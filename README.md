# DonConnect Beta 3

## Описание на русском

DonConnect - расширение для Streamer.bot, которое принимает донаты с разных площадок и приводит их к одному формату для Streamer.bot, OBS-виджетов, цели, таймера, титров и лидерборда.

Beta 3 включает встроенный браузерный редактор виджетов, OBS-док с последними донатами, донат-алерты, цель, таймер, титры, лидерборд, медиатеку, фильтр запретных слов и проверку новых версий. Пользователю не нужно устанавливать Node.js, npm, Python, Docker, Electron или отдельный сервер: редактор запускается самим расширением локально на `127.0.0.1`.

- Русская инструкция: [README_RU.md](README_RU.md)
- Патчноут Beta 3: [PATCH_NOTES_RU.md](PATCH_NOTES_RU.md)
- Файл для установки: [DonConnect.Beta3.sb](DonConnect.Beta3.sb)

## Быстрый запуск для тестеров

1. Скачайте `DonConnect.Beta3.sb`.
2. В Streamer.bot нажмите **Import**.
3. Перетащите файл в окно импорта или вставьте его содержимое в **Import String**.
4. После импорта откройте **DonConnect Widgets** -> `DonConnect - Widget Editor`.
5. Нажмите правой кнопкой по **Command Trigger** и выберите **Test Trigger**.
6. Редактор откроется в браузере, а ссылки для OBS можно скопировать прямо внутри редактора.

Можно ставить поверх прошлой версии, но для чистого теста лучше удалить старые группы/actions DonConnect и импортировать Beta 3 заново. Горячую клавишу можно назначить вручную на action `DonConnect - Widget Editor`, например `Ctrl+Alt+D`.

---

DonConnect is a Streamer.bot extension for receiving donations from several services and exposing them in one shared format for Streamer.bot actions, OBS widgets, goals, timers, credits, and leaderboards.

## Quick Start: Tokens And API Access

### DonationAlerts And Other Providers

1. Import `DonConnect.Beta3.sb` into Streamer.bot.
2. Find the action `DonConnect - Подключение площадок`.
3. Right-click its **Command Trigger** and choose **Test Trigger**.
4. The unified provider connection page will open in your browser.
5. For DonationAlerts, follow the four large steps in its card: copy the Redirect URL, create an app, paste Client ID and Client Secret, then authorize.
6. For Streamlabs, create an OAuth app, use `http://127.0.0.1:8598/donconnect/streamlabs/callback/`, whitelist your account while the app is unapproved, paste Client ID and Client Secret, then authorize.
7. For ODA, enter the login/e-mail and password for the ODA account and click **Connect ODA**. Local DonConnect forwards the password only to `auth.oda.digital`, never writes it to settings or logs, and clears it from the form after the attempt.
8. Other provider cards have their own Save and Reset buttons. The footer button still saves all providers together.
9. Return to Streamer.bot and run `DonConnect - Widget Editor`.

Provider rows are collapsible. Each header shows the current connection status, while diagnostic errors are displayed inside the row. The widget editor also has a **Connect providers** shortcut back to this page.

Beta 3 no longer bundles shared DonationAlerts application credentials. Each user creates their own DonationAlerts app, and the keys stay only in local DonConnect settings.

DonationAlerts now receives new donations through the official REST API at roughly five-second intervals. This provider no longer depends on the Windows WebSocket component, so a `WebSocketProtocolComponent` failure does not require reinstalling Windows or recreating the DA application.

Useful links:

- DonationAlerts dashboard: https://www.donationalerts.com/dashboard
- DonationAlerts API documentation: https://www.donationalerts.com/apidoc

### Token Links

The provider page includes direct links to the relevant service dashboards and API settings.

- StreamElements: account/channel settings and JWT token, https://streamelements.com/dashboard/account/channels
- StreamElements help: https://support.streamelements.com/hc/en-us/categories/10474362906642-Getting-Started
- DonatePay RU: https://donatepay.ru/page/api
- DonatePay EU: https://donatepay.ru/page/api
- DonatePay/DonationPay API docs: https://api.donationpay.org/documentation/
- DonateX.gg: https://donatex.gg/
- ODA can be connected with the regular account login on DonConnect's local provider page; manual token fields remain available under the advanced section.
- ODA docs: https://opendonationassistant.mintlify.app/auth
- Donate.Stream: https://donate.stream/
- Trula: secret token in the Trula dashboard, "Integration" section (https://trula.io/lk/integration); API docs: https://trula.io/docs
- Streamlabs API and app registration: https://dev.streamlabs.com/docs/register-your-application

Streamlabs, Donate.Stream, and deStream already have provider implementations. StreamEngine is currently shown as **In development**.

Do not paste tokens into stream chat, Discord screenshots, public GitHub issues, or OBS text sources.

## Install

Use one file:

```text
DonConnect.Beta3.sb
```

In Streamer.bot:

1. Open **Import**.
2. Drop `DonConnect.Beta3.sb` into the import window, or open it as text and copy its full content.
3. If you copied the file content, paste it into **Import String**.
4. Press **Import**.

After import, the DonConnect actions will appear in Streamer.bot.

## Open The Widget Editor

Run one action:

```text
DonConnect - Widget Editor
```

Select this action, right-click its **Command Trigger**, and choose **Test Trigger**. The action starts the built-in local server and opens the browser editor:

```text
http://127.0.0.1:3987/donconnect/editor
```

No extra software is required. Users do not need Node.js, npm, Python, Docker, Electron, or a separate server.

## OBS URLs

Use the editor button to copy the current widget URL, or paste one of these URLs manually.

```text
Donation alert:  http://127.0.0.1:3987/donconnect/widget
Goal:            http://127.0.0.1:3987/donconnect/goal
Goal milestones: http://127.0.0.1:3987/donconnect/milestones
Timer:           http://127.0.0.1:3987/donconnect/timer
Credits:         http://127.0.0.1:3987/donconnect/credits
Leaderboard:     http://127.0.0.1:3987/donconnect/leaderboard
OBS dock panel:  http://127.0.0.1:3987/donconnect/dock
```

Recommended OBS Browser Source sizes:

```text
Donation alert:  1280 x 720
Goal:            1280 x 520
Goal milestones: 1280 x 620
Timer:           1280 x 420
Credits:         1920 x 1080
Leaderboard:     1280 x 720
OBS dock panel:  OBS custom browser dock
```

## What Is Included In Beta 3

- Built-in browser editor served from the Streamer.bot extension itself.
- Direct editing for alert, goal, and timer elements: move, eight-handle resize, rotation, per-element reset, optional grid, and center guides without snapping.
- Donation alert widget with media library, custom tests, replay history, text-to-speech, and blacklist filtering.
- Goal widget with presets, horizontal/vertical progress, image-fill modes, provider labels, last donor settings, and detailed layout controls.
- Separate goal-milestones widget with up to 10 stages, automatic completed states, a segmented progress view, a checklist view, and its own OBS URL.
- Timer widget with presets, count-up mode, donation-to-time conversion, and manual test amount.
- Credits widget with Streamer.bot credits data, pause button, presets, and live style editing; section visibility follows Streamer.bot Credits settings.
- Leaderboard widget with presets, editable entries, blacklist filtering, and recent donation history.
- OBS dock panel for recent donations and replay buttons.
- Local JSON settings stored in the DonConnect folder next to Streamer.bot, not in AppData.
- Update check on startup.

## Update Notifications

On startup, DonConnect checks:

```text
https://raw.githubusercontent.com/DrPlankton/DonConnect/main/version.json
```

If the installed version is older, Streamer.bot startup shows a dedicated popup with the version, short release notes, and `Download now` / `Cancel` buttons. Downloading opens the matching GitHub release page. Nothing is posted to chat, and no popup is shown when the installed version is current. DonConnect does not upload tokens, settings, donation messages, or personal data.

## Duplicate Donation Warning

Some services can proxy donations through another provider. For example, StreamElements may send a donation that also appears through DonatePay EU, and ODA can aggregate DonationAlerts, DonatePay, DonateX, and other providers.

If you connect both the aggregator and the original provider, test carefully. DonConnect has deduplication, but provider APIs do not always expose the same donor name or transaction id.

## Variables Exposed To Streamer.bot

DonConnect keeps normalized donation variables available for user actions:

```text
donationSource
donationUser
donationAmount
donationCurrency
donationMessage
donationId
donationTimestamp
donationRawJson
donationIsAnonymous
```

Compatibility aliases are also kept:

```text
tipUser
tipAmount
tipCurrency
tipMessage
```

## Security

The local editor server binds only to:

```text
127.0.0.1
```

It is not exposed to the local network and does not require admin rights or HTTPS certificates. Tokens and secrets are not printed in full logs.

## Troubleshooting

If the editor does not open, run `DonConnect - Widget Editor` again and check the Streamer.bot log for the local URL.

If port `3987` is busy, close the other local process using that port or restart Streamer.bot.

DonConnect automatically starts its local server and enabled providers with Streamer.bot. Opening the editor before every stream is not required.

If OBS does not update after Streamer.bot starts, make sure the `DonConnect - Auto Start` action and its `Streamer.bot Started` trigger are enabled, and verify that the OBS Browser Source URL starts with `http://127.0.0.1:3987/donconnect/`.

If a provider does not connect, run the DonConnect diagnostics action and check whether the provider is enabled and connected.
