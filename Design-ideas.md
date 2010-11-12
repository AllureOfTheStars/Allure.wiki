## Generalities

Generally, good guys are to the left, bad guys are to the right. Higher is easier, lower is harder.

### Genre

The game will be at the same time a dungeon crawler, squad combat game and tower defense. Inspiring free examples of the first two genres are [[UnAngband|http://unangband.blogspot.com]] and [[UFO: AI|http://ufoai.ninex.info]]. No tower defense game was a direct inspiration, but the tower defense mode of [[Dwarf Fortress|http://www.bay12games.com/dwarves]] has both dungeons and tactical combat, joined in a one of a kind game, far from dungeon crawlers and squad combat games.

### Setting

See the general guidelines for the world creation at the start of the [[content]] page.

### Heroes' backstory

## Gameplay

### Game milestones

### Heroes

They advance somehow. No learn-by doing, as this encourages micro-management. Experience/skill points/whatever divided equally between all members, regardless if they killed any enemy, etc., or we get another temptation for micro-management. Generally, the player has to be very free in how he advances a particular hero. Fixed limitations implied by the backstory of a hero are acceptable. Easily surmountable ones, like the need to amass a certain number of common objects, are OK too, but beware of the grind (better occasional grind than constant micro-management, though).

### Enemies

*Tentative:* Procedurally generated. The letter that denotes an enemy is assigned according to a dominant characteristics. Ideally the one of the main characteristics that is most harmful to the player if he's caught unawares, but unfortunately, this depends on player gear, terrain, etc. Let the text descriptions have some procedurally-generated flavour too, consistent with the properties of the enemy.

### Squad membership

Are old members always kept forever or can they be sacked or killed by enemies? 

*Tentative:* For the mood and player's attachment to heroes: no sacking and even no dying. Game ends if even one hero dies. Normally, heroes don't die, but get unconscious. If all are unconscious, the game ends, too.

How many members? Constant number or variable? Changing only at game milestones, or at any time? All members take part in all battles? New members hired from a pool or joining rarely on their own accord?  Accepting a new member a no-brainer or can there be disadvantages?

4--10 members, denoted on map by digits. Too early to answer the detailed questions. Initially, let the squad size be constant throughout the game, but configurable at the start and let's experiment.

### Squad movement

### Combat

There should be lots of melee which, given close quarters, is not that unnatural. Melee should usually be much more powerful than distance attacks,  otherwise it won't be used. Bigger damage or faster reload or limited ammo...

## Technicalities

### Display

ASCII for now and for the foreseeable future, as in rougelikes. Letters are especially well recognized by the human eye, by design and by training, so tiles are not a substitute for big maps and isometric tiles additionally break the map metaphor. Perhaps, in the distant future, we can have an optional 3D interface, with both first person and free overhead camera, as in UFO: AI, though collision detection and visibility rules will need adjusting.

If needed, multiple windows or subwindows will be available for minimap, backpack, etc. Before that, hotkeys and menu will switch view modes on the main screen.

### Input

Keypad and alternatively Vi keys for movement. In the future also mouse, with path finding, as in some Angband variants.

Keyboard keys for command shorthands. In the future all commands should also be available from the menu and rare commands and options only from the menu. Not many keys should be used. A universal "apply" command, which performs the default action on an object is worth considering.

### Libraries

Gtk for UI, because it has mouse, menus, fonts and sensible keys encoding. Let's keep bare terminal compatibility for as long as it's easy, too, for debugging and to make sure the UI API does not leak.

ConfigFile for configuration and perhaps also items data and some other content. Some data will be probably procedurally rebalanced, just as monster data in UnAngband, so the read/write functionality of ConfigFile is very handy. Any non-binary content, in general, should be stored in separate files in a human-readable way. Ideally, save games and high scores, too. 

For random numbers, let's try some simple dynamic processes, so that if a map section is filled by terrain randomly, it will sometimes look intriguingly fractal-like. Also, it's boring when the size of monster waves, in the long run, matches the bell curve. It's much more fun when there are curious patterns and irregularities and no guarantee they will eventually even out. Instead let the player grow stronger from the extra look/EXP, to compensate for the chaos regularly throwing at him large monster waves in this particular game instance. So, the game has to be partially dynamically self-balancing, which is a nice property for lazy developer, anyway.