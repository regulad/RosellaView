# AGENTS.md: RosellaView

A RosellaSoftware app, published by Parker Wahle <regulad@regulad.xyz>: a screen-mirroring receiver (iPhone, iPad, Mac → TV) for Fire TV devices on Vega OS, built on UxPlay's protocol library. Its goals are in [`.claude/docs/PLAN.md`](.claude/docs/PLAN.md), its decisions in [`.claude/docs/DECISIONS.md`](.claude/docs/DECISIONS.md), and open work in [GitHub issues](https://github.com/regulad/RosellaView/issues).

## Conventions (don't re-litigate without asking)

- **The UI is as small as possible.** It has an idle screen ("Open Screen Mirroring and select <name>", a single "Remove watermark" button, and a small grey underlined "About & privacy" link), the mirroring screen with its audio-delay overlay, and the bouncing 80%-opacity watermark until the IAP entitlement is owned. The About screen (`app/src/About.tsx`) holds the licence and privacy notices and the one setting, Compatibility Mode (MSE video). No other settings or menus. Add UI only when the owner asks.
- **GPL compliance is the rule.** The binary contains third-party GPLv3 code: `lib/playfair` (Esteban Kubata) and `lib/crypto.c` (RPiPlay: Florian Draschbacher, Jaslo Ziska; modified by F. Duncanh).
  - Nothing GPL-incompatible goes in unless it's a System Library (GPLv3 §1).
  - **System Libraries:** the OS's libraries loaded at runtime (`libkeplerscript.so`, `libapmf.so`, …), and the SDK's *generated interface glue* for calling them (APMF IDL import libraries, `kepler_add_idl_import_library`). That glue serves only to use the OS, like OS SDK headers and import stubs (DECISIONS.md D10).
  - **Not System Libraries:** bundled vendor *libraries* with their own functionality (the static `libturbomoduleAPI.a`, Play-Services-style client libraries). Don't add those.
  - **The native module:** a pure Node-API addon, built against `third_party/node-api-headers` (MIT). It links only the SDK's `turbomoduleAPI::napiStub` (the OS's `libkeplerscript.so`) and registers via `autoLinkKeplerTurboModulesV1()` → `napi_module_register()`. JS reaches it via `globalThis.__turboModuleProxy`.
- **Every third-party dependency is a git submodule under `third_party/`, built from source and statically linked.** If a vendored library needs a code change, fork it to `regulad/<name>` on its own branch (e.g. `rosella`), point `.gitmodules`'s `url`/`branch` at the fork, and keep the diff small and clean. Never leave uncommitted changes inside a submodule.
  - `libRosellaView.so` may need only `libkeplerscript.so`, `libc.so.6`, `libm.so.6`, `libpthread`/`libdl` if used, and `ld-linux-armhf.so.3`. That keeps it inside Strict ABI Check, with no second `.so` to version (a CI check: #14).
- **UxPlay is used for `lib/` only.** `renderers/` and `uxplay.cpp` (GStreamer, X11, the CLI) are not built. Our receiver implements `raop_callbacks_t` itself.
  - The fork's `rosella` branch is upstream `master`, because no release has `lib/mdnsd` yet, plus our commits (D5, D7).
  - mDNS is UxPlay's `lib/mdnsd` (LGPL-2.1+). Avahi and `dns_sd` aren't available to Vega apps; the system avahi-daemon holds port 5353 with `SO_REUSEADDR`, and the app binds it too.
- **Licence: AGPL-3.0-or-later.** Don't add dependencies whose licence is incompatible with the GPL, e.g. libfdk-aac or a GPL/non-free FFmpeg configuration.
- **Never mention "Vega" in Appstore listing text, and never put "AirPlay" or Apple's glyph in the app's name or icon.** Description wording is in `docs/ASSETS.md`.

## Where documents go

- **`.claude/docs/`:** working notes for agents and the owner: `PLAN.md` (goals), `DECISIONS.md` (D1…), `AIRPLAY.md` (sender behaviour). Vega platform facts go in `~/repositories/ProjectRosella/VEGA.md`.
- **`~/vega-probe/`** (private, not part of this repo): the research behind the decisions (`REPORT.md`, `research/01`–`08`) and the probe logs. `research/06` describes Amazon headers marked confidential: never copy from it into the repo.
- **`.claude/scratch/`:** throwaway files (gitignored).
- **`docs/`:** what people read or publish: `COMPATIBILITY.md` (support and listing), `PRIVACY.md` (the hosted policy's source; the `gh-pages` copy must match), `ASSETS.md` (the Appstore listing's files and their formats) and `brand/` (logo and mark sources).
- **`assets/`:** the Appstore listing itself (icon, background, screenshots, listing text), as described in `docs/ASSETS.md`. The app's bundled images are in `app/`.

## Formatting and linting

- **Tools:** run `npm install` once at the repository root (its `package.json` is tooling only). `npm run check` runs everything; `npm run format` rewrites.
  - **TypeScript/JS/JSON:** Prettier (`.prettierrc.json`: single quotes, 120 columns, no bracket spacing).
  - **Lint:** ESLint (`eslint.config.mjs`: recommended + typescript-eslint + react-hooks).
  - **Our C and C++:** clang-format (`native/.clang-format`, 4-space K&R; `native-view/.clang-format`, Google), via `scripts/clang-format.sh`. `fmp4.c`'s box writers are `clang-format off`, to keep their table layout.
  - **Not formatted:** Markdown, which is wrapped by hand, and `third_party/`.
- **Commit hook:** `.pre-commit-config.yaml` runs the three checks on staged files (the repo's git hook is pre-commit's).

## Tooling first

- **Don't invent harnesses for tasks that existing SDK tooling performs.** Before writing a one-off build, script or code path to change device state (purchases, app data, settings), look for the SDK or device tool that does it: the IAP App Tester and its configuration, `vega device …`, `vda`, `loggingctl`. Use that instead, and ask if nothing fits.

## Node-API runtime quirks (each one crashed the app)

- `napi_create_async_work`/`napi_queue_async_work` abort. Use your own `pthread` and settle via `napi_threadsafe_function`.
- `napi_get_value_string_utf8(env, v, NULL, 0, &len)` (the length query) aborts. Pass a real buffer, and NUL-terminate it yourself at the returned length: Vega doesn't.
- `napi_create_arraybuffer` is "not implemented" (it logs an error and returns no buffer). Use `napi_create_external_arraybuffer` with a finalizer.
- `syslog()` from the app doesn't reach `loggingctl log -f`, but JS `console.log` does (first line only).

## Device loop

The SDK and CLI live in the `vega` distrobox (its home is `~/vega-probe/box-home`, so the SDK installer doesn't touch host rc files). The stick is in developer mode on the laptop's AP at `10.42.24.48:5555`.

```
distrobox enter vega -- bash -lc 'vega exec vda connect 10.42.24.48:5555'
distrobox enter vega -- bash -lc 'vega device install-app --packagePath <vpkg>'
distrobox enter vega -- bash -lc 'vega device launch-app --appName <component-id>'
distrobox enter vega -- bash -lc 'vega exec vda -s 10.42.24.48:5555 shell "loggingctl log -f"'
```

**Stick unreachable?** The laptop's AP is `bridge-ap.service`, started by hand, never at boot. Check `systemctl is-active bridge-ap`, then follow "If the stick is unreachable" in the [Vega notes gist's `wifi-bridge-ap.md`](https://gist.github.com/regulad/d06a96cfe3de8dcf0b13f5df629b9e0b#file-wifi-bridge-ap-md). Any sudo, firewall change or restart needs the owner's OK. Don't retry a NetworkManager hotspot on this adapter.

Reinstall native modules into the app from an `npm pack` tarball. A `file:` symlink bundles fine but fails at runtime with `Cannot find module`. After repacking a module at the same version, run `npm uninstall` and then `npm install file:<tgz>`, because npm otherwise keeps the cached copy.

**UI and layout changes:** boot the Vega Virtual Device (`vega virtual-device start`, the x86_64 vpkg), take screenshots and fix the layout before asking the owner to check on the TV. Playback, media and hardware stay on the stick. RN widths on Vega are in dp, so prefer percentages to fixed pixels (2026-11-07). On the VVD, use a development build (production is armv7 only). To test under a locale, build with a throwaway `setlocale(LC_ALL, "fr_FR.UTF-8")` hook in the native module (the VVD has fr_FR and de_AT). The app's `log()` lines reach Sentry's logs, under the build's release. How to drive the VVD (screenshots, keys) is in the gist's VEGA.md.

**The Fedora WSL machine** has no distrobox. Its Vega SDK (2.0.13986, installed 2026-11-17 the way CI does, with HOME isolated) is in `/home/regulad.linux/vega-probe/box-home/vega`. Build with that HOME and the SDK's env, then restore the lockfile the build rewrites:

```
HOME=/home/regulad.linux/vega-probe/box-home bash -c '. /home/regulad.linux/vega-probe/box-home/vega/env && cd /home/regulad.linux/repositories/RosellaView && SENTRY_UPLOAD=0 scripts/build.sh <environment>'
git checkout app/package-lock.json
```

## Building and Sentry

Use `scripts/build.sh [environment] [--install]` from the host. It:
- stamps the release (`rosellaview@<version>+<git sha>`, with a unique suffix for uncommitted builds) into `app/src/buildInfo.ts`, restoring the committed default afterwards
- builds the native module and the app (Hermes with `-output-source-map`)
- composes the Hermes and Metro source maps and uploads them, with the native debug files, to Sentry (org `regulad`, project `rosellaview`)
- for a build-number release (CI's tag builds, `rosellaview@6`), attaches the commits since the previous build's tag. A `Fixes ROSELLAVIEW-…` line in one of them then resolves that issue in that release; without the commits, Sentry only marks it as referenced.

Its uploads need `sentry-cli login`; the token needs `project:write`, `org:read` and `project:releases` scopes. A plain `npm run build` works, but its reports aren't symbolicated.

- **JS** (`app/src/Sentry.ts`, `app/src/Telemetry.ts`) uses `@sentry/core` alone, with a fetch transport and a Hermes stack parser. The React Native SDK needs iOS/Android native code. It reports:
  - errors and unhandled rejections
  - receiver events as breadcrumbs and logs
  - sender details as context and tags
  - playback stats as metrics, every 5 s while connected
  - each streaming session as a transaction (`streaming session`, op `receiver.session`), for usage: the TV's model, whether the unlock is owned, audio or mirroring, and the sender's kind, as attributes and tags. Nothing that identifies the viewer.
  - sessions, for release health
- **Native** (`native/src/sentry.c`) uses sentry-native with the inproc backend. Crashes go into `/data/rosellaview/sentry` and are sent on the next launch, through JS (`Receiver.onSentryEnvelope`); there's no native HTTP. On armv7, an `on_crash` hook rebuilds the stack from pc, lr and a stack scan, because sentry-native's unwinder gets nothing usable there.
- **No development hooks ship.** The crash and error test hooks were removed before submission (in git history before the About screen commit, should they be needed again). The native surface's status lines arrive as `native_status` receiver events, so they're in Sentry's logs.

## Releasing

A release is identified by its build number alone, the only number the Appstore uses: the manifest's `version`, a plain integer.

1. `scripts/bump.sh` (next build) or `scripts/bump.sh <build>` sets the manifest's `version`, `app/package.json`'s `<build>.0.0` (the Appstore may read it: build 3 showed as 0.2.0) and the ad-hoc release in `app/src/buildInfo.ts`.
2. Commit and push, so the shipped commit is public. Tag only on the owner's go-ahead: the tag is the release. Tags are signed, so give a message: `git tag -m 'Build <build>' <build> && git push origin <build>`.
3. `.github/workflows/release.yml` checks the tag against `version`, builds with the pinned SDK, sends source maps and debug files to Sentry as `rosellaview@<build>` (secret `SENTRY_AUTH_TOKEN`, an organization token), and attaches the `.vpkg` files to the GitHub Release.
4. The owner uploads `rosellaview_armv7.vpkg` in the Developer Console by hand (#13). It's the Fire TV Stick build; Amazon's build docs name `armv7-release/*_armv7.vpkg`.

Production builds need `app/assets/raw/AppstoreAuthenticationKey.pem`, the app's public key (console: Upload Your App File > Additional information > View public key). Without it the purchase screen never opens (code 4), which failed build 3's review. Don't install a release on the stick unless asked. Builds 1 and 2 predate build-number releases: `rosellaview@0.1.0+95fd4e1b7866` (tag `v0.1.0`) and `rosellaview@0.1.1` (tag `v0.1.1`).

## Privacy questionnaire (suggested answers)

- **Does the app collect user data?** Yes.
- **Data types:**
  - **Crash logs and diagnostics:** yes. Errors, crash reports, performance and playback statistics.
  - **Device or other IDs:** no. Device names, AirPlay IDs and MAC/IP addresses are kept off Sentry (Telemetry.ts, receiver.c), and the Sentry project doesn't store IP addresses.
  - **Device information:** the sender's model and OS version; the TV's model and software version. Not linked to a person.
  - **Purchase history:** no. Amazon handles purchases.
  - **Audio, video, photos, screen content:** no. Mirrored content isn't recorded or transmitted off the local network.
  - **Location, contacts, health, financial, browsing:** no.
- **Purpose:** app functionality and analytics (diagnostics) only. No advertising, no sale, no sharing beyond the processor.
- **Third party:** Sentry (Functional Software, Inc.), as processor.
- **Encrypted in transit:** yes (HTTPS).
- **Deletion:** nothing is linked to a person, so there's nothing to request deletion of; questions by email.
- **Children:** not directed at children.

## Reviewer notes

Write them for every submission: Amazon rejected another Vega mirroring app with "Displays could not connect to the device". Spell out the steps: same Wi-Fi network; on the iPhone, Control Center → Screen Mirroring → the name shown on the TV. Say that no account is needed, and that the watermark is the paid feature.
