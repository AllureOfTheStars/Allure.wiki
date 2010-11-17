### Game milestones

Most milestones should be about new weapons available (and armor, etc.). The plot should support that and add flavour, but in the worst case, the ship may be divided into areas like greenery, then area under construction, then millionaire's arsenal, with tough fights to enter a new area and naturally occurring new weapons. Probably somehow randomized, but the general order fixed. Each milestone will consist of conquering new, unknown terrain, fortifying it and then fighting back much stronger, counterattacking  alien forces on known terrain, sometimes falling back steadily to upper, fortified levels. 

Current draft milestones:

* first 5 levels, fists and clubs, assassin monsters (low HP, high damage) that die if two players hit them at once or one hits them twice; they incapacitate a hero in two blows, but the medical bay is close and they don't wake up spontaneously, so it's easy to avoid serious danger

* the next milestone is, exceptionally, without a hard fight and amounts to breaking through to level 6 using a welding equipment found on level 1; not sure what to put there, perhaps crew cabins, a kitchen with some knives. bathrooms

* greenery, with forks, hatchets, mowing equipment; densely overgrown with plants, animal-like aliens may prefer that area

* construction area (which means the area was either being refurbished or things were constructed there and moved to the other areas) with electric drills, pneumatic rivet setters and nail shooters, lots of rubble and empty spaces

* an area/time window with personal weapons, such as pistols, shotguns; hunting weapons?

* an area/time window with army weapons up to small grenades, without RPG or rocket launchers

* an area/time window with available, working alien weapons; this may coincide with alien-built structure and/or a chaos/fractal chaos of rubble; make 3 such areas, first mostly melee weapons and close quarters levels, then mostly various strange weapons and strange rooms, at last mostly ranged weapons and quite open levels --- it's just aliens choosing weapons according to the terrain

* a very tough alien area with varied terrain, where heroes at last can and at last want to smash whole level sections to pieces, very strong alien counterattacks, which push heroes back almost to the start of the ship, most of the ship gets smashed to pieces in the process, but the newly acquired potent ranged weapons work OK in open areas

* the endgame area, large mostly empty cargo bay for the final battle (in zero gravity? with some outside human help?)

### Heroes

They advance somehow. No learn-by doing, as this encourages micro-management. Experience/skill points/whatever divided equally between all members, regardless if they've killed any enemy or done anything, or we get another source of micro-management temptation. Generally, the player has to be very free in how he advances a particular hero. Fixed limitations implied by the backstory of a hero are acceptable. Easily surmountable ones, like the need to amass a certain number of common objects, are OK too, but beware of the grind (better occasional grind than constant micro-management, though).

It may be an interesting challenge to only advance heroes abilities when they have enough XP *and* enter a training room for a particular ability (which must be built first) and spend enough time there. When a combat breaks out, there is choice whether to break the training, loosing all invested town. Good defenses are even more important, to slow down invaders until all training squad members are ready to fight.

### Enemies

*Tentative:* Procedurally generated. The letter that denotes an enemy is assigned according to a dominant characteristics. Ideally the one of the main characteristics that is most harmful to the player if he's caught unawares, but unfortunately, this depends on equipment, terrain, etc. The color may describe the attack form and the general danger level among aliens with the same letter. Let the text descriptions of limbs, bulk, stare, etc. be procedurally generated, too, and  consistent with the properties of the foe, proving hints about what he is capable of. Later, based on the enemy's behavior, the description should be completed with less flavourful and more informative details. It's a burden for the player to take notes and there are no spoilers to refer to, so perhaps even go down to the bare numbers. 

To justify the the variety of aliens, let's allow alien cyborgs and alien robots. Of course different carried weapons also provide variety, but won't be visible on the map, so intelligent aliens should be marked with alarming color for the player to inspect carried weapon of any such single foe.

### Combat

Melee is fun so there should be lots of melee. The setting and game rules should encourage it or it won't be used, because it puts heroes at greater risk. Possible in-game reasons to use melee: other weapons not available, limited ammo, no reload time needed, less noise attracting foes, less risk of explosion, ricochet, decompression, destruction of enemy possessions. (BTW, intentional explosions and ricochets should be possible). Additionally, terrain obstacles and temporary darkness prevent using ranged weapons at longer ranges, making melee more viable.

Research is needed to see whether and why or why not contemporary infantry ever uses melee. The same for special forces. Hmm, Wikipedia says melee charges still scare enemies to this day, so perhaps, in game, foes should more likely be scared by melee charge. Long rifles are also supposed to be easily pushed aside in close quarters, so perhaps only pistols should be usable in hand to hand combat. New US bayonets are reported to easily penetrate bulletproof vests, which suggests Dune-like motives for using melee: at least for some foes, it should damage them more than bullets.

Do all members take part in all battles?

* There will be no separate missions, but a continuous combat, with all levels accessible at once and peace only if the heroes clear some area and fall back. So, if some heroes stay behind guarding something or if they are on separate levels, they will not take part in a particular local battle, but should get equal experience. In this setup, heroes may leave battle and join at any time or leave one battle and join another, if two are being fought at the same time.

### Squad membership

Are old members always kept forever or can they be sacked or killed by enemies? 

* *Tentative:* For the mood and player's attachment to heroes: no sacking and even no dying. Game ends if even one hero dies. Normally, heroes don't die, but get unconscious. If all are unconscious, the game ends.

How many members? Constant number or variable? Changing only at game milestones, or at any time? New members hired from a pool or joining rarely on their own accord?  Accepting a new member a no-brainer or can there be disadvantages?

* 4--10 members, denoted on map by digits. Too early to answer the detailed questions. Initially, let the squad size be constant throughout the game, but configurable at the start and let's experiment.

### Squad movement

Turn based, of course. But more like in roguelikes than in squad combat games. Ideally, for simplicity, almost everything would take 1 turn, though perhaps some things would cause more fatigue. The current idea is that in each turn only one hero moves and something between only one foe and (number_of_awake_foes/maximum_allowed_number_of_heroes) enemies at once. A single hero would be able to have a few moves, while the others recover their balance after their share of frantic moves, spot targets and catch breath behind some cover. If needed, the heroes can be ordered to make only 1 move each, in turn, but the rules should make it rarely advantageous. The passive heroes still spot things in a circular FOV.

### Visibility and shooting

The Field of View algorithm has to be fully symmetric. Firing and throwing will use analogous definition of accessibility as the Line of Sight implied by FOV, so if you can see it, it can see you and you can shoot it. Unless any better symmetric algorithm can be devised (unlikely), the following FOV will be used: [[http://roguebasin.roguelikedevelopment.org/index.php?title=Digital_field_of_view]] (or this with extreme permissiveness: [[http://roguebasin.roguelikedevelopment.org/index.php?title=Precise_Permissive_Field_of_View]] or this [[http://roguebasin.roguelikedevelopment.org/index.php?title=Mutual_Visibility_Field_Of_View]]) and the following LOS: [[http://roguebasin.roguelikedevelopment.org/index.php?title=Digital_lines]].  PERMISSIVE 8 algorithm seems 

### Items

Every item can be decomposed into part, some of which may be broken in the process. Some items can be composed, e.g. a torch, a tape and a hat. Some early weapons will be built in this way, e.g. a wooden stick and nails. Later, one can attach sights to a rifle, extra protection to an armor, etc. No cooking modeled this way, though. :)
