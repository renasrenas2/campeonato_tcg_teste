# Pokemon Tournament Manager

A single-file, offline-first tournament runner for Pokémon TCG events — built for running casual Round Robin and Swiss events entirely from a browser, with no server, no account, and no internet connection required after the file is downloaded.

Everything lives in one HTML file. Open it in a browser, run your event, close the tab — your data is saved locally and will still be there next time you open the same file in the same browser.

## What it does

You pick a tournament format, add players, and the app walks you through the same pair → announce → play → report → repeat loop a real Tournament Organizer runs, complete with a live countdown clock, standings, and an optional single-elimination top cut — finishing in a clearly separated final placement list.

* Pairings
* Standings
* Round countdown timer


## Formats

### Round Robin
Every player faces every other player once. Good for small, casual groups (leagues, training sessions, prereleases) where a full Swiss/cut structure would be overkill. Round count and round time are fully organizer-set, defaulting to 30 minutes per round.

### Swiss
The competitive format used at real League Challenges and League Cups:

- **Age divisions** — Junior, Senior, and Master, matching the official Play! Pokémon age-based categories.
- **Automatic pod merging** — when a division has fewer than 6 registered players, it's folded into an adjacent division for pairing purposes only (Junior → Senior → Master cascade), following the exact rule from the Play! Pokémon Tournament Rules Handbook (§5.2.1). Standings and top cut always stay separate per division, even when pairing pools are merged.
- **Swiss pairing engine** — pairs players with matching or close records, avoids repeat opponents whenever mathematically possible (with a documented fallback for late-tournament edge cases where a rematch becomes unavoidable), and assigns byes fairly, weighted toward whoever has the fewest byes so far.
- **Suggested rounds & top cut, calculated automatically** — based on the official League Cup structure (Handbook §5.5.4.1: Variant #3 — TCG Single Day). A field of 31 Masters, for example, is automatically suggested 5 Swiss rounds and a Top 8 cut. Every suggestion is editable via a small ⚙ control if you want to run something different — including setting top cut to "None" to run League Challenge rules (pure Swiss, no elimination bracket) instead.
- **Standings math** — match points (win = 3, tie = 1, loss = 0), Opponents' Win %, and Opponents' Opponents' Win %, with the same 25%-floor tiebreaker formula used by official tournament software. Validated directly against a real TOM (.tdf) export and matched the official final placements exactly.

### Top Cut
Once Swiss concludes, top cut plays out with the *exact same flow* as Swiss rounds — pair, announce, start the clock, report results, finish, pair the next round — through Quarterfinals, Semifinals, and Finals, ending in a crowned champion. Eliminated players are ranked by their original Swiss seed within whichever round they lost in, per Handbook §5.5.7, so there are no unresolved ties in the final bracket standings.

Top cut gets its own configurable round time (defaulting to 60 minutes, since best-of-three finals commonly run longer than Swiss rounds), separate from the Swiss round timer.

## Final standings

Once everything is decided, the standings screen clearly separates:
1. **Top Cut** — placement, player, and their Swiss record for context, champion marked and highlighted.
2. **Swiss Standings** — everyone who didn't make the cut, ranked by Swiss performance, numbered continuing on from the cut size (e.g., a Top 8 cut means this section starts at 9th place).

## Running a round

- **Pair Next Round** — generates pairings from current standings.
- **Pairing screen** — shows the full pairing list (round robin and Swiss list every player alphabetically with their opponent and current record, matching the format of official TOM pairing sheets; top cut shows bracket matchups by table).
- **Start Round** — locks in pairings and starts a large, always-legible countdown timer (dark digits on a light panel or light digits on a dark panel, whichever contrasts with your current theme).
- **Report results** — win/loss buttons per table (plus a Tie option for Swiss/Round Robin; top cut is single-elimination, so no ties there).
- **Finish Round** — locks results and returns to standings.

## Other features

- **Light / dark theme toggle**, matching PokemonKlub's own brand colors, with a countdown timer that's always legible regardless of theme.
- **Table numbers** on every pairing screen.
- **Restart** (back to Round 0, keeping players and settings) vs. **Reset** (wipe everything and start over) as two distinct, deliberate actions.
- Works fully offline once downloaded — no data ever leaves your browser.

## Limitations

- This is a community tool, not official Play! Pokémon software — it doesn't submit results anywhere or generate official tournament reports.
- All data is stored in your browser's local storage, tied to that specific browser. Clearing browser data, or opening the file in a different browser, will not carry a tournament over. It's a good idea to keep the HTML file itself as your record if you want a permanent copy.

## License

MIT