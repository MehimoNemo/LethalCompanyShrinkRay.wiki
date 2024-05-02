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