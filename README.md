# GTA3-ADDON-FIXCRASH

**GTA III 1.0 Add-on Vehicle Crash Fix**  
Current module: **ADDON3 — Door Lock Protection**  
Current version: **v1.1.0**

## Purpose

This project documents a CLEO workaround for a repeatable crash observed in GTA III 1.0 while certain add-on vehicles were involved in repeated collisions.

The current ADDON3 module targets add-on vehicle model IDs **152, 155, 156, and 159**. In the tested setup, maintaining the vehicle door-lock field at state `4` avoided the observed collision-related crash. The exact underlying crash path has not been proven by full disassembly, so this is described as an experimentally observed association rather than a fully established root cause.

## How it works

1. Detects when the player is driving one of the target model IDs.
2. Keeps the vehicle's door-lock field at value `4` while the player remains inside.
3. On the first original Pad15 press, temporarily writes value `1`.
4. Uses CLEO opcode `044B` to detect when the player has actually reached the on-foot state.
5. If the player has not exited, the next control cycle restores lock state `4`.
6. Once the player is standing outside, it leaves state `1` and ends monitoring for that vehicle session.
7. Monitoring starts again when the player enters a target vehicle.

The optimized version reads the field first and writes `4` only when the current value differs. The main loop remains 10 ms.

## Installation

Place `ADDON3.cs` in the game's CLEO scripts folder. Intended for **GTA III PC 1.0** with a compatible CLEO installation. Back up the game and test in a separate installation first.

## Research documentation

- [Development history](docs/DEVELOPMENT_HISTORY.md)
- [Technical notes](docs/TECHNICAL_NOTES.md)
- [Experiment log](docs/EXPERIMENT_LOG.md)
- [Failed approaches](docs/FAILED_APPROACHES.md)
- [Test report](docs/TEST_REPORT.md)
- [Changelog](CHANGELOG.md)

## Test status and limitations

The user confirmed that the optimized source compiled and passed in-game testing. This is a targeted workaround for the listed model IDs and tested GTA III 1.0 environment, not a universal vehicle crash fix. Compatibility with other executables, CLEO builds, vehicle packs, or memory-modifying scripts is not claimed.

## Author

Vissan_Ban
