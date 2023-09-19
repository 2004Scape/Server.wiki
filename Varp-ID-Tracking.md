**Note to other projects: this level of detail has no benefit beyond documenting the original game. The later your revision, the harder it will be.**

## March 3 2004

* Regenerated IDs

Lots of unknowns here. Assumption is that .varp files are loaded alphabetically based on their folder/filename (everything else is) and we don't know the 2004 folder structure. We know some of OSRS' structure, but I have seen reorganization done across OSRS design streams that means we can't rely on it 100%.

|Varp|Name|Folder|Note|
|-|-|-|-|
|0|mcannon_progress|src/scripts/mcannon/|Has to be in top-level mcannon folder to appear first|
|2|varp_2|src/scripts/mcannon/|Related to cannon ammo and if (%var2 = 4 & calc(map_world % 128)). Not confirmed name.|
|3|mcannon_ammo|src/scripts/mcannon/|
|5|grail_progress||Not sure how this is organizationally laid out, maybe not named after prefix, maybe named inside an area folder, etc|
|10|cog_progress|
|11|fishingcompo_progress|
|14|arthur_progress|
|17|arena_progress|
|18|music_mode|src/scripts/music/|
|20|music1|src/scripts/music/|
|21|music2|src/scripts/music/|
|22|music3|src/scripts/music/|
|23|music4|src/scripts/music/|
|24|music5|src/scripts/music/|
|25|music6|src/scripts/music/|
|26|ikov_progress|
|29|cook_progress|
|30|drunkmonk_progress|
|31|doric_progress|
|32|haunted_progress|
|43|attackstyle|
|44|com_stabattack||No confirmation on varp. Equipment bonuses.|
|45|com_stabdef||No confirmation on varp. Equipment bonuses.|
|46|com_slashattack||No confirmation on varp. Equipment bonuses.|
|47|com_slashdef||No confirmation on varp. Equipment bonuses. Leaked name.|
|48|com_crushattack||No confirmation on varp. Equipment bonuses.|
|49|com_crushdef||No confirmation on varp. Equipment bonuses.|
|50|com_magicattack||No confirmation on varp. Equipment bonuses. Leaked name.|
|51|com_magicdef||No confirmation on varp. Equipment bonuses.|
|52|com_rangeattack||No confirmation on varp. Equipment bonuses.|
|53|com_rangedef||No confirmation on varp. Equipment bonuses.|
|54|com_strength||No confirmation on varp. Equipment bonuses.|
|55|com_prayer||No confirmation on varp. Equipment bonuses.|
|56|com_attackanim||No confirmation on varp.|
|57|com_defendanim||No confirmation on varp. Leaked name.|
|58|com_attacksound||No confirmation on varp.|
|59|com_attackspeed||No confirmation on varp.|
|60|sheepherder_progress|
|62|gobdip_progress|
|63|runemysteries_progress|
|67|waterfall_progress|
|68|waterfall_progress|
|71|hetty_progress|
|75|boat_takeoff|
|76|scorpcatcher_progress|
|77|barcrawl_progress|
|79|xplamp|
|80|druid_progress|
|83|prayer1|
|84|prayer2|
|85|prayer3|
|86|prayer4|
|87|prayer5|
|88|prayer6|
|89|prayer7|
|90|prayer8|
|91|prayer9|
|92|prayer10|
|93|prayer11|
|94|prayer12|
|95|prayer13|
|96|prayer14|
|97|prayer15|
|101|questpoints|
|106|newcomers_pos|
|107|priest_progress|
|108|attackstyle_magic|
|111|tree_progress|
|112|itgronigen_progress|
|115|bank_noted|
|116|zombiequeen_progress|
|122|squire_progress|
|130|blackknight_progress|
|131|itexam_progress|
|139|legends_progress|
|143|gnomeball|
|144|romeojuliet_progress|
|147|zanaris_progress|
|148|crest_progress|
|150|grandtree_progress|
|153|glider_takeoff|
|156|target1||Ranging minigame interface|
|157|target2||Ranging minigame interface|
|158|target3||Ranging minigame interface|
|159|seaslug_progress|
|160|imp_progress|
|161|upass_progress|
|165|elena_progress|
|166|game_brightness|
|168|music_volume|
|169|sound_volume|
|170|mouse_buttons|
|171|chat_effects|
|172|auto_retaliate|
|173|player_run|
|174|temp_run|
|175|junglepotion_progress|
|176|dragon_progress|
|178|vampire_progress|
|179|sheep_progress|
|180|fluffs_progress|
|188|hero_progress|
|192|murder_progress|
|197|desertrescue_progress|
|200|totem_progress|
|210|smithing_bars|
|211|smithing_level|
|212|itwatchtower_progress|
|222|demon_progress|
|223|hazeelcult_progess|
|226|ball_progress|
|261|temp_if1||Thessalia makeover interface|
|262|temp_if2||Thessalia makeover interface|
|263|temp_if3||Thessalia makeover interface|
|267|magearena_progress|
|273|prince_progress|

## March 17 2004

* Revision 204

|Varp|Name|Folder|Note|
|-|-|-|-|
|281|tutorial_progress|src/scripts/tutorial/|

## March 25 2004

* "Duelling and Extras"

|Varp|Name|Folder|Note|
|-|-|-|-|
|286|duel_settings|

## April 1 2004

* "RuneScape chat improved!"
* Split private chat onto main window

|Varp|Name|Folder|Note|
|-|-|-|-|
|287|split_privatechat|

## April 15 2004

* Revision 216 or 217
* "The Underground Pass"
* Underground Pass launched (varp 161 in use for quest progress as it was available pre-launch)
* Iban staff usable/chargeable
* Hide option in chat filter

|Varp|Name|Folder|Note|
|-|-|-|-|
|288|iban_staff||No confirmation on varp. For charges.|
|289|upass_grid||No confirmation on varp.|

## April 20 2004

* Revision 218
* "Enchanting Rings"

|Varp|Name|Folder|Note|
|-|-|-|-|
|290|ring_of_recoil||No confirmation on varp. For charges.|
|291|ring_of_forging||No confirmation on varp. For charges.|

## May 5 2004

* Revision 222
* "Bigger Banks & Treasure Trails"

### src/scripts/minigames/game_trail/

|Varp|Name|Folder|Note|
|-|-|-|-|
|292|trail_clue|src/scripts/minigames/game_trail/|

## May 18 2004

* Revision 225
* "Big Chompy Bird Hunting"

|Varp|Name|Folder|Note|
|-|-|-|-|
|293|chompybird_progress|src/scripts/quests/quest_chompybird/|No confirmation on folder name|
|294|chompybird_kills|src/scripts/quests/quest_chompybird/|No confirmation on varp|
