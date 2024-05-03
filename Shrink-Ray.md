![ShrinkRay.png](https://github.com/MehimoNemo/LethalCompanyShrinkRay/blob/main/Wiki/Images/ShrinkRay.png)
## Description
A powerful, futuristic gun that offers the ability to modify the size of other players, objects and creatures! The company provides this tool for a tremendous price, that only the best assets can afford!

The store price can be modified by the `General` ShrinkRayCost config option.

## Targeting
[Preview from gyazo](https://i.gyazo.com/bba89dc02f70063a6a690a24a28dcdc9.gif)

When hovering over a target, a red circle appears around it. This circle will stay during the resizing process and while keeping the focus on the target. The config allows to disable the circle for better performance through to option
- `General` ShrinkRayTargetHighlighting

Targets are by default players, items (except those that are created through enemy events) and enemies. The config allows to disable item & enemy targeting, by setting the options
- `Sizing` ItemSizeChangeStep
- `Sizing` EnemySizeChangeStep
to 0.