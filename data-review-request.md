# Data review request: `quick_suggest.supports_redirect_ads`

Bug: [2107158](https://bugzilla.mozilla.org/show_bug.cgi?id=2107158)
Revision: [D353921](https://phabricator.services.mozilla.com/D353921)

1. **What questions will you answer with this data?**
   - How many sponsored Suggest impressions and clicks come from clients that cannot show ads with redirects (for example, clients with uBlock Origin)?
   - Does the Merino filter for these clients work as designed? Clients that send false must not get impressions for ads with redirects.
   - What is the effect of the filter on impressions, clicks, and revenue?

2. **Why does Mozilla need to answer these questions? Are there benefits for users?**
   Many ads go through one or more redirects on the path to the landing page. These redirects are not malicious. Mozilla controls which sponsored suggestions are shown, and reviews their redirects before approval and regularly. The redirects are a common practice in the ads industry, so that each party in the sale (for example, the advertiser and the ad network) can attribute the click.

   Some ad-blocking add-ons, for example uBlock Origin, block these redirects. Today, users with these add-ons still see sponsored suggestions. When they click one, the add-on shows a large warning page, not the landing page. This is a bad user experience.

   Firefox now tells Merino not to serve ads with redirects to these users. This field lets us confirm that the fix works, and that these users no longer get the warning page after a click.

3. **What alternative methods did you consider?**
   - Measure on the Merino server only. Merino knows what it served, but it does not know about impressions or clicks. Merino also cannot measure suggestions from offline mode (Remote Settings data). It only sees online requests, and on desktop these come only from the US today. By design, for privacy, Merino data cannot be joined to the ads revenue pings (the `quick-suggest` ping).
   - A separate ping. A new ping is too much for one boolean field, and it cannot be joined to impressions and clicks either.

4. **Can current instrumentation answer these questions?**
   No. No current metric records whether the client can show ads with redirects.

5. **List all proposed measurements and indicate the category of data collection for each measurement.**

   | Measurement | Description | Data collection category | Tracking bug |
   |---|---|---|---|
   | `quick_suggest.supports_redirect_ads` (boolean) | The value Firefox sent to Merino for the query that showed the suggestion (the same for all queries in a urlbar session). False when a listed add-on is active, or when the check failed. Not set when no Merino request was made for the query, for example when online Suggest is disabled and Firefox shows only offline suggestions. | Category 1: technical data (see note) | [2107158](https://bugzilla.mozilla.org/show_bug.cgi?id=2107158) |

   Note for the data steward: we chose Category 1 (technical), because the value is compatibility information about add-ons (third-party software) that interact with Firefox. It does not record which add-on, and it is also false when the check fails. The value tells if an add-on from a short list of known redirect-blocking add-ons is active. The list is in the `ads-config` Remote Settings collection. It does not tell if any other ad blocker is installed, and many ad blockers are not on the list. The add-on ID is not recorded. Only the boolean is recorded. The `quick-suggest` ping cannot be joined to other pings by design, `context_id` is disabled, and the ping is sent through OHTTP. 

   With access to the `supports_redirect_ads` boolean value being sent in the request, and using the public Remote Settings list of redirect-blocking ad-blockers, it is possible to derive that a user does or does not have one or more of the add-ons listed. If the add-on list only has a single entry, it is possible to derive whether a user does or does not have that particular add on installed. I think this is okay because the boolean is only traveling via the `quick-suggest` impression and click ping which is not joinable to any client identifiers or specific users, so even if we can derive add-on state, we have no way to connect it to users. I'd love confirmation from the data stewards here.

6. **Please provide a link to the documentation for this data collection.**
   The Glean Dictionary entry for `quick_suggest.supports_redirect_ads`, after the patch lands. The definition is in `browser/components/urlbar/metrics.yaml`.

7. **How long will this data be collected?**
   Permanently, as for the other `quick-suggest` ping fields. The ads team (ads-eng@mozilla.com) owns it.

8. **What populations will you measure?**
   All channels, all locales, and all regions where sponsored Suggest is enabled. Only users who have sponsored Suggest enabled send the ping. Private windows do not send the ping.

9. **If this data collection is default on, what is the opt-out mechanism for users?**
   The `quick-suggest` ping is sent only when sponsored Suggest is enabled. Users can disable sponsored suggestions in Settings. This also disables the ping.

10. **Please describe how you will analyze this data.**
    Compare impressions, clicks, and CTR between the two values, by advertiser and by date. Compare the share of `false` impressions for ads with redirects before and after the Merino filter starts.

11. **Where do you intend to share the results of your analysis?**
    Inside Mozilla only. Under the ads data handling tiers, the ping data and the analysis by advertiser are Category 2 ads data, shared with the ads teams (which include the Sponsored Suggest team). Aggregated results with no advertiser or client identifier (for example, by date and country) are Category 1, and can be shared in business reviews.

12. **Is there a third-party tool (i.e. not Glean or Telemetry) that you are proposing to use for this data collection?**
    No.

## Related data flow (not telemetry)

Firefox also sends `supports_redirect_ads=true|false` as a parameter on Merino requests. By default, these requests go through Oblivious HTTP (OHTTP): the relay cannot read the request, and Merino does not see the client's IP address. This is a server request, not telemetry, and it does not need a separate data review. Merino uses the value only to choose which ads to serve.
