# Fortress
A simple [ASCII](http://www.ascii-codes.com/) [Roguelike](https://en.wikipedia.org/wiki/Roguelike) using [OpenGL](https://www.opengl.org/), [GLUT](https://www.opengl.org/resources/libraries/glut/) and [SOIL](www.lonesock.net/soil.htm).

## Features
### Gameplay
* An adventurer that can move
* Orcs that move randomly around
* Orcs move towards you when close by
* Kill Orcs with a single blow
* Take ten Orc hits before you die
* Procedurally generated rooms
* Has a splash screen
* Descriptions of entities
* You can lose!
* Support for [Dwarf Fortress](http://bay12games.com/dwarves) [tilesets](http://dwarffortresswiki.org/Tileset_repository)

### Technical
* [Unit test](https://code.google.com/p/googletest/) coverage of around 85%
* Uses a [Component Based Entity Model](https://en.wikipedia.org/wiki/Entity_component_system)

## Upcoming Features
* Equipment
    * Gone are the days that you one-hit Orcs with your bare hands
    * Equippable Weapons, armour, rings, etc which drop upon death and can be inspected
    * See them in a new Equipment Window for details of what they do
    * Use your weapons to slay your foes or defend their blows
* Basic FOV
    * So you can only see around you in a 3 tile radius, but it's better than specs
    * You can't see what you haven't visited, clairvoyance is gone...

## Planned Features
* Loading/Saving
    * In the middle of a game, but your train is arriving? Save it! Then reload it! Without issues!
* Editable Pre-fabs
    * Orcs are no longer hard-coded
    * Quickly generate new monsters
    * Create new weapons, armour, shields, etc 