# Technical Notes

## Target

- Game: GTA III PC 1.0
- Script: CLEO `.cs`
- Model IDs: 152, 155, 156, 159

## Lock enumeration

The re3 GTA III `Vehicle.h` `eCarLock` enumeration was used as a structural reference:

| Value | Symbol | Meaning |
|---:|---|---|
| 1 | `CARLOCK_UNLOCKED` | Unlocked |
| 4 | `CARLOCK_LOCKED_PLAYER_INSIDE` | Locked while player is inside |

## Field

- Member: `m_nDoorLock`
- Vehicle structure offset: `0x224` (548 decimal)
- Access size: 4 bytes

The offset was derived from structure-layout research and verified by reading/writing it in the target GTA III 1.0 game. No cross-version offset compatibility is claimed.

## CLEO operations

| Opcode | Purpose |
|---|---|
| `05E7` | Get vehicle structure address |
| `000A` | Add `0x224` |
| `0A8D` | Read four-byte field |
| `0A8C` | Write four-byte field |
| `0601` | Detect Pad15 |
| `044B` | Detect on-foot state |
| `03C1` | Get player's current vehicle |
| `0441` | Read vehicle model ID |
| `00E0` | Check player in vehicle |

The script uses a 10 ms loop. It checks completed on-foot state first; otherwise, a new Pad15 press writes `1`. On other cycles, it reads the field and restores `4` only if needed.

## Evidence boundaries

Confirmed in the user's tests: values `1` and `4` behaved as described; offset `0x224` was usable in GTA III 1.0; opcode `044B` distinguished completed on-foot state; optimized script compiled and passed in-game testing.

Not claimed: a full disassembly-level proof of the original crash cause, or compatibility with other executables, CLEO builds, vehicle packs, and memory-modifying scripts.
