# FoodTicketCard

HarmonyOS smart watch demo of a meal voucher card: log in with an email or phone number, verify a 6-digit OTP (mock code `123456`, countdown and resend), see the card balance, pay with a PlusPay code generated on the watch or with an NFC flow that reads a tag in reader mode and sends an APDU over ISO-DEP, with vibration and progress feedback. While the app is open it publishes a rotating food campaign notification every 30 s. All data is mocked; there is no backend. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `Navigation` with a `navDestination` builder in `Index.ets` |
| SDK | Compatible HarmonyOS 5.1.0(18); no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | Connectivity Kit (`tag` reader mode, `IsoDepTag`), Notification Kit, Crypto Architecture Kit (payment code), `@ohos.vibrator`, `@ohos.arkui.ArcScrollBar`, Ability Kit |
| Permissions | `ohos.permission.NFC_CARD_EMULATION`, `ohos.permission.NFC_TAG`, `ohos.permission.PUBLISH_AGENT_REMINDER`, `ohos.permission.VIBRATE` |
| Skills | `EntryAbility` also declares the `ohos.nfc.tag.action.TAG_FOUND` action |
| Bundle | `com.hmosdemos.wearable.food_ticket_card` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host, maps `*Builder` names to pages, campaign ticker (`setInterval`, 30 s) |
| `entry/src/main/ets/pages/LoginPage.ets` | Email or phone validation |
| `entry/src/main/ets/pages/OTPPage.ets` | OTP entry, countdown, accepts `123456` |
| `entry/src/main/ets/pages/MainPage.ets` | Card and balance, opens payment |
| `entry/src/main/ets/pages/PaymentPage.ets` | Choice of NFC or PlusPay |
| `entry/src/main/ets/pages/PlusPayPage.ets`, `service/GenerateCodeService.ets` | 6-digit payment code from a secure random, with a countdown |
| `entry/src/main/ets/pages/NFCPaymentPage.ets` | `tag.on('readerMode', ...)` for NFC-A/B/F/V, ISO-DEP connect and transmit, vibration |
| `entry/src/main/ets/service/NotificationService.ets`, `data/Campaign.ets` | Notification publishing and mock campaigns |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Requests notification permission, checks NFC availability |

## Before it runs

- NFC needs a watch with NFC; the emulator has none. Reader mode only works while the page is in the foreground.
- `nfcTagElementName` in `NFCPaymentPage.ets` has the bundle name hard-coded; keep it in sync with `AppScope/app.json5`. Its `moduleName` is `'ability'`, while the module is named `entry`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use automatic signing or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- New pages: add a `@Builder` and a branch in `Index.pages`, then `pushPathByName('<Name>Builder', ...)`.
- Turn reader mode off (`tag.off('readerMode', ...)`) and clear timers when a page disappears.
- Keep the OTP and payment data mocked; this is a UI sample, not a payment integration.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS". The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
