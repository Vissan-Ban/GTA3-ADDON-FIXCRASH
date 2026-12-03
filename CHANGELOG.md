# Changelog

## v1.1.0 — ADDON3 Door Lock Protection

- Finalized monitoring for model IDs 152, 155, 156, and 159.
- Preserved original Pad15 input.
- Used opcode 044B to detect the completed on-foot state.
- Kept lock state 4 while inside; temporarily wrote state 1 on the exit input.
- Left state 1 after successful exit and ended that monitoring session.
- Optimized by reading the field and writing state 4 only when necessary.
- The optimized source compiled and passed in-game testing.

Earlier diagnostic and prototype stages are documented as research history, not as separately released versions.
