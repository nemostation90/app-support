# Remote ad configuration (`ads.json`)

`ads.json` in this folder is served at
`https://nemostation90.github.io/app-support/config/ads.json`. Apps that support it read it in the
background and look up their own bundle id. It lets you change an app's **ad unit IDs** or switch ads
off without shipping an update.

## Format (schema 1)

```json
{
  "_comment": "...",
  "schema": 1,
  "updated": "2026-12-12",
  "apps": {
    "com.example.app": {
      "enabled": true,
      "units": {
        "banner": "ca-app-pub-5016211312697811/1234567890",
        "interstitial": null,
        "appOpen": "off",
        "rewarded": "ca-app-pub-5016211312697811/2345678901"
      },
      "minBuild": 12
    }
  }
}
```

- `schema`: stays `1`. Only raise it for a change old apps must not read: an app that sees a higher
  number than it knows ignores the whole file.
- `updated`: the date of your last edit (for you; apps don't use it).
- `apps`: one entry per app, keyed by its exact bundle id.
  - `enabled`: `false` = no ads at all in that app (master switch). Missing = `true`.
  - `units`: any of `banner`, `interstitial`, `appOpen`, `rewarded`.
    - an ad unit ID (`ca-app-pub-<16 digits>/<10 digits>`) = use this unit,
    - `"off"` = don't show this format,
    - `null` or left out = use the ID built into the app.
  - `minBuild` (optional): only builds with this build number (`CFBundleVersion`) or higher use the
    entry; older builds keep their built-in IDs. Must be a plain number (`12`, not `"12"`): an entry
    whose `minBuild` can't be read is ignored completely.
- Unknown keys are ignored, so you can add notes (e.g. `"_note": "..."`) anywhere.

## How to…

- **Add an app:** add `"<bundle id>": { "enabled": true, "units": { ... } }` under `apps`. Copy the
  IDs the app has built in (its `Config/AdMob-Release.xcconfig`) so nothing changes on day one. The app
  must also contain the reader (Gridwright 1.1.0 build 11 is the first).
- **Change an ID:** replace the value under `units`. Use a unit from **the same AdMob app** (same
  publisher number `ca-app-pub-5016211312697811`) as the build.
- **Switch one format off:** `"interstitial": "off"`. Back on: put the ID back (or `null` for the
  built-in one).
- **Switch all ads off:** `"enabled": false`.
- Before committing, check the JSON: `python3 -m json.tool config/ads.json`. A broken file is
  ignored by every app (they keep their last good copy), so a typo is safe but has no effect.

## What the file cannot do

- **The AdMob app ID** (`GADApplicationIdentifier`) is read by Google's SDK from the app's Info.plist at
  launch; it cannot come from this file. A unit only serves under the AdMob app it belongs to, so the
  file can swap units **within the AdMob app/account the build was made for**. It cannot move a shipped
  build to another AdMob account — that needs an app update.
- **Another publisher's IDs are refused.** Each app accepts only units of the publisher of its own
  built-in app ID, plus never Google's demo IDs in a store build. A refused field falls back to the
  built-in ID; the rest of the entry still applies.
- No code, features, ad placement or frequency: only unit IDs and on/off.

## How long a change takes

1. GitHub Pages publishes the commit within a few minutes, and its CDN may serve the old copy for up to
   about 10 minutes more.
2. An app fetches the file at most once per launch and at most every 6 hours, and only for free users
   (Pro users never download it).
3. A new copy is used from the **next launch** after it was downloaded.

So a typical daily user gets a change within a day or two (the launch that downloads it, then the next
launch). Someone who doesn't open the app keeps the old IDs until they do. If the file is unreachable,
apps keep their last good copy (or the built-in IDs on a fresh install).

## Privacy

The request is a plain GET of this static file: no query parameters, cookies, user data or device
identifiers, and a generic user agent. The file contains no personal data.
