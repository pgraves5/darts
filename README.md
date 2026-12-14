# Darts Games Scoreboard

A responsive, browser-based darts scoreboard application supporting **X01 Games** (601, 501, 401, 301, 201, 101), **Standard Cricket**, **3-Way Cricket**, **BowTie**, and **Shanghai**. Open `index.html` directly in any modern desktop, tablet, or mobile browser to play.

---

## Table of Contents
1. [Match Setup & Navigation](#match-setup--navigation)
2. [Universal Rules & Controls Across All Games](#universal-rules--controls-across-all-games)
3. [X01 Games](#x01-games-601-501-401-301-201-101)
4. [Standard Cricket](#standard-cricket-1-4-players)
5. [3-Way Cricket](#3-way-cricket-3-players)
6. [BowTie](#bowtie-1-16-players)
7. [Shanghai](#shanghai-1-16-players)
8. [Keyboard & Input Shortcuts](#keyboard--input-shortcuts)

---

## Match Setup & Navigation

### Starting a Match
1. **Game Mode**: Choose from **601, 501, 401, 301, 201, 101, Standard Cricket, 3-Way Cricket, BowTie,** or **Shanghai**.
2. **Player Count**:
   - X01 and Standard Cricket support 1–4 players; 3-Way Cricket always uses 3 players; BowTie and Shanghai support 1–16 players.
   - When switching game modes, the current player count is preserved if supported by the destination mode. Otherwise, it is reduced to that mode's maximum.
3. **Player Names**:
   - Names are preserved when switching game modes. Any newly added player slots use defaults (`P1`, `P2`, `P3`, etc.).
   - Names are automatically converted to uppercase and may contain letters, numbers, and `:`, `-`, `/`, or `.`.
   - Player names are limited to 4 characters in every game, regardless of player count.
4. **Starting Mode (X01 Only)**: Choose between **Straight-in** (score counts immediately) and **Double-in** (must hit a double to begin scoring).
5. **3-Way Cricket Rules**: Choose **Standard** (3 marks to close) or **Double-Out** (6 marks to close and begin scoring). Standard is selected by default.
6. Select **START MATCH** to begin live scoring.

### In-Match Navigation
- **Header Title**: Dynamically displays the active game mode and rule set (e.g. `501 - Double-in`, `3-Way Cricket - Standard`, or `3-Way Cricket - Double-Out`).
- **HELP Button**: Located in the top header bar next to New Match. Selecting **HELP** opens `README.html` in a new tab for instant access to game rules, keyboard shortcuts, and match mechanics.
- **New Match**: Located at the top right of the header bar. Selecting **New Match** returns to the setup screen at any time to configure and launch a fresh match.
- **Reload**: Refreshes the current page.
- **Enhanced High-Visibility Displays**: All scoreboards, target matrices, player cards, average displays, and keypad controls are scaled up with high-contrast typography for optimal readability across phones, tablets, and large screens.

---

## Universal Rules & Controls Across All Games

### Turn Score Limits
- In standard darts, the maximum possible score with 3 darts in a single turn is **180** (three Triple 20s).
- **X01** rejects turn scores above 180. **BowTie** enforces a round-specific limit: 9 times the target for numbered rounds (e.g. 180 in round 20), 150 for Bull, and 180 for other rounds.
- An over-limit entry is rejected with a bold red alert showing the applicable limit; X01 also identifies the entry as a bust.
- The entered score is **not** automatically capped or recorded at the limit. The input remains available for correction with **Delete** or the keypad.

### Multi-Level Undo
- The **UNDO** button rolls back the most recent completed turn or individual dart action.
- Undo restores the exact snapshot of scores, marks, round progression, active player, and turn states.
- Selecting **UNDO** clears any active warning or validation messages.

### Active Player Highlight (All Games)
- The current player's name is displayed in **YELLOW** on their score card/score box so it is immediately obvious whose turn it is.
- When **ENTER** is hit to submit the turn, the previous player's name returns to white and the next player's name turns yellow automatically.
- Applies to all game modes: X01, Standard Cricket, 3-Way Cricket, BowTie, and Shanghai.
- In BowTie and Shanghai, selecting a player's scorecard starts score correction: the selected total turns red, **ENTER** replaces it with the entered total, and **MISS** sets it to zero. The game returns to the player who was active before correction.

---

## X01 Games (601, 501, 401, 301, 201, 101)

### Objective
Each player begins with the chosen starting score (e.g., 501). Players alternate turns, throwing up to 3 darts per turn, subtracting their turn total from their remaining score until reaching exactly **0**.

### Rules & Mechanics
- **Starting In Rules**:
  - **Straight-in**: Any dart scores points immediately starting from the first throw.
  - **Double-in**: A player's score does not begin counting down until they hit any double (D1–D20) or the Double Bull (50). Darts thrown prior to the first double do not score.
- **Bust Rule**:
  - A turn is a **Bust** if the turn score reduces the remaining score below 0 or leaves a remaining score of exactly 1 (since it is impossible to finish on a double with a score of 1).
  - On a bust, the turn scores 0 points, the player's score reverts to what it was at the start of that turn, and the message `"You Busted....use UNDO to correct this if appropriate."` is displayed.
- **Finishing (Double-Out)**:
  - The final winning dart must land on a **Double** (D1–D20) or the **Double Bull** (50) to reach exactly 0.
- **Live Checkout Suggestions**:
  - For scores of 170 or lower, checkout suggestions are displayed on a single line. When the remaining score is a valid double finish (≤ 50), both the 1-dart (double out) option and a 2-dart option are shown; otherwise the best 2-dart and/or 3-dart routes are shown. Generated routes prioritize standard tournament doubles (D20, D16, DBull).
  - For selected scores from 41 to 170 that have built-in suggestions, the app uses those routes; all other scores use generated checkout options. Score 48 shows both supplied options.
- **Running 3-Dart Average**:
  - The live scoreboard tracks and displays each player's 3-dart running average on their score card.

### Keypad & Scoring Controls
- **Numeric Keypad (0–9)**: Enter turn scores directly.
- **Arithmetic Operators (`+`, `*`)**: Enter multi-dart formulas, e.g. `20*3 + 19` or `60+60+20`.
- **Delete**: Deletes the last entered character.
- **MISS/ENTER**: The submit button shows **MISS** while the turn score is zero, then changes to **ENTER** once scoring begins. Selecting it with no score records a zero-point turn. There is no separate MISS button.
- **BUST**: Manually records a bust for the active player.
- **BUST/UNDO Placement**: These buttons are positioned below the **0** and **×** keys, respectively.
- **Quick Preset Buttons**: One-tap buttons for common turn scores: `26`, `41`, `45`, `60`, `81`, and `100`.
- **ENTER**: Submits the turn, applies bust checks and the max score guard (> 180), and advances to the next player.

---

## Standard Cricket (1-4 Players)

### Objective
Close all designated targets and accumulate a point total equal to or higher than every opponent. The first player to close all targets with equal or greater points than every opponent wins the match.

### Targets & Markings
The 7 active targets are **20, 19, 18, 17, 16, 15, and Bullseye (B)**.
- **Single Hit**: 1 mark (`/`)
- **Double Hit (D)**: 2 marks (`X`)
- **Triple Hit (T)**: 3 marks (`⨷` - closed)
- **Single Bull (outer)**: 1 mark
- **Double Bull (inner)**: 2 marks (Double hit)

### Scoring Points & Permanent Score Rule
- A target is **closed** for a player once they earn **3 marks**.
- Once a player has closed a target, subsequent hits award points (face value per mark; Bull awards 25 points per mark) only while **all other players have not closed it**.
- **Permanent Score Guarantee**: Points earned on open targets are **permanently kept**. When another player subsequently closes that target, the first player stops earning *new* points on it, but previously scored points are **never** wiped out or reset to zero. Scores are only adjusted if **UNDO** is clicked.

### Closed-for-Game Rule
- A target becomes **closed for the game** when **all players have earned 3 or more marks on it**.
- Once closed for the game, no player can score points on that number.
- The target's T, single, and D controls are grayed out for the active player once all players have closed it, or when the active player and at least one other player have closed it.
- If the active player has not closed the target, its controls remain active so they can add marks, even if other players have closed it.
- Closed target controls are disabled. If a target attempt is rejected by the closed-target guard:
  - The click does **not** count as a dart (turn darts do not increment).
  - No marks or scores are altered.
  - A red notification appears directly above UNDO and ENTER:
    > **"# is already closed, select UNDO or ENTER or another number to continue"**
  - Selecting **UNDO**, **ENTER**, or any unclosed target dismisses the message.

### Turn Entry & Controls
- Up to 3 darts may be recorded per turn. If a player attempts a 4th hit, the app prompts: `"3 dart hits recorded, click on UNDO or ENTER to continue"`.
- Use the **T** (Triple), **Target** (Single), and **D** (Double) buttons in each target row to record hits.
- **UNDO**: Reverts the last recorded hit and its associated points.
- The turn submit button shows **MISS** until a hit is recorded, then changes to **ENTER**; selecting **MISS** submits the turn without a hit.
- **ENTER**: Finalizes the 3-dart turn and passes the turn to the next player.
- **Four-player layout**: Standard Cricket displays all four player names and scores in one row.
- The **Score for round** input box (e.g. `T20 D19 18`) and its label are enlarged (**2 sizes larger**) for easy readability.
- The alert line reserves spacing (`\u00A0`) so the UNDO and ENTER buttons remain large and never squish under the board.

---

## 3-Way Cricket (3 Players)

### Objective
A 3-player version of Cricket using the same targets (20, 19, 18, 17, 16, 15, and Bull). Choose **Standard** or **Double-Out** at match setup; the selection is also shown in the scoreboard title.

### Rules & Mechanics
- **Standard**: A player closes a target at 3 marks and can score on it after that, subject to the exclusive-closer rule below.
- **Double-Out**: A player must earn 6 marks on a target before it closes and scoring can begin. The mark display shows at most two closed-circle symbols; extra scoring marks add points without adding more circles.
- **Scoring Points (Exclusive Closer Rule)**:
  - For number targets, only the player who closes first may score beyond the closing threshold, and only while **both opponents** have not closed that target.
  - Bulls remain scoreable in 3-Way Cricket regardless of other players' marks.
  - Scoring beyond the closing threshold stops as soon as either opponent closes the target.
  - Points once earned remain in the player's total even after another player closes the target.
- **Disabled Targets**: Number-target controls are grayed out for the current player when that player and at least one opponent have closed the target, or when all players have closed it. A player who has not yet closed it can still add marks; controls are evaluated again on the next player's turn.
- **Closed Target Feedback**: A target attempt rejected by the closed-target guard does **not** count as a dart and displays:
  > **"# is already closed, select UNDO or ENTER or another number to continue"**
- The Cricket turn submit button shows **MISS** until a hit is recorded, then changes to **ENTER**; selecting **MISS** submits the turn without a hit.
- **Winning**: A player wins after closing all targets and reaching at least the score of every opponent. The player with the highest total points wins.

---

## BowTie (1-16 Players)

### Objective
Navigate through a sequence of **12 specific target rounds**. Players aim to maximize their score while avoiding the **Halving Penalty**.

### The 12-Round Sequence
1. **Free**: Any dart that hits the board scores face value. If no dart hits a scoring segment, the player's score is halved.
2. **20**: Only hits on segment 20 (single, double, or treble) score points.
3. **19**: Only hits on segment 19 score points.
4. **Double**: The entered round total must be positive and **divisible by 2**.
5. **18**: Only hits on segment 18 score points.
6. **17**: Only hits on segment 17 score points.
7. **Treble**: The entered round total must be positive and **divisible by 3**.
8. **16**: Only hits on segment 16 score points.
9. **15**: Only hits on segment 15 score points.
10. **3 Color**: Any positive entered round total qualifies.
11. **BowTie**: An entered round score must be greater than 38 (at least 39). Leaving the entry blank and selecting **MISS** is still allowed.
12. **Bull**: Single Bull scores 25 points; Double Bull scores 50 points.

### The Halving Penalty
- If a player fails to make a qualifying hit during a round (or scores 0 points), their accumulated score is **cut in half**.
- **Odd Number Adjustment**: If a player's score is an odd number when halved, it is rounded up before halving so the score remains an integer (for example, a score of `41` becomes `21`).

### Controls & Input
- **Active Round Indicator**: The current round is highlighted in red on the left-hand TARGETS list.
- **Target Quick-Add**: Clicking buttons 20–15 or Bull in the left targets list appends the target value to the round input, adding ` + ` when there is already an entry.
- **Score for Round Input**: The **Score for round** label and input text are enlarged (**2 sizes larger**) for easy readability. Enter scores as total points (e.g. `60`), space/comma separated hits (`20 20 18`), or multiplication expressions (`20*3`).
- **Target Round Validation**: In rounds 20–15, every entered score must be evenly divisible by that round's target value. Invalid entries are rejected instead of silently ignored. In Double and Treble rounds, the entered total must be divisible by 2 or 3, respectively. Invalid target, Double, and Treble entries explain why they do not count and prompt the player to use **CLEAR** or **Delete** before re-entering. Each component of Bull arithmetic entries must be divisible by 25.
- **BowTie Layout**: The target column uses compact labels (Double, Treble, BowTie, Bull), and the keypad number keys are enlarged. With 12 or fewer players, scorecard names and scores are 0.5rem larger; at 13 or more, they use their standard size.
- **Numeric Keypad**:
  - Standard 0–9 keypad with arithmetic operators (`+`, `×`).
  - Column 4 contains **Delete** (Row 1), **CLEAR** (Row 2), **UNDO** (Row 3), and **ENTER/MISS** (Row 4, in the former SPACE position).
  - The submit button shows **MISS** until a score is recorded, then changes to **ENTER**. No SPACE button is used.
- **Score Limits**: A round is capped at 9 times the target for rounds 20–15 (for example, 180 in round 20); Bull is capped at 150 and other rounds at 180. BowTie scores below 39 are rejected when entered. Higher-than-maximum totals are rejected with a max-score message.
- **Winning**: After all players have completed Round 12 (Bull), the player with the highest overall BowTie score is declared the winner.
- **Score Correction**: Select a player's scorecard to replace their total. The selected score turns red and a prompt names the player; enter the replacement and choose **ENTER**, or choose **MISS** to set it to zero. The active player returns to the one who was taking a turn before correction.
- **Recap**: The indigo **Recap** button beside the player/round heading opens a per-target breakdown of each player's points and running total. The first target shows only its bold total; later targets show points in regular text with the bold, indented total below. A total is highlighted red for a zero-point target only when the previous total was above zero.

---

## Shanghai (1-16 Players)

### Objective
Shanghai is a fast-paced dart game where players throw three darts per round at a single target number, moving sequentially from 1 through 10. You can win either by having the highest total score at the end of the final round, or by ending the game immediately with an instant-win "Shanghai" on any single turn.

### Setup & Objective
- **Players**: 1–16.
- **Player Scorecards**: With 12 or fewer players, names and scores are 0.5rem larger; at 13 or more, they use their standard size.
- **Targets**: Numbers 1 through 10, played in numerical order (Round 1 is 1s, Round 2 is 2s, up to Round 10).
- **Goal**: Score the most points by the end of the final round, or end the game immediately by hitting a Shanghai.

### Throw at the Target Number
On your turn, all three darts must be aimed at the active number for that round. Only darts that land in the active number count toward your score. Any darts hitting other numbers or missing the board score 0.

- **Single**: Face value of the number (e.g., Single 5 = 5 points).
- **Double**: 2× the number (e.g., Double 5 = 10 points).
- **Triple**: 3× the number (e.g., Triple 5 = 15 points).

Each scoring button (Single, Double, Triple) may be hit more than once per turn — for example, a player can record three Triples of the round number in a single three-dart turn.

Use one hit button for each scoring dart, up to three hits. The submit button shows **MISS** until a scoring hit is recorded, then changes to **ENTER**. There is no separate MISS button. A turn can be submitted with fewer than three hits; if no hits were recorded, its score is zero and the round's zero-score penalty applies.

### Instant Win ("Shanghai")
If a player hits a Single, a Double, and a Triple of the round's active number in a single three-dart turn (in any order), they immediately win the game — regardless of how far behind they are in points.

### Penalties (Zero-Score Turns)
If a player misses the target and scores 0 for the round:
- **Miss Target 3**: the player's score goes to zero.
- **Miss Target 5**: the player's score is cut in half (rounded up if odd before halving).
- **Miss Target 8**: the player is eliminated — skip this player for targets 9 and 10.
- In a two-player game, eliminating one player on target 8 immediately makes the other player the winner. With more players, play continues while eliminated players are skipped.

### Winning
- The game ends after Round 10; the surviving player with the highest total score wins.
- A Shanghai instant win ends the game immediately, no matter the scores.
- **Score Correction**: Select a player's scorecard to replace their total. The selected score turns red and a prompt names the player; enter the replacement and choose **ENTER**, or choose **MISS** to set it to zero. The active player returns to the one who was taking a turn before correction.
- **Recap**: The indigo **Recap** button beside the player/round heading opens a per-target breakdown of each player's points and running total. The first target shows only its bold total; later targets show points in regular text with the bold, indented total below. A total is highlighted red for a zero-point target only when the previous total was above zero.

---

## Keyboard & Input Shortcuts

- **Enter Key**: Submits the current turn in X01, Cricket, BowTie, or Shanghai.
- **Backspace**: Deletes the last character in the active input field.
- **Numbers (0–9)**: Enters values into the score expression or input box.
- **`+` / `*` / `x`**: Enters addition or multiplication into score calculations.
- **Touch / Mobile Optimization**: Interactive elements feature active press scaling (`transform: scale(0.95)`), `touch-action: manipulation` for rapid tap response, and zero browser overscroll.
