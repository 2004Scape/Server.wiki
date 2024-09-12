## Firemaking adjacent logs
When you light a fire, there's checks to see if the LOC can spawn on the log tile. There's also area based checks, to see if you're in an area that allows firemaking. These area based checks check the player coord, not the log coord!

https://github.com/user-attachments/assets/87b8480a-7b38-40c2-b440-c50b6ba6a8ce


## Firemaking and moving
When you use a tinderbox on a log in the inventory, you stop moving. There is an exception to this though! If you light a log on the exact tick you're expected to finish lighting a fire, you will light the log 'instantly'. This instant firemaking mechanic does not prevent your movement, but it still pushes you west in the same tick movement is processed.

Pushing west is done with the `p_teleport()` command. This command resets the players follow tile to west:

https://github.com/user-attachments/assets/a0fc771f-cfb6-4bce-8f3d-0fa1f385c63b

If you instant firemake whilst moving west, you move an extra tile that tick. If instant firemake whilst moving east, you move one less tile that tick.

https://github.com/user-attachments/assets/82246d1e-f2e0-4b11-9940-b3ce926786ac


https://github.com/user-attachments/assets/e63e7f60-7bef-47c8-927c-c2a993c7f77b

## Firemaking and moving with queued script

If the player has a script queued onto them, and if they're delayed or have a modal interface open, movement is paused. However, since `p_teleport()` is used for the pushing effect on the player, that 'movement' isn't paused, only normal movement. You can see the effect this has when we have something queued and try to instant firemake whilst moving:

https://github.com/user-attachments/assets/27bc691f-ed99-48e8-b60d-fd42e9f414f4


## Firemaking with Extended Delay
The firemaking script checks for `lineofwalk()` and if the player is still on the log tile, before pushing the player. If the player is still somehow on the log tile after pushing the player, the script attempts to push the player in the next direction in the WESN priority, causing an extra delay in the process.

A very common case for this is instant firemaking whilst walking east. Since the movement isn't cleared from the instant firemaking, you will move back onto the log tile after the `p_teleport()`.

In this clip, west is checked then pushes and delays the player west. The player's movement isnt cleared, so we continue to move east, 'canceling' the push in a way. The script resumes after the delay, and sees the players still on the log tile. It checks east and pushes east, the player's movement isnt cleared, so it 'combines' with the push causing the player to move two tiles in one tick.

https://github.com/user-attachments/assets/7837f1c1-f6c9-470e-a9e5-4bcd73196292

Depending on the terrain, you can take this a step further to cause the player to keep pathing onto the log tile!


https://github.com/user-attachments/assets/32456377-b201-40c1-8b31-c065a10bfb13


## Double firemaking trick
When `p_opobj()` is called, the player will move to and interact with the current active OBJ of the script. In the logic that pushes the player, if the player interacted with the OBJ in the previous tick, the movement towards the OBJ is preserved (i have no idea why its coded this way). This creates some interesting scenarios where if you instant firemake whilst lighting a log normally, you're delayed an extra tick and you move east instead of west.

https://github.com/user-attachments/assets/95fd918b-dfad-48ff-a44b-62157062f1e7

If east is blocked, you move south. If south and east is blocked, you move north.

https://github.com/user-attachments/assets/508da13e-3293-4c12-89cd-92cc4248cd6c


Even if you have something queued, the movement is *still* preserved. Its just paused an extra tick.

https://github.com/user-attachments/assets/a4c2f2d0-b62e-4376-b103-399ce81da133


