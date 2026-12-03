# Experiment Log

This summarizes observed experiments without inventing exact timestamps or unconfirmed per-model test counts.

| Stage | Experiment | Observation / conclusion |
|---|---|---|
| Initial diagnosis | Repeated collisions with add-on IDs 152, 155, 156, 159 | C0000005 observed in the user's GTA III 1.0 setup. |
| Door-state test | Opcode `020A`, door status `4` | Crash did not recur in reported test; permanent locking interfered with exiting. |
| Structure research | re3 `Vehicle.h` | Identified `m_nDoorLock` and lock enumeration. |
| Memory validation | Vehicle structure + `0x224` | Values `4` and `1` confirmed in GTA III 1.0. |
| Exit detection | Candidate exit/driver signals | Alternatives were unreliable for separating animation from completed exit. |
| On-foot detection | Opcode `044B` | Became true after player stood outside in the tested sequence. |
| State-machine test | Temporary unlock / restore / retain unlocked | User confirmed behavior worked in-game. |
| Optimization | Read before restoring state `4` | Avoids unnecessary repeated writes. |
| Final verification | Compile and test optimized ADDON3 | User confirmed compilation and in-game test passed. |

Original Pad15 input retained; final loop is 10 ms; no debug display opcode is present. No long-duration stress-test result or individual model pass count is claimed.