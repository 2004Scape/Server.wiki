Each section is listed in order.

## World processing

- world queue
- NPC spawn scripts
- NPC hunt

## Client input

- read packets
- calculate pathfinding request

note: pathfinding calculates *once* at the end to save processing time! do not do it for every move packet

## NPC processing

- if not busy:
  - resume suspended script
  - stat regen
  - timer
  - queue
  - movement
  - player/npc ops

note: npc stat regen is done at the engine level

## Controller processing

- timer
- queue

note: controllers do not exist in these early years. Included for completeness.

## Player processing

- resume suspended script
- close interface if strong queued
- primary queue
- weak queue
- timers
- soft timers
- engine queue
  - levelup trigger, area trigger, (maybe run energy restore?)
- loc/obj interactions
- movement
- player/npc interactions
- close interface if attempting to logout

note: player stat regen is a soft timer  
note: player run energy is at the engine level (not controlled in runescript)  
note: [weak queues were introduced september 2004, and strong came separately after that](https://github.com/2004scape/Server/wiki/RuneScript-Feature-History#11)

## Player logout

## Loc/obj despawn/respawn

## Client output

- map update (load new zones)
- player info
- npc info
- zone updates
- flush packets
