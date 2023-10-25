The following code examples does not necessarily have to reflect the code for 2004scape.
This is only to explain the general process of how this works.
A typical combat interaction begins when a player does an op2/ap2 action.

1. opnpc trigger only runs when the player does the action.
2. ai_queue only runs one time when set.
3. npc modes runs every tick when set.

# opnpc2

Here is a script example for initiating the interaction in op range.
This has an active player pointer.

```ts
[opnpc2,_]
// this means the npc is not avail to fight i.e dead
if (npc_stat(hitpoints) = 0) {
    return;
}

// this means we are currently unavailable to fight
if (%action_delay > map_clock) {
    p_opnpc(2); // TODO p_apnpc()
    return;
}

~p_combat_stat; // update combat varps before swinging

if (~combat_hit_chance = true) {
}

anim(%com_attackanim, 0); // our attack animation
sound_synth(%com_attacksound, 0, 0); // our attack sound
npc_queue(2, 0); // queue the npc on ai_queue2
npc_setmode(opplayer2); // set the npc to ai mode for this specific interaction
npc_anim(human_unarmedblock, 0); // make the npc defend this tick
// set the skill clock depending on the weapon attack rate
def_obj $weapon = inv_getobj(worn, ^wearpos_rhand);
%action_delay = add(map_clock, oc_param($weapon, attackrate)); // set our action delay for our weapon speed
// repeat the process here
```

# ai_queue2

When you set `npc_queue(2, 0);`, this is queueing an `ai_queue2` on the npc with a delay of 0 (1 tick).
`ai_queue2` is specifically only used for applying damage on an npc and handling what happens to that npc when they take damage.
This does not have an active player pointer.

```ts
[ai_queue2,_]
def_int $damage = 100; // the amount of damage to apply
if ($damage = 0) {
    npc_damage(^hitmark_block, 0); // npc blocks the damage
} else {
    npc_damage(^hitmark_damage, $damage); // npc gets the damage applied
}

// if the npc is now dead
if (npc_stat(hitpoints) = 0) {
    npc_setmode(none); // set the npc mode to `none` which makes the npc do nothing
    npc_queue(3, 0); // queue the npc to `ai_queue3`
}
```

# ai_queue3

When you set `npc_queue(3, 0);`, this is queueing an `ai_queue3` on the npc with a delay of 0 (1 tick).
`ai_queue3` is specifically only used for making an npc die and remove from the world.
This does not have an active player pointer.

```ts
[ai_queue3,_]
npc_anim(human_death, 0); // make the npc do a human death animation.
npc_delay(1); // delay the npc 2 ticks (how long the death animation should be)
npc_del; // remove the npc from the world
// drop items on floor here.
```

# ai_opplayer1-5

This is a general example of an `ai_opplayer2` which runs every tick when set on the npc mode.
`ai_opplayer2` is specifically used for an npc to defend from an enemy in combat for op range interactions.
This is how you would code for an npc attacking the active player back for example.
These types of npc modes has an active player pointer.

```ts
[ai_opplayer2,_]
if (%npc_action_delay > map_clock) { // this means the npc is currently unavailable to fight
    return;
}
if_close; // closes interfaces on the active player
npc_anim(human_unarmedpunch, 0); // make the npc do the attack animation

def_int $attack_roll;
def_int $maxhit_roll;
$attack_roll, $maxhit_roll = ~npc_combat_stat; // grabs npc combat stats similar to how player does theirs.

// apply damage on the active player.
def_int $damage = randominc($maxhit_roll);
if ($damage = 0) {
    damage(uid, ^hitmark_block, 0);
} else {
    damage(uid, ^hitmark_damage, $damage);
}

// make the active player to their defend animation.
def_obj $weapon = inv_getobj(worn, ^wearpos_rhand);
anim(oc_param($weapon, defend_anim), 0);
%npc_action_delay = add(map_clock, nc_param(npc_type, attackrate)); // set the npc action delay for their attack speed (varn)
%combat_logout_delay = add(map_clock, 17); // set the active player logout delay
// this trigger is automatically ran again every tick.
```