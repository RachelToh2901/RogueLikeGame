# Design o' Souls – Java Roguelike

A turn-based, text-based **roguelike game** played in the terminal. It was built in Java for the Monash **FIT2099 Object-Oriented Design and Implementation** unit (Semester 2, 2021) on top of the unit's game engine. You play the **Unkindled** (`@`): explore two maps, fight Skeletons, Undead and two Lords of Cinder, collect souls, and spend them at the Vendor on weapons and items.

![Gameplay in the terminal](docs/screenshots/gameplay.png)

---

## 1. What it does

Each turn the game prints the map as ASCII characters. You then choose one action from a numbered/lettered menu.

### Features

- **Two maps:** *Profane Capital*, the starting map, and *Anor Londo*. Step on a **Fog Door** (`=`) to travel between them.
- **Enemies with AI:** enemies wander until you come close, then follow and attack (`WanderBehaviour`, `FollowBehaviour`). Yhorm switches to an enraged *Ember Form* when his HP falls below half.
  - **Skeleton** (`S`) and **Undead** (`U`, spawned from **Cemeteries** `C`)
  - **Yhorm the Giant** (`Y`), a Lord of Cinder with Yhorm's Giant Machete
  - **Aldrich the Devourer** (`A`), a Lord of Cinder with the Darkmoon Longbow (ranged attack)
- **Souls economy:** defeating enemies gives you souls. If you die, you drop a **Token of Souls** (`$`) that you can go back and retrieve.
- **Bonfires** (`B`): rest to heal and **reset the world** (enemies respawn), light new bonfires, and teleport between them.
- **Estus Flask:** heals you. It has 3 charges, which refill when you rest.
- **Weapons with active skills:**
  - Broadsword (`1`)
  - Giant Axe (`T`) with *Spin Attack*
  - Storm Ruler (`7`) with *Charge* and *Wind Slash*
- **Vendor** (`F`) shop:

  | Item | Price (souls) |
  |---|---|
  | Broadsword | 500 |
  | Giant Axe | 1000 |
  | +25 max HP | 200 |
  | **C4 Bomb** *(creative-mode feature)* | 200 |
  | **Invisible Cloak** *(creative-mode feature)* | 500 |

- **Creative-mode features** (Assignment 3):
  - **C4 Bomb:** drop it on Dirt. It explodes after 2 turns, deals 50 damage to everything nearby (including you) and stuns survivors for a turn.
  - **Invisibility Cloak:** makes you invisible, so enemies stop attacking and go back to wandering.

### Example turn

```text
..................................###___###...................+++...............
..................................#_______#......................+++............
...........++.....................#__F@___#.......................+.............
.........+++......................#_______#........................++...........
............+++...................####_####........S.................+..........
Unkindled(10000/10000), holding BroadSword, 0 Souls
a: Unkindled (Player) drinks Estus Flask(3/3)
8: Unkindled (Player) moves North
6: Unkindled (Player) moves East
2: Unkindled (Player) moves South
4: Unkindled (Player) moves West
5: Unkindled (Player) does nothing
b: Rest at Firelink Shrine bonfire
c: Unkindled (Player) purchase BroadSword with 500 souls
d: Unkindled (Player) purchase Giant Axe with 1000 souls
e: Unkindled (Player) buys max HP modifier (+25HP): 200
f: Unkindled (Player) purchase C4 Bomb with 200 souls
g: Unkindled (Player) purchase Invisible Cloak with 200 souls
```

Type the key next to an action and press **Enter**. Movement uses the **number-pad layout**:

```
7 8 9
4 5 6      5 = do nothing
1 2 3
```

### Map legend

| Symbol | Meaning | Symbol | Meaning |
|---|---|---|---|
| `@` | You (Unkindled) | `.` | Dirt |
| `S` | Skeleton | `_` | Floor |
| `U` | Undead | `#` | Wall |
| `Y` | Yhorm the Giant | `+` | Valley (instant death!) |
| `A` | Aldrich the Devourer | `C` | Cemetery (spawns Undead) |
| `F` | Vendor | `B` | Bonfire |
| `1` | Broadsword | `=` | Fog Door (travel between maps) |
| `T` | Giant Axe | `x` | Bombed ground (C4 dropped here) |
| `7` | Storm Ruler | `v` | Burning ground (around a C4 blast) |
| `L` | Yhorm's Giant Machete / Cinders of a Lord | `X` | C4 Bomb |
| `D` | Darkmoon Longbow | `$` | Token of Souls |
| `E` | Estus Flask | `?` | Invisible Cloak |

---

## 2. Project structure

```
RogueLikeGame/
├── src/
│   ├── edu/monash/fit2099/
│   │   ├── engine/            # Game engine supplied by FIT2099 (World, GameMap, Actor, Action, Item, Ground, Display, Menu ...)
│   │   └── demo/              # Engine demo games (Conway's Life, Mars) – not part of this game
│   └── game/
│       ├── Application.java   # Entry point – builds the world, both maps and the player, then runs the game loop
│       ├── Player.java        # The Unkindled: HP, souls, inventory, menu display
│       ├── BonFireManager.java, ResetManager.java, CleanBattleField.java, NameGenerator.java
│       ├── actions/           # AttackAction, RangeAttackAction, DrinkEstusFlaskAction, ResetAction, TeleportToBonfireAction, InvisibleAction ...
│       ├── activeskills/      # Weapon skills: SpinAttackAction, ChargeAction, WindSlashAction
│       ├── behaviors/         # Enemy AI: WanderBehaviour, FollowBehaviour, EnragedBossFollowBehavior
│       ├── enemies/           # Enemies (abstract), Skeleton, Undead, LordOfCinder (Yhorm), AldrichTheDevourer
│       ├── enums/             # Status and Abilities capabilities (e.g. STUNNED, INVISIBLE)
│       ├── grounds/           # Dirt, Floor, Wall, Valley, Cemetery, Bonfire, FogDoor, Vendor, BombedGround, BurningGround
│       ├── interfaces/        # Behaviour, Resettable, Soul
│       ├── items/             # EstusFlask, TokenOfSouls, CindersOfALord, C4Bomb, InvisibleCloak ...
│       ├── shopactions/       # PurchaseAction (abstract) and its Purchase* subclasses for the Vendor
│       ├── weapons/           # MeleeWeapon, BroadSword, GiantAxe, StormRuler, YhormsGiantMachete, DarkmoonLongBow
│       └── worldmap/          # ProfaneCapital, AnorLondo, Worldmap, MapsManager (map layouts and fog doors)
├── docs/                      # Assignment 1 design: class diagrams, sequence diagrams, design rationale
├── assignment 2 design docs/  # Assignment 2 class & sequence diagrams and design rationale
├── assignment 3 design docs/  # Assignment 3 (creative mode) class & sequence diagrams and design rationale
├── out/                       # IntelliJ compiled output (can be regenerated)
├── .idea/, project.iml        # IntelliJ IDEA project files
└── README.md
```

### Design diagrams

Overall class diagram of the game package (Assignment 1):

![Game class diagram](docs/class%20diagram%20-%20game.png)

Assignment 3 class diagrams for the new features, e.g. items and shop actions:

| Items | Shop actions |
|---|---|
| ![Item package](assignment%203%20design%20docs/Class%20Diagrams/item%20Package.png) | ![Shop actions package](assignment%203%20design%20docs/Class%20Diagrams/shopActions%20Package.png) |

More class and sequence diagrams, plus the design rationale PDFs, are in `docs/`, `assignment 2 design docs/` and `assignment 3 design docs/`.

---

## 3. Setup and usage

### Requirements

- **Java JDK 11 or newer** (`java -version` to check)
- Optional: **IntelliJ IDEA**. The repo is already an IntelliJ project.

### Option A – IntelliJ IDEA

1. **File → Open…** and select the `RogueLikeGame` folder.
2. If asked, set the Project SDK to your installed JDK (**File → Project Structure → Project**).
3. Open `src/game/Application.java` and click the green ▶ next to `main`.
4. Play in the **Run** console at the bottom.

### Option B – Command line

```bash
git clone https://github.com/RachelToh2901/RogueLikeGame.git
cd RogueLikeGame

# compile every source file into ./build
javac -d build $(find src -name "*.java")

# run
java -cp build game.Application
```

On Windows PowerShell, compile with:

```powershell
javac -d build (Get-ChildItem -Recurse -Filter *.java src).FullName
java -cp build game.Application
```

### How to play

1. The map and your status (`Unkindled(HP/maxHP), holding <weapon>, <n> Souls`) are printed every turn.
2. Pick an action from the menu by typing its key and pressing **Enter**.
3. Kill enemies to earn souls, and spend them at the **Vendor** (`F`) next to the starting bonfire.
4. Rest at a **Bonfire** to refill your Estus Flask. Watch out: resting also respawns the enemies.
5. Defeat **Yhorm the Giant**. The **Storm Ruler** (`7`) lies next to him, and its *Wind Slash* skill is designed for fighting Lords of Cinder. Then go through the **Fog Door** to Anor Londo and defeat **Aldrich the Devourer**.
6. Avoid **Valleys** (`+`). Stepping in one kills you instantly.

> **Note:** `Player.java` currently starts the player with **10,000 HP**, which looks like a testing value. To play with the normal 100 HP set in `Application.java`, change `super(name, displayChar, 10000);` to `super(name, displayChar, hitPoints);` in `Player.java`.

---

## Assignment notes

The rest of this README is the original FIT2099 assignment write-up. It explains how the creative-mode requirements were met.

#### Requirements Implemented for Creative Mode

### Requirement 4: C4 Bomb

Souls can be traded by the Player to buy a new item called C4 Bomb through the Vendor. 
The price of the C4 Bomb will be 200 souls. The player can place the bomb anywhere on 
the map(as long as the Player can enter that area), but the bomb will only activate if
it is dropped on Dirt ground, otherwise it will just deactivate (do nothing). 

Once the Player drops the bomb, it will take 2 turns before the bomb explodes and causes
damage to actors that are in the surrounding area, including the player himself. The 
damage caused by the bomb will be 50 hit points. If an actor is still conscious after 
receiving damage, he will be stunned for a turn.

The bomb can only be activated once, then it will be removed from the map after it has been used.



|                     Requirements                           |   Features (HOW)/ Your Approach / Your Answer   |
| ---------------------------------------------------------- | ----------------------------------------------- |
| Must use at least two (2) classes from the engine package. |   Classes like Location and Exit from the engine package are being used for this requirement. (there are more classes from engine package being used) |
| Must use/re-use at least one (1) existing feature          |   The C4 bomb can be purchased from the Vendor which we have implemented in assignment 2                                             | 
| Must use existing or create new abstraction/interfaces     |   Purchase of this C4Bomb will be done using PurchaseC4BombAction which extends from the PurchaseAction class which is an abstract class |
| Must use existing or create new capabilities.              |   We have made use of the STUNNED capability.When an actor receives damage by stepping on the bombed ground and he is still conscious, this actor will be added a capability of  STUNNED status. |
| Must explain why it adheres to the SOLID principles.       |   We have created a new class for the C4 bomb. This abides by the Single Responsibility principle as the class has only one responsibility. This one class contains all the functionality needed to support that responsibility. We have also created a PurchaseC4BombAction class which extends the PurchaseAction class so that the Player can purchase the bomb through the Vendor. This abides by Liskov Substitution Principle as the PurchaseC4BombAction inherits its functions and abilities from its parent class                                            |  


### Requirement 5:  Invisibility

Souls can be traded by the Player to buy a new item called invisibility cloak which makes the Player invisible 
to enemies. The price of the invisibility cloak will be 500 Souls. The Player can equip the cloak anytime. If the 
invisible cloak is used, the player will be invisible in the map, enemies will stop attacking the player if they are 
already attacking, and continue their wandering behaviour. If no enemy is attacking player, enemies will ignore the 
presence of the player even if player is nearby.



||                     Requirements                           |   Features (HOW)/ Your Approach / Your Answer   |
| ---------------------------------------------------------- | ----------------------------------------------- |
| Must use at least two (2) classes from the engine package. |  We have created 3 new classes- InvisibleCloak, InvisibleAction and PurchaseInvisibleCloak. The Invisible cloak extends the Item class and the InvisibleAction extends the Action class                                              |
| Must use/re-use at least one (1) existing feature          |  The invisible cloak can be purchased from the Vendor which we have implemented in assignment 2                                              | 
| Must use existing or create new abstraction/interfaces     |  Purchase of this C4Bomb will be done using PurchaseC4BombAction which extends from the PurchaseAction class which is an abstract class.                                              |  
| Must use existing or create new capabilities.              |  We have created a new capability called INVISIBLE. When the player executes InvisibleAction, this INVISIBLE status will be added to the player as a new capability.                                               |
| Must explain why it adheres to the SOLID principles.       |  We have created a new class for the invisible cloak, this abides by the single responsibility principle as the class has only one responsibility. This one class contains all the functionality needed to support that responsibility. We have also created a PurchaseInvisibleCloak class which extends the PurchaseAction class so that the Player can purchase the Invisible Cloak through the Vendor. This abides by Liskov Substitution Principle as the PurchaseInvisibleCloak class inherits its functions and abilities from its parent class
|
