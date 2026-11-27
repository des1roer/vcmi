# Project memory (android-bundled-data branch)

Append new timestamped entries below; do not delete old ones. Format: `## YYYY-MM-DD HH:MM`, then what succeeded, what is pending, exact resume command.

## 2026-11-27 00:27 MSK

### Context
Branch `android-bundled-data` (origin = `git@github.com:des1roer/vcmi.git`, your fork; `upstream` = `https://github.com/vcmi/vcmi.git`). Contains one feature commit `a43ce3af0` "Android: optionally bundle Heroes III data into the APK" (new launcher activity `ActivityBundledData` copies bundled assets into VCMI's data dir on first run, then hands off to `ActivityLauncher`; gated by Gradle property `bundledGameDataDir`). Two parallel tasks in flight: (1) sync branch with upstream, (2) add a GUI cheat menu to the adventure map client.

### 1. Upstream merge — DONE
- `origin/develop` was ~269 commits behind `upstream/develop`. Merged `upstream/develop` into `android-bundled-data` locally: commit `ab5b81976` "Merge remote-tracking branch 'upstream/develop' into android-bundled-data".
- Only real conflict: `android/AndroidManifest.xml` — resolved by keeping `.ActivityBundledData` as the launcher activity (HEAD side), discarding upstream's `eu.vcmi.vcmi.ActivityLauncher` on that one line (ActivityLauncher activity itself is still declared further down in the file, unchanged — bundled-data flow still hands off to it).
- `dependencies` submodule: merge advanced it to upstream's pointer `2f949cad829a48b9684ad8e9e784c111ccd3b75c`; ran `git submodule update dependencies` to materialize it.
- **Not pushed to origin.** Working tree is clean on the Windows checkout (`C:\dev\vcmi`). Push is a user decision (visible/shared action) — ask before pushing, even though it's just the user's own fork.
- Verified `a43ce3af0`'s files (`ActivityBundledData.java`, `build.gradle` bundledGameDataDir wiring, strings.xml) survived the merge intact — diff checked directly, not just trusted.

### 2. Cheat menu feature — IN PROGRESS (background fork agent, check status before redoing this work)
User wants: a button in the top-left of the adventure map screen that opens a window listing buttons for existing cheat codes (not free-text/numeric entry — confirmed by user explicitly).

Researched cheat system (for whoever picks this up, so you don't have to re-discover it):
- Cheats are **server-authoritative**. Client sends the typed word as ordinary chat text: `GAME->interface()->cb->sendMessage(text, ...)` (`lib/callback/CCallback.cpp`) → builds/sends the `PlayerMessage` pack (`lib/networkPacks/PacksForServer.h`). Server's `PlayerMessageProcessor::handleCheatCode()` (`server/processors/PlayerMessageProcessor.cpp`) matches the word against `config/cheats.json` (4 categories: `localCheats`, `townTargetedCheats`, `playerTargetedCheats`, `heroTargetedCheats`) and executes it via `CGameHandler`. **A GUI cheat menu needs no server-side changes** — it just needs to send the same strings a player would type in chat, then the existing round-trip (`PlayerMessage` → server → `PlayerCheated`/`PlayerMessageClient` back to clients) handles the rest.
- No existing cheat-menu widget anywhere in the codebase (confirmed by grep) — this is a new window.
- Adventure map toolbar is JSON-driven, not hardcoded: `config/widgets/adventureMap.json` (+ `adventureMapPortrait.json` for portrait), built via `AdventureMapWidget::buildMapButton()` (`client/adventureMap/AdventureMapWidget.cpp`), builder type `"adventureMapButton"`. Existing buttons live in `buttonsContainer` at `top:196, right:57` (bottom-right of the console panel) — nothing currently occupies the actual top-left corner, need to check `CResDataBar`/`CInfoBar` layout for free space there.
- Button→action wiring: `client/adventureMap/AdventureMapShortcuts.h/.cpp` — new `EShortcut` enum value + dispatch-table entry + handler method (pattern: `adventureOptions()`-style method that opens a window).
- i18n strings go in `Mods/vcmi/Content/config/translations/english.json` (confirmed this is the current path post-merge — translations now live under the `vcmi` mod's content, not under `lib/texts/`).

A **fork subagent** (not a fresh agent — it inherited full conversation context) was launched to implement this end-to-end: new `CheatMenuWindow` class, toolbar button wiring, i18n keys, CMakeLists.txt registration. **Check `ListAgents` / wait for its task-notification before assuming it's done or redoing this work.** If it already finished and left working-tree changes, review the diff (`git status` / `git diff` in `C:\dev\vcmi`) before trusting it blindly — it was told to self-verify but hasn't been human-reviewed yet.

Curated cheat list the fork was asked to expose as buttons (one alias per cheat, grouped by category): reveal map, hide map, win, lose, give resources, give army, give spellbook+spells, build all in town, unlimited movement, level up hero, all artifacts. Check the final `config/cheats.json` for exact alias strings used (prefer the plain `vcmiXxx` alias, e.g. `vcmimap`, `vcmiresources`, `vcmiwin`, `vcmilose`, `vcmibuild`, `vcmiarmy`, `vcmispells`, `vcmiartifacts`, `vcmimove`, `vcmilevel`).

### 3. Android build environment — mapped out, build in progress

**Two independent checkouts of the same repo exist on this machine, kept in sync manually (no shared filesystem):**
- `C:\dev\vcmi` — the Windows-side checkout Claude Code operates on directly (Read/Edit/Bash-via-Git-Bash). This is the authoritative one; always make source edits here.
- `~/proj/vcmi` inside **WSL Ubuntu distro** (`wsl.exe -d Ubuntu`) — used only as a scratch build checkout, mounted into Docker for the actual Android compile. It was stale (HEAD at pre-merge commit `5d048de14`, with uncommitted copies of the bundled-data feature files) until resynced today via:
  ```sh
  wsl.exe -d Ubuntu -- bash -s <<'EOF'
  rsync -a --delete \
    --exclude='.git' \
    --exclude='releases/' \
    --exclude='android/.gradle/' \
    --exclude='android/vcmi-app/build/' \
    --exclude='android/.cxx/' \
    /mnt/c/dev/vcmi/ ~/proj/vcmi/
  EOF
  ```
  Repo (excluding `.git` and `releases/`) is only ~65MB so this rsync is fast (seconds). **Re-run this exact rsync any time `C:\dev\vcmi` changes and you need a fresh WSL build checkout** — `~/proj/vcmi`'s own git state is intentionally not kept in sync (don't trust `git status`/`git log` inside `~/proj/vcmi`, it's just a file mirror for building).
  - Don't use Git Bash (`/c/...` paths) for anything inside WSL — use `wsl.exe -d Ubuntu -- bash -s <<'EOF' ... EOF` heredocs (see the `wsl` skill). `/mnt/c/dev/vcmi` is the Windows repo as seen from WSL.

**Android build tooling lives only inside a pre-built Docker image, not on bare WSL** (WSL host has no conan/ninja installed — don't bother installing them there, it's unnecessary): image `vcmi-android-build:latest` (5.77GB), built previously from `docker/BuildAndroid-aarch64.dockerfile`. It bundles JDK17, Android SDK (platform 35, NDK 29.0.14206865), Conan with a restored dependency cache (all 38 conan packages already cached — Qt 5.15.19, SDL3, ffmpeg, onnxruntime, boost, etc. — so `conan install` inside the container is fast, no source rebuilds of dependencies needed).

Build invocation (see the hardcoded-preset workaround further down — plain `-e CMAKE_PRESET=...` does not work):
```sh
wsl.exe -d Ubuntu -- bash -s <<'EOF'
cd ~/proj/vcmi
docker run --rm -e CMAKE_PRESET=android-conan-ninja-release -v ~/proj/vcmi:/vcmi vcmi-android-build
EOF
```
**Important gotcha found today:** the image's baked-in `ENV CMAKE_PRESET` default is `android-daily-release`, a preset name that existed in the **pre-merge** `CMakePresets.json` but was renamed to `android-conan-ninja-release` by the upstream merge. The current `docker/BuildAndroid-aarch64.dockerfile` in the repo already declares the correct new default, but the already-built image predates that file version, so its baked env is stale. **Always pass `-e CMAKE_PRESET=android-conan-ninja-release` explicitly** when invoking this image until someone rebuilds it with `docker build -f docker/BuildAndroid-aarch64.dockerfile -t vcmi-android-build .` (which would take a long time — re-downloads/rebuilds the whole conan dependency cache from `vcmi-dependencies` GitHub releases — avoid unless the Dockerfile's dependency list itself changed).

First attempt (without the `-e` override) failed fast with `CMake Error: No such preset in /vcmi: "android-daily-release"` right after a successful `conan install` — so conan/cache side was never the problem, only the preset name.

**`-e CMAKE_PRESET=android-conan-ninja-release` did NOT fix it** — the build failed again with the identical `"android-daily-release"` error, even though a standalone `docker run --rm -e CMAKE_PRESET=android-conan-ninja-release vcmi-android-build sh -c 'echo $CMAKE_PRESET'` printed the correct overridden value. Root cause not fully diagneded (possibly the image's baked default `CMAKE_PRESET` gets re-asserted somewhere between container start and the CMD script's `--preset $CMAKE_PRESET` expansion — not worth digging further). **Workaround that works:** don't rely on the env var at all — override the entire container command, copying the Dockerfile's `CMD` script verbatim but with the preset name hardcoded as a literal instead of `$CMAKE_PRESET`:
```sh
wsl.exe -d Ubuntu -- bash -s <<'EOF'
cd ~/proj/vcmi
docker run --rm -v ~/proj/vcmi:/vcmi vcmi-android-build sh -c '
set -e
cd /vcmi
mkdir -p "$GRADLE_USER_HOME"
echo android.bundle.enableUncompressedNativeLibs=true > "$GRADLE_USER_HOME/gradle.properties"
conan install . --output-folder=conan-generated --build=never --profile=dependencies/conan_profiles/android-64 --profile=dependencies/conan_profiles/base/android-system -c tools.android:ndk_path=$ANDROID_HOME/ndk/$NDK_VERSION
cmake -DANDROID_GRADLE_PROPERTIES=$(python3 CI/android/gradle_daily_props.py) --preset android-conan-ninja-release
cmake --build --preset android-conan-ninja-release
cmake --build out/build/android-conan-ninja-release --target build_apk
'
EOF
```
This is the command to use going forward (section 3's resume command below is superseded by this one — use this exact form, not the plain `docker run -e ...` form).

Build produces (per `docs/developers/Building_Android.md`): APK under `out/build/android-conan-ninja-release/android-build/vcmi-app/build/outputs/apk/<config>/` inside `~/proj/vcmi`. This default container `CMD` only builds the **plain** APK (no bundled Heroes III data) — the `bundledGameDataDir` Gradle property is never set by the default CMD. User explicitly chose "plain APK" for this round (h3data-bundled variant deferred — would need `-e` or a custom command passing `-PbundledGameDataDir=...` pointing at `~/proj/h3-assets/vcmi-data`, which already exists on disk from a previous session, plus mounting it into the container).

Old prebuilt APKs from the **previous session (2026-11-13, pre-merge, pre-cheat-menu)** still sit in `C:\dev\vcmi\releases\` (gitignored dir): `vcmi-1.8.0-dev-arm64-v8a.apk` (41MB, plain) and `vcmi-1.8.0-dev-arm64-v8a-h3data.apk` (1GB, bundled). These predate today's work — don't confuse them with a fresh build.

### 4. Target device — POCO Pad
- `adb.exe` lives at `C:\Android\Sdk\platform-tools\adb.exe` (not in Git Bash `PATH` — call with full path, or add it if doing this often). WSL also has platform-tools visible via `/mnt/c/Android/Sdk/platform-tools` (same underlying SDK, just mounted).
- Connected device: serial `19279312`, model `2405CPCFBG` (matches POCO Pad per the global device-targeting rule). Shows up **twice** in `adb devices -l` (once as plain USB transport, once as `adb-19279312-zphBYE._adb-tls-connect._tcp` wireless/mDNS transport) — same physical device, two transports. Test whether `adb -s 19279312 ...` is unambiguous before relying on it; if adb complains about multiple matches, use the full wireless target string or disconnect one transport.
- Per global instructions: always confirm target with `adb devices -l` fresh (don't trust this memory entry blindly — device list can change) and install with explicit `-s <serial>`.
- Install command once APK is ready: `"C:\Android\Sdk\platform-tools\adb.exe" -s 19279312 install -r <path-to-apk>`.

### 3b. Two more Dockerfile/build bugs found and worked around (2026-11-27 00:40)

After the `CMAKE_PRESET` env-override mystery (section 3, unsolved — just use the hardcoded-preset workaround), two more real bugs surfaced when actually running the full build script:

1. **Unquoted command substitution with a space in it.** The Dockerfile's (and anyone's naive copy of it) `cmake -DANDROID_GRADLE_PROPERTIES=$(python3 CI/android/gradle_daily_props.py) --preset $CMAKE_PRESET` is missing quotes. `CI/android/gradle_daily_props.py` prints `applicationIdSuffix=.daily;applicationLabel=VCMI daily;applicationVariant=daily;signingConfig=dailySigning` — note the space in `VCMI daily`. Unquoted, the shell word-splits this into two tokens, and the second fragment (`daily;applicationVariant=...`) gets interpreted by CMake as a positional source-directory argument, producing a confusing `Could not read presets from /vcmi/daily;applicationVariant=...` error that looks nothing like a quoting problem at first glance. **Fix: always quote it** — `PROPS="$(python3 CI/android/gradle_daily_props.py)"` then `cmake "-DANDROID_GRADLE_PROPERTIES=$PROPS" --preset ...`.
2. **`sdkmanager` in the Dockerfile never installs Android build-tools.** Only `"platform-tools" "platforms;android-$SDK_VERSION" "ndk;$NDK_VERSION"` get installed (see `docker/BuildAndroid-aarch64.dockerfile` line 30) — no `build-tools;...` package at all. Qt's `Qt5AndroidSupport.cmake` needs build-tools to detect a version and fails with `Cannot determine version of Android build tools. Please specify ANDROID_SDK_BUILD_TOOLS_REVISION manually.` at the `include(Qt5AndroidSupport)` step inside the main `cmake --preset` configure (so this failure happens *after* conan install succeeds and *after* the configure has already gotten fairly far — don't assume configure failing here means conan/toolchain problems). **Fix: install it explicitly before configuring** — `sdkmanager --install "build-tools;35.0.0"` (35.0.0 matches `SDK_VERSION=35` from the Dockerfile; confirmed available via `sdkmanager --list`) then `yes | sdkmanager --licenses`.

**Both fixes only patch the running container, not the image** (container runs with `--rm`, so nothing persists). Every fresh `docker run` against `vcmi-android-build:latest` needs to redo the `sdkmanager --install "build-tools;35.0.0"` step (fast — local cache in `/root/.cache/sdkmanager` may or may not persist depending on whether it's inside a volume; assume it doesn't and budget ~1 min for the download) **unless** someone fixes `docker/BuildAndroid-aarch64.dockerfile` properly (add `"build-tools;$SDK_VERSION"` to the `sdkmanager --install` line, add quotes to the `ANDROID_GRADLE_PROPERTIES` line) and rebuilds the image with `docker build -f docker/BuildAndroid-aarch64.dockerfile -t vcmi-android-build .` (slow — redownloads the whole conan dependency cache). Consider doing that properly once this branch's work is confirmed working, and mention these two bugs to upstream/in the PR description (contributor writes the actual PR per `AGENTS.md`, but they should know about both bugs).

**Yet another gotcha (2026-11-27 00:50): rsync race with the in-flight cheat-menu fork.** The very first `rsync` of section 3 was run *while* the cheat-menu fork (section 2/3c) was still mid-edit. Its task-notification "completed" event arrives only once the fork is fully done, but it had already been writing files to `C:\dev\vcmi` for a while before that — so the rsync caught a **torn, inconsistent snapshot**: `AdventureMapShortcuts.cpp` already had the `showCheatMenu()` body calling `CheatMenuWindow`, but not yet the `#include "CheatMenuWindow.h"` line (added by the fork in a later edit pass), and `CheatMenuWindow.cpp` + the `CMakeLists.txt` registration didn't exist on disk yet at all. Building from that stale mirror produced a real-looking compile error (`use of undeclared identifier 'CheatMenuWindow'`) that had nothing to do with the actual (complete, correct) code sitting in `C:\dev\vcmi` — wasted a full build cycle chasing a ghost. **Lesson: never trust a WSL sync taken while a background fork/agent that touches the same files is still running — always re-run the rsync after its completion notification arrives, right before the build, not before.** Re-synced (same rsync command, now also excluding `out/`, `conan-generated/`, `CMakeUserPresets.json` to avoid clobbering in-progress CMake build state and build artifacts) and confirmed all three files/edits were present afterward — fixed.

Also baked the `build-tools;35.0.0` install (section above) into a new tag so it survives across `--rm` container runs instead of re-downloading every time: 
```sh
CID=$(docker run -d vcmi-android-build sh -c 'sdkmanager --install "build-tools;35.0.0" && yes | sdkmanager --licenses || true; sleep 2')
docker wait "$CID" && docker commit "$CID" vcmi-android-build:fixed && docker rm "$CID"
```
**Use `vcmi-android-build:fixed` (not the bare `vcmi-android-build`) for all builds from now on** — it already has build-tools baked in, so the `sdkmanager --install "build-tools;35.0.0"` step can be dropped from the run script (harmless to leave in too, it'll just say already installed).

**Final, actually-working build command** (combines everything above — use this one going forward):
```sh
wsl.exe -d Ubuntu -- bash -s <<'EOF'
cd ~/proj/vcmi
docker run --rm -v ~/proj/vcmi:/vcmi vcmi-android-build sh -c '
set -e
sdkmanager --install "build-tools;35.0.0"
yes | sdkmanager --licenses || true
cd /vcmi
mkdir -p "$GRADLE_USER_HOME"
echo android.bundle.enableUncompressedNativeLibs=true > "$GRADLE_USER_HOME/gradle.properties"
conan install . --output-folder=conan-generated --build=never --profile=dependencies/conan_profiles/android-64 --profile=dependencies/conan_profiles/base/android-system -c tools.android:ndk_path=$ANDROID_HOME/ndk/$NDK_VERSION
PROPS="$(python3 CI/android/gradle_daily_props.py)"
cmake "-DANDROID_GRADLE_PROPERTIES=$PROPS" --preset android-conan-ninja-release
cmake --build --preset android-conan-ninja-release
cmake --build out/build/android-conan-ninja-release --target build_apk
'
EOF
```
This got past both bugs (conan install + build-tools install + full native C++ compile of all ~1086 objects + Gradle `assembleRelease`), but then hit a **fourth, final bug**:

### 3d. `androiddeployqt` fails silently after a successful Gradle build — use Gradle's own APK output directly

The last ninja step (`cmake --build out/build/android-conan-ninja-release --target build_apk`) runs Qt's `androiddeployqt` tool (from the conan-provided Qt 5.15.19 package), which internally stages native libs/assets then shells out to Gradle itself. The nested Gradle run genuinely succeeds (`BUILD SUCCESSFUL in 5m 58s`, all 52 tasks including `packageRelease` and `assembleRelease` complete with no errors) — but `androiddeployqt`'s own post-Gradle step then exits with code 1 and **prints absolutely nothing** explaining why (confirmed by grepping the entire build log for `sign`/`error`/`Error` near the failure — nothing). Root cause (not fully proven, but consistent with the evidence): `androiddeployqt` ships with Qt 5.15 and expects the Android Gradle Plugin to produce an intermediate `*-unsigned.apk` which it then signs/aligns itself via its own `--sign`/zipalign logic; **modern AGP (8.13.2, from this merge) already fully signs and finalizes the APK inside Gradle itself** and only ever produces `vcmi-release.apk` (no `-unsigned` artifact), so the old Qt tool can't find the file it's looking for and bails with no diagnostic.

**The actual, complete, correctly-signed APK already exists** at this point — androiddeployqt's failure is in its own redundant finalization step, not in the real build. Found and used directly:
```
<wsl-build-dir>/out/build/android-conan-ninja-release/android-build/vcmi-app/build/outputs/apk/release/vcmi-release.apk
```
Confirmed it's genuinely signed (`unzip -l vcmi-release.apk | grep META-INF` shows `CERT.SF`/`CERT.RSA`/`MANIFEST.MF`) and it installed and (presumably) runs fine via plain `adb install -r`. **So: don't chase the `androiddeployqt` "failed with code 1" error — once you see `BUILD SUCCESSFUL` in the Gradle sub-log right before it, the real APK is already sitting in that `outputs/apk/<buildtype>/` path; just grab it from there.** This is a real latent bug in `docker/BuildAndroid-aarch64.dockerfile`'s toolchain (Qt/AGP version mismatch) that predates this session's other fixes — worth flagging alongside the other two.

**Successful end-to-end result (2026-11-27 00:56):** copied `vcmi-release.apk` to `C:\dev\vcmi\releases\vcmi-fresh-arm64-v8a.apk` and installed on the POCO Pad (`adb -s 19279312 install -r ...` → `Success`). This is the **plain** variant (no bundled h3data — matches what the user asked for this round) and **includes the cheat-menu feature** (this was the whole point — confirms `CheatMenuWindow` compiles and links correctly once the WSL mirror was properly in sync, see 3c/race-condition note above). Note: it was still built with `CI/android/gradle_daily_props.py`'s properties (`applicationIdSuffix=.daily`, label "VCMI daily") since that's what the Dockerfile's default script passes — this just affects the app's display name/package suffix, not functionality; a `.daily`-suffixed app can coexist on-device alongside a differently-suffixed build without conflict.

**Not yet done:** actually opening the app on the device and clicking the new cheat-menu button to visually confirm it works — install succeeded but UI/runtime behavior on-device hasn't been eyeballed. Someone should do that next.

### 3e. MISTAKE (2026-11-27 01:05): never use `CI/android/gradle_daily_props.py` for a local test install

The Dockerfile's default `CMD` unconditionally bakes in `-DANDROID_GRADLE_PROPERTIES=$(python3 CI/android/gradle_daily_props.py)`, which sets `applicationIdSuffix=.daily`. This is correct for the CI "daily" nightly-build pipeline but **wrong for a local dev/test install** — it makes the build's `applicationId` become `is.xyz.vcmi.daily` instead of the user's existing `is.xyz.vcmi`. Result when installed: it lands as a **second, separate app** next to the user's real VCMI install, not an update — and since Android scopes Storage Access Framework folder grants per-package, the new `.daily` app has no access to the game-data folder the user already picked for the real app, so it shows the "select game folder" picker on first launch, looking broken. User caught this immediately after the first install (`появилось еще приложение vcmi daily`).

**Fix applied:** `adb uninstall is.xyz.vcmi.daily` (safe — it's the throwaway one just installed, holds no user data), then rebuild with `"-DANDROID_GRADLE_PROPERTIES="` (explicit **empty string**, not just omitting the flag — see the cache gotcha below) so the resulting `applicationId` matches the existing `is.xyz.vcmi` and `adb install -r` updates in place instead of creating a new package.

**Gotcha: CMake caches this variable.** Simply dropping `-DANDROID_GRADLE_PROPERTIES=...` from the command line on a subsequent `cmake --preset ...` call does **not** clear it — CMake persists cached variables across reconfigures (they live in `CMakeCache.txt` under the build dir) unless you explicitly overwrite or `-U` them. Must pass `"-DANDROID_GRADLE_PROPERTIES="` (empty value) explicitly to actually clear the stale `.daily` suffix from a prior configure; otherwise the rebuild silently keeps producing the `.daily` package again even though the run script "looks" like it stopped requesting it.

### 3f. Signing mystery fully solved, and the actually-correct local build recipe (2026-11-27 01:10)

`signingRoot` (referenced in `android/vcmi-app/build.gradle`'s `LoadSigningConfig()`) is defined in **`android/vcmi-app/gradle.properties`** (a small, easy-to-miss, tracked file — `signingRoot=/vcmi/CI/android`), pointing at two **tracked** properties files:
- `CI/android/releaseSigning.properties` — `STORE_FILE=android-release.jks`, `KEY_ALIAS=vcmi`, **no password** (relies on `ANDROID_STORE_PASSWORD`/`ANDROID_KEY_PASSWORD` env vars — these are real production secrets injected only in the actual GitHub release CI job, never available locally). Using this config locally **always fails** with `SigningConfig "releaseSigning" is missing required property "storePassword"` — this is by design, not a bug.
- `CI/android/dailySigning.properties` — `STORE_FILE=vcmi-travis.jks`, `STORE_PASSWORD=traviskey`, `KEY_ALIAS=vcmitraviskey`, `KEY_PASSWORD=traviskey` — a long-standing, publicly-committed, **non-secret test keystore** (named after Travis CI, from the project's old CI setup), fully self-contained, builds and signs successfully with zero external secrets. **This is the only signing config that works for a local/dev build.**

So the one-line Gradle property to pass is **just** `signingConfig=dailySigning` — **not** the full `CI/android/gradle_daily_props.py` output (which also sets `applicationIdSuffix=.daily` etc., causing the separate-app problem in 3e). This cleanly decouples "which key signs it" from "what the package/app name is".

**Confirmed working end-to-end recipe:**
```sh
wsl.exe -d Ubuntu -- bash -s <<'EOF'
cd ~/proj/vcmi
docker run --rm -v ~/proj/vcmi:/vcmi vcmi-android-build:fixed sh -c '
set -e
cd /vcmi
mkdir -p "$GRADLE_USER_HOME"
echo android.bundle.enableUncompressedNativeLibs=true > "$GRADLE_USER_HOME/gradle.properties"
conan install . --output-folder=conan-generated --build=never --profile=dependencies/conan_profiles/android-64 --profile=dependencies/conan_profiles/base/android-system -c tools.android:ndk_path=$ANDROID_HOME/ndk/$NDK_VERSION
cmake "-DANDROID_GRADLE_PROPERTIES=signingConfig=dailySigning" --preset android-conan-ninja-release
cmake --build --preset android-conan-ninja-release
cmake --build out/build/android-conan-ninja-release --target build_apk || true
'
EOF
```
(the trailing `|| true` on the last line is deliberate — `androiddeployqt`'s own post-Gradle step always fails per section 3d, this just stops that *known, harmless* failure from aborting the whole script before you can grab the real APK). **Remember the CMake-cache gotcha from 3e: any time you change `ANDROID_GRADLE_PROPERTIES` between runs, you must pass the new value explicitly on every subsequent `cmake --preset ...` call — CMake keeps the old cached value otherwise, it does not revert to "unset" just because you stopped passing it.**

Real, correctly-named, correctly-signed output lands at:
```
~/proj/vcmi/out/build/android-conan-ninja-release/android-build/vcmi-app/build/outputs/apk/release/vcmi-release.apk
```
with `output-metadata.json` right next to it confirming `"applicationId": "is.xyz.vcmi"` (no `.daily` suffix) — check that file to confirm before installing, it's cheap and avoids repeating the 3e mistake.

**This build is signed with the public `vcmi-travis.jks` test key, which will NOT match a production-signed (e.g. Play Store or official GitHub release) install of VCMI.** First install after switching to this key chain always needs `adb uninstall is.xyz.vcmi` before `adb install -r` (`INSTALL_FAILED_UPDATE_INCOMPATIBLE` otherwise) — **confirmed this with the user explicitly before doing it** (destructive: wipes the app's private settings; the external game-data folder the user picked via SAF should survive on disk, but its SAF grant is revoked by the uninstall, so the user will see the "pick game folder" screen once more after reinstalling — tell them this in advance). **After this first uninstall+reinstall, all *future* rebuilds with this same `dailySigning` key will update in place via plain `adb install -r`, no more uninstalls needed** — the incompatible-signature problem was strictly a one-time transition cost from whatever signed the previous install.

### 3g. Building the h3data-bundled variant (2026-11-27 01:20)

User asked for the bundled-data APK after all (wanted the folder-picker screen to disappear). Traced `ActivityBundledData` (`android/vcmi-app/src/main/java/eu/vcmi/vcmi/ActivityBundledData.java`): it extracts APK assets under the `vcmi-data` folder (`Const.VCMI_DATA_ROOT_FOLDER_NAME = "vcmi-data"`, `Const.java:12`) into `Storage.getVcmiDataDir(this)`, which resolves under the app's **private internal storage** (`getFilesDir()`-based, see `NativeMethods.java:73`) — not SAF/external storage. So a successful bundled build genuinely skips the folder-picker screen entirely (VCMI finds its data already in place on first launch), it's not merely cosmetic.

`bundledGameDataDir` (read in `android/vcmi-app/build.gradle:60-61`) must point at a directory that **contains** a `vcmi-data` subdirectory (with `Data/`, `Maps/`, `Mp3/` inside it) — the asset data itself already exists in this WSL environment at `~/proj/h3-assets/vcmi-data` (~930MB, found during the original Android-build-environment investigation in section 3, pre-existing from an earlier session, not something this session produced).

Confirmed `ANDROID_GRADLE_PROPERTIES` is a generic passthrough, not restricted to known AGP keys: `CMakeLists.txt:899-906` literally writes every semicolon-separated `key=value` pair as its own line into `android/vcmi-app/gradle.properties` at CMake configure time (right next to the `signingRoot=...` line it writes itself) — so **any** Gradle project property can be smuggled through this mechanism, not just the handful Qt's androiddeployqt recognizes. This means `signingConfig=dailySigning` and `bundledGameDataDir=<path>` can both ride in the same semicolon-joined string.

**Build command for the bundled variant** — same as the final recipe in 3f, but also bind-mounts the h3-assets directory (which lives *outside* `~/proj/vcmi`, so it needs its own `-v`) and adds `bundledGameDataDir` to the properties string:
```sh
wsl.exe -d Ubuntu -- bash -s <<'EOF'
cd ~/proj/vcmi
docker run --rm -v ~/proj/vcmi:/vcmi -v ~/proj/h3-assets:/h3-assets:ro vcmi-android-build:fixed sh -c '
set -e
cd /vcmi
mkdir -p "$GRADLE_USER_HOME"
echo android.bundle.enableUncompressedNativeLibs=true > "$GRADLE_USER_HOME/gradle.properties"
conan install . --output-folder=conan-generated --build=never --profile=dependencies/conan_profiles/android-64 --profile=dependencies/conan_profiles/base/android-system -c tools.android:ndk_path=$ANDROID_HOME/ndk/$NDK_VERSION
cmake "-DANDROID_GRADLE_PROPERTIES=signingConfig=dailySigning;bundledGameDataDir=/h3-assets" --preset android-conan-ninja-release
cmake --build --preset android-conan-ninja-release
cmake --build out/build/android-conan-ninja-release --target build_apk || true
'
EOF
```
Expect this to run noticeably longer than the plain build at the Gradle/asset-packaging stage (bundling ~930MB of assets into the APK) and to produce a ~1GB `vcmi-release.apk` at the same `android-build/vcmi-app/build/outputs/apk/release/` path as before. Same `androiddeployqt`-fails-at-the-end / grab-the-real-apk-from-Gradle's-own-output workaround from 3d still applies. `applicationId` should still come out as `is.xyz.vcmi` (no daily suffix) since `signingConfig=dailySigning` only affects the signing key, same as 3f — check `output-metadata.json` to confirm before installing, same as always. Since it's signed with the same `dailySigning` key as the currently-installed app (after the one-time uninstall/reinstall transition in 3f), a plain `adb install -r` should update in place with no further signature-mismatch uninstall needed.

**Confirmed working (2026-11-27 01:34):** build succeeded (`BUILD SUCCESSFUL in 1m 8s`, same expected `androiddeployqt` tail failure as always — ignored). `vcmi-release.apk` was 1017575754 bytes (~970MB, consistent with the ~930MB of bundled assets). `output-metadata.json` confirmed `"applicationId": "is.xyz.vcmi"` (no daily suffix) — copied to `C:\dev\vcmi\releases\vcmi-bundled-h3data-arm64-v8a.apk` and installed via plain `adb -s 19279312 install -r ...` → `Success`, **updating in place with no signature-mismatch uninstall needed this time** (confirms the one-time transition in 3f is indeed one-time — same `dailySigning` key now consistently used). **Still not visually confirmed on-device** (app not actually opened to check the folder-picker screen is gone and bundled data extracts correctly) — next step for whoever picks this up.

**Final verified state (2026-11-27 01:14, plain/non-bundled variant):** `adb -s 19279312 uninstall is.xyz.vcmi` → `adb -s 19279312 install -r C:\dev\vcmi\releases\vcmi-fresh-arm64-v8a.apk` → both `Success`. `adb shell pm list packages | grep vcmi` shows exactly one package, `is.xyz.vcmi` — no more stray `.daily` variant. This APK has the cheat-menu feature built in. **Still not done: actually opening the app and clicking the cheat-menu button on-device to visually confirm it works** — only the install itself has been verified so far, not in-app behavior.

### 3c. Cheat-menu fork output — reviewed, looks correct
A background fork (`af36e7a441887aaef`) implemented the cheat menu per section 2's brief. Reviewed the diff by hand (not just trusting the fork's self-report):
- `client/adventureMap/CheatMenuWindow.h/.cpp` — new `CWindowObject`, two columns of category-grouped `CButton`s, each captures a cheat-code string and calls `GAME->server().getGameChat().sendMessageGameplay(cheatCode)` then `close()`. Signature double-checked against `client/GameChatHandler.h:34` — matches (single `const std::string &` arg, no second param needed, earlier research-agent guess about a second arg was wrong).
- Toolbar button: new `EShortcut::ADVENTURE_CHEAT_MENU` (`client/gui/Shortcut.h`), hotkey name `"adventureCheatMenu"` (`client/gui/ShortcutHandler.cpp`), gated by a new `AdventureMapShortcuts::optionCheatsAllowed()` that reads `cb->getStartInfo()->extraOptionsInfo.cheatsAllowed` (the same flag the lobby's "allow cheats" checkbox sets) — so the button's shortcut won't fire if cheats are disabled for the game, consistent with how typed cheat codes already behave server-side.
- Button placed as a new `overlay:true` JSON container (`overlayCheatMenuButton`) in both `config/widgets/adventureMap.json` and `adventureMapPortrait.json`, at `left:54, top:13` (next to the existing top-left player-color "gem" overlay, since the literal top-left corner is the live map viewport, not free chrome — there was no way to add real estate there without an overlay).
- New icon `Mods/vcmi/Content/Sprites/cheatMenu.png` — confirmed valid 32x32 RGBA PNG. Uses the same `generateFromBaseImage`/`generateSmall`/`playerColored` pipeline as the existing `buttonLayerOther` button (verified against `AdventureMapWidget::buildMapButton()` — this is a real, already-used mechanism, not invented).
- i18n keys added to `Mods/vcmi/Content/config/translations/english.json`: verified the `"help"` field in the JSON button config (a plain string `"vcmi.adventureMap.cheatMenu"`) is correctly expanded by `InterfaceObjectConfigurable::readHintText()` into `.hover`/`.help` suffixed keys — both present in the file. `vcmi.cheatMenu.*` keys for the window itself (title, 5 category headers, 10 cheat button labels+help) all present and placed in alphabetical position matching file convention.
- `client/CMakeLists.txt` — both new files registered in `vcmiclientcommon_SRCS`/`_HEADERS`.
- Cheat strings sent, cross-checked against `config/cheats.json`: `vcmimap` (reveal map), `vcmihidemap` (hide map), `vcmispells`, `vcmiartifacts`, `vcmimove`, `vcmilevel`, `vcmiarchangel`, `vcmibuild`, `vcmiresources`, `vcmiwin`, `vcmilose`.
- **Not yet verified: does it actually compile.** The fork could not build (no compiler run, by its own constraints) — this is the first real compile test and is happening as part of the Android build in section 3b/3. If the Android build fails on a `CheatMenuWindow.cpp` compile error, that's the next thing to fix, not a build-environment issue.
- Everything is still uncommitted in the working tree (`C:\dev\vcmi`) as of this writing — intentional, the user hasn't asked for a commit yet.

### 3h. MAJOR FINDING (2026-11-27 10:00-10:40): Android APKs do NOT bundle `config`/`Mods`/`scripts` at all — rebuilding/reinstalling the APK cannot update engine config or mod content on a device that already has them

After installing the fresh cheat-menu build on the POCO Pad, **the new cheat button never appeared** on the adventure map, even after a fully verified cold process restart (force-stop, relaunch via `ActivityBundledData`, through the Launcher, through a fresh "Play" → intro → main menu → load save). Spent a long investigation to find out why — this is a real, important architectural fact about how VCMI ships on Android, not a bug in this session's work:

- `lib/CMakeLists.txt`/root `CMakeLists.txt`: for every OTHER platform, `install(DIRECTORY config DESTINATION ${DATA_DIR})` + `scripts` + `Mods` ship the engine's config/mod data next to the binary (`CMakeLists.txt:912-918`, inside the `else()` of `if(ANDROID) ... else() install(...) endif()`). **For `ANDROID` this whole block is skipped** — confirmed by reading the exact `if(ANDROID)/else()` structure directly, twice, to be sure.
- Checked `android/vcmi-app/build.gradle`'s `assets.srcDirs` (only extended conditionally for `bundledGameDataDir`, i.e. the *optional Heroes 3 data* feature from this branch — nothing default), checked the whole `android/` gradle tree, `cmake_modules/`, and the **official CI workflow** `.github/workflows/github.yml` (lines ~389-407, the real release/daily build pipeline) — it runs the *exact same* `cmake --preset android-conan-ninja-release` + `cmake --build ... --target build_aab` sequence we've been using, with the exact same `gradle_daily_props.py` properties mechanism. **Officially-built VCMI Android APKs also do not bundle `config`/`Mods`/`scripts`.**
- Empirically confirmed by unzipping our own built plain APK (`vcmi-fresh-arm64-v8a.apk`): `assets/` inside it contains only `assets/dexopt/*` (AGP's own baseline profile files) — nothing VCMI-related at all.
- Yet the device plays the game correctly, in Russian, with several mods active (Horn of the Abyss ✓, "Дополнения VCMI" ✓, a portrait pack ✓, etc., all visible with checkmarks in the Launcher's Mods tab) — meaning a **full, working `config`+`Mods` tree already exists in the app's persistent storage**, left over from however this install was originally set up (long before this session), and it **survived our `adb uninstall` + reinstall cycle** earlier today (section 3f) — on stock AOSP that would normally wipe all app-private storage, but this is a heavily customized MIUI/HyperOS tablet, which is known to silently back up/restore app data around reinstalls; that's the most likely explanation, not something this session did.
- Where that persistent tree actually lives: `lib/VCMIDirs.cpp`'s `VCMIDirsAndroid::dataPaths()` returns exactly one search root, `internalPath`, which comes from Java's `NativeMethods.internalDataRoot()` = `getFilesDir()/vcmi-data` (app-private **internal** storage — NOT the external, SAF-reachable `Storage.getVcmiDataDir()` = `getExternalFilesDir(null)/vcmi-data` used for the H3 game assets/saves and exposed via `VcmiDocumentsProvider`; these are two different physical folders that happen to share the leaf name `vcmi-data`). This `config`/`Mods` tree is therefore **not reachable via the exported `VcmiDocumentsProvider`** (it only exposes the external one), **not reachable via `adb push`/`run-as`** against the installed release build (non-debuggable, confirmed: `run-as: package not debuggable: is.xyz.vcmi`), and the device is not rooted (`su` unavailable).
- Conclusion: **rebuilding and reinstalling the APK is fundamentally insufficient to update `config/widgets/adventureMap.json`, any other `config/*` file, or `Mods/vcmi/Content/*` on an Android device that already has an existing install with its own `config`/`Mods` tree already populated.** Our C++ code changes (the cheat button's C++ side, `EShortcut`, window class etc.) compile and ship fine in the `.so` — only the **JSON/data side** of the cheat-menu feature (the actual button definition in `config/widgets/adventureMap.json`+`adventureMapPortrait.json`, the icon `Mods/vcmi/Content/Sprites/cheatMenu.png`, the translation strings) cannot reach this specific device through a normal rebuild+install cycle. How real end users' devices normally get their initial `config`/`Mods` tree populated was not fully root-caused (most likely a first-run download/setup flow in the Launcher app pulling from a VCMI content/mod repository over network — the Launcher's "Моды" tab clearly talks to a live repository already, "Загрузка каталог модов... завершено" — but this wasn't confirmed by tracing actual code, just inferred; don't state it as fact to the user without verifying further if it matters later).

**Workaround in progress to verify the C++ build-side work regardless:** build the Android **`debug`** Gradle variant instead of `release` from the *already-compiled* native libraries (no need to recompile C++ — `androiddeployqt`'s earlier run already staged the `.so` files into the generated Gradle project at `~/proj/vcmi/out/build/android-conan-ninja-release/android-build/`). Debug builds have `android:debuggable="true"` automatically (standard AGP default via the `debug` buildType — see `android/vcmi-app/build.gradle`'s `buildTypes { debug { debuggable true; applicationIdSuffix = debugSuffix ... } }`), which makes `adb shell run-as <debug-package>` work, which in turn should make it possible to directly overwrite `getFilesDir()/vcmi-data/config/widgets/adventureMap.json` (and add the new sprite / translation file) on the device without needing to solve the "real" content-delivery mechanism at all. Command used:
```sh
wsl.exe -d Ubuntu -- bash -s <<'EOF'
docker run --rm -v ~/proj/vcmi:/vcmi vcmi-android-build:fixed sh -c '
cd /vcmi/out/build/android-conan-ninja-release/android-build
export GRADLE_USER_HOME=/vcmi/.cache/gradle
./gradlew assembleDebug
'
EOF
```
Status as of this writing: launched, not yet confirmed to finish or to actually solve the problem (need to check the debug package's actual applicationId — likely `is.xyz.vcmi.debug` per `debugSuffix` derived from root `android/build.gradle`'s `ext.namespace = "is.xyz.vcmi.debug"` — this will install as a **third**, separate package next to `is.xyz.vcmi`, which is fine/expected for this one-off diagnostic push, not meant to replace the user's real install).

**If resuming this and the debug-push approach didn't pan out**, the more correct long-term fix is understanding and replicating whatever the real Launcher-side content-delivery mechanism is (needs tracing `android/vcmi-app` Launcher Activity / Qt launcher C++ code, specifically what happens on a truly first-run / empty `internalPath`), so a locally-built APK can actually ship/update `config`/`Mods` content the way a real distributed release would. That's a materially bigger task than anything attempted so far in this file.

### Resume checklist for a fresh session
1. `git -C C:\dev\vcmi status` / `git log -3` — confirm merge commit `ab5b81976` (or later) is still there, working tree clean.
2. Check cheat-menu fork/agent status (`ListAgents`, or just read `git status`/`git diff` in `C:\dev\vcmi` for untracked/modified client files — `client/windows/CheatMenuWindow.*` or similar, `config/widgets/adventureMap.json`, `Mods/vcmi/Content/config/translations/english.json`). **Review this diff before trusting it** — it was written by an autonomous fork, not yet human-reviewed.
3. If `C:\dev\vcmi` has changed since the last WSL sync, redo the `rsync` command in section 3 before rebuilding.
4. Rebuild with the `docker run ... -e CMAKE_PRESET=android-conan-ninja-release ...` command above (background task, can take a long time even with warm conan cache — expect real native compilation of vcmi's own ~hundreds of source files for ARM64).
5. Locate the fresh APK under `~/proj/vcmi/out/build/android-conan-ninja-release/android-build/vcmi-app/build/outputs/apk/`, copy/convert its WSL path to a Windows-reachable path if needed (`\\wsl.localhost\Ubuntu\home\des\proj\vcmi\...` or just `adb install` directly from within WSL using WSL's own adb/platform-tools mount), then `adb -s 19279312 install -r <apk>`.
6. After confirming the build works, consider: (a) asking the user whether to push `android-bundled-data` to `origin`, (b) rebuilding the `vcmi-android-build` Docker image properly so the `-e CMAKE_PRESET=...` workaround is no longer needed, (c) building the h3data-bundled variant if the user wants to test that flow fresh too.
