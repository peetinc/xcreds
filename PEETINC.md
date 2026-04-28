# peetinc xcreds fork — customization record

This document tracks customizations the peetinc fork makes on top of upstream Twocanoes xcreds. It serves as the reapply checklist when bumping to a new upstream version.

**Current upstream baseline:** `tag-5.9.1(9157)` (commit `8d59e0b`).
**Prior baseline:** `tag-5.8(9059)` — preserved on branch `5.8_peetinc` (commit `1ac4f42`).

To audit what 5.8 looked like with peetinc customizations, diff against `5.8_peetinc`. To see what we changed during a future bump, branch from this commit and diff back.

---

## 1. Signing identity (must reapply)

Applied across every target build configuration in `XCreds.xcodeproj/project.pbxproj`.

| Setting | Twocanoes (upstream) | peetinc |
| --- | --- | --- |
| `DEVELOPMENT_TEAM` | `UXP6YEHSPW` | `UW6CS5W75L` |
| `PRODUCT_BUNDLE_IDENTIFIER` prefix | `com.twocanoes.xcreds.*` | `com.peetinc.xcreds.*` |

**Targets to update:** main `XCreds` app, `XCredsLoginPlugin.bundle`, `XCreds Login Overlay.app`, `XCreds Login Autofill.app`, `XCreds Login Password.appex`, `xcredstap.appex`, `FileVaultLogin.app`, `FilevaultLoginHelper`. Verify every target — easy to miss one.

Leave `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` at upstream values (they self-bump per release).

---

## 2. License bypass (must reapply)

Re-signing with peetinc's Developer ID means the bundled `ProductLicense.framework` (Twocanoes' Paddle-based licensing) won't validate. We strip it.

**Code stubs:**

- `XCreds/LicenseChecker.swift` — `currentLicenseState()` body deleted; replaced with single line returning `.valid(365 * 24 * 60 * 60)`.
- `XCreds/AppDelegate.swift` —
  - Remove `xcredsSetup()` call from `applicationDidFinishLaunching`
  - Remove `VersionCheck.shared.reportLicenseUsage(event: .checkin)`
  - Empty out `checkForUpdates()` body (keep the empty function for ABI)
  - Remove `ClearSecrets` ParsableCommand subcommand and its registration in `subcommands:` array
- `XCredsLoginPlugIn/Mechanisms/XCredsUserSetup.swift` — remove `import ProductLicense` and the `xcredsSetup()` call in `run()`.
- `XCreds/XCreds-Bridging-Header.h` — remove `#import <ProductLicense/ProductLicense.h>`.
- `XCreds/XCredsLoginPlugin-Bridging-Header.h` — remove `#import <ProductLicense/ProductLicense.h>` and `#import "TCTaskHelper.h"`.

**`project.pbxproj` cleanup of `ProductLicense.framework`:**

- All `PBXBuildFile` entries referencing it
- Its `PBXFileReference`
- All three "Embed Frameworks" copy-phase entries (one per target that embedded it)
- All three Frameworks build-phase link entries

Keep the Carthage `FRAMEWORK_SEARCH_PATHS` setting untouched — other Carthage frameworks still need it.

---

## 3. SecureToken handling — **stripped from 5.8 fork** (decision needed for 5.9.1)

> **Important context:** the 5.8 peetinc fork removed all of upstream's SecureToken bootstrap/escrow logic. Given the in-progress LAPS bridge work with LithiumBridge — which depends on SecureToken handoff — we likely want to **keep** upstream's SecureToken plumbing in 5.9.1 (or selectively re-enable it), not strip it again.

What 5.8 fork stripped (do **not** automatically reapply for 5.9.1):

- `XCreds/SecureToken.swift` — file removed from project
- `XCredsLoginPlugIn/Mechanisms/XCredsLoginMechanism.swift` — entire `shouldSetSecureToken` branch removed (timer + connectivity-status observer + admin-secure-token autologin path); `useAutologin()` default flipped to `true`; filevault-username sticky autologin branch removed; `secureTokenError` hint propagation removed
- `XCredsLoginPlugIn/Mechanisms/XCredsUserSetup.swift` — `SecureToken().secureTokenUsers()`, `numberOfUsersWithSecureTokens()`, `bootstrapTokenStatus()` escrow check, `secureTokenAttempted` state file, `shouldSetAdminSecureToken` hint — all removed; admin-credential resolution reverted to inline prefs read of `localAdminUserName` / `localAdminPassword`
- `XCredsLoginPlugIn/Mechanisms/XCredsCreateUser.swift` — `resetUserPassword()` reverted to `Void`; caller no longer aborts with `denyLogin` on failure
- `XCreds/PasswordUtils.swift` — `DSQueryable` conformance + `localAdminCredentialsFromPrefs()` + `isAdminUser(username:)` helpers removed
- `NomadLogin/LocalCheckAndMigrate.swift` — `else` branch reverted to direct prefs read; early `return .syncPassword` (when no localAdmin hint exists) removed
- `XCreds/PrefKeys.swift` — removed cases: `googleHostDomain`, `shouldUseBasicAuth`, `shouldSkipSettingSecureTokenForAdmin`, `shouldHideSecureTokenStatus`, `shouldAllowEmptyLocalPassword`
- `XCreds/defaults.plist` — removed defaults: `shouldHideSecureTokenStatus`, `shouldSkipSettingSecureTokenForAdmin`, `shouldUseBasicAuth` (all `false`)

**Reapply decision:** keep upstream's SecureToken code in 5.9.1. We'll likely *extend* it for the LAPS handoff (wiring up `addSecureToken()` at `XCredsCreateUser.swift:934` which today is stubbed but never called), not remove it.

---

## 4. Other functional changes (review each against 5.9.1)

These are smaller behavior tweaks — review the upstream 5.9.1 version of each before bringing forward, since some may be acceptable in their 5.9.1 form.

- `XCreds/AppDelegate.swift` — TKTokenWatcher insertion handler triggered for any smart card (removed the `xcredstap` token-ID guard); `SetAdminUser` CLI subcommand sets credentials unconditionally (removed `isLocalPasswordValid` + `isAdminUser` validation); status-menu `shareMenuItemName` override lookup removed.
- `XCreds/WebViewController.swift` — fancy fade-in HTML loading page deleted (`defaultsPath` lookup + ~60 lines of styled HTML literal); `shouldUseBasicAuth` branch removed in OIDC code exchange (now calls `getToken(code:)` without `basicAuth:` arg).
- `XCreds/MainController.swift` — two `signInViewController?.view.isHidden` toggles around cloud-login flow removed.
- `Profile Manifest/com.twocanoes.xcreds.plist` and `Profile Manifest/jamf/com.twocanoes.xcreds.json` — branding / removed prefs that no longer apply (Google host domain, basic auth, secure token hide).
- `Sample Profile/xcreds-OneLogin.mobileconfig` — removed in 5.8 fork (51 deletions).
- `Sample Profile/xcreds_example_okta.mobileconfig` — minor (1 line).

---

## 5. Dependencies

- `Package.resolved` — `OIDCLite` pinned to `twocanoes/OIDCLite.git` `develop` branch, revision `dad2dbea722711d8ba3f774ac0f850032b160a33`. Verify whether 5.9.1 still needs this pin or resolves differently.

---

## 6. Files reapply will NOT touch (pure noise from 5.8_peetinc snapshot)

These show as modified on `5.8_peetinc` but contain no real content changes — mode bits, line endings, Xcode user-state, etc. ~229 of the 285 changed files fall here. Don't waste time on them.

- `*.xcuserdata/tperfitt.xcuserdatad/*` — Twocanoes dev's Xcode personal state
- `tap/*` mode 644→755 changes — accidental from a build run
- All TCSOpenSourceTools submodule "modifications" — 0-content noise
- File-mode-bit-only changes across the repo
- `release-notes.md` (-296) — auto-regenerated per release

---

## Reapply checklist (work in progress)

When bumping to a new upstream version, work through this list:

- [ ] Reset `main` to the new upstream tag, force-push fork
- [ ] **Signing identity** — `DEVELOPMENT_TEAM` and bundle ID prefix across all targets in `project.pbxproj`
- [ ] **License bypass** — stub `LicenseChecker`, strip `ProductLicense` from pbxproj + bridging headers, gut `xcredsSetup`/`checkForUpdates`/`reportLicenseUsage`/`ClearSecrets`
- [ ] **SecureToken policy** — decide: keep upstream as-is, extend for LAPS handoff, or strip (default: keep + extend)
- [ ] **Functional reverts** — review each item in §4 against new upstream; bring forward only the ones that still matter
- [ ] **Dependencies** — verify OIDCLite pin still applies
- [ ] **Build, sign with peetinc Developer ID, install on test device, verify loginwindow/FileVault flows**
- [ ] **Tag** — annotated tag like `peetinc-5.9.1.1` after build verified
- [ ] **Update this doc** — record any new customization category that emerges from the bump
