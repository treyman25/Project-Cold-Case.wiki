The mousetrap is used to fix the time machine. It becomes enabled when [cheese](cheese) is moved onto it.

### Assets
1. Enabled mouse trap
2. Enabled mouse trap w/ mold
3. Unenabled mouse trap
4. Unenabled mouse trap w/ dead mouse

## Interactions
### Moving
The mouse trap appears in the same location in the present as moved in the past.
1. If the mouse trap is enabled on the ground, in the present it will become un-enabled and a dead rat will appear next to it. The [time machine](time-machine) will now be fixed in the present.
2. If the mouse trap is enabled off the ground, in the present the cheese will mold
3. If the mouse trap is unenabled it will have no changes between the past and the present.

## Inspect Text
### Past
Mousetrap unenabled 
> Alex must have a rat problem

Mousetrap is trigged with a killed rat
> There's the rat... I've gotta check those wires

Mousetrap is enabled off the ground
> Stinky cheese...

### Present
Mousetrap unenabled 
> Alex must have a rat problem

## Pseudo code
```
objectID = 4
isInspectable = true
isMoveable = true
isBreakable = false
```