# Farkle Scorekkeper

A responsive, installable Farkle scorekeeper PWA. No ads, accounts, backend, or paid services are required for the app itself.

## Run locally

For service-worker/offline testing, serve this folder over HTTP (not by double-clicking `index.html`).
For example, with Python installed:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Install

* iPhone/iPad: open the hosted HTTPS URL in Safari, tap Share, then Add to Home Screen.
* Desktop: use the browser's install option if available.

## Current scoring behavior

* Scores are entered manually using the keypad.
* `+` banks the current entry into a pending hot-dice stack and clears the entry for the next roll.
* Bank adds the pending stack and current entry to the player's total.
* Banked turn totals must end in 00 or 50.
* Farkle discards the entire pending stack and current entry.
* Undo reverses the last score-entry, stack, bank, or Farkle action.
* Game state is saved locally in the browser on that device.



## Latest update
- Swapped the keypad positions of `00` and `50`.
- Added a final round after the first player reaches the target. Every other player gets one final turn, and the highest final score wins (ties are shown as a tie).
- Added drag handles and an on-screen hint to reorder players in New Game.
- Locked the game screen to the device viewport to prevent page scrolling/bouncing.
- Added short, quiet synthesized sound effects for Farkles and the winner.
