# NeNeJong 2

**Version: v0.6.6 (prototype)**

NeNeJong 2 is a four-player, mahjong-inspired game based on the distinct products in an N×N multiplication table.

## Run

Open `index.html` in a modern browser. No build step, server, or dependencies are required. The game is responsive and intended to work on desktop and mobile browsers.

## Settings

- **N**: multiplication-table size (4–16).
- **Hand size M**: configurable from 2 to 10 tiles per player.
- The game checks that the selected N/M combination leaves enough distinct tile types for all four initial hands and at least one wall tile.

## v0.6.6 rules and CPU strategy

- 4 players: human + 3 CPU opponents. Every player starts with 300 points.
- 8 fixed rounds; dealer rotates after every round, including a draw.
- Tile set: unique products `a*b` for `1 <= a,b <= N`, one tile per distinct product.
- A normal win occurs when all M+1 tiles belong to at least one common multiplication row.
- If multiple rows are completed, score each completed row independently and add the row scores.
- Per completed row: 60 base points +20 for each 1-band tile +8 for each 2-band tile. Tiles with 3+ bands add no tile bonus.
- An (M+1)-tile all-square hand is a special 60-point win if no multiplication-row win is also present. Square wins also receive the same per-tile band bonus: +20 for each 1-band tile and +8 for each 2-band tile.
- Ron and tsumo are supported. Multiple ron claims use head-bump: the nearest eligible player clockwise from the discarder wins.
- Furiten is not enforced.
- After a draw, the round's riichi sticks are gathered into the center display as `∞アイコン × N`; the deposited points remain in the pot and carry over to the next round.
- Riichi is available after discarding into tenpai: pay 8 points into the pot, then draw-discard only. A riichi win adds 20 points before payment multipliers. The winner collects the pot. The declaration briefly displays a 1-second “Riichi!” popup. Each 8-point deposit appears as a white horizontal stick marked ∞ beside the declarer's river: above the human player's river, below the opposite player's river, and rotated 90 degrees on the inner side of each left/right player's river.
- Ron: child-on-child 1.0×; if the winner is dealer or the discarder is dealer, 1.5×. The win result shows the dealer and explains the multiplier for each payment.
- Tsumo by dealer: each child pays 0.5×. Tsumo by child: dealer pays 0.5× and each other child pays 0.25×. The win result shows why each payer uses that multiplier.
- Draw penalty pool is 24 points: 1 tenpai gets 24; 2 tenpai split 8 each; 3 tenpai get 8 each; 0 or 4 tenpai means no transfer.
- Dealer changes after every round.
- Riichi pot carries over on an ordinary draw. If the eighth round ends in a draw, the current overall leader receives the pot. If the eighth round ends with a win, the winner collects it.
- Final exact-score ties are settled by repeated independent draws of a number from 1 to N; the higher number wins, and tied draws are repeated.

## Notes / prototype limitations

- This is an initial playable prototype, not a fully balanced release.
- CPU discard strategy now scores progress toward each multiplication row, keeps multiple promising row options, considers the all-square special-win path, and factors in the number of matching tiles remaining in the wall. Completed tenpai is prioritized, with more live waits preferred. The human hint uses the same evaluator.
- Tenpai is evaluated structurally: the M-tile hand must already share a row, or consist entirely of squares. Wait counts are based on winning tiles still in the wall. CPU potential scoring is heuristic, not a full probability-optimal search.
- The square-only special win is treated as a 60-point alternative; if the same hand also completes one or more multiplication rows, row scoring takes precedence.


## v0.6.6 changes

- Hide the tenpai indicator for CPU opponents unless they have declared riichi; CPU tenpai state is still retained internally for draw settlement.
- Rotate the discard tile that declares riichi by 90 degrees relative to that player's normal discard orientation.
- Change tile faces and number-label backgrounds to solid white.
