# Changelog

## 0.13.0-beta.3.23 - Trula.io provider

- Added Trula.io as a donation provider: donations arrive over the official Trula WebSocket (`wss://trula.io/ws/api`) in push mode, with no API polling in normal operation.
- The provider uses the same managed WebSocket transport introduced in Hotfix 22, so Trula works on Wine and on Windows systems with the broken system WebSocket component.
- A REST fallback (`GET /api/v1/public/events`) activates only while the WebSocket is unavailable; the first snapshot is used as a baseline, so old history from the 7-day log is never replayed as new alerts.
- Point-redemption events (`type=redemption`) are ignored; only donations are forwarded to Streamer.bot events. A dedicated `donconnect.donation.trula` trigger was registered.
- Connect the provider on the DonConnect providers page with a secret token from the Trula dashboard ("Integration" section, `events:read` permission only), or via the `SetupTrula` action with the `trulaToken` argument.
- Provider diagnostics show the active transport (`websocket` or `rest-polling`), and invalid tokens stop retries with a clear message instead of looping.
- Fixed a spurious "Widget Test" donation alert in OBS every time the widget server restarted: the alert page now resyncs silently when the event counter resets instead of treating the placeholder donation as a new event.

## 0.13.0-beta.3.22 - DonatePay over Centrifugo

- DonatePay RU donations now arrive over the official Centrifugo WebSocket (`wss://centrifugo.donatepay.ru`), delivering instantly and bypassing the REST "1 request per 20 seconds" limit that previously caused `429 Too Many Requests` disconnects.
- The WebSocket transport is implemented in managed code and does not depend on the system `WebSocketProtocolComponent`, so it also works on Wine and on Windows systems affected by the system WebSocket error.
- Connection and subscription tokens are requested via `POST /api/v2/socket/token`, the channel is `$public:<user id>`, the user id is taken from the JWT claim, and sessions are refreshed before the 6-hour expiry.
- The REST fallback (`/api/v1/transactions`) only activates while Centrifugo is unreachable and now honors `Retry-After`; every `/api/v1` call goes through one shared 21-second window that survives provider restarts.
- DonatePay rate-limit replies rendered as HTML pages are no longer misreported as invalid API keys.
- The minimum DonatePay REST polling interval was raised from 10 to 25 seconds, the default is now 25 seconds, and the immediate REST request on every provider save was removed.
- Provider diagnostics now show the active transport (`centrifugo` or `rest-polling`) and the subscribed channel.

## 0.13.0-beta.3.21 - local DonationAlerts hotfix

- Replaced DonationAlerts `ClientWebSocket` event delivery with the official `/api/v1/alerts/donations` REST endpoint, avoiding `System.Net.WebSockets.WebSocketProtocolComponent` initialization failures on affected Windows systems.
- DonConnect checks for new donations every five seconds, remaining well below the documented API limit of 60 requests per minute.
- Added persisted last-donation tracking and a safe baseline: a fresh installation does not replay old history, while reauthorizing the same account keeps its cursor and catches donations received during downtime.
- Large backlogs are scanned through up to 45 history pages without advancing the cursor before a safe boundary is found; `429` responses honor `Retry-After`.
- On stop or reconnect, the previous DonationAlerts polling loop finishes before the new one starts and can no longer advance the cursor silently.
- Refreshed access tokens are now revalidated through the DonationAlerts profile endpoint; ordinary network failures are no longer reported as successful refreshes.
- Only authorizing a different account or fully resetting DonationAlerts clears the saved history cursor.

## 0.13.0-beta.3.20 - local test build

- Reworked the provider connection page in DonConnect's dark theme, including cards, inputs, status messages, and the mobile layout.
- Streamlabs now validates a real Donations API JSON response, rejects redirects to the public website, and proactively refreshes OAuth access tokens.
- Fixed Streamlabs diagnostics to use the current `accessToken` setting while retaining legacy `token` compatibility.
- Added local ODA sign-in with account login/e-mail and password. The password is sent directly to ODA, never persisted, and cleared from the form after each attempt.
- ODA now persists and refreshes its access/ID and refresh tokens, validates them through the History API, and accepts payment events only.
- ODA `major` + `minor` amounts are parsed as decimals, so `2` and `99` become `2.99` rather than `299`.
- Initial ODA synchronization now baselines only the newest events instead of replaying older history pages as fresh donations.
- Manually replacing an OAuth token no longer reuses the refresh token or expiry timestamp from a previously connected account.
- Saving or resetting one provider no longer clears unsaved fields in other cards, and required credentials are validated before settings are written.

## 0.13.0-beta.3.19 - DonConnect Beta 3 Hotfix 19

- Update checks now run once per Streamer.bot launch and no longer post update messages to chat.
- When GitHub contains a newer version, DonConnect shows a dedicated popup with its version, release type, and short release notes.
- The popup offers `Download now` and `Cancel`; downloading opens the matching GitHub release page.
- Version comparison now handles hotfix, beta/RC, and stable release precedence. No popup is shown when the installed version is current.
- The update popup supports Russian, English, and Ukrainian Windows UI languages.

## 0.13.0-beta.3.18 - local test build

- Fixed DonConnect startup with Streamer.bot: the main C# module is now precompiled on application start, so `Init()` reliably starts the local widget server and enabled providers without opening the editor.
- Kept `DonConnect - Auto Start` as a fallback and made it call a dedicated idempotent startup method without restarting connections that are already running.
- Runtime instance locking is now process-local instead of persisted to disk, preventing a stale lock after a crash or reboot from delaying provider startup.

## 0.13.0-beta.3.17 - local test build

- Rebuilt the DonationAlerts card as a large four-step setup flow with a dedicated Redirect URL copy control and clear Client ID/Secret examples.
- Added per-provider Save and Reset controls; resetting one provider does not change any other connection.
- Replaced the ambiguous Streamlabs token setup with the official OAuth v2 flow using `donations.read`, user-owned app credentials, refresh tokens, and real API validation.
- Improved DonationAlerts recovery after VPN/network changes with system proxy support, WebSocket keepalive, and fresh token reads on reconnect.
- Added a separate `/donconnect/milestones` OBS widget with up to 10 goal stages, segmented progress, a completed checklist, and profile persistence.

## 0.13.0-beta.3.16 - DonConnect Beta 3 Hotfix 16

- The provider connection page no longer saves an empty/unchecked state after a load error or `Failed to fetch`; Save is disabled until the current settings are loaded.
- Provider diagnostics now distinguishes enabled providers with errors from truly disabled providers.
- Hardened HTTP networking for DonationAlerts, DonatePay, and other HTTP providers with TLS 1.2, no `Expect: 100-continue`, stable timeouts, and a DonConnect `User-Agent`.
- DonationAlerts no longer overwrites an existing refresh token when the API refresh response only contains a new access token.
- Fixed comma/locale amount parsing: values like `2,99 EUR`, `2.99 USD`, and `1 234,56` now convert as decimals instead of whole numbers.
- Removed historical/all-time Bits-style sections from DonConnect Credits so Beta 3 Credits remain stream-session oriented.

## 0.13.0-beta.3.15 - DonConnect Beta 3 Hotfix 15

- The timer widget no longer shows the last-donor line; that block remains goal-only.
- The default donation alert layout is centered more tightly so first-run elements do not appear shifted.
- Cleared old provider values from setup actions (`Client ID`, `Client Secret`, JWT, API keys, access tokens, and custom endpoint), so the importable `.sb` no longer contains data from the test machine.
- Added `BETA3_CLOUD_REFERENCE_RU.md` as a complete Beta 3 feature reference for the future DonConnect cloud version.

## 0.13.0-beta.3.14 - DonConnect Beta 3 Hotfix 14

- Timer decorative images are now separated from goal decorative images, so timer reset/upload no longer affects goal artwork.
- Fixed timer decor layer bindings in the direct preview editor, including move, resize, rotate, and reset.
- Repacked `DonConnect.Beta3.sb` so the Streamer.bot import contains hotfix 14 code.

## 0.13.0-beta.3.13 - DonConnect Beta 3 Hotfix 13

- Donation logs now use the compact daily line format: `dd/mm/yy - donor - amount currency - platform - message`.
- Moved the OBS Dock log-folder button next to Refresh and renamed it to Open logs.
- Moved the OBS Dock editor tab to the end of the editor navigation.
- Fixed goal preview resizing for the goal bar and goal text layers, including multi-selection reset behavior.
- Fixed timer preview layer selection for providers and hidden timer layers; timer-only mode no longer shows the last donation line.
- Added decorative image controls for donation alerts, timer, and leaderboard.

## 0.13.0-beta.3.12 - DonConnect Beta 3 Hotfix 12

- Fixed direct preview resizing for layered widgets: resizing one alert/goal/timer element now preserves the visual positions of the other editable layers.
- Stabilized donation alert layout slots so increasing donor, amount, platform, message, or media size no longer pushes neighboring alert elements.

## 0.13.0-beta.3.11 - DonConnect Beta 3 Hotfix 11

- Unified daily donation log paths: real donation logs and the editor/OBS Dock "open logs" button now use the same DonConnect data folder.
- Added height resizing for the goal/timer panel background in the direct preview editor.
- Rechecked direct preview editing, widget startup retries, profile export/import coverage, provider-secret exclusion, and embedded browser JavaScript before repacking Beta 3.

## 0.13.0-beta.3.10 - DonConnect Beta 3 Hotfix 10

- Hardened local widget server startup: DonConnect now retries startup and runs a watchdog after Streamer.bot starts, so OBS widgets should not require opening the editor to recover.
- Automatic Credits/leaderboard session reset now also runs from DonConnect startup with retries while Streamer.bot HTTP Server is still becoming available.
- Added a donation log folder button to the OBS dock.
- Renamed the editor OBS Dock log button to make daily donation logs easier to find.

## 0.13.0-beta.3.9 - DonConnect Beta 3 Hotfix 9

- Renamed the stream-start reset action to `DonConnect - Stream Start Reset`; it now resets Credits and leaderboard only once per local day.
- A repeated `Stream Online` event on the same day, such as after a short outage or quick stream restart, no longer clears Credits and leaderboard again.
- Manual Credits reset is now strict: if Streamer.bot HTTP Server does not answer `/ClearCredits`, DonConnect reports failure instead of treating the reset as successful.
- Leaderboard auto-reset on startup is also protected from repeated same-day resets.

## 0.13.0-beta.3.8 - DonConnect Beta 3 Hotfix 8

- Added a small “Reset credits” button to the OBS dock. It clears DonConnect credits and calls Streamer.bot’s native Credits reset when its HTTP Server is available.
- Added a `DonConnect - Reset Credits` action that can be assigned to `Twitch -> Channel -> Stream Online` for stream-start Credits resets.
- Prevented stale Streamer.bot Credits file cache from immediately reappearing after a manual credits reset.
- Rechecked Beta 3 critical paths: local server startup, media-preserving profiles, daily donation logs, provider secrets, timer, goal, and direct preview editing.

## 0.13.0-beta.3 - DonConnect Beta 3

- Added a separate goal deadline timer inside the goal widget. It is disabled by default, uses an end date/time, can be moved in preview, and has its own layer.
- Made Streamer.bot Credits filtering safer: if a Streamer.bot settings schema is not recognized, DonConnect no longer treats missing section arrays as disabled sections.
- Removed bundled DonationAlerts application credentials; users now connect through their own DonationAlerts app.
- Improved startup resilience: the widget/editor server starts independently from provider startup failures.
- Updated the DonationAlerts provider page with app-creation guidance, Redirect URL instructions, and Client ID/Secret validation before authorization.
- Clarified widget profile export/import: used media files are included, provider tokens are not.
- Confirmed provider status: Streamlabs, Donate.Stream, deStream, and the existing providers remain active; StreamEngine stays marked as in development.

## 0.12.1-beta.2.8 - DonConnect Beta 2 Hotfix 8

- Fixed Credits speed logic: the slider now behaves as speed, so moving it right makes Credits faster.
- DonConnect Credits now resolves donor names from `name`, `donor`, `user`, and related aliases instead of falling back to `Viewer`.
- Long Credits rolls auto-accelerate unless “Do not speed up long credits” is enabled.
- Improved installed Windows/custom font fallback for family names with `Regular/Bold/Italic` suffixes.
- Fixed grouped preview movement so nested selected elements no longer move at double speed.
- Prevented alert/goal text and media from being clipped while resizing in the preview editor.
- Made leaderboard slide transitions smoother.
- Updated the import package with the Hotfix 8 code.

## 0.12.1-beta.2.7 - DonConnect Beta 2 Hotfix 7

- Made the provider connection page compact and collapsible, with diagnostic connection status in each header.
- Added navigation between the widget editor and provider setup, direct DonatePay API links, and a StreamEngine placeholder.
- Added direct move, eight-handle resize, rotation, and per-element reset for alert, goal, and timer previews.
- Added an optional alignment grid, canvas center axes, and selected-element center guides without snapping.
- Enabled direct manipulation for alert and goal images.
- Removed direct preview controls from Credits and Leaderboard until those editors are ready for element-level manipulation.

## 0.12.1-beta.2.6 - DonConnect Beta 2 Hotfix 6

- Credits now follow the enabled sections in Streamer.bot Credits settings; roll duration is calculated from the amount of content.
- Added a local JSON backup for provider settings, tokens, and goal/timer state next to Streamer.bot.
- Fixed decimal opacity persistence and added leaderboard text alignment.
- Added independent X/Y controls for donor, amount, message, and platform in donation alerts.
- Fixed manual fallback currency conversion and made timer tests use the production conversion path.
- Added widget profile export/import without provider secrets; used alert media files are included.
- Added a browser-based provider connection page that never returns saved secrets to the browser.
- Added direct drag and resize editing for supported preview elements.
- Made recommended OBS Browser Source dimensions more prominent.

## 0.12.1-beta.2.5 - DonConnect Beta 2 Hotfix 5

- Fixed test Credits being replaced by the regular `credits.cache` on the next poll.
- The test button now toggles a stable test mode and restores live Streamer.bot Credits on the second click.
- Streamer.bot Credits and DonConnect donations are now rendered together.
- Removed duplicate Streamer.bot section controls from the DonConnect editor; section visibility remains managed in Streamer.bot.
- Added DonConnect donation-section controls for title, donor names, amounts, platforms, and messages.
- Live mode no longer inserts fake donation rows when DonConnect has no donation history.

## 0.12.1-beta.2.4 - DonConnect Beta 2 Hotfix 4

- Fixed severe Credits widget stuttering caused by blocking Streamer.bot HTTP requests and repeated full DOM rebuilds.
- DonConnect now reads the local Streamer.bot `data/credits.cache` first and uses short background HTTP requests only as a fallback.
- Restored the complete Streamer.bot Credits section list, including empty sections, roles, Hype Train, Bits, rewards, groups, and custom sections.
- Fixed Credits section checkboxes returning to their previous state after saving or reloading.
- Saving Credits settings no longer forcibly restarts the rolling animation.

## 0.12.1-beta.2.3 - DonConnect Beta 2 Hotfix 3

- Added separate donation voice toggles for donor name, amount, platform, and message.
- The selected speech lines are saved to JSON and apply to real donations, the voice test button, and fallback browser TTS.
- All speech lines remain enabled by default to preserve existing behavior.

## 0.12.1-beta.2.2 - DonConnect Beta 2 Hotfix 2

- Fixed donation alert text-to-speech by loading `System.Speech` correctly and adding a Windows SAPI fallback.
- The voice test button now returns a real result and shows the speech engine or error.
- The editor now lists server-side Windows voices that DonConnect can actually use.
- If an old saved voice is unavailable, DonConnect falls back to the default Windows voice instead of staying silent.

## 0.12.1-beta.2.1 - DonConnect Beta 2 Hotfix 1

- Fixed donation text-to-speech by using Windows voices from DonConnect itself.
- Added voice toggle, voice selection, and a voice test button to the donation alert editor.
- Added a mini goal bar, goal reset button, and mini timer to the OBS dock.
- Fixed manual refresh in the OBS dock.
- Updated README instructions with right-click **Test Trigger** startup steps and upgrade notes.

## 0.12.1-beta.2 - DonConnect Beta 2

- Added the built-in browser widget editor served by the Streamer.bot extension itself.
- Added OBS widgets for donation alerts, goal, timer, credits, leaderboard, and compact OBS dock panel.
- Added media library, alert replay history, custom test alert, text-to-speech support, and blacklist filtering.
- Added more configurable goal, timer, credits, and leaderboard editors with presets and live preview.
- Added local JSON settings stored in the DonConnect folder next to Streamer.bot.
- Added startup update check using `version.json` from GitHub.
- Added ODA beta setup notes and duplicate-provider warnings for aggregator scenarios.
- Replaced older install artifacts with one Beta 2 import file: `DonConnect.Beta2.sb`.

## 0.8.1-beta

- Initial public beta build.
