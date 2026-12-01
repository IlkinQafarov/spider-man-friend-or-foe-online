![Two independent clients connected through a shared input stream](docs/banner.svg)

# Spider-Man: Friend or Foe — co-op research

Two friends, two Windows game instances, and an independent English or Russian language choice on each PC. This project connects the game's native two-player controls through a synchronized input stream.

**Beta · active development.** The latest player build is v1.3.1-beta. Bring your own copy of the game and a Steam installation. The launcher's play mode uses the native campaign route. The bounded Tokyo scenario remains available for automated connection checks. [Releases](https://github.com/IlkinQafarov/spider-man-friend-or-foe-online/releases)

## v1.3.1-beta — movement after mission pause

The guest regains movement when the host resumes a mission, including after the players swap characters. Both players need v1.3.1-beta to connect. The movement fix passed paired tests on one PC with simulated input. See [verification and limits](docs/STATUS.md).

## v1.3.0-beta: rooftop launcher, comic-paper menus and original DVD support

The launcher now has an illustrated rooftop home screen and matching comic-paper lobby, Join and Settings menus. Settings has Display, Game & Steam, and Help & Log tabs. Eleven languages, readable mode, keyboard controls and selectable lobby codes remain available. Host verification can be cancelled and retried before a game or Steam lobby starts. Short original sounds and a launcher icon complete the update.

The stock English DVD executable is supported alongside the existing English/Russian build. Import your own game; the original installation is not modified. The release includes the pinned SafeDiscLoader2 compatibility library, matching source and GPLv3 license. No game files or Steam library are bundled.

The download is the player edition. Test bots, scripted test scenarios and fault fixtures cannot be enabled; QA scripts are not shipped. Normal play has no test frame limit. Required co-op synchronization and guest catch-up still apply. See [launcher details](docs/LAUNCHER.md) and [verification and limits](docs/STATUS.md).

## Join an active mission

**v1.1.0-beta** lets a friend join or reconnect in the host's current mission without a trip to the Helicarrier or an area restart. The host waits while the incoming game reconstructs the mission from recorded inputs, verifies its state, and takes over the existing companion. Admission waits until ordinary gameplay if a pause or cutscene is active.

English/Russian automated checks passed first arrival under simulated bad internet (1,904 matching frames afterward), swapped-character reconnect (1,898), and joining inside Doc Ock's arena after its native area transition and introduction (1,887). Cancellation and exhausted history kept the host playing. These are local automated checks, not a new two-PC Steam or physical-controller certification.

Catch-up is not an instant snapshot: longer histories take longer to reconstruct. Up to one hour of simulation history is retained per mission. An unverifiable or unavailable history refuses the join while preserving the host's game; it never falls back to restarting the area. Both players must use the same release. See [verified results and limits](docs/STATUS.md), [test procedures](docs/TESTING.md#live-mission-admission), and [remaining work](docs/ROADMAP.md).

## v1.2.0-beta: launcher and joining update (1 November 2026)

The source now includes an illustrated WPF launcher with a fixed 900x600 window, reversible accessibility mode and a single-EXE bundler. Steam component discovery checks libraries across local drives. The joiner's New Game/Load rows are hidden while waiting for the host, and a host-only friend-joined notification supports all eleven launcher languages.

The packaged UI and extraction/upgrade checks passed. A focused English/Russian game regression passed 601 matching frames and normal exits after the host's automatic New Game choice. These changes are packaged in [v1.2.0-beta](https://github.com/IlkinQafarov/spider-man-friend-or-foe-online/releases/tag/v1.2.0-beta) as a single EXE download; its sibling `FriendOrFoe` folder stores runtime files and player data. Existing v1.1.0-beta assets remain available separately. See [launcher build/behavior](docs/LAUNCHER.md) and [current evidence](docs/STATUS.md).

## Current state (2026-10-27, v1.1.0-beta)

The campaign route runs end to end in automated tests: New Game or Continue on the host, the Helicarrier hub, the mission computer, missions and the return to the hub. A test runner that shortens each mission to its ending played **the whole campaign, all 20 missions, in one co-op run** (60,000 frames, Tokyo 1 to the final Venom fight), with all seven bosses (Doc Ock, Green Goblin, Sandman, Scorpion, Rhino, Mysterio, Venom); level exits, boss intro cutscenes, results screens and the recorded progress were identical on both games after every mission. Most regions were also checked over a simulated bad connection (240 ms round trip, jitter, a 600 ms freeze every 10 s). Two crashes that are in the game's own code are repaired at start-up by the add-on, only when the exact broken bytes are present: Mysterio's laser (its code was overwritten by an old no-CD loader stub in this Game.exe build) and an empty draw-list entry in Transylvania 3.

- **Launcher:** two big buttons, HOST and JOIN, in 11 languages. HOST opens the host's game and the lobby; the friend pastes the code and clicks JOIN, and their game opens and connects by itself. Import ("Locate game install") links the game files instead of copying them.
- **Two ways in, chosen automatically:** if the friend joins while the host is still in the main menu, both start together and watch the opening (the host picks New Game). If the host is in the Helicarrier, the friend joins there. If the host is in a mission, the friend catches up and takes over the companion in that mission. A friend who leaves can rejoin.
- **Player 2:** the friend plays the campaign's chosen sidekick and can pick another unlocked one at the sidekick computer. In a mission, either player holds TAB for half a second to swap characters.
- **Cutscenes:** each player may skip or watch; the one ahead waits with a "Waiting for your partner…" box until the other catches up.
- **Settings:** Audio Settings are also in the main menu's Options; keyboard players start with the game's Laptop controls layout; the game's settings are kept between launches. The game runs at 60 frames per second, alone and in co-op.

All of this was checked with bots on one PC with a mock Steam relay. Players have finished the first Tokyo mission together on two PCs over real Steam; the later missions so far only ran with bots (shortened to their endings). Real controllers and shared saves remain untested.

## Changes in v1.0.1-beta

v1.0.1-beta uses wire protocol 5 to exchange the host's in-mission cursor alongside delayed inputs. A first-area English/Russian regression now checks the actual tutorial hint: the friend's attempts are ignored and the host's click closes the hint on both games at the same tick. This release includes the revised save-slot handling, normal session close and mission rejoin. See [Status](docs/STATUS.md) for verified results and remaining checks. Both players must use the same protocol version.

## What has been demonstrated

Historical **scenario 11 / wire protocol 3** passed two English/Russian gates: **7,200 ticks with three fixture-driven area transitions**, and **3,600 ticks with native pause/resume**. Both used keyboard/controller fixtures, jitter and a mock Steam relay. All consecutive selected-state samples matched; games, launchers and relays exited 0 without timeout or forced cleanup. Each relay sent/received 921,808 bytes in the transition gate and 461,008 in the pause gate, with zero discarded bytes. These remain bounded same-machine tests.

On **scenario version 5**, two separate English/Russian game processes completed a bounded **7,200-tick** automated gate with keyboard/controller input fixtures, injected timing jitter, a mock Steam relay and **three fixture-driven area swaps**. Selected state checks matched, all owned game/launcher/relay processes exited normally, and each relay sent and received 921,808 bytes with zero discarded bytes. This is historical evidence for that scenario, not a pass for the current source.

A separate **scenario-5** check reached **361 ticks** on the unlimited real-input code path, with input fixtures disabled and quiet diagnostics enabled. Closing only the owned host window delivered an ordered stop to the peer; both sides exited normally. This checks startup and shutdown wiring. It does not establish physical keyboard/controller usability.

Actual two-PC Steam delivery, ordinary campaign transitions and menus, save/resume, reconnect and complete world-state coverage remain unverified. A Steam lobby create/leave smoke check passed, but carried no game traffic. See the [evidence and limits](docs/STATUS.md) before interpreting any pass.

Current source has broader area, progress and mode checks, bounded native keyboard-name lookup and canonical internal key names. Own-code key-name/mode/progress/profile fixtures pass. Recent failed gates, corrections and their limits are recorded in [Status](docs/STATUS.md#current-source-and-recent-failures).

Earlier **run 033** failed on both clients during native startup, before gameplay. The guarded scenario-11 runs passed; the original trigger remains unconfirmed. Current internal naming requires an already-loaded standard US keyboard layout, preserves native display labels and changes no Windows settings. Other layouts and physical input usability need further validation. See [Status](docs/STATUS.md#current-source-and-recent-failures).

## How far along?

**About 90 / 100 toward the intended co-op experience** (updated 2026-10-27, v1.1.0-beta). This is an engineering judgement about milestones, not a measured coverage percentage or a delivery date.

What works in automated tests (bots, one PC, mock Steam relay):

- The campaign route end to end: New Game or Continue, the Helicarrier, the mission computer, missions and the return to the Helicarrier.
- The whole campaign (20 missions, 7 bosses) shortened to each mission's ending, in sync in one run; most regions also over a simulated bad connection.
- Starting together from the main menu, joining in the Helicarrier, and joining or reconnecting inside an active mission.
- Picking the friend's sidekick, swapping characters with TAB, native pause, cutscenes skipped at different times.
- A player launcher in 11 languages with HOST / JOIN, published as alpha and beta releases; game settings are kept between launches.

Remaining work:

- Whole missions played start to finish by real players on two PCs (so far: the first Tokyo mission).
- Shared save/Continue recovery, physical controllers, and a new two-PC Steam check of mid-mission admission. Broader late-mission and long-history join coverage remains to be expanded.

The [score breakdown](docs/STATUS.md#progress-estimate) and [roadmap](docs/ROADMAP.md) explain what remains.

## Explore the source

| Component | Purpose |
| --- | --- |
| [`probe/`](probe/README.md) | Exact-build x86 hooks, guarded launch, local player routing and input lockstep |
| [`steam/native/`](steam/native/README.md) | Standalone x64 relay; explicit Steam API loading and a loopback game stream |
| [`steam/`](steam/README.md) | Python reference relay and own-code API/transport fixtures |
| [`launcher/`](launcher/README.md) | Windows host/join UI, verified content import and owned-process cleanup |
| [`compatibility/`](compatibility/README.md) | File-hash preflight for the known English and Russian packs |
| [`qa/`](qa/README.md) | Bounded paired-game gates and strict result scoring |

Start with [Building](docs/BUILDING.md), [Testing](docs/TESTING.md) and the [Architecture](docs/ARCHITECTURE.md). Build prerequisites are developer tools; the intended packaged launcher/relay do not require Python. Packaging is not a release-readiness claim.

## Compatibility

The launcher accepts two Windows x86 executables by SHA-256.

| PC copy | Game.exe SHA-256 |
| --- | --- |
| English or Russian PC build 1.0.0.111 | `ebd30047d7e58c95bf7dc4bd1fb4a5780e16aa472b61c25a8c421632662083db` |
| Original English DVD (`Spider-Man-Friend-or-Foe_Win_EN_DVD`) | `b9130323b5d842cf11672aac440c5f880ab637d83c99b720cf110baa81feb129` |

For the **stock English DVD**, open **Settings → Game & Steam → Locate game install** and select the installed Activision game folder. The launcher verifies the DVD files and runs its original `Game.exe` from the private import. The launcher supplies a [SafeDiscLoader2](https://github.com/nckstwrt/SafeDiscLoader2/tree/91b6b89da8296276c36ff1a8fea2456c892ca865) compatibility library for that build. Its corresponding source and GPLv3 license are in the package’s `probe` folder.

## Project context and license

Work began through [coop-anything claim #71](https://github.com/cranebeaker/coop-anything/issues/71). Development is continuing. Useful contributions include reproducible test cases, bounded sync oracles, campaign state mapping and portability fixes. Keep game assets, saves, raw runtime logs, account data and personal paths out of contributions.

Original project code and documentation use the [MIT license](LICENSE). That license does not cover the game, its assets, trademarks or third-party libraries. This is an independent fan research project, unaffiliated with the game's rights holders or Valve.
