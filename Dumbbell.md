The dumbbell is the secondary murder weapon in the scene. Alex can only be killed with the dumbbell when the [knife](knife) is hidden. If the dumbbell is *also* hidden, Alex will be strangled to death.

### Assets
1. Regular dumbbell
2. Bloody dumbbell

## Interactions
### Moving
The dumbbell can only be hidden in the [cabinet](cabinet) since it is too large to fit in the vase.
1. If the knife is *not* hidden, the dumbbell will remain in the same position from past to present.
2. If the knife *is* hidden, then the dumbbell will appear bloody next to the [death sign](death-sign) in the present.
3. If *both* the knife and the dumbbell are hidden, Alex will be strangled. There will be no blood texture in the scene.

Following the [lockbox sequence](lockbox-sequence), the player can move the dumbbell on top of the [strange machine](strange-machine) to shatter the crystal and expose the inside of the machine.

## Inspect Text
### Past / Present
Regular cases
> Sample text (e.g A dumbbell feels out of character for Alex)

### Present
Bloody dumbbell
> Sample text (e.g Judging by the blood, a dumbbell must've been the second-best murder weapon)

## Pseudo Code
```
objectID = 17
isInspectable = true
isMoveable = true
isBreakable = false
```