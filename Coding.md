The main technical design principle is KISS (Keep It Simple, Stupid). When fleshing out and encoding the game rules, this implies orthogonality: instead of a single attribute with 22 discreet values, have two attributes, 5 values each, 3 of the combinations never used in practice, or even explicitly caught and forbidden. The dozen most often tweaked game rule formulas and constants should be put in a separate file, for easier balancing. It's not possible to put *all* rules in one file, since a quarter of the program code is game rules.

### Display

ASCII for now and for the foreseeable future, as in rougelikes. Letters are especially well recognized by the human eye, by design and by training, so tiles are not a substitute for big maps and isometric tiles additionally break the map metaphor. Perhaps, in the distant future, we can have an optional 3D interface, with both first person and free overhead camera, as in UFO: AI, though collision detection and visibility rules will need adjusting. It may also seem a bit flat, with only one level visible at once, though obstacles will have different height and characters will be able to climb some of them (as in UnAngband). Hiding behind big obstacles and peeking from behind them can be implemented in ASCII interface by a terrain type that is not passable and cannot be shot through, but does not block vision.

If needed, multiple windows or subwindows will be available for minimap, backpack, etc. Before that, hotkeys and menu will switch view modes on the main screen.

### Input

Keypad and alternatively Vi keys for movement. In the future also mouse, with path finding and auto-explore, as in some Angband variants.

The Tab key cycles between heroes. The top row number keys might choose them, too, but on some systems and with some libraries they are identical to the keypad keys with NumLock, which makes it problematic.

Keyboard keys for command shorthands. In the future all commands should also be available from the menu and rare commands and options only from the menu. Not many keys should be used. A universal "apply" command, which performs the default action on an object, is worth considering. Try to have many one-key (or one-menu-click) commands and, where not appropriate, one key for command and one key for choice.

For interacting with anything on the map, just equip an appropriate item in your right hand, or two in both hands, and bump onto the thing (open a door, hit a door to crash it open, lock a door with a key, etc., depending on the state of the door and item in hand). Only dangerous and irreversible actions should require a keystroke or confirmation. Try to replace key commands with map movement, e. g., skill training via entering a training room and staying there as long as needed, merging two items by equipping both and bumping into a designated workshop wall tile; with only one item in hand, it would get decomposed.

### Libraries

Gtk for UI, because it has mouse, menus, fonts and sensible keys encoding. Let's keep bare terminal compatibility for as long as it's easy, too, for debugging and to make sure the UI API does not leak.

ConfigFile for configuration and perhaps also items data and some other content. Some data will be probably procedurally rebalanced, just as monster data in UnAngband, so the read/write functionality of ConfigFile is very handy. Any non-binary content, in general, should be stored in separate files in a human-readable way. Ideally, save games and high scores, too. Try to save levels as seeds and delta.

For random numbers, let's try some simple dynamic processes, so that if a map section is filled by terrain randomly, it will sometimes look intriguingly fractal-like. Also, it's boring when the size of monster waves, in the long run, matches the bell curve. It's much more fun when there are curious patterns and irregularities and no guarantee they will eventually even out. Instead let the player grow stronger from the extra look/EXP, to compensate for the chaos regularly throwing at him large monster waves in this particular game instance. So, the game has to be partially dynamically self-balancing, which is a nice property for a lazy developer, anyway. Even let a strong monster wave sometimes inexplicably retreat after throwing the heroes to their knees. That's better than pampering the player in advance and making things random but predictable.

### AI architecture

Precompute some AI stuff during player's turn. Invalidate parts of it , whenever player does something. This way some info will also survive from turn to turn.