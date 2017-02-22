Where text is displayed the following markup can be used:
https://docs.unity3d.com/Manual/StyledText.html

# quest.ini

All quests must have a quest.ini file.  This is in ini format and identifies the quest.

# ini Sections
ini sections can exist in any included ini file (other than those that must be in quest.ini), multiple files are used for convenience only. All section names must be unique. Unrecognised section names will be ignored.

## Quest

Defines general quest information. Must exist in quest.ini

### name
Name of the quest.

### description
Optional description.

### type

Can be D2E or MoM.

### minpanx/maxpanx/minpany/maxpany

Limts the distance the camera can be moved in game board spaces. Defaults:
* minpanx=-20
* maxpanx=20
* minpany=-20
* maxpany=20

### packs

A space separated list of expansion pack IDs.  If these are not selected this quest will not be available.

### minorperil/majorperil/deadlyperil

The threat level at which each of these perils should be triggered.  Threat is increased by 1 each round and can be modified in events.

## QuestData
An optional list of ini files that are to be included in the quest.  Note: The editor will remove this section and place all data in your quest.ini.  Other files will not be changed.

## Tile<Name>

Information on a tile that is part of the map.  Transitions, extensions, caps and entrances are all tiles.  Note that all tiles are hidden until revealed with an event.

### side

The tile side name to use.  This must match the names from the content packs.

### xposition

The horizontal position in squares of the left most square on the tile (before rotation)

### yposition

The vertical position in squares of the top most square on the tile (before rotation)

### rotation

rotation angle in degrees around the top left corner of the tile.


## Event<Name>

Information on an event that will happen in a dialog box.  This can be triggered from other events or game states.

EventEnd is a special event name, any event starting with this text will cause the quest to end.

### xposition

Optional, if provided will move the camera to the horizontal position in squares.

### yposition

Optional, if provided will move the camera to the vertical position in squares.

### text

The text to be displayed when this event is triggered. "{rnd:hero}" can be used to fill in a random hero name.  If used more than once in the same event the names will match.  If the event is called multiple times the name may change.  "{rnd:<min>:<max>}" can be used to insert a random number from min to max inclusive.  This is generated for every entry, every time the event is called.

If this is empty the event will complete silently without raising a dialog box.

### event

A space separated list of events to call if the dialogue is confirmed or passed (optional).  The first event which is not disabled due to flags will be triggered, the rest will be ignored.

### failevent

Optional setting for pass/fail dialogue. If set the confirm button is replaced with a pass button and a fail button is added.  This is set to a space separated list of events which will trigger on failure.  The first event which is not disabled due to flags will be triggered, the rest will be ignored.

### maxhero

Maximum number of Heroes that can be selected during this event.  Set to 0 to disable selection (default).

### minhero

The minimum number of Heroes required to be selected during this event.

### hero

Optional event name in which Heroes were selected to highlight during this event.  If maxhero is also set this selection can be changed.

### highlight

Can be set to true to trigger a highlight on the target location, defaults to false.

### add

An optional space separated list of names of tokens, tiles and doors.  These will be added to the map.

### remove

An optional space separated list of names of tokens, tiles and doors.  These will be removed from the map.

### trigger

An optional trigger for this event.  Supported triggers are:

EndRound - Called at the end of each round
EndRound1 - Called at the end of round 1 (replace 1 with desired round)
Defeated<MonsterName> - Called when that type of monster is defeated
DefeatedUnique<MonsterName> - Called when that type of monster is defeated or the unique in that group
NoMorale - The party has run out of morale (less than 0)

### confirmtext

Text to use on confirm button, defaults to "Confirm" or "Pass", if used sets color to white.

## failtext

Text to use on fail button, defaults to "Fail", if used sets color to white.

### flags

An optional space separated list of quest flags which must have been set by other events for this event to trigger.

"#monsters" is a special flag that is set when monsters are present and cleared when they are not.

"#2hero" "#3hero" etc are set based on the number of heros.

"#TT" "#MoR" etc are set based on expansions.

### set

An optional space separated list of quest flags to set with this event.

### clear

An optional space separated list of quest flags to clear with this event.

### threat

Amount to change threat by.  If preceded with at '@' character will set the threat level to the specified number.

### randomevents

If set to true will randomly pick a non disabled event to trigger from the appropriate list rather than triggering the first available.

## Token<Name>

Information on a token that exists on the map.  Villages, objectives and search tokens are all tokens.  Note that all tokens are hidden until revealed with an event.  Tokens have all the same data as an event, as well as:

### type

Type of token to display, default is 'TokenSearch'.  Options are from the tiles included in the content packs.

If a token has no nextevents that are not blocked by tags then the confirm button will not be displayed.

## Monster

A monster spawn event.  This has all data from an event as well as the entries below.  And {type} text found in the text body will be changed to the selected monster type name.

### monster

The monster type.  This can be a space separated list, in which case the first that is available will be used (so that expansion monsters can be listed first).

### traits

A space separated list of traits to fetch a random monster by.  If no monster types match then a monster type will be chosen randomly that matches all of the provided traits.  If this is used in combination with specific placement it is recommended to use a size trait (small, medium, huge, massive).

### placement2/placement3/placement4

A space separated list of MPlace sections.  If this is provided for the number of heros playing then the location for the Monster section will not get a marker (the camera will still move there) and instead each of the MPlate monsters will be shown.

### unique

Set to true to flag this monster as unique, which provides special info text and allows the 'defeat unique' option and event trigger.

### uniquetitle

Title to use for the unique monster info text, defaults to "Master {type}".  {type} can also manually to insert the monster type.

### uniquetext

Text to use for the unique monster info.

## MPlace

A section to define an individual monster to be placed.  Default rotation is horizontal.

### xposition

Horizontal position of the top left square (before rotation).

### yposition

Vertical position of the top left square (before rotation).

### rotation

Set to true to make monster vertical (default false).

### master

Set to true to place master rather than minion (default false).

## Door

Information on a door that exists on the map.  Note that all doors are hidden until revealed with an event.

If a token has no nextevents that are not blocked by tags then the confirm button will not be displayed.

Doors have all the same data as an event, as well as:

### rotation

Rotation in degrees of the door (0 Degrees is vertical and the default).

### color

Doors can optionally be set to a color using #RRGGBB hexadecimal notation or by standard html color names.  Default is white.

### text

This is common with event, however doors have a default text of "You can open this door with an "Open Door" action.".

## UniqueMonster

### base

This is the monster type to use for all information not provided in the quest

### image

Path to image to use for the monster

### name

Display name for the monster

### info

Text to display for monster info.

### activation

A space separated list of monster activations, can include standard and custom activations

## Activation

### ability

Ability text for this activation.

### minion

Minion actions for this activation.

### master

Master actions for this activation.

### minionfirst

If set to true minions will always activate first.

### masterfirst

If set to true masters will always activate first.