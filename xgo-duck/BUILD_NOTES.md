# XGO Duck build notes

This Raspberry Pi 5 adaptation is a rehearsal and commissioning kit, not a validated walking controller. The included offline workbench and Python exercises can be used without any hardware. See the [project README](README.md) for commands and [references](references.md) for the original drawings, manuals and component specifications.

## Parts and assembly

- Start from the manufacturer's V2 Standard print files and illustrated body assembly guide. The STLs under `physics/assets/` are for simulation, not manufacturing.
- Use the matching fasteners for each step. Label both ends of wiring before routing it, check that joints move freely, and leave room for cable travel. The stock UNO Q mount is not a Raspberry Pi 5 mount; verify fit before fabricating an adapter.
- Record the actual servo-board model and revision, servo models and count, supply rating and connector labels in [the bench record](records/bench_record.csv). Do not assume that a board or cable matches an illustration.

## Bench commissioning

- Use the board manufacturer's revision-specific wiring and firmware documentation. Verify connector pinout and continuity with power disconnected. Power the Pi separately and use the appropriate regulated, current-limited supply for the identified servo setup.
- Follow the bench sequence in the README. Start with one unloaded, secured servo. Read and log its ID and position before considering motion. Confirm position mode and protection settings against the matched firmware documentation. Keep the motor power switch within reach.
- Do not proceed to powered assembly or walking until the lab has validated current capacity, power distribution, joint limits, feedback and the response to feedback or communication loss.

## Attribution

Original XGO Duck by Luwu Dynamics, based on Microduck by Pollen Robotics. Manufacturing files and third-party manuals remain at their publishers. The included simulation files and browser workbench attribution are documented in [physics/NOTICE.txt](physics/NOTICE.txt); the upstream simulation license is in [physics/LICENSE.txt](physics/LICENSE.txt).

Third-party documentation, fabrication designs, and manuals are not bundled. Refer to the upstream publisher for their respective terms.
