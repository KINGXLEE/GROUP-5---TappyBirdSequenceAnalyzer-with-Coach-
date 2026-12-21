# Tappy Bird - Game Sequence Analyzer

A Data Structures and Algorithms (DSA) project written in Java (Swing/AWT).
It is a Tappy Bird game that records everything the player does and then analyzes it
to find repeated patterns, common mistakes and to give feedback.

All credits in the game are **simulated**. No real money is involved.

> Course / group details (fill in): group name, members, lecturer, date.

---

## 1. How to run

1. Open the `TappyBird` folder in IntelliJ IDEA.
2. Right-click `src` > Mark Directory as > Sources Root (if IntelliJ has not done it).
3. Open `Main.java` and click Run. Any JDK from 8 upwards works. No libraries are needed.

### Controls

| Screen | Controls |
|--------|----------|
| Menu | Click EASY / HARD, the - / + buttons or a preset stake, then PLAY |
| Playing | SPACE, UP arrow or mouse click = flap. **D** or DASH button = dash. **W** or WITHDRAW button = collect credits |
| Game over | PLAY AGAIN (R), REPORT (P) (shows **SEE PLAN** when the coach has a new plan), MENU (M) |

---

## 2. What our improvement does (from the proposal)

The proposal listed five improvements. This table shows where each one is in the code.

| Proposed improvement | What the program does | Where in the code |
|---|---|---|
| Record taps, pipe passes and collisions | Every action is stored as a `GameEvent` (type, time, round). DASH, WITHDRAW, game start and restart are recorded too. | `TappyBirdGame.tapAction()`, `onPipePassed()`, `crash()` call `SequenceAnalyzer.record(...)` |
| Analyze sequences to find repeated patterns | Looks at the order of TAP / DASH / PIPE_PASSED events and finds runs that repeat. | `SequenceAnalyzer.countSequences()`, `countPattern()`, `preCollisionPatterns()` |
| Count how often actions and patterns happen | Counts every event type, every repeated sequence and every crash cause. | `SequenceAnalyzer.countEvents()`, `countSequences()`, `collisionCauses()` |
| Performance report with mistakes and statistics | A text report with round summaries, totals, rankings, patterns and mistakes. | `ReportGenerator.generate()` |
| Simple feedback from the patterns | Sentences built from the recorded events of the round and of all rounds. | `SequenceAnalyzer.feedbackForRound()`, `feedbackForSession()` |

The limitations of the old game that the proposal mentioned are covered like this:

| Limitation of the old game | How we fixed it |
|---|---|
| Only score and survival were shown | The report shows taps, pipes, DASH uses, collisions, crash causes and rankings |
| Players repeat mistakes without knowing the pattern before failure | The report shows the last 3 actions before every crash and points out repeats |
| Earlier attempts are not analyzed | Every round stays in the history and the report compares rounds (restarting does not erase anything) |
| No feedback based on history | Session feedback uses all rounds, and the history is saved to a file so it also works across sessions |

### Pattern Coach (added after the proposal)

The report no longer only describes what happened. When the player **crashes 3 rounds in a row**,
the **Pattern Coach** looks for the pattern behind those crashes and gives a **plan**: a short rhythm
to follow in the next rounds. If the next 3 rounds also crash, the plan has failed and the coach
makes a **different** plan. If a round is better (a cash-out, or more pipes than the crashed rounds),
the plan has worked and the counting starts again.

| Where the player sees it | What is shown |
|---|---|
| Game over screen | A coloured strip: `CRASH 2 OF 3 IN A ROW`, `NEW COACH PLAN #1: ...`, `Try 1 of 3 failed` or `PLAN #1 WORKED!`. The REPORT button becomes **SEE PLAN** when a new plan is waiting. |
| REPORT window, **Coach** tab | The pattern found, the evidence (numbers from the events), the pattern to follow, the steps, and the earlier plans with their result. It opens on this tab when there is a new plan. |
| "TAP TO START" screen | A card with the active plan's pattern, so the player can read it right before the round. |
| Full text report | A `PATTERN COACH` section. |

The coach recognises 7 kinds of mistakes (each is a `CoachPlan.Kind`):

| Kind | What it found in the 3 crashed rounds | Pattern the player is given |
|---|---|---|
| `TAP_FREEZE` | 2 or fewer taps in the last 2 seconds before each crash | A steady "heartbeat" beat, one tap about every 0.5 s |
| `TAP_SPAM` | 5 or more taps in the last 2 seconds | At most 4 taps in any 2 seconds, watch the bird between taps |
| `TOO_LOW` | 2 or 3 crashes with the bottom pipe or the ground | A faster beat, and never pause longer than 0.55 s |
| `TOO_HIGH` | 2 or 3 crashes with the top pipe or the ceiling | A slower, lighter beat (about 0.66 s) |
| `SAME_WALL` | The same pipe count (within 1) every round | Use DASH at that pipe, or line up the gap first if DASH was already used |
| `REPEATED_SEQUENCE` | The same last 3 actions before 2 or 3 crashes (pattern matching) | A rule that breaks that exact habit, for example "never tap 3 times in a row" |
| `BANK_EARLY` | Always possible (the last resort) | WITHDRAW at the pipe the player usually reaches, and keep the credits |

The tap rhythm numbers come from the game physics: after a tap the bird is level again after
`2 x 430 / 1500 = 0.57 s`, so taps closer together than that climb and taps further apart sink.

---

## 3. Data structures and algorithms used

| Required item | How we use it | Where |
|---|---|---|
| **ArrayList** | `events` stores every gameplay event in the order it happened. `rounds` stores the statistics of every round. | `SequenceAnalyzer` (fields at the top) |
| **HashMap** | Counts how many times each event type, repeated sequence and crash cause occurs (key = name, value = count). | `countEvents()`, `countSequences()`, `collisionCauses()` |
| **Searching** | Binary search finds where a round starts in the event list (events are stored in round order). Linear search finds the first, last or all events of a type. | `indexOfFirstEventOfRound()`, `findFirst()`, `findLast()`, `search()` |
| **Loops** | Loops go through the events of a round to count taps, pipes, DASH uses and collisions. | `finishRound()`, `countEvents()`, `tapsBeforeCollision()` |
| **Pattern matching** | A sliding window of 3 or 4 actions moves along each round to find repeated sequences. A second method looks for one exact sequence, for example `PIPE_PASSED -> TAP`. | `countSequences()`, `countPattern()`, `preCollisionPatterns()` |
| **Sorting** | An insertion sort that we wrote ourselves ranks events, sequences and crash causes from most to least frequent. | `rankByCount()` |

The Pattern Coach (`PatternCoach.java`) reuses the same tools: an **ArrayList** for the crash streak and the
issued plans, **HashMaps** for crash causes, pre-crash sequences and the evidence score of every plan kind,
**pattern matching** on the last 3 actions before each crash, and the same **insertion sort**
(`SequenceAnalyzer.rankByCount`) to rank the candidate plans. The best plan that has not been tried yet is chosen.

Time complexity (n = number of events):

| Operation | Complexity |
|---|---|
| Add an event to the ArrayList | O(1) on average |
| Binary search for a round | O(log n) |
| Linear search for an event type | O(n) |
| Count events with a HashMap | O(n) |
| Sliding window of size k over n actions | O(n x k) |
| Insertion sort of m distinct items | O(m squared). m is small (about 7 event types), so this is fast. |

---

## 4. Game features

- **Difficulty.** Easy has wide gaps and slower pipes (10 steps, max multiplier x4.81). Hard has narrow gaps, faster pipes and, from the 6th pipe on, purple *moving* pipes whose gap slides up and down (15 steps, max multiplier x40.56).
- **Stake.** Pick a stake with - / + or a preset. The menu shows the maximum win.
- **Multiplier.** It grows with every pipe passed. The top bar shows the steps, milestone diamonds, the win right now and the max win.
- **DASH.** A short burst (0.45 s) that lets the bird pass through pipes. It has a 5 second cooldown and every use is recorded.
- **WITHDRAW.** Collects the current credits (stake x multiplier) before a crash. It becomes available after the first pipe.
- **Game over screen.** Score, difficulty, highest multiplier, pipes passed, taps, DASH uses, stake and payout, with buttons for PLAY AGAIN, REPORT and MENU.
- **Saved history.** Finished rounds are saved to `.tappybird/history.txt` in the home folder and loaded at the next start. RESET HISTORY on the menu erases it.

---

## 5. Class overview

| File | Purpose |
|------|---------|
| `Main.java` | Opens the window and starts the game |
| `TappyBirdGame.java` | The game itself: menu, gameplay, DASH, WITHDRAW, game over screen. Uses a Swing `Timer` for animation. |
| `EventType.java` | The kinds of events: TAP, PIPE_PASSED, COLLISION, DASH, WITHDRAW, GAME_STARTED, GAME_RESTARTED |
| `GameEvent.java` | One recorded event: type, timestamp, round (and a small detail text) |
| `SequenceAnalyzer.java` | The DSA part: storage, counting, searching, pattern matching, sorting, feedback |
| `ReportGenerator.java` | Turns the analyzer's results into the report text (including the coach section) |
| `PatternCoach.java` | Replays the rounds; after 3 crashes in a row it finds the pattern and issues a plan; 3 more crashes issue a different plan |
| `CoachPlan.java` | One plan: kind, what was found, the evidence, the pattern to follow, the steps and its result (active / worked / failed) |
| `Difficulty.java` | Settings for Easy and Hard (gaps, speed, steps, multipliers) |
| `RoundStats.java` | The statistics of one round |
| `HistoryStore.java` | Saving and loading the history file |
| `ReportWindow.java` | The window where the analyzer's data is shown (6 tabs) |
| `Obstacle.java` | Abstract parent class of everything the bird flies through |
| `PipePair.java` | Normal green pipes (extends `Obstacle`) |
| `MovingPipePair.java` | Purple pipes with a sliding gap, used on Hard (extends `Obstacle`) |

How these fit together is explained step by step in [WALKTHROUGH.md](WALKTHROUGH.md).

---

## 6. Object-oriented design

| OOP idea | Where it is used |
|---|---|
| **Abstraction** | `Obstacle` is abstract. The game only talks to `Obstacle` and does not care which kind it holds. |
| **Inheritance** | `PipePair` and `MovingPipePair` extend `Obstacle`. `TappyBirdGame` extends `JPanel`. |
| **Polymorphism** | The game keeps one `List<Obstacle>`. Calling `update()`, `gapCenter()` and `draw()` on each item runs the version of its own subclass: a `PipePair` keeps its gap still, a `MovingPipePair` slides it. |
| **Encapsulation** | Fields are `private` and read through getters. `SequenceAnalyzer` returns its event list as read-only. |
| **Immutable objects** | A `GameEvent` cannot be changed after it is created. |
| **Enums with behaviour** | `Difficulty` holds the settings and methods of each mode (`gapAt()`, `multiplierAt()`, `isMovingPipe()`). |
| **Template method** | `Obstacle.draw()` draws the pipes and asks the subclass for its colours. |
| **Composition** | `TappyBirdGame` has a `SequenceAnalyzer`, which has `GameEvent` and `RoundStats` objects. |
| **Interfaces** | `TappyBirdGame` implements `ActionListener`, `KeyListener`, `MouseListener`, `MouseMotionListener`. |

---

## 7. Where to see the analyzer's data

The analyzer runs **while you play**. Every tap, pipe, dash, withdraw and collision is added to its
ArrayList at the moment it happens. The bottom bar of the game shows a live **EVENTS** counter.

The data is shown in the **analyzer window**. Open it with the **REPORT** button on the game over
screen (or press **P**), or with **VIEW REPORT** on the menu. It has six tabs:

| Tab | What you see |
|---|---|
| **Report** | The full text report: latest round, all rounds, totals, rankings, repeated sequences, mistakes, feedback and the last events |
| **Event log** | Every recorded event (round, time, type, detail). Choose an event type and/or a round to search. The bottom line says which algorithm was used (linear search or binary search). |
| **Rounds** | One row per round: mode, result, pipes, taps, DASH, highest multiplier, stake, payout, net, duration |
| **Frequency** | Event types ranked from most to least frequent (HashMap + our insertion sort) |
| **Patterns** | Repeated action sequences ranked by count. Choose a sequence length from 2 to 5. |
| **Coach** | The plan made after 3 crashes in a row: pattern found, evidence, pattern to follow, steps, and the earlier plans with their result |

The raw history is also in the file `.tappybird/history.txt` in your home folder.

---

## 8. How we tested it

- Compiled with no errors.
- The game was also started in a real window and driven with real mouse and keyboard events: menu buttons, PLAY, flapping, DASH, WITHDRAW, the analyzer window and its tabs, PLAY AGAIN and a crash.
- A test program played the game through the real mouse and keyboard handlers for several rounds and checked that: every button works, the analyzer records real gameplay, restarting keeps the history, a held key records only one TAP, and the per-round numbers match a fresh count of the event list.
- A second test closed and reopened the game and checked that the history is loaded correctly, round numbers continue, damaged files are ignored and reset works.
- `test/CoachTest.java` tests the Pattern Coach: made-up round histories check every rule (3 crashes make a plan, a cash-out resets the streak, 3 failed tries make a different plan, plans never repeat inside one chain, saved history gives the same plans), and the real game is played through the keyboard handlers to check the game over strip, the plan card and the report text.
  Run it with `javac -d out src/*.java test/CoachTest.java` then `java -Djava.awt.headless=true -cp out CoachTest`.
- A third test checked the obstacle classes (inheritance and polymorphism) and that the tables in the analyzer window match the analyzer's own counts.

---


