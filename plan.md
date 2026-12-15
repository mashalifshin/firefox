# SPONS-537: plan to land `supports_redirect_ads`

Target: Firefox 165 is fine and probably more realistic, because of the end-of-year break and the data review. Firefox 164 only if the reviews finish before the 164 soft freeze. We do not push the reviewers.

## Status on 2026-12-17

- Meta bug: 2107156.
- Stack in review, on branches `spons-558-ads-redirect-support`, `spons-557-ads-config-dump`, and `spons-561-redirect-ads-merino-param`:
  1. Revision 1, ads component: bug 2107015, D353750, `#urlbar-reviewers`. The two review-bot comments are done.
  2. Revision 2, `ads-config` dump: bug 2107157, D353909, `#remote-settings-reviewers`.
  3. Revision 3, session check, Merino param, and ping field: bug 2107158, D353921. Reviewers: mak (`#urlbar-reviewers` rotation) and `sensitive-data-review` (tagged `data-classification-high`). The data review request is comment 2 on bug 2107158.
- Collection: live in prod (bug 2106131, confidential). The first record `redirect-blocker-ublock-origin` (`uBlock0@raymondhill.net`) is live in prod `main` since 2026-12-17.
- Prototype: branch `spons-537-ad-blocker-aware-client-prototype` on the fork. It does not land.
- Decided: we ship a dump (SPONS-557).
- Decided: no off-by-default pref.
- Decided: until the ads component and `#ads-reviewers` exist, use `Firefox :: Address Bar` and `#urlbar-reviewers`. The follow-up is in the `mots.yaml` Jira ticket.
- Decided: the ping field is not set when no Merino request was made for the query (not `false`). SPONS-564 is updated to agree.

## Now

| # | Item | Owner |
|---|---|---|
| 1 | Get the stack reviewed: D353750, D353909, D353921. Answer review comments, then `moz-phab submit` again. | you, reviewers |
| 2 | Confirm in Merino: a missing value means false, and the filter does not start before the Firefox release with this change reaches users. | you |
| 3 | Ads ownership: request the `Firefox :: Ads` component and the `#ads-reviewers` group, and get team accounts. Then do the `mots.yaml` Jira ticket. | you, ads team |

Later: check if uBlock Origin Lite (probably `uBOLite@raymondhill.net`) blocks the same redirects. If it does, add a second record.

## Before the stack lands

1. Done on 2026-12-18: `manual-test.md` steps 1 to 4 pass on a local build of the `spons-561-redirect-ads-merino-param` branch, with the prod server. Do it again if the code changes in review.
2. Check that the Merino item is confirmed.
3. If the data stewards have not approved D353921 when the rest is accepted, move the ping field to a separate revision, and land revision 3 without it.
4. Land the stack with Lando ("View Stack in Lando"). Start SPONS-563 (measure the delay) in Nightly the next day.
5. After it lands, tell the downstream data team about the new field.

## Notes

**A. Dump.** The file is `services/settings/dumps/main/ads-config.json`, with a line in the browser-only list in `services/settings/dumps/main/moz.build`. The periodic-updates bot keeps it current from prod. It must hold the real prod record. Change the `realClient` test in `test_RedirectAdSupport.js`, because an empty database will load the dump. The Remote Settings team usually reviews dump changes.

**B. Empty list.** An empty list means that no add-on blocks redirects, so the value is `true`, also with uBlock Origin. Do not delete the last `redirect-blocker` record in prod while revision 3 is live.

**C. Ping field.** `data_sensitivity` stays `technical`. We opt in to `data-classification-high`, as for all ads-related ping fields, so `data-stewards` is a blocking reviewer. The Merino API docs (`browser/components/urlbar/docs/firefox-suggest-telemetry.md`) list `supports_redirect_ads`.

**D. Notes files.** This file is untracked on the revision branches. Do not add it to a revision commit.
