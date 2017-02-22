This was the early concept, it hasn't changed much but at some point this needs to be updated with proper documentation.

	; content packs include a content header ini which has:
	[ContentPack]
	name=Descent Journeys in the Dark Second Edition

	; Optional description
	description=Base Game, required to play

	; Optional image locaiton
	Image="img/base_cover.png"

	; Data, all of these files will be read
	; names are cosmetic, data can be anywhere
	[ContentPackData]
	heros.ini
	tiles.ini
	classes.ini
	skills.ini
	items.ini
	monsters.ini
	activations.ini

	; Further data from here can be in files listed above

	;Each named tile has A and B sides (in the case of D2E this is just A/B)
	[Tile1]
	sidea=1A
	sideb=1B
	; optional priority, allows content packs to duplicate content and replace items
	; priority=0

	[Tile2]
	sidea=2A
	sideb=2B

	; Each tile side has a section
	[TileSide1A]
	; Optional name for display (if spaces or other formatting required)
	; name="Fred"
	; Length in number of character spaces (partial required for jigsaw fit)
	length=3.1
	; Width in number of character spaces (partial required for jigsaw fit)
	width=6.1
	; offset to top of first space (allow for jigsaw)
	top=0
	; offset to left of first space (allow for jigsaw)
	left=0
	; image to display
	image="img/tiles/tile1A.png"
	; list of traits that tile has
	; This will probably need some work to standardise
	traits=water inside
	; optional priority, allows content packs to duplicate content and replace items
	; priority=0

	[HeroFred]
	; Optional name for display (if spaces or other formatting required)
	name="Fred the Amazing"
	; image to display
	image="img/heros/fred.png"
	; Hero Archetype
	archetype=warrior
	; This will probably need some work to standardise
	traits=male amazing
	; optional priority, allows content packs to duplicate content and replace items
	; priority=0

	[ClassFoo]
	; Optional name for display (if spaces or other formatting required)
	name="Foo Bringer"
	; Class Archetype
	archetype=warrior
	; This will probably need some work to standardise
	traits=foo
	; List of skills
	skills=this that other
	; List of starting items
	items=foo moreFoo
	; optional secondary archetype for hybrid classes (type for second class)
	; secondaryArchetype=
	; optional priority, allows content packs to duplicate content and replace items
	; priority=0

	[SkillFoo]
	; Optional name for display (if spaces or other formatting required)
	name="Foo Bringer"
	; Experience Cost (default 0)
	cost=1
	; optional priority, allows content packs to duplicate content and replace items
	; priority=0

	[ItemThis]
	; Optional name for display (if spaces or other formatting required)
	name="Foo Bringer"
	; Sell price (default 0 - not for sale)
	sell=25
	; Buy price 0 is special case (not for sale) default 0
	; buy=0
	; act 1, 2 or 0 (undefined, default)
	; act=0
	; optional Minimum Fame for purchase (default 0)
	; fameMin: 0
	; optional Maximum Fame for purchase (default to -1, unlimited)
	; fameMax: -1
	; This will probably need some work to standardise (relics can be a trait)
	traits=starting foo weapon
	; optional priority, allows content packs to duplicate content and replace items
	; priority=0

	[MonsterFooDestroyer]
	; Optional name for display (if spaces or other formatting required)
	name="Foo Destroyer"
	; image to display
	image="img/monsters/foodestroyer.png"
	; Description text regarding surge/ability use
	info="Applies Foo"
	; This will probably need some work to standardise
	traits=foo
	; optional priority, allows content packs to duplicate content and replace items
	; priority=0

	[MonsterActivationFooDestroyerRush]
	; Optional name for display (if spaces or other formatting required)
	; name="Foo Destroyer Rush"
	; Unique ability text
	ability="Double damage!"
	; Minion actication
	minion="Do things"
	; Master activation
	master="Do other things"
	; Optionally force master to activate first
	; masterfirst = 0
	; Optionally force minion to activate first
	; minionfirst = 0
	; optional priority, allows content packs to duplicate content and replace items
	; priority=0

