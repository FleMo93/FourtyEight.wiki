Values in Document are subject to futher Balance, but are still important.


# Game Design Document FourtyEight

## 1.Loop:
Player tries to survive vs Hordes of enemies by building Towers and Walls.
Player has HP, when it reaches 0, the game ends.

## 2.Feature:
Enemy waves come from the Left.
Tilebased Terrain with Mountain-Diging to the right.

## 3.Player:
- 100HP.
- 1 Weapon ( Photon Tool) that is used for Mining (destroying Tiles) and last defence (vs weak enemies) 5 dmg per attack (or mine, while mine is == attack).
- moves with WASD or Arrowkeys.
- no Inventory
- Projectile collision can be handled throu Trigger (no need for Rigidbody3d)

## 4.Terrain:
size 128x32x2 (bottom layer is not minable, top layer Mountain layer is minable)
Tilebased 
Hills and Mountains not passable
Height is Hardlimit, Left is hardlimit, right is Hardlimit for now, can be infinite later
Greengrass , left some hills and a move open are
middle has surroundings of Mountain/Blackborder 
right is infinite Mountain
+ some Random stones are laying around as semi-Starter resources.
Some Parts in the mountain leave a marked ground, this can be used to extract exotic minerals (iron, crystals etc).

## 4.1 Mountain:
Mountain is minable, 
has special Material tiles, those give bonus on Mining AND leave a special Tile for Extrators

## 5.Buildings:
Player makes buildings to help him survive a little longer.
Buildings will be placed instantly.
Buildings serve as BLOCKER of pathing, are "undefined" in height (infinite) x,y up to 4,2 

## 5.1 Towers:
### 5.1.1 Tower_Lazer:
Costs 5 metal
Stationary Defence, shoots lazers
best for beginning, weak later on

### 5.1.2 Tower_Bomb:
costs 10 metal
Stationary, shoots AOE dmging things

## 5.2 Walls:
prevents enemies from Pathing, if they cant find a way "close by" the will attack the wall instead (close means about 5 tiles)

## 5.3 Gates:
Like Walls but player can walk freely thou it 

## 5.4 Extractors:
Placable only on special Map Tiles (findable in Tileset[x,y,0])
Give periodic (10 full sec) income 
size 1x1

## 6. Enemies:
### 6.1 hovering Box:
Tries to reach the player to deal damage, is meele
15 hp (3 hit from player) 
Deals 10 dmg

### 6.2 moving lightPost.
Tries to reach player to deal damage, is ranged
10hp
deals 5 dmg

## 5. User Interface
The user interface is there to ensure the interface from the player to the game.
### 5.1 Main menue
In the main menu, the player can make rough game settings, start the game or quit. The main menu offers the following navigation options:
* Start Game
* Options
* Quit Game
### 5.2 Ingame Interface

Resourcen / Leben / Baumenü / Hauptmenü / Infoboxes of Objectes klicked
