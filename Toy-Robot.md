The robot can be broken to reveal a gear inside. The gear is used to complete the [gear sequence](gear-sequence).

## Assets
1. Regular Robot
2. Broken Robot

## Interactions
### Moving
The robot will appear in the same location from past to present.

### Breaking
Breaking the robot drops the [gear](gear). It will appear the same in the present.

## Inspect Text
### Past / Present
Regular cases
> It's a toy robot, that looks similar to the one in the picture

Broken robot
> I'm sorry, but you have something I need to solve this case

## Pseudo code
```
id = 19
isInspectable = true
isMoveable = true
isBreakable = true
```