# Failed and Superseded Approaches

## Permanent door lock with opcode `020A`

Setting door status to `4` prevented the previously observed collision crash in the reported test, but a permanent lock interfered with normal exiting. The final script temporarily unlocks for an exit attempt.

## Fixed timing windows

500 ms single-check and 2000 ms fixed-window prototypes were considered/tested. They were not retained because opcode `044B` checks the actual completed on-foot state rather than relying on a fixed delay.

## Alternative exit indicators

Opcodes `00DF`, `0449`, `046C`, and vehicle driver-pointer checks (`pDriver`) were investigated but were unreliable for distinguishing exit animation from completed exit in the tested setup. Final choice: `044B` actor on_foot.

## Unconditional memory writes

Writing state `4` every cycle was superseded by reading the field with `0A8D` and writing only when its value differs.

## Deliberately unchanged

- Original Pad15 input retained.
- 10 ms loop retained.
- No debug text output added.