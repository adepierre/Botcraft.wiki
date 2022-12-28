Here you can track the history of the project from the time I started this page. Only main points are added when I don't forget, see commit history for a complete version.

# 12/22
- Add a function to send commands to server for all versions
- Add 1.19.3 compatibility, including 1.20 preview features
- Fix MSVC compiler warnings for a clean compile output

# 11/22
- Add effects to entities (slowness, haste, etc...)
- Add best tool data to all blockstates
- Digging task now uses accurate breaking time based on tool, block, effects etc...
- Add previously missing TadPole entity (fixing dispenser farm example)
- Add automatic test framework to the project

# 10/22
- Improving block placement task to be more vanilla like (togglable midair placement)

# 09/22
- Add support for signed chat in 1.19.1+
- Add automatic release generation

# 08/22
- Update to 1.19.1 and 1.19.2
- Add support to connect to enforce-secure-profile=true servers for 1.19+

# 07/22
- Physics now works with climbable blocks (ladder/vines/scaffholding etc...)
- Pathfinding can use climbable blocks to go up/down and free fall without taking damages
- New detailed compilation guide in the [wiki](https://github.com/adepierre/Botcraft/wiki/Detailed-installation-guide)

# 06/22
- Update to 1.19
- Fix chat parsing on modified servers (like Paper)

# 04/22

- More chunk loading optimizations. The following table presents the average loading time of chunks in ms (same hardware, same world, average of 5 runs of 461 chunks).

| Botcraft version                | 2021       | 01/2022    | 04/2022   |
|---------------------------------|------------|------------|-----------|
| Average chunk loading time (ms) | 7.77 ± 1.3 | 5.28 ± 1.4 | 3.2 ± 0.6 |

# 03/22

- Add item max stack size information
- Add block variable info to blockstates ("age" for crops, "facing" for pistons etc...)
- Improve inventory related behaviour tasks
    - Add trading (version 1.14+ only)
    - Add crafting (in inventory and with a crafting table)
    - Add right click for inventory
    - Various bug fixing
- New full example available: fully automatic dispenser farm

# 02/22

- Add basic logger
- Add 1.18.2 support

# 01/22

- Add entity system
- Add entity bounding box rendering
- Many code optimizations to reduce bottlenecks:
    - chunk data loading
    - game assets loading
    - chunk rendering faces generation