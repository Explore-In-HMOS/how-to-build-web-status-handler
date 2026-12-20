# How to Build Web Status Handler

HarmonyOS smart watch codelab that exercises ArkWeb error and authentication callbacks through a hidden 1 x 1 `Web` component (`WebCallbackBridge`). Six predefined scenarios (resource error, request details, SSL error, HTTP authentication, client authentication, custom resource handler) run in Simulated mode (callbacks are synthesized, no real handler) or Live mode (the bridge loads the scenario's `testUrl`), and a Custom URL page runs any URL. Detected callbacks (`onErrorReceive`, `onHttpErrorReceive`, `onSslErrorEventReceive`, `onHttpAuthRequest`, `onClientAuthenticationRequest`, page begin/end/progress) open prompts that resolve the real `SslErrorHandler` (confirm/cancel), `HttpAuthHandler` (credentials/cancel) and `ClientAuthenticationHandler` (confirm/cancel/ignore), and every event lands in a history list with a detail page. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single `@Entry` page switching views by `ErrorHandlerScreen` state (no router) |
| SDK | Target HarmonyOS 5.1.0(18), compatible 5.0.5(17) (`build-profile.json5`) |
| Kits | ArkWeb (`webview`, `Web` callbacks, `WebResourceResponse`), ArkUI, Basic Services Kit |
| Permissions | `ohos.permission.INTERNET` |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Screen switch (menu, scenario test, picker, custom URL, history, details) plus the always-mounted `WebCallbackBridge` |
| `entry/src/main/ets/components/WebCallbackBridge.ets` | Hidden `Web` (`about:blank`) wiring every callback into the view model |
| `entry/src/main/ets/view/` | `MainMenuPage`, `ScenarioPickerPage`, `ScenarioTestPage`, `CustomUrlTestPage`, `EventHistoryPage`, `EventDetailPage` |
| `entry/src/main/ets/components/` | Cards, list items, `PromptPanel` (SSL, HTTP auth, client cert prompts), `CustomUrlInputPanel` |
| `entry/src/main/ets/viewmodel/` | `ErrorHandlerViewModel` (facade), `ErrorHandlerRunViewModel` (simulated and live runs), `ErrorHandlerWebEventViewModel` (callback handling, prompts), `ErrorHandlerNavigationHistoryViewModel` |
| `entry/src/main/ets/service/` | `ErrorHandlerAuthManager` (holds and resolves the pending handlers), web controller and navigation services, history, logger, custom scheme manager and response factory (`weberrorhandler://`) |
| `entry/src/main/ets/model/ErrorHandlerScenario.ets` | `ERROR_HANDLER_SCENARIOS` with category, mode and `testUrl` |
| `entry/src/main/ets/model/` | Event, prompt and UI state types |

## Before it runs

- Every `testUrl` in `ERROR_HANDLER_SCENARIOS` is a placeholder (`'xxxxxx'`, "add your test url"). Live mode needs real endpoints: one that fails to load, one with an invalid certificate, one behind HTTP Basic/Digest auth, one requiring a client certificate. Simulated mode works without them.
- The custom scheme classes (`ErrorHandlerSchemeManager`, `ErrorHandlerSchemeResponseFactory`) are not connected to the `Web` component (no `onInterceptRequest`), so `weberrorhandler://` URLs are not intercepted in Live mode.

## How the handlers are resolved

- `ErrorHandlerAuthManager` keeps at most one pending handler per type and clears it after `handleConfirm`/`confirm`/`cancel`/`ignore`; an unanswered handler stalls the load.
- `onHttpAuthRequest` returns the view model result from `handleHttpAuthRequest`; returning `true` keeps the request open for the app prompt.
- The view model notifies `Index` through `bindUiRefreshHandler`, which bumps `refreshTick` to re-render pages; new views that show view model data need that tick as a prop.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized (the current title still has a lowercase "to").
- Never commit test credentials, client certificates or private keys, or signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
