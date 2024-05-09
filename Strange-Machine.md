The strange machine is the most essential object in the game. It is the only object that can be interacted with in the present. Activating it will send the player to the past. If they are already in the past, the scene will be reset. Interacting with the machine when the conditions are right (the [gear sequence](gear-sequence)) will trigger the ending of the game.

## Assets
1. Regular time machine
2. Time machine w/ chewed wired

## Interactions
### Pressing button
Pressing the button on the machine changes the game scene to the past version. If the machine is pressed when it is broken and a [gear] is inside, it will send the player to the time of the murder.

## Inspect Text
### Past
Any scenario
> I've got no option to return to the present without acting. However, I can reset things to how they were when I first got here

### Present
Regular cases
> I have to find out the meaning of this machine

First time in scene
> This is a peculiar machine, I wonder what it does and why it's the centerpiece of the room

## Pseudo Code
```
objectID = 1
isInspectable = true
isMoveable = false
isBreakable = false
```