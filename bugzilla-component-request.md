# Bugzilla component request

File this in `bugzilla.mozilla.org :: Administration`. Agree on the TODO items with the ads team first.

**Summary:** Please create the component Firefox :: Ads (name TBD)

**Description:**

Please create a new component for Firefox desktop ads code that more than one surface can use (sponsored Suggest now, New Tab later). The code is in `browser/components/ads/`.

- Product: Firefox
- Component name: TODO (for example "Ads")
- Description: Shared Firefox desktop code for ads, for example the check for add-ons that block ad redirects. Not for New Tab or urlbar UI bugs.
- Triage owner: TODO
- Default assignee: nobody@mozilla.org
- Default QA contact: none
- Watchers / mailing list: TODO (for example ads-eng@mozilla.com)

## Reviewers (not part of the BMO request)

Agree with the ads team on one of these:

- A new Phabricator group, for example `#ads-reviewers`. A Phabricator admin creates it.
- An existing group that already reviews ads code.

When the component exists, change `BUG_COMPONENT` in `browser/components/ads/moz.build`, and add the reviewer group to the review rules for that directory.
