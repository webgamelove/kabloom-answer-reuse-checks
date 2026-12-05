# Kabloom Game answer reuse checks

Use this checklist to test answer reuse and timing in the modern seven-question mode of [Kabloom Game](https://kabloomgame.org/). For a browser check, pick two questions in the same climb that share a valid answer with a known alternate spelling. The second question also needs a fresh valid answer so you can test recovery.

## A repeatable two-question fixture

Use these invented names for a test fixture. Give question 1 the accepted IDs A and B, and question 2 the accepted IDs A and C. Register both `Aster Vale` and `A. Vale` as names for A. Keep the clock controlled so the same steps produce the same results every time.

| Time from start | Action | Expected result |
|---|---|---|
| 3.5 s | Submit `Aster Vale` for question 1. | The game accepts A and records one scored answer. |
| 6 s | Advance to question 2. | Two seconds of reading precede the 25-second answer window. The deadline is 33 s. |
| 9 s | Submit `A. Vale`. | The game reports a reused answer. The climb stays on question 2 with one scored answer and the same deadline. |
| 11 s | Submit a recognised name of the wrong type. | The guess is rejected. The clock keeps running and no entity is added to the used list. |
| 15 s | Submit the accepted name for C. | The game accepts C and records a second scored answer. |

Repeat the fixture without the last submission. Reload the saved run after 33 s and confirm that it ends on timeout. For a boundary check with a controlled clock, a valid answer sent exactly at 33 s also expires.

For Classic archive puzzles, test the untimed opening and cumulative rules separately. A timeout there may keep the previous answer if it satisfies the current rules.
