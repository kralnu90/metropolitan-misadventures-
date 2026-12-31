# Notes

Handover notes for Metropolitan Misadventure. The whole game is `index.html`; `sw.js` makes it work offline.

AIs that have worked on it: Claude (code). Add others here so the credits stay accurate.

## build 31 Dec 2026: fixes from the 31 December audit

| Audit item | What changed |
| --- | --- |
| 1 Soft-lock | `REACH` marks every spot you can walk to from a road. Leaving a car only uses those spots, an automatic rescue covers being knocked into a gap, and the pause menu has **I'm stuck** |
| 2 Keyboard | Touch and keyboard side by side on the title screen and in How to Play. M opens the map |
| 3 HUD overlap | Labels are drawn last, above buildings and night, and skip the HUD. The off-screen arrow stops at the HUD. Toasts, stats and objective have solid backgrounds. Sound, Book and Menu sit under the minimap |
| 4 Readability | Bigger outlined player with a pointer above. ENTER is dim until a car is in reach |
| 5 Objective | The card always says what's next, with direction and distance. New players get two first steps (`tut`, `goal()`) |
| 6 City map | Full map with district names, legend and tap for details |
| 7 Saves | Continue, New game, Start a new game in Settings, and a list of what saves. Position and current car now save (`at`, save v6; older saves still load) |
| 8 Economy | Pay shown on phone booths. "Kb" always reads Kb (Bungee only has capitals, so the unit uses the body font, class `ku`) |
| 9 Notebook | N closes it too, and Leave stays in view |
| 10 City life | More people and traffic, kept near the player. Bumps give words, sound and a bit of heat |
| 11 Toasts | Queued. Events and new days wait for a quiet moment |

Also fixed, not in the audit:

- Job offers quoted less than they paid (Del's first job said 300 Kb and paid 680). `scaleTxt` still looked for `$` after the switch to K-Buks.
- Typing "p" in the review form closed the menu, and spaces were blocked.
- A level-up message was lost when a job finished at the same moment.

## Known limits

- Tested in an emulated phone browser, not on a real phone yet.
- A job in progress and wanted stars are not saved.
- The finale and most story jobs were not played start to finish for this build.
- The hub news post and game card at kralnugames.com still need updating for this version.
