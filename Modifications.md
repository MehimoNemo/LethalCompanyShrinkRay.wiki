There are currently two modifications coming with this mod: Shrinking & Enlarging. 
Their effects vary and depend on the target. 
The following ingame objects can be modified: 

## Player
Shrinking a player affects their speed and jump height in a position way. On the other side shrunken players are heavier affected by the weight of held items, slowing them down quicker than normal sized players. The voice of smaller players is high-pitched (like chipmunks), while players larger than you have a darker voice.

All effects can be adjusted by the config options
- `Shrunken` MovementSpeedMultiplier
- `Shrunken` JumpHeightMultiplier
- `Shrunken` WeightMultiplier
- `Shrunken` PitchDistortionIntensity

Enlarging a player is purely visual in the current version. Effects will be added later, likely being the opposite of the shrunken ones.

Additionally, any players that are smaller than yourself **can be grabbed**, thrown and sold to the company! The larger the size difference between holder and grabbed player, the further the player can be thrown.

Throwing can be disabled by setting the config option `Interactions` ThrowablePlayers to false.
Selling can be disabled by setting the config option `Interactions` SellablePlayers to false.

Shrunken players are unable to open the storage cabin doors, as they're too heavy. Set `Shrunken` CantOpenStorageCloset to false in the config, to disable this feature.

With `Interactions` JumpOnShrunkenPlayers enabled, larger players cause a Goomba-like animation when jumping on smaller players.

Another major feature for players below normal size is the ability to **use vents** to travel between them!

## Items
Scaling items affects their weight and scrap. Enlarging them increases weight and value, while shrinking does the opposite. 

The effects for enlarging them get applied over time, as an attempt to minimize the strategy of enlarging them in front of the sell counter. A wireframe effect will show the expected outcome.

_This feature can be disabled by setting `Sizing` ItemSizeStepChange to 0._

## Enemies
The effects of scaling enemies vary and depend on their species. There are three possible effects taking place: 
- Behaviour when smaller than the player
- Behaviour when larger than the player
- Shrunken to death

The following list contains a description of each enemy among with their effects. 

_Enemy scaling using the shrink ray can be disabled by setting `Sizing` EnemySizeStepChange to 0._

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