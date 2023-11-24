# 2001 p_finduid(player_uid player)

## Command Details

|![#f03c15](https://placehold.it/15/f03c15/000000?text=) Opcode|2001|![#f03c15](https://placehold.it/15/f03c15/000000?text=) Command|p_finduid|
|-|-|-|-|

|![#f03c15](https://placehold.it/15/f03c15/000000?text=) Script|rs2|
|-|-|

|![#f03c15](https://placehold.it/15/f03c15/000000?text=) Description|Gets protected access for a player by its UID|
|-|-|

## Parameters

|Argument|Data type|Range|Default|Description|
|-|-|-|-|-|
|*player*|player_uid|||uid of player|

## Return Types

|Returns|Data type|Range|Description|
|-|-|-|-|
||boolean||Returns true if protected access was obtained|

## Pointers

|Required|Protected Player Access|Set|Corrupted|
|-|-|-|-|
|None|Yes|active_player|None|

## Examples

<details>
<summary>Catching protected access fail</summary>

```
if (p_finduid($uid) = false) {
    queue(runwhenever, 0);
    return;
}
```
</details>
