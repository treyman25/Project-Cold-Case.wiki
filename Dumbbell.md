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
> Based on the case file this being here is out of character for Alex. 
### Present
Bloody dumbbell
> Based on the blood this must've been the best solution without the knife, let's see if I can still save him.

## Pseudo Code
```
objectID = 17
isInspectable = true
isMoveable = true
isBreakable = false
```