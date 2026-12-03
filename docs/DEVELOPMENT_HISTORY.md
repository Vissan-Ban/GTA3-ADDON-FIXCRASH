# Development History

This is a consolidated account of the research leading to ADDON3 v1.1.0. It does not assign fabricated commit dates to earlier experiments.

## Initial symptom

Repeated collisions involving add-on model IDs 152, 155, 156, and 159 were associated with a GTA III 1.0 C0000005 crash in the user's setup.

## Door-lock relationship

An experiment using opcode `020A` to set door status to `4` prevented the previously observed crash during reported repeated-collision testing. Permanently applying that state interfered with normal exiting, so a permanent lock was not an acceptable final solution.

## Structure and memory research

The re3 GTA III `Vehicle.h` definition was consulted. The `m_nDoorLock` field was identified at vehicle-structure offset `0x224`, four bytes wide. The offset and runtime read/write behavior were then checked in GTA III 1.0 using CLEO operations `05E7`, `0A8D`, and `0A8C`. Values `4` (locked while player is inside) and `1` (unlocked) were verified.

## Exit detection breakthrough

Several signals were investigated. Opcode `044B` (`actor on_foot`) remained false during the exit animation and became true once the player stood outside in the user's tests.

## State machine and optimization

The final logic preserves Pad15: temporarily unlock on the first press; restore state `4` if the player has not reached the on-foot state; leave state `1` and stop monitoring after completed exit; require key release before another attempt; restart monitoring upon entering a target vehicle. The 10 ms loop reads the field and writes state `4` only when needed.

## Final result

The user confirmed the optimized source compiled and passed in-game testing.
