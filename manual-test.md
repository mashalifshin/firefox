# SPONS-537: manual test of `supports_redirect_ads`

This procedure runs a local Firefox build of the prototype branch, with the real `ads-config` Remote Settings collection. It shows the `supports_redirect_ads` param in the Merino requests.

Note: the queries go to the production Merino server, as with any Nightly build.

## Setup

1. Build Firefox:

   ```sh
   ./mach build
   ```

2. Make a new test profile in `artifacts/` (git ignores this folder). Do not use a profile from an earlier test, because it can have fake `ads-config` data in its local database.

   ```sh
   mkdir -p artifacts/redirect-ads-profile
   ```

3. Write this `artifacts/redirect-ads-profile/user.js`. The prefs turn on online sponsored Suggest and the debug logs. The `services.settings` log shows when Firefox loads the dump or syncs:

   ```js
   user_pref("browser.urlbar.quicksuggest.enabled", true);
   user_pref("browser.urlbar.amp.featureGate", true);
   user_pref("browser.urlbar.quicksuggest.online.available", true);
   user_pref("browser.urlbar.quicksuggest.online.enabled", true);
   user_pref("browser.urlbar.suggest.quicksuggest.all", true);
   user_pref("browser.urlbar.suggest.quicksuggest.sponsored", true);
   user_pref("browser.search.region", "US");
   user_pref("browser.urlbar.loglevel", "All");
   user_pref("browser.ads.redirectAdSupport.loglevel", "All");
   user_pref("services.settings.loglevel", "debug");
   user_pref("devtools.console.stdout.chrome", true);
   user_pref("devtools.chrome.enabled", true);
   ```

4. Choose the Remote Settings server:

   - **Prod** (default): has the `redirect-blocker-ublock-origin` record since 2026-12-17. Add no prefs.
   - **Stage with preview**: use this to test a new or changed record before it is approved. After **Request review** on stage, the record is in `main-preview`. Add these prefs to `user.js`:

     ```js
     user_pref("services.settings.server", "https://firefox.settings.services.allizom.org/v2");
     user_pref("services.settings.preview_enabled", true);
     ```

     Firefox uses the stage signing root for an `allizom.` server automatically. Local builds and Nightly accept these prefs. Beta and Release also need the environment variable `MOZ_REMOTE_SETTINGS_DEVTOOLS=1`.

5. Start Firefox. Do not use `--setpref`, because it does not work with `--profile`.

   ```sh
   ./mach run --profile artifacts/redirect-ads-profile > artifacts/run.log 2>&1
   ```

6. Check which records Firefox will get from the server:

   ```sh
   # Prod
   curl -s "https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/ads-config/changeset?_expected=0" | jq '.changes'
   # Stage, preview
   curl -s "https://firefox.settings.services.allizom.org/v1/buckets/main-preview/collections/ads-config/changeset?_expected=0" | jq '.changes'
   ```

   Note: Firefox has a dump of the prod records (`services/settings/dumps/main/ads-config.json`). On prod, a new profile gets the records from the dump first, not from the server.

## Where to see the result

- In the Browser Console (Cmd+Shift+J on macOS, Ctrl+Shift+J on Windows and Linux).
- In `artifacts/run.log`, because `devtools.console.stdout.chrome` sends chrome console output to stdout. To filter it:

  ```sh
  grep -E "supports_redirect_ads|RedirectAdSupport" artifacts/run.log
  ```

Two types of log lines are important:

```
console.debug: RedirectAdSupport: "supportsRedirectAds" ({value:true, durationMs:1.23})
console.debug: URLBar: MerinoClient [SuggestBackendMerino]: "Fetch details" ({query:"am", ..., url:"https://merino.services.mozilla.com/api/v1/suggest?q=am&country=US&locale=en-US&supports_redirect_ads=true&sid=...&seq=0"})
```

Firefox sends the request over OHTTP, so a `"Sending request using OHTTP"` line follows. The URL in `"Fetch details"` is the URL inside the OHTTP request.

## Before each query: start a new urlbar session

The value is checked one time for each urlbar session. A session ends when the address bar loses focus, or when you pick a result. To end a session, click in the page. Then type in the address bar again.

Esc does not end a session, because the address bar keeps focus.

## Steps

### Step 1: first query, uBlock Origin not installed

Type `amazon` in the address bar.

Expected:
- The local database is empty, so the first check loads the records from the dump. With the `services.settings` log, you see `main/ads-config imported 1 records from dump`. On stage, Firefox does not use the dump, so the first check syncs from the server.
- `value:true`, and `supports_redirect_ads=true` in each Merino request.
- All Merino requests in the session have the same `sid`, and `seq` increases by 1.

### Step 2: install uBlock Origin

Install uBlock Origin from addons.mozilla.org. Start a new session, and type `amazon`.

Expected: `value:false`, and `supports_redirect_ads=false` in each Merino request.

### Step 3: disable uBlock Origin

Disable uBlock Origin in `about:addons`. Start a new session, and type `amazon`.

Expected: `value:true` again.

### Step 4: a change on the server

After a record changes on the server (for example, after approval, or a new record), force a sync in the Browser Console:

```js
const { RemoteSettings } = ChromeUtils.importESModule("resource://services-settings/remote-settings.sys.mjs");
await RemoteSettings("ads-config").sync();
```

If the server has new data, the sync sends a `"sync"` event, and the module replaces its list with no restart. If the local data is current, the sync sends no event, and the list does not change. Start a new session, and type `amazon`. The value uses the new list.

## Other checks you can do

- **Change during a session:** In one session, type `am`, then enable uBlock Origin, then continue to type. The value does not change until the next session.
- **Sponsored Suggest disabled:** Set `browser.urlbar.suggest.quicksuggest.sponsored` to false. The Merino requests do not have the param, and no `RedirectAdSupport` line shows.
- **Fake data (no server change):** Paste this in the Browser Console. It writes the records to the local database, and sends the same event as a real sync. Use `const records = [];` to test an empty list.

  ```js
  const { RemoteSettings } = ChromeUtils.importESModule("resource://services-settings/remote-settings.sys.mjs");
  const client = RemoteSettings("ads-config");
  const records = [{ id: "redirect-blocker-ublock-origin", type: "redirect-blocker", "redirect-blocker": { addon_id: "uBlock0@raymondhill.net" } }];
  await client.db.importChanges({}, Date.now(), records);
  await client.emit("sync", { data: { current: records } });
  ```

- **Reset the local data:** Run `await RemoteSettings("ads-config").db.clear();` in the Browser Console, then restart Firefox. Or delete the profile folder. The module keeps its list in memory, so `db.clear()` has no effect until the restart. After the restart, the next check loads the dump again.

## Earlier finding: a missing collection gave `true` (fixed)

Before the collection existed, `get()` returned an empty list when the sync failed, and every session sent `true`. `RedirectAdSupport` now calls `get({ emptyListFallback: false })`, so a failed sync gives `false`, and the next session tries again. With the dump, this occurs only when there is no dump, for example with a server other than prod. The `realClient` task in `test_RedirectAdSupport.js` covers this.
