# Eyes • Annex | Build b0ba891

Changes since 89f3e9e

## DEAD! now requires all three buildings

Visit the Mansion, Hospital and School in any order, collect **100 bags** and return to the south gate. The new **BUILDINGS** counter tracks your progress. Open the map with **M** to see which buildings are marked in green.

- Step inside to register a visit. Standing at the threshold or looking through a hunter’s eyes does not count.
- If a pickup would take you to 100 or more before your third visit, the bag stays where it is. A prompt names the missing buildings. Cursed bags still count for three and only trigger their effect when collected.
- The gate checks both objectives. Starting a new run clears all three visits.

## Chase balance

A full forward sprint on level ground reaches 6.00 m/s. Your speed still drops as stamina runs out.

| Difficulty | Hunter speed in pursuit | At full sprint |
| --- | ---: | --- |
| Normal | 5.70 m/s | You gain 30 cm per second. |
| Hard | 6.00 m/s | You hold your lead. |
| Impossible and DEAD! | 6.18 m/s | The hunter gains 18 cm per second. |

- Patrols and noise investigations stay below pursuit speed. Krasue keeps her flicker without the old speed spike. Charlie can still travel through paintings.
- Hunters on the single-building maps now use the same hearing rules as hunters indoors in DEAD! They can hear ordinary noise up to 18 m away and a sprint up to 22 m away. Outside, the limits are 28 m and 35 m. A wall or door in the way reduces the range to 58% of the usual distance. The chance of reacting to a sound is unchanged.
- A catch now requires at least 0.36 seconds of sight during pursuit and 0.12 seconds in reach. The timers can overlap. The game checks sight, height and obstacles again before a catch. Reach is 1.14 m for most hunters and 1.32 m for Good Boy.

## Doors, paths and hiding places

- Swinging doors now pause if a hunter blocks the arc of the door and resume once the path is clear. Hunters check the moving panel itself when walking and looking through a doorway.
- Hunters can route around furniture and blocked passages. Each hunter in DEAD! tracks its own detour and contact time.
- Fixed a spot on the Mansion’s upper floor where the Witch could get stuck beside a locked door.
- Updated the Mansion’s locker layout. On Impossible, the same 14 hiding places are available as in the Mansion section of DEAD! The blue wardrobe still belongs to the portrait puzzle.
- Fixed cleanup of Charlie’s painting fade when restarting a run in DEAD!

## Verification

Automated input replays completed all 36 combinations of building, difficulty and hunter, plus 10 distinct DEAD! layouts. The route planner used item and hunter positions to find routes. Each successful route was replayed from spawn to escape with the planner off, without console cheats or player teleports. No obstacle crossings or speed violations were recorded across 692,650 monitored hunter movements. Charlie’s painting transitions are excluded from that measurement.

A separate two-building run stopped at 99 and the gate stayed shut. On the same layout, visiting the third building allowed the player to reach 100 and escape.
