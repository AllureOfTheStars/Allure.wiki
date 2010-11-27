### Game milestones

Most milestones should be about new weapons available (and armor, etc.). The plot should support that and add flavour, e.g. with arriving armed external actors or with shopping for weapons on newly visited planetary orbit. In the worst case and in the early stages of development, the new weapons will lay on the floors and some may be carried by aliens, according to the depth and area of the ship, like greenery, area under construction, millionaire's arsenal, etc. See the [[spaceship]] page for details. Entering the new areas, with the new weapons, will require exploring, tough fights, then fortifying the terrain and then fighting back much stronger, counterattacking  alien forces on the known terrain, sometimes falling back steadily to earlier, fortified levels. 

### Heroes

Skills, no classes. Either initially nonzero skills or initial stats that influence the decision who becomes what. Stats, if any, increase very rarely --- no way to have all stats equal on all heroes by the endgame. Not specializing with skills should be disadvantageous, so the skill costs should grow exponentially. XP per level, if we go that way, can be exponential, with fixed number of skill points per level.

No learn-by doing, as this encourages micro-management. Experience or directly skill points divided equally between all members, regardless if they've killed any enemy or done anything, or we get another source of micro-management temptation. Generally, the player has to be very free in how he advances a particular hero. Fixed limitations implied by the backstory of a hero are acceptable (and reflected in stats). Easily surmountable ones, like the need to amass a certain number of common objects, are OK too, but beware of the grind (better occasional grind than constant micro-management, though).

To spend skill points, a hero must enter a training room devoted to a particular ability (which must be built first) and spend enough time there. When a combat breaks out, there is choice whether to break the training, loosing all invested time. Good defenses are even more important then, to slow down invaders until all training squad members are ready to fight.

TODO: look at the skill system and melee skills of [[TOME 4|http://wiki.te4.org/tome4:charhints]]

### Enemies

*Tentative:* Procedurally generated. The letter that denotes an enemy is assigned according to a dominant characteristics. Ideally the one of the main characteristics that is most harmful to the player if he's caught unawares, but unfortunately, this depends on equipment, terrain, etc. The color may describe the attack form and the general danger level among aliens with the same letter. Let the text descriptions of limbs, bulk, stare, etc. be procedurally generated, too, and  consistent with the properties of the foe, proving hints about what he is capable of. Later, based on the enemy's behavior, the description should be completed with less flavourful and more informative details. It's a burden for the player to take notes and there are no spoilers to refer to, so the raw numbers should be visible at the end, with nothing withheld. 

Let there be two species of aliens (the smart and the dumb) and two species of extraterrestrial animals (one for sniffing, one for chasing) all from the same planet, so all similarly different from the Earth creatures, e.g.  all one-eye or something. To justify the the variety of aliens, let's allow alien robots and alien cyborgs, but not deformed nor mixed aliens. Of course different carried weapons also provide variety, but won't be visible on the map, so intelligent aliens should be marked with an alarming color, to remind the player to inspect their carried weapons. Earthly animals will be found in natural form, deformed, mixed among themselves and with robot parts. To avoid obscenity and pretend moral choices, there won't be any human body parts added into the mix. Don't mix alien and non-alien parts, whether organic or mechanic; that's against the storyline.

### Body parts

Have body parts in 3 sizes. Bigger noses smell better, bigger trunks have more HP, but all body parts have a bit of HP. No being can have at once parts of the small and big kind, but it may have no body part worth mentioning of a given kind, e.g. no tail, no ears or no eyes. If most of the parts are of the big kind, the being has a HUGE flag, as in UnAngband and is denoted by a capital letter. Crocodiles on the ship have a medium size trunk, so little legs are legal, but make them slow on the ground. They have medium tails, which is why they are fast in water. Which implies that monkeys are fast in water, too. Ah, well.

### Combat

Melee is fun so there should be lots of melee. The setting and game rules should encourage it or it won't be used, because it puts heroes at greater risk. Possible in-game reasons to use melee: other weapons not available, limited ammo, no reload time needed, less noise attracting foes, less risk of explosion, ricochet, decompression, destruction of enemy possessions. (BTW, intentional explosions and ricochets should be possible). Additionally, terrain obstacles, ships' hull curvature and darkness prevent using ranged weapons at longer ranges, making melee more viable.

Research is needed to see whether and why or why not contemporary infantry ever uses melee. The same for special forces. Hmm, Wikipedia says melee charges still scare enemies to this day, so perhaps, in game, foes should more likely be scared by melee charge. Long rifles are also supposed to be easily pushed aside in close quarters, so perhaps only pistols should be usable in hand to hand combat. New US bayonets are reported to easily penetrate bulletproof vests, which suggests Dune-like motives for using melee: at least for some foes, it should damage them more than bullets.

Not all squad members take part in all battles. There are no separate missions, but a continuous combat, with all levels accessible at once and peace only if the heroes clear some area and fall back. So, if some heroes stay behind guarding something or if they are on separate levels, they will not take part in a particular local battle, but should get equal experience. In this setup, heroes may leave battle and join at any time or leave one battle and join another, if two are being fought at the same time.

Fighting in a bit above Moon gravity at the last levels might be strange, but judging by the Moon walking videos, it's not extreme. Especially that there is not much space for Moon jumps inside the 3m high decks. TODO: How will the Coriolis effect affect aiming and shooting? TODO: Calculate the more and more limited FOV towards the centre of the ship stemming from the curvature. Probably even carbines don't use their full effective range, forget about sniper rilfes. This is great.

### Squad membership

Old members are always kept forever and can't be sacked. For the mood and player's attachment to heroes they are not even allowed to die. Game ends if even one hero dies. Normally, heroes don't die, but get unconscious. If all are unconscious, the game ends.

How many members? Constant number or variable? Changing only at game milestones, or at any time? New members hired from a pool or joining rarely on their own accord?  Accepting a new member a no-brainer or can there be disadvantages?

* 4--10 members, denoted on map by digits. Too early to answer the detailed questions. Initially, let the squad size be constant throughout the game, but configurable at the start and let's experiment.

### Squad movement

Turn based, of course. But more like in roguelikes than in squad combat games. Ideally, for simplicity, almost everything would take 1 turn, though perhaps some things would cause more fatigue. The current idea is that in each turn only one hero moves and something between only one foe and (number_of_awake_foes/maximum_allowed_number_of_heroes) enemies at once. A single hero would be able to have a few moves, while the others recover their balance after their share of frantic moves, spot targets and catch breath behind some cover. If needed, the heroes can be ordered to make only 1 move each, in turn, but the rules should make it rarely advantageous. The passive heroes still spot things in a circular FOV.

### Visibility (FOV)

The required properties of the FOV algorithm (most taken from [[discussion|http://roguebasin.roguelikedevelopment.org/index.php?title=Discussion:Field_of_Vision]]):

1. symmetry (everything you see can see you, and vice versa) 
  2. digital lines (there is a [[digital line|http://roguebasin.roguelikedevelopment.org/index.php?title=Digital_lines]] to every visible tile)
  3. efficiency (we'll have battles involving many friendly units)
  4. expansive wall display (you can see all of a room's walls while standing anywhere inside of it)
  5. retreating is safe (if you keep retreating into a corridor, once you are hidden from an immovable monster's sight, you stay hidden;  this applies for arbitrarily twisted width 1 corridors (probably enough to consider digital lines); with symmetry this implies that retreating doesn't improve you vision)
  6. no blind corners (moving diagonally around a corner does not place you in melee range of a previous non-visible tile)
  7. permissive (we'll have strange randomly filled areas, exploring them is tedious if there's lots of shadows)
  8. realistic physical interpretation of walls, so that visible = reachable by walking, if no translucent obstructions

Property 5 is only satisfied by algorithms that analyze visibility from a section spanning the width of the corridor, not a finite set of points. The algorithms are beam casting (e.g, parallel beams starting from diagonals of a tile), digital FOV (visibility from a cross dividing a tile into 4 squares), Precise Permissive FOV (visibility from an 'X'  dividing a tile into 4 triangles). Beam casting is usually either costly or has artifacts. Digital FOV and Permissive FOV easily satisfy 4 and 6, which are not so natural for many other algorithms. Digital FOV satisfies 8 (walls are beveled and pillars are diamonds) and is more permissive than Permissive FOV, but the latter is much more efficient, at least in current implementations, and the digital lines to the invisible tiles are the less straight ones.

Let's stick with [[Precise Permissive FOV|http://roguebasin.roguelikedevelopment.org/index.php?title=Precise_Permissive_Field_of_View]] and see what happens.

To simplify exploring reveal all boring walls bordering any visible floor tile. We have no passwall monsters to worry about. Still do not mark the wall with the "currently visible" colour, to mark that if the wall is removed the tile will not be inside FOV.

### Targeting (LOS)

The required properties of the LOS algorithm:

1. symmetry (including the line to target, which should be the same as line from target)
  2. digital lines
  3. visible = directly targetable (implies that no trick shots required)
  4. retreating is safe

By setting visible = targetable and the properties of FOV, we get properties 3, 4. By drawing lines to target with Bresenham's line algorithm, swerving one tile, whenever required, we get 1 and 2.

###  Terrain

The normal size of the visible portion of map on the screen is 65 x 180 tiles. With 1m by 1m tiles (this is a bit crowded on the battlefield, but 1m thick walls are already hard to explain, even with air ducts and various pipes inside), this fits the whole shortest level of the ship or one fifth of the longest. At 16:9 aspect ratio with standard X Window fixed 9x15 bold font you can fit 70 x 235 tiles on the 1920x1080 screen and it's quite readable on > 20' monitors. It lives us a few lines above and below for window titles, messages and status bar and a bit of space to the left for hero information, minimap and whatnot. Unless the user insists by resizing the window, scrolling is only needed in the vertical line. For comparison, Angband is 72x212, but most people don't view it all on screen at once, though some do.

For general ideas about terrain types, see the relevant DESIGN.markdown section of the LambdaHack documentation.

### Items

Every item can be decomposed into parts, some of which may be broken in the process. Some items can be composed, e.g. a torch, a tape and a hat. Some early weapons will be built in this way, e.g. a wooden stick and nails. Later, one can attach sights to a rifle, extra protection to an armor, etc. No cooking modeled this way, though. :)
