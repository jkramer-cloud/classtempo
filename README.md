# Class Tempo v2.14 — Mini-games Control Fix

## Installation
1. Open your `classtempo` GitHub repository.
2. Replace the existing root `index.html` with the `index.html` in this folder.
3. Commit the replacement. No other app files need to be changed.
4. Refresh Class Tempo (hard reload if your browser is still showing the old version).

## Fixes
- Mini-game controls no longer freeze just because School Bells reports before school, a passing period, a weekend, or after school.
- Mini-games continue working after a manual countdown finishes. Main and activity timers remain independent.
- Snake works with arrow keys or WASD, the visible direction buttons, and touch swipes. Click **Play Snake** to begin; it returns to automatic demo after 15 seconds of no input.
- Chess and Checkers support clicking/tapping a piece and then a highlighted valid destination. New-game/reset and computer/two-player mode are preserved.
- Chess piece glyphs correctly distinguish white and black pieces.

## Scope
This is a cumulative full-file replacement built from the root `index.html` in `jkramer-cloud/classtempo` at Git blob `bb582892d973575b5378ab67f7f9ec511942cc28` (the exact current source when the fix was prepared). Existing timer, visual theme, school schedule, activity-timer, and background-snake functionality remains present.
