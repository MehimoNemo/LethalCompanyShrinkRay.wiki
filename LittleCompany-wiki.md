# Welcome to the LittleCompany wiki!
An all-in-one mod for anything size-related in the game. The mod can be found on [Thunderstore](https://thunderstore.io/c/lethal-company/p/Toybox/LittleCompany/).

This wiki contains the following content:
- Shrink Ray
  - Description
  - Targeting
- Potions
  - Description
  - Types
  - Configuration
- Modifications
  - Players
  - Items
  - Enemies
    - Events
      - Death shrinking (list any)
    - Behaviours when smaller (list any)
    - Behaviours when larger (list any)

# Shrink Ray
![ShrinkRay.png](https://github.com/MehimoNemo/LethalCompanyShrinkRay/blob/main/Wiki/Images/ShrinkRay.png)
## Description
A powerful, futuristic gun that offers the ability to modify the size of other players, objects and creatures! The company provides this tool for a tremendous price, that only the best assets can afford!

## Targeting
[Preview from gyazo](https://i.gyazo.com/bba89dc02f70063a6a690a24a28dcdc9.gif)

When hovering over a target, a red circle appears around it. This circle will stay during the resizing process and while keeping the focus on the target. The config allows to disable the circle for better performance through to option
- [General] ShrinkRayTargetHighlighting

Targets are by default players, items (except those that are created through enemy events) and enemies. The config allows to disable item & enemy targeting, by setting the options
- [Sizing] ItemSizeChangeStep
- [Sizing] EnemySizeChangeStep
to 0.


# Potions
Small glasses that contain liquid from an unknown source. Drinking it modifies the size of the consumer.
This item is mainly aimed for Singleplayer games, while also giving players a cheaper way in early gameplay to modify their own size.

Potions have a configurable value. Once consumed they become an "Empty Glass" item with a fixed value of 5.

Their spawn rate aswell as their size price can be fully configured.


# Modifications
There are currently two modifications coming with this mod: Shrinking & Enlarging. 
Their effect varies and depends on the target. 
The following insane objects can be modified: 

## Player
Shrinking a player affects their speed and jump height in a position way. On the other side shrunken players are heavier affected by the weight of held items, slowing them down quicker than normal sized players.

Enlarging a player is purely visual in the current version. Effects will be added later, likely being the opposite of the shrunken ones.

Additionally, any players that are smaller than yourself **can be grabbed** and thrown! The larger the size difference between holder and grabbed player, the further the player can be thrown.

Shrunken players are unable to open the storage cabin doors, as they're too heavy.

## Items
Scaling items affects their weight and scrap. Enlarging them increases weight and value, while shrinking does the opposite. 

The effects for enlarging them get applied over time, as an attempt to minimize the strategy of enlarging them in front of the sell counter. A wireframe effect will show the expected outcome.

_This feature can be disabled by setting [Sizing] ItemSizeStepChange to 0._

## Enemies
The effects of scaling enemies vary and depend on their species. There are three possible effects taking place: 
- Behaviour when smaller than the player
- Behaviour when larger than the player
- Shrunken to death

The following list contains a description of each enemy among with their effects. 

### BaboonHawk
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### Bees
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: A lightning strike will happen at death location.

### Bees (Harmless)
Nothing, they're harmless.

### Bracken
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: A dark orb will spawn and steadily increase in size, damaging everything inside of it.

### Butler
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: Spawns 3 butler bees to deal with.

### ButlerBees
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### Centipede ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### Coilhead ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: Teleports in front of another player and increases its size back to the one it had when the death shrink was triggered.

### EyelessDog ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### ForestGiant ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### GhostGirl ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### HoarderBug ###
- **Smaller**: WIP
- **Larger**: Able to grab the player and treat them as an item. Likelyness of a bug going for players can be set using the config option [Enemies] HoardingBugBehaviour.
- **Shrunken to death**: WIP

### Jester ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### ManticoilBird ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### Masked ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### Nutcracker ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### Puffer ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP

### Robot ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: Spawns a burning toy robot that deals massive periodical damage while being held. Soul-binds the player initiating the death-shrink to it and deals small damage once a bound player moves too far away. Soul-binds any player that holds it till round end.

### Slime ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: Spawns 5 smaller slimes with increased speed. Those can be shrunken to death without any drawbacks.

### Spider ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: Fills the area around the death location with spider webs.

### Thumper ###
- **Smaller**: WIP
- **Larger**: Up to the config option [Enemies] ThumperBehaviour, the thumper can kill the player with one bite, or send them flying in the direction it is looking.
- **Shrunken to death**: Creates a resistant quicksand at death location.

### Worm ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: Spawns a gold bar item at death location, while mirroring direction and scaling and flying back to its emerge point. Additionally spawns another worm near the player.

### TulipSnake ###
- **Smaller**: WIP
- **Larger**: WIP
- **Shrunken to death**: WIP