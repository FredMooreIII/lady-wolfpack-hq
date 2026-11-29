# Fred-confirmed changes

Changes Fred gave Claude directly in chat. **These outrank Crossbar, MyHockeyRankings and every other source.** The site already reflects them.

Rules for anyone (Claude, ChatGPT/Codex, the Monday task) working on this repo:
- Never change a site value listed here to match another source. If Crossbar disagrees, report the difference; don't "fix" it.
- Remove a line only after its date has passed, or when Fred changes it again.
- Add a dated line every time Fred confirms a schedule, result or roster fact in chat.

## Schedule
- 2026-11-04 — Sun 1/10/2027 @ Hamden U12 Girls (Louis Astorino Ice Arena): **8:00 AM** (Crossbar showed 9:10 AM).
- 2026-11-13 — There is **no Jan 30 game at Enfield**. MHR lists one; ignore it.

## Practices
- 2026-11-13 — Thu 11/26 (Thanksgiving) practice is **cancelled**.

## Results and game details
- 2026-11-04 — Sat 10/31 @ South Windsor A1: **L 0-7**, entered from Fred's scoresheet. Sun 11/1 vs Girls Hat Trick CGHL: **W 1-0**, Ana Straker goal (skated out), Adde Zuck shutout.

- 2026-11-08 — Sun 11/8 @ South Windsor B: **W 7-0**, entered from Fred's scoresheet. Ana Straker in goal the whole game (shutout). Absent: Adde Zuck, Rory Malone, Vivianne Currence. The 3rd-period goal written as "#7" is #77 Eve Krause (confirmed by Fred). Corrections from Fred: the 3rd goal (Noe, P1 1:47) was assisted by Emma Zhang, not Olivia Schortman; the 7th goal (P3 0:44) was scored by Emma Zhang, not Evangeline Zhang.

- 2026-11-08 — Game MVP, Sun 11/8 @ South Windsor B: **Hailey Reilly** (Fred wrote "Hailey Rylie"; #91 Hailey Reilly is the only Hailey on the roster).

- 2026-11-14 — Sat 11/14 vs West Hartford Wolves B (home): **W 5-2**, entered from Fred's scoresheet. Ana Straker in goal the whole game. Absent: Vivianne Currence, Olivia Schortman, Adde Zuck. No penalties. Emma Zhang hat trick. Fred confirmed goal 1 assist #77 Eve Krause and goal 7 scorer #97 Rory Malone.

- 2026-11-14 — Game MVP, Sat 11/14 vs West Hartford Wolves B: **Emma Zhang**.

- 2026-11-16 — Sun 11/15 @ Wonderland Wizards 12U B Blue: **L 2-3** confirmed by Fred. Game sheet not in yet (score only, no game report).

- 2026-11-16 — Game MVP, Sun 11/15 @ Wonderland Wizards 12U B Blue: **Khloe Starkey**.

- 2026-11-21 — Sat 11/21 vs Avon 12U B (home): **L 0-2**, entered from Fred's scoresheet. Ana Straker in goal the whole game. Absent: Adde Zuck, Olivia Schortman, Eve Krause.
- 2026-11-21 — Game MVP, Sat 11/21 vs Avon 12U B: **Mackenzie Moore** (photo from Fred).
- 2026-11-23 — Sun 11/22 @ Central A1: **L 0-4** confirmed by Fred. Game sheet not in yet (score only, no game report).
- 2026-11-23 — Game MVP, Sun 11/22 @ Central A1: **Adde Zuck**.

- 2026-11-23 — Sun 11/22 @ Central A1: scoresheet entered. Adde Zuck in goal the whole game; Ana Straker skated out. Absent: Olivia Schortman, Lizzie Melchiorre, Hailey Reilly. Central's 4th goal (4:03) read as the 2nd period.
- 2026-11-23 — **Vivianne Currence stays on the roster but is marked absent for every game.** She hasn't played and won't be playing. Every new game must list her as absent (game report block or `KNOWN_ABSENCES` in data/config.js).

- 2026-11-28 — Avon Thanksgiving Tournament, from the tournament GameSheet and Fred: **Fri 11/27 L 0-2 vs Avon Panthers; Fri 11/27 L 0-10 @ Salisbury; Sat 11/28 L 0-9 @ West Hartford.** Ana Straker in goal all three games. Absent: Adde Zuck and Olivia Schortman (all three), Hailey Reilly (both Friday games), Bailey Pelletier ("BP", first game only), plus Vivianne Currence (standing rule).
- 2026-11-28 — Team went 0-3, so no Sun 11/29 final. Removed the TBD final row from the schedule.

- 2026-11-28 — No Game MVPs confirmed for the Avon Thanksgiving Tournament (Fred not sure there were any). Cleared last week's MVPs per the current-week rule. Add any if Fred names them.

## Pack Business (newsletter + site)
- 2026-11-15 — Holiday Drive: Team News card on the Home tab until Sun 11/29 (data/announcements.js). Include it in Pack Business in the Nov 16 newsletter. The wish-list link lives in Claude's private newsletter notes. It goes in the email only, never on the public site or in this repo.

## Display rules
- 2026-11-04 — Game MVP section shows **only the current week's MVPs**. Remove older ones when adding new ones.
- 2026-11-04 — Player of the Week: hidden (`null`) unless Fred names one for that week.
- 2026-11-04 — A goalie who skates out and records a goal, assist or penalty appears on the skater leaderboard (tagged G).
- 2026-11-04 — Avon Panthers uses the Avon logo (same program as Avon 12U B). Salisbury has no logo; leave it blank.
