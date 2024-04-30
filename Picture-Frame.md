The picture frame can be inspected to show a family picture of Alex's. A date is written on the photo which is used in the cipher printed by the [printer](printer). After opening the [lockbox](lockbox), thanks to this information, it is learned that the date is the death of the family and the same day the photo was taken.

## Assets
1. Regular picture frame
2. Shattered picture frame

## Interactions
### Moving
If the frame is moved, it will return to the original location in the present (unless it is broken).

### Breaking
If broken, the frame will remain where it is shattered in the present.

If the machine has not been upgraded, the following text will appear instead of the object breaking:
> I don't feel strong enough to break this. The machine that sent me here must have some issues

## Inspect text
### Past / Present
Frame is not broken
> This must be Alex's family. There's also a date on the picture...must be significant. <br/> *(The picture in detail is overlayed on-screen)*

Frame is broken
> Not the first shattered family picture I've seen. This could curse me.

After the lockbox has been inspected
> It's hard to look at this photo the same now. The family must've died that day.

## Pseudo code
```
objectID = 12
isInspectable = true
isMoveable = true
isBreakable = true
```