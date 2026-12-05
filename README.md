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

This game was built over three FIT2099 assignments by a team of three: **Rachel (Toh Xiao Ying)**, **Stanley Ng** and **Deeksha**. This section summarises what each assignment asked for and how the team designed it. The full write-ups are the design rationale PDFs in the design-doc folders.

| Assignment | Goal | Design documents |
|---|---|---|
| **1** | Design only: UML class diagrams, sequence diagrams and a design rationale for the base game | [`docs/`](docs) ([Design Rationale](docs/DESIGN%20RATIONALE.pdf), [Work Breakdown Agreement](docs/Work_Breakdown_Agreement.txt)) |
| **2** | Implement the base game: player, Estus Flask, bonfire, souls, enemies, terrains, soft reset, weapons, vendor | [`assignment 2 design docs/`](assignment%202%20design%20docs) ([Design Rationale](assignment%202%20design%20docs/Assignment%202%20Design%20Rationale.pdf)) |
| **3** | Extend the game: a second map, an upgraded bonfire, a second boss, plus two **creative-mode** features the team designed (C4 Bomb and Invisibility) | [`assignment 3 design docs/`](assignment%203%20design%20docs) ([Design Rationale](assignment%203%20design%20docs/Assignment%203%20Design%20Rationale-4.pdf)) |

Throughout, the design aimed to make the game easy to extend. It does this with inheritance from the engine's classes (`Actor`, `Item`, `Ground`, `Action`), shared abstract classes (`Enemies`, `MeleeWeapon`, `PurchaseAction`, `Worldmap`), and the SOLID and DRY principles.

### Assignment 2 – Base game

#### Requirement 1: Player and Estus Flask
- The player's HP is printed every turn from `Player.playTurn()` with the engine's `Display`. No new health system was needed (DRY).
- `EstusFlask` extends `Item`. The player starts with it, and it can't be dropped because `getDropAction()` returns `null`. It has **3 charges**, and its menu description shows the charges left.
- `DrinkEstusFlaskAction` extends `Action` and heals the player by **40% of max HP**, using one charge (Single Responsibility).

#### Requirement 2: Bonfire
- `Bonfire` extends `Ground` rather than `Actor`, because a bonfire doesn't need HP or the ability to be hurt. It is placed on the map as `B`.
- `canActorEnter()` only lets actors with the `REST` ability enter, so enemies can't. A general `Bonfire` class, instead of a hard-coded *Firelink Shrine*, makes it easy to add more bonfires (which Assignment 3 does).

#### Requirement 3: Souls
- `Player` and `Enemies` implement the `Soul` interface (`addSouls`, `subtractSouls`, `transferSouls`).
- Each enemy carries a soul reward. When it dies, `die()` calls `transferSouls()` to give the reward to the player. Rewards: Undead **50**, Skeleton **250**, Lords of Cinder **5000**.

#### Requirement 4: Enemies
- An abstract `Enemies` class extends `Actor` and implements `Resettable` and `Soul`. It holds the behaviour list, initial location and soul reward, so a new enemy only needs a small subclass (Open/Closed).
- Enemies **wander** (`WanderBehaviour`) until the player comes close. Then they **follow and attack** (`FollowBehaviour`), and sometimes use their weapon's active skill.
- **Undead** (`U`, 50 HP): spawned by Cemeteries. Each turn it has a **10% chance to die instantly** (`DieByChanceAction`). Attacks with an intrinsic weapon that deals 20 damage.
- **Skeleton** (`S`, 100 HP): randomly holds a Broadsword or a Giant Axe, and has a **50% chance to revive** the first time it dies.
- **Yhorm the Giant** (`Y`, `LordOfCinder`, 500 HP): below **50% HP** he enters **Ember Form**. His machete's hit rate goes up by 30, and he switches to `EnragedBossFollowBehavior`, which extends `FollowBehaviour`. That behaviour sets the dirt around him on fire as `BurningGround` (`v`). Burning ground lasts 3 turns and deals **25 damage** to anyone other than Yhorm standing on it. When he dies he drops **Cinders of a Lord**.

#### Requirement 5: Terrains – Valley and Cemetery
- `Cemetery` (`C`) extends `Ground`. In `tick()` it has a **25% chance** each turn to spawn an Undead on nearby Dirt.
- `Valley` (`+`) extends `Ground`. Stepping on it kills the player, which triggers the soft reset (Requirement 6).

#### Requirement 6: Soft reset and dying
- `Player` implements `Resettable`. `ResetAction` goes through the `ResetManager` singleton, so resetting is in one place and can't happen by accident (encapsulation).
- **Resting at a bonfire** restores HP, refills the Estus Flask to 3 charges, and resets the enemies.
- **Dying** drops a **Token of Souls** (`$`) holding your souls where you died. You can pick it up later with `RetrieveSoulAction`. Then the same reset runs and you go back to the bonfire. The same `ResetAction` handles both cases (DRY).

#### Requirement 7: Weapons
All weapons extend `MeleeWeapon`, so new weapons are easy to add (Open/Closed). Active skills extend the engine's `WeaponAction`.

| Weapon | Holder / source | Special |
|---|---|---|
| Broadsword (`1`) | Vendor, Skeletons | 20% chance to deal double damage |
| Giant Axe (`T`) | Vendor, Skeletons | Active skill **Spin Attack** (`SpinAttackAction`): hits every adjacent actor for half the weapon's damage |
| Storm Ruler (`7`) | Lies next to Yhorm | **Charge** (`ChargeAction`) builds up charges. **Wind Slash** (`WindSlashAction`) deals double damage to an adjacent Lord of Cinder and stuns him |
| Yhorm's Giant Machete (`L`) | Yhorm | Hit rate +30 in Ember Form |

#### Requirement 8: Vendor
- `Vendor` (`F`) extends `Ground` and stands next to the starting bonfire.
- Purchases are actions. `PurchaseWeaponAction` swaps the player's weapon for the bought one, and `PurchaseBroadswordAction`, `PurchaseGiantAxeAction` and `PurchaseStatAction` (+25 max HP) build on it. Each checks the player has enough souls and shows a message if not. In Assignment 3 this became the abstract `PurchaseAction` base class, so new shop items (C4 Bomb, Invisible Cloak) only need a small subclass.

### Assignment 3 – Extending the game

#### Requirement 1: New map and Fog Door
- An abstract `Worldmap` class defines what every map provides: `spawnEnemies()`, `spawnFogDoor()`, `spawnBonfire()`, `getGameMap()` and `getFogDoorLocation()`. **`ProfaneCapital`** (the starting map: player, Skeletons, Yhorm and the Storm Ruler) and **`AnorLondo`** (Aldrich the Devourer) extend it, each with its own ASCII layout.
- `MapsManager` keeps a `HashMap<String, Worldmap>` of all maps. Its `spawnFogDoor()` places a **Fog Door** (`=`) on every map, and stepping through one moves the player to the other map. Passing the manager into the maps (dependency injection) keeps `Application.main` short and makes a third map easy to add.

#### Requirement 2: Updated Bonfire
- Each map now has its own bonfire, and a bonfire must be **lit** (`LitBonfireAction`) before you can use it.
- `BonFireManager` keeps a `HashMap` of every registered bonfire and remembers the **last bonfire the player interacted with**.
- At a lit bonfire you can **rest** (`ResetAction`) or **teleport** to any other lit bonfire (`TeleportToBonfireAction`, which extends `MoveActorAction`).
- When you die you respawn at the **last bonfire you lit or teleported to**, not always at Firelink Shrine.

#### Requirement 3: Aldrich the Devourer (second Lord of Cinder)
- `AldrichTheDevourer` (`A`, 350 HP, 5000 souls) extends `Enemies`. It reuses the follow/wander logic and resets to its starting location when the world resets.
- It holds the **Darkmoon Longbow** (`D`), a long-ranged weapon that has a 15% chance to deal double damage and can't be dropped.
- `RangeAttackAction` lets Aldrich shoot the player from a distance (within a 3×3 range). It checks the ground in between with `blocksThrownObjects()`, so walls block arrows.

#### Requirement 4: C4 Bomb (creative mode)

Souls can be traded by the Player to buy a new item called C4 Bomb through the Vendor. The price of the C4 Bomb will be 200 souls. The player can place the bomb anywhere on the map (as long as the Player can enter that area), but the bomb will only activate if it is dropped on Dirt ground, otherwise it will just deactivate (do nothing).

Once the Player drops the bomb, it will take 2 turns before the bomb explodes and causes damage to actors that are in the surrounding area, including the player himself. The damage caused by the bomb will be 50 hit points. If an actor is still conscious after receiving damage, he will be stunned for a turn.

The bomb can only be activated once, then it will be removed from the map after it has been used.

**How it works**
- `C4Bomb` (`X`) extends `Item`. It can't be picked up again once dropped (`getPickUpAction()` returns `null`). Its `tick()` deactivates it straight away if it isn't on Dirt. After 2 turns it turns its own square and the Dirt around it into `BombedGround` (`x`), then removes itself.
- `BombedGround` extends `Ground`. Any actor on it takes **50 damage**, and survivors get the **`STUNNED`** status. After a few turns it turns back into Dirt.
- `CleanBattleField` removes any actor killed by the blast. For an enemy, that means giving its souls to the player; for the player, it triggers the normal death reset.
- `PurchaseC4BombAction` extends `PurchaseAction` so the bomb can be bought from the Vendor.

| Requirements | Features (HOW) / Our approach |
|---|---|
| Must use at least two (2) classes from the engine package. | `Item`, `Ground`, `Location`, `Exit`, `GameMap` and `Display` from the engine are used. |
| Must use/re-use at least one (1) existing feature. | The C4 Bomb is bought from the **Vendor** implemented in Assignment 2, and reuses the **souls** system and the **death/reset** logic. |
| Must use existing or create new abstraction/interfaces. | `PurchaseC4BombAction` extends the abstract `PurchaseAction`. `C4Bomb` extends the abstract engine class `Item`, and `BombedGround` extends the abstract `Ground`. |
| Must use existing or create new capabilities. | The **`STUNNED`** status: an actor that survives the blast is given `STUNNED` and loses its next turn. |
| Must explain why it adheres to the SOLID principles. | **Single Responsibility:** `C4Bomb` only handles the countdown, `BombedGround` only handles damage and stun, `CleanBattleField` only handles removing dead actors, and `PurchaseC4BombAction` only handles the purchase. **Liskov Substitution:** `PurchaseC4BombAction`, `C4Bomb` and `BombedGround` can be used anywhere their parent classes (`PurchaseAction`, `Item`, `Ground`) are expected. **Open/Closed:** the feature is added through new subclasses without changing the Vendor or engine code. |

#### Requirement 5: Invisibility (creative mode)

Souls can be traded by the Player to buy a new item called Invisible Cloak which makes the Player invisible to enemies. The price of the Invisible Cloak is 500 souls. The Player can use the cloak at any time. While the cloak is in use, the player is invisible on the map. Enemies stop attacking the player if they already were, and go back to wandering. If no enemy is attacking the player, enemies ignore the player even when nearby. The invisibility lasts **3 turns**, after which the cloak can be used again.

**How it works**
- `InvisibleCloak` (`?`) extends `Item`. It offers `InvisibleAction` as an allowable action. Its `tick()` counts the turns while the cloak is in use, and after 3 turns it removes the `INVISIBLE` status and resets.
- `InvisibleAction` extends `Action`. It gives the player the new **`INVISIBLE`** status and marks the cloak as in use.
- Enemies check for `INVISIBLE` before following or attacking, so they ignore an invisible player.
- `PurchaseInvisibleCloak` extends `PurchaseAction` so the cloak can be bought from the Vendor.

| Requirements | Features (HOW) / Our approach |
|---|---|
| Must use at least two (2) classes from the engine package. | Three new classes build on the engine: `InvisibleCloak` extends `Item`, `InvisibleAction` extends `Action`, and `PurchaseInvisibleCloak` builds on the engine's `Action` through `PurchaseAction`. `Actor` and `Location` are also used. |
| Must use/re-use at least one (1) existing feature. | The cloak is bought from the **Vendor** implemented in Assignment 2 with **souls**, and enemies fall back to their existing **`WanderBehaviour`**. |
| Must use existing or create new abstraction/interfaces. | `PurchaseInvisibleCloak` extends the abstract `PurchaseAction`. `InvisibleCloak` extends the abstract engine class `Item`, and `InvisibleAction` extends the abstract `Action`. |
| Must use existing or create new capabilities. | A new capability, **`INVISIBLE`** (in `enums/Status`), is added to the player when `InvisibleAction` runs and removed after 3 turns. |
| Must explain why it adheres to the SOLID principles. | **Single Responsibility:** `InvisibleCloak` only tracks how long the effect lasts, `InvisibleAction` only applies it, and `PurchaseInvisibleCloak` only handles the purchase. **Liskov Substitution:** `PurchaseInvisibleCloak`, `InvisibleCloak` and `InvisibleAction` can be used anywhere their parent classes are expected. **Open/Closed:** invisibility is added through a new capability and new subclasses, without rewriting the enemy classes' structure. |
