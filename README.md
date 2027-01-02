# WIRIPER

### Your PC. Now a console.

WIRIPER is a console-first gaming environment for Windows 11: a full-screen,
controller-first launcher that turns a gaming PC into something that feels
like a PS5/Xbox dashboard — Home, Arcade, Library, Store, Social and Search —
while Windows itself stays one step away and always recoverable.

> **Status: BETA — not final.** WIRIPER is under active development by
> WIRIPER contributors. Builds are currently
> **unsigned**, so Windows SmartScreen will warn on first run. Update
> integrity is protected by a signed update manifest + SHA-256 verification
> (see [In-app updates](#in-app-updates)). Real-PC / TV / controller
> validation is ongoing; nothing here claims to be a finished product.

![WIRIPER Home](docs/home.png)

## Download

Get the latest build from **[Releases](https://github.com/w1ripero/wiriper/releases/latest)**:

| Package | What it is |
|---|---|
| `WIRIPER-<version>-Setup.exe` | Per-user installer (no admin needed). Installs to `%LOCALAPPDATA%\Programs\WIRIPER`, adds Desktop + Start Menu shortcuts and a clean uninstaller. |
| `WIRIPER-<version>-Portable-win-x64.zip` | Portable build. Unzip anywhere and run `WIRIPER.exe`. No installation. |
| `update-manifest.json` | Signed update manifest consumed by the in-app updater. |
| `SHA256SUMS.txt` | SHA-256 checksums for every release asset. |

**Requirements:** Windows 11 x64 (Windows 10 x64 may work, untested),
a DirectX 11-class GPU, ~250 MB free disk. A controller is recommended;
keyboard and mouse work everywhere.

> ⚠️ **SmartScreen warning:** because builds are not yet Authenticode-signed,
> Windows may show "Windows protected your PC". Choose *More info → Run
> anyway* only if you downloaded from this repository's Releases page and
> the SHA-256 matches `SHA256SUMS.txt`.

## What WIRIPER does

### Console shell
- **Home** — Continue Playing, free-game events, profile, clock, controller
  and audio status, exactly like a console dashboard.
- **Arcade / Library / Apps** — every installed game and app in one place.
- **Store** — live deals and free games aggregated from official sources
  only: Steam and GOG for deals, Epic and GamerPower for free games
  (optional IsThereAnyDeal key for wider multi-store coverage). Wishlist
  price alerts, deal history from real observations, free-claim reminders.
  Official store links only — no keyshops, no cracked-game downloads, ever.
- **Social / Search** — on-screen keyboard, command palette, notifications,
  achievements where the source provides them. No fake friends, no fake
  presence, no invented numbers anywhere: unknown data is shown as unknown.
- **Welcome setup** — an iPhone-unboxing-style first run: multilingual
  greeting (including «خوش آمدید» in Sheed SemiBold), language, name,
  avatar, then straight into Home. The interface itself is English.
- **TV & controller** — overscan-safe inset with calibration guides,
  controller reconnect focus reclaim, unified D-pad behaviour in dialogs,
  reduced motion, text scaling, high-contrast focus ring.

### Library intelligence
- Automatic detection of Steam / Epic / GOG / Riot and folder-installed
  games across all drives, with a review queue for uncertain matches —
  WIRIPER asks instead of guessing.
- Artwork and metadata fetched from official/keyless sources and cached
  locally; edition-aware matching; missing-artwork repair.
- Library Health: detection confidence with evidence, duplicate installs
  kept separate (never auto-merged), honest playtime (real Steam/session
  records only), hashed library backup export/import.

### Performance suite (measured, reversible)
- **System Intelligence** — CPU/GPU/RAM/motherboard/disks/network with
  evidence-only health reporting.
- **Windows Optimization Center** — Performance / Competitive / Balanced /
  Quality / Streaming / Custom profiles with preview, confirmation,
  restore point, measured Before/After and one-click rollback.
  Defender, Firewall and Windows Update are never disabled.
- **CPU / GPU / RAM centers** with evidence-based bottleneck diagnosis.
- **Gaming Performance** — frame pacing and 1% lows via PresentMon,
  post-session reports with A–E session grade, click-through overlay
  presets (no DLL injection, no game-memory access — anti-cheat safe).
- **Smart Game Profiles** — per-game launch arguments, config
  backup/restore with SHA-256, in-game graphics presets with byte-exact
  restore, measured profile suggestions (never auto-applied).
- **Network Center** — real ping / packet-loss / jitter / DNS diagnostics;
  honest about what DNS can and cannot do for game latency.
- **Cleaner & Maintenance** — preview-before-delete caches and temp,
  storage analyzer, duplicate detection by hash. Personal files are
  never auto-deleted.
- **Live Monitoring & Benchmark Laboratory** — live charts, saved
  sessions, CSV export; CPU/GPU/RAM/storage/network benchmarks with a
  transparent score formula and Before/After regression flags.
- **Performance Doctor** — a local rules engine (honestly labelled
  "not cloud AI") that explains *why* performance is poor from measured
  evidence, with risk, rollback and verification for every recommendation.
  Nothing is applied automatically.
- **Crash analysis** — correlates abnormal exits with measured sessions
  and Windows event data.
- **PC Test** — 19 read-only one-click checks (GPU, audio, display,
  Bluetooth, controller, TV, Store, downloads…) with a redacted export
  bundle for support.
- **Local profile** (227.1) — milestones earned only from verified
  sessions on this PC; no friends list, no connected accounts, nothing
  invented or uploaded.
- **Strict audit 230.7** (release candidate) — remaining toggles
  were silent-fail: cleaner schedule, smart notifications, overlay
  metrics, monitor interval/visible metrics, free-claim reminders,
  avatar clear, corrected-match clear, Game Mode suspend list, RGB
  assignment/profile delete and Data saver ignored the save result
  and still claimed success, so a failed write reverted on next
  launch without a word. Every caller now checks whether the write
  persisted; success is claimed only when verified, otherwise an
  honest "Could not save" toast. QA verdict unchanged: **REJECTED
  for final certification** until the real-PC retest; RC only.
- **Strict audit 230.6** (release candidate) — settings toggles
  were silent-fail: automatic backups, backup schedule, Auto
  Gaming Mode, quiet hours and AOD toggle/idle/preview ignored the
  save result and still claimed success, so a failed write
  reverted on next launch without a word. Every caller now checks
  whether the write persisted; success is claimed only when
  verified, otherwise an honest "Could not save" toast. QA
  verdict unchanged: **REJECTED for final certification** until
  the real-PC retest; RC only.
- **Strict audit 230.5** (release candidate) — per-game profile
  edits were silent-fail: audio volume/mute, controller
  deadzone/vibration/remap, both profile-remove buttons, deadzone
  calibration and night-mode prefs all ignored the save result and
  still claimed success, so a failed write reverted on next launch
  without a word. Every caller now checks whether the write
  persisted; success is claimed only when verified, otherwise an
  honest "Could not save/remove" toast. QA verdict unchanged:
  **REJECTED for final certification** until the real-PC retest;
  RC only.
- **Strict audit 230.4** (release candidate) — history-clear
  actions were silent-fail: crash/session/report/FPS/notification
  clears ignored store-write failures and still toasted "cleared",
  so a failed clear resurrected on next launch without a word.
  Every clear now returns whether it persisted (crash clear needs
  both stores) and success is claimed only on a verified write.
  QA verdict unchanged: **REJECTED for final certification** until
  the real-PC retest; RC only.
- **Strict audit 230.3** (release candidate) — pin-to-hero save was
  silent-fail: every persistence error was swallowed and the UI
  still toasted "Pinned to Home" / "Unpinned", so a failed save
  reverted on next launch without a word. The save is now atomic
  (tmp + move) with read-back verification; success is claimed only
  when verified, otherwise the toast gives the exact reason. QA
  verdict unchanged: **REJECTED for final certification** until the
  real-PC retest; RC only.
- **Strict audit 230.2** (release candidate) — wishlist save was
  silent-fail: every persistence error was swallowed and the UI
  still toasted "Added to wishlist" / "Removed from wishlist", so
  a failed save reverted on next launch without a word. The save
  is now atomic (tmp + move) with read-back verification; success
  is claimed only when verified, otherwise the toast gives the
  exact reason. QA verdict unchanged: **REJECTED for final
  certification** until the real-PC retest; RC only.
- **Strict audit 230.1** (release candidate) — wallpaper selection
  save was silent-fail: every persistence error was swallowed and
  the UI still toasted "Wallpaper applied", so a failed save
  reverted on next launch without a word. The save is now atomic
  (tmp + move) with read-back verification; success is claimed only
  when verified, otherwise the toast says session-only with the
  exact reason. Removing a custom wallpaper no longer double-toasts.
  QA verdict unchanged: **REJECTED for final certification** until
  the real-PC retest; RC only.
- **Strict audit 230.0** (release candidate) — eleven self-tests
  (gaming performance, smart profiles, network, cleaner, monitor,
  benchmark, doctor, ecosystem, fast-start, health, setup wizard)
  ran and printed in the evidence but never gated the overall
  result, so any of them could fail while `result=PASS` was still
  reported. All eleven now gate the result with failures named, and
  a regression self-test proves the gate rejects a failing member.
  QA verdict unchanged: **REJECTED for final certification** until
  the real-PC retest; RC only.
- **Strict audit 229.9** (release candidate) — version identity fixed:
  the build name was hard-coded to an old repair build, so `--version`
  and every report (benchmark, store self-test, crash/support export)
  named the wrong version. The name is now derived from the version
  itself and can never go stale; the recovery guard no longer depends
  on a stale prefix. QA verdict unchanged: **REJECTED for final
  certification** until the real-PC retest; RC only.
- **Ultimate Phase 18** (229.8, release candidate) — release engineering
  and final delivery, with an honest independent QA verdict computed
  from evidence, not declared by the build: **REJECTED for final
  certification** while real-PC blockers (GPU Tune on the real GPU,
  installer/uninstaller, controller, Iran-network Store/metadata) and
  the Sheed font licence remain unverified. This build ships as an RC
  only. A new Release page (Performance Doctor) lists every blocker
  with its severity and evidence; the phase registry is now complete
  (Ultimate phases 01-18). Only a real-PC retest can change the verdict.
- **Ultimate Phase 17** (229.7, release candidate) — integration and
  regression validation: the overall self-test result was permanently
  FAIL because dozens of legacy checks compared the version string for
  exact equality with an old release, masking real regressions, and the
  newest phases were not gated at all. Version checks are now "at
  least", every Ultimate phase self-test gates the result with failures
  named, environment-dependent checks are reported separately, and a
  new Integration page (Performance Doctor) shows the phase registry
  with live checks for this build. Not final until retested on the
  real PC.
- **Ultimate Phase 16** (229.6, release candidate) — wallpaper
  personalization, licensed and user-imported only: bundled wallpapers
  ship with WIRIPER, and you can import your own JPG/PNG/WebP/BMP image
  (validated by file content, not just extension; under 30 MB). WIRIPER
  downloads and scrapes no wallpapers from anywhere. Imported images are
  copied into WIRIPER's own folder under a content-hash name — your
  original file is never touched, and removing a custom wallpaper
  deletes only WIRIPER's copy. The rights to an imported image are yours
  to check.
- **Ultimate Phase 15** (229.5, release candidate) — social, honest
  and local only: there is no WIRIPER backend, account, friends list or
  online presence, and the Social page now says so plainly instead of
  implying friends are coming. The activity feed is computed only from
  verified sessions WIRIPER itself observed on this PC (duplicate,
  unverified and interrupted sessions never count); other launchers'
  last-played values are no longer shown as WIRIPER activity. Nothing
  is uploaded — the only share path is a plain-text activity summary
  you copy yourself.
- **Ultimate Phase 14** (229.4, release candidate) — achievements &
  profile, real only: 14 achievements computed from verified sessions
  WIRIPER itself observed on this PC (earned dates derived from that
  record; duplicate/unverified/interrupted sessions never count) plus
  current library/favorite records, a transparent points/level score,
  a three-day streak and verified playtime by game. No Steam/Epic
  account is connected, so no platform achievement counts are shown
  or invented.
- **Ultimate Phase 13** (229.3, release candidate) — console
  controller UX: dominant-axis left-stick navigation (diagonals follow
  the stronger push), accelerating hold-to-repeat, LT/RT page jumps,
  right-stick list scrolling, and a Console Controls page listing the
  real bindings with honest connected/not-detected state. No simulated
  controller, no invented battery percentage.
- **Ultimate Phase 12** (229.2, release candidate) — background
  intelligence & safe automatic maintenance: one scheduler owns
  background upkeep with a visible journal. Read-only health and cache
  checks run on schedule and are deferred while a game is running,
  loading or rescanning. The only automatic cleanup is WIRIPER's own
  diagnostic logs older than 30 days, opt-in and off by default; user
  files, saves and Windows settings are never touched, and no service
  is disabled. Every run records its exact result.
- **Ultimate Phase 11** (229.1, release candidate) — real AI
  infrastructure, honest and offline-first: no embedded or shared API
  key ever; optionally configure your OWN OpenAI-compatible endpoint +
  model + key (key encrypted on this PC, never shown/logged/backed up)
  or a local model server on loopback (Ollama / LM Studio). Remote
  endpoints must be HTTPS, TLS validation is never disabled, the system
  proxy is honoured, and nothing is sent until you press Ask — the
  context is redacted local evidence you can preview first. Answers are
  text only; suggested actions are allowlist-validated and only navigate
  to the existing journaled tools, never apply settings. Unconfigured,
  offline or failed requests answer from the local rules engine,
  labelled "not cloud AI". Reachability from any specific network is
  not promised; failures report the exact reason.
- **Ultimate Phase 10** (229.0, release candidate) — real crash
  diagnostics with privacy: crash evidence is redacted at collection
  and again on Copy/Export (user paths, IPs, SteamID, JWT/bearer
  tokens, passwords, UNC paths), nothing is uploaded; Clear history
  clears both crash stores; WER/log scanning is bounded; corrupt
  crash records are sanitized on load instead of breaking the page.
- **Ultimate Phase 09** (228.9, release candidate) — Download Manager
  engine & tray parity in the Launcher: Pause all / Resume all use the
  tray's exact shared selection (held browser proposals are never
  bulk-paused or bulk-resumed from either surface); the offline
  Downloads page no longer loops on "Connecting…" forever (auto-connect
  at most once per 30s, Start engine forces); stale tasks are cleared
  when the engine disconnects instead of being shown as live; engine
  event refreshes are coalesced instead of storming tasks.list; tray
  agent presence (installed / running / not installed) and Start tray
  are available from the Launcher, with engine version and Manager
  status shown honestly. One shared engine, one database — Launcher,
  Manager and tray always show the same tasks. Legal sources only;
  nothing auto-runs.
- **Ultimate Phase 08** (228.8, release candidate) — game discovery &
  multi-source management, legal sources only: Steam manifests whose
  install folder was deleted are skipped and counted instead of
  showing as installed ghost entries; EA and Ubisoft installs are
  read from their official registry records (custom install paths
  included, verified on disk, stale rows rejected); Humble and
  Wargaming folder roots join Steam, Epic, GOG, Xbox, Battle.net,
  Rockstar, Amazon, itch.io, PC folders and manual adds; every scan
  records a per-source report (found count + exact error) shown on
  the Game scanning page. Same game across sources merges once with
  all sources kept; distinct same-title installs stay separate.
- **Ultimate Phase 07** (228.7, release candidate) — artwork & metadata
  intelligence: Iran-first provider fallback with no key needed
  (official Steam/Epic → Wikipedia/Wikimedia → optional IGDB /
  SteamGridDB / RAWG), Wikipedia exact-title + "(video game)" +
  "(YEAR video game)" candidates with unrelated-article rejection
  (an exact-title page about something else is never assigned as game
  art), 45-second overall metadata deadline per game with honest
  deferral, cached data kept offline.
- **Ultimate Phase 06** (228.6, release candidate) — complete drive &
  storage detection: every volume (fixed, removable, network, optical,
  not-ready) with label, capacity, free space, filesystem and type.
  The old 3-drive cap that hid F: onward is gone; Storage pages all
  volumes with a Refresh re-scan, Storage depth pages every drive.
  Inaccessible volumes are listed honestly, never silently dropped.
- **Ultimate Phase 05** (228.5, release candidate) — real, measurable
  Boost / Cleaner / Auto Tune: Boost reports a median-of-3 baseline,
  the heaviest background apps (never touched), exactly which tweaks
  apply or are skipped and why, a measured before/after delta and the
  rollback path; an already-optimized PC changes nothing and asks for
  no admin prompt. Cleaner verifies freed space by re-scan against the
  preview estimate. Auto Tune always explains why it stopped, persists
  its last report, and verifies the revert instead of claiming
  "back to normal" blindly. No FPS is promised; Defender, firewall
  and Windows Update are never touched.
- **Ultimate Phase 04** (228.4, release candidate) — GPU detection &
  management repair: explicit operation state machine (Idle, Detecting,
  Preparing, Applying, Verifying, Completed, Failed, Cancelled) so
  "GPU change already in progress" can never wedge forever — a hung
  operation times out after 90 s, releases the page and reports the
  exact failure; exceptions free the lock; Advanced apply/Keep/Revert
  run async (no UI freeze). All adapters are enumerated (registry +
  nvidia-smi) with vendor, integrated/dedicated kind and driver;
  unsupported tuning (AMD/Intel) stays hidden with an honest reason.
  Windows has no supported global active-GPU switch here — per-game
  GPU preference with registry readback is the supported path, and
  nothing claims a switch it did not make. Reduce Motion stays OFF
  by default. **Release candidate — not final until retested on the
  real PC.**
- **Ultimate Phase 03** (228.3, release candidate) — first-run
  onboarding, iPhone-style: greeting (پارسی welcome-only, Sheed
  SemiBold), language, name, avatar, then real system detection
  (OS/CPU/GPU/RAM/display/controller/drives), library discovery,
  all-drive storage choice with a most-free-space suggestion, and
  preferences (animations on by default, start with Windows, deal
  alerts, startup sound), ending in a summary. Progress persists —
  an interrupted setup resumes where it stopped; existing users are
  never forced through it again; a detection failure shows an honest
  state, never a black screen. **Release candidate — not final
  until retested on the real PC.**
- **Ultimate Phase 02** (228.2, release candidate) — UI stability:
  async metadata/artwork/rescan completions no longer rebuild the page
  under your focus (the Settings-opens-News index shift), same-page
  rebuilds restore focus by action identity, a parked mouse no longer
  steals focus from freshly built tiles, double-press/non-left presses
  cannot double-navigate, and a page that fails to build shows
  Retry/Home with the exact error instead of a blank screen. Reduce
  Motion stays OFF by default; the explicit toggle works centrally and
  save failures are reported. Phase 01 audit P0 fixes carried (GPU
  readback, optimizer verify/restore honesty, empty store/news
  responses no longer wipe cache). **Release candidate — not final
  until retested on the real PC.**
- **Repair phase** (228.1, release candidate) — after a real-PC test
  reported Optimize/GPU Tune/Store/Console Mode broken, the root causes
  were fixed: Console Mode readback called a non-existent registry API
  (switch always showed OFF), GPU Tune could report success when the
  driver ignored writes (now readback-verified, NVML searched in
  System32/NVSMI/DriverStore), optimizer presets asked one UAC prompt
  per tweak (now one prompt incl. restore point, exact errors, rollback journal),
  Store offers were withheld behind slow enrichment on filtered
  networks (now budgeted, fallback hosts, exact per-source errors,
  offline cache), technical collectors could hang forever on a stuck
  tool (now hard timeouts), metadata gained a Wikipedia/Wikimedia
  fallback reachable from Iran, and news gained Zoomit (زومیت) RSS.
  New **Repair diagnostics** page shows exact subsystem state and
  exports a redacted log. **Release candidate — not final until
  retested on the real PC.**
- **Network depth** (227.8) — DNS benchmark ranking your current DNS
  against Cloudflare / Google / Quad9 / OpenDNS by repeated real
  queries (lookup speed only — DNS never claimed to cut in-game
  latency), per-game ping history with trend from measured gateway +
  internet series, an MTU probe, and measured adapter guidance.
  Nothing is applied from the page.
- **Storage depth** (227.7) — per-drive game sizes from Steam manifests
  or measured folders (unknown stays unknown, never estimated), safe
  move-game guidance using each store's own supported route (WIRIPER
  never moves game files itself), duplicate installs with a
  wasted-space estimate, and a cleanup-candidates preview that deletes
  nothing.
- **Audio & display depth** (227.6) — per-game volume/mute profile
  applied on launch with the previous volume restored on exit, measured
  display guidance (current mode vs supported refresh/resolution/HDR),
  and a night-mode schedule (warm tint in WIRIPER, default off).
- **Controller profiles per game** (227.5) — per-game deadzone, vibration
  and remap preset (Standard / Southpaw / A-B / X-Y / triggers-as-bumpers)
  with a remapping preview, plus deadzone calibration from real rest
  samples. Profiles apply to WIRIPER navigation/vibration on launch,
  never injected into games. Gyro/touchpad are not exposed by XInput and
  are reported unavailable, never estimated.
- **Backup export/import + schedule** (227.4) — portable local package of
  settings, library and profiles, optionally password-encrypted
  (AES-256-GCM); import verifies integrity and shows the restore preview
  before anything changes. Backup schedule Daily / Weekly / Off on start.
- **Grouped notifications + quiet hours** (227.3) — Games / Downloads &
  Store / Devices / System groups with unread counts, a quiet-hours
  schedule that wraps midnight next to manual Quiet (events always
  record), history by day, and media/quick toggles in Control Center.
- **Universal search** (227.2) — one search across installed games,
  settings, actions and live deals/free/upcoming offers, with typo
  tolerance ("setings" still finds Settings), recent searches/commands,
  and controller on-screen-keyboard word suggestions from real titles.
- **About** (227.0) — version, live update-feed status and honest
  unsigned/licence notes in one page, plus a **redacted crash-report
  export**: identifiers are stripped locally before writing and nothing
  is uploaded.

### Downloads & ecosystem
- Native **Downloads** section connected to the separate WIRIPER Download
  Engine service (segmented multi-connection downloads, crash-safe resume,
  queues, scheduling, integrity checks — legal/official sources only).
  When the service is not installed, WIRIPER says so honestly.
- **Ecosystem** page shows real installed/running status of the companion
  apps (WIRIPER Doctor, Download Manager) — detected from disk and
  process state, never faked.

### In-app updates
Settings → System → Updates:

1. **Check for updates** reads the signed manifest from this repository's
   latest GitHub Release.
2. The manifest signature (ECDSA P-256) and the package SHA-256 are
   verified before anything is installed; unsigned, tampered or corrupted
   updates are refused.
3. Settings and library state are backed up automatically before updating.
4. The previous build is kept for **one-click rollback**.
5. An update safety dry-run proves the refusal paths on demand.

## Honest limitations

- **Beta, not final.** Expect rough edges; report them in Issues.
- **Unsigned builds** — SmartScreen will warn (see above).
- **Sheed font licence:** the «خوش آمدید» welcome greeting uses Sheed
  SemiBold, a commercial typeface supplied by the project owner for his
  own builds. A software licence is required before any wider commercial
  redistribution; if you fork this project, replace that font.
- Sensor readings (temperatures, GPU power) depend on your hardware and
  drivers; unavailable sensors are shown as unavailable, never invented.
- Some Windows-only paths (registry tweaks, NVML tuning, PresentMon
  capture) are still being validated on real hardware.
- Glass surfaces are baked material plates, not live backdrop blur.

## Building from source

WIRIPER is C# / .NET 8 / Avalonia 11.2.3, code-only UI, built on Linux for
Windows x64:

```bash
dotnet publish -c Release -r win-x64 --self-contained true
```

The launcher references the shared download-engine IPC project from the
companion download-engine repository; see `Wiriper.csproj`.

## Project family

- **WIRIPER** (this repo) — the console launcher.
- **WIRIPER Download Engine / Manager** — background download service +
  standalone manager.
- **WIRIPER Doctor** — PC diagnostics, security and repair companion.
- **WIRIPER website** — https://w1ripero.github.io/wiriper-site/

## Licence

Source is published for transparency and personal use. Third-party
components keep their own licences (Inter, IBM Plex Sans Arabic and
Microsoft Fluent Emoji under their respective terms; PresentMon under
`LICENSE-PresentMon.txt`; Sheed as noted above). Game artwork and store
data belong to their respective owners and are fetched at runtime from
official sources.
