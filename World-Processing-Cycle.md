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
- loc/obj ops
- movement
- player/npc ops
- close interface if attempting to logout

note: player stat regen is a soft timer

## Player logout

## Loc/obj despawn/respawn

## Client output

- map update
- player info
- npc info
- zone updates
- send packets