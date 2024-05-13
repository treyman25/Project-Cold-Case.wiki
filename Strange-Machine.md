The strange machine is the most essential object in the game. Interacting with the machine allows the player to time travel. After following the [gear sequence](gear-sequence), the player can trigger the game's ending.

## Assets
1. Regular time machine
2. Time machine w/ chewed wired

## Interactions
### Pressing button
Pressing the button on the machine changes the game scene to the past version. Pressing it in the past will reset the scene.

Under the right condition (the machine is broken with the [dumbbell](dumbbell) and a [gear](gear) is inside) pressing the button will send the player to the time of the murder, triggering the game's ending

## Inspect Text
### Past
Any scenario
> I've got no option to return to the present without acting. However, I can reset things to how they were when I first got here

Crystal broken
> The front panel fell off from the force of the dumbbell. Looking inside it seems I need a gear like in the diagram I saw.

### Present
Regular cases
> I have to find out the meaning of this machine

First time in scene
> This is a peculiar machine, I wonder what it does and why it's the centerpiece of the room

The gear is placed inside
> I can set the machine to the time of the murder. There's no returning now.

## Pseudo Code
```
objectID = 1
isInspectable = true
isMoveable = false
isBreakable = false
```