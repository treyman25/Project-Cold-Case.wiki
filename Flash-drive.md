When the [vase](vase) is broken, a USB flash drive appears in the rubble. Moving this flash drive onto the printer will trigger a sequence where pages are printed. This object is used in the [Lockbox Sequence](lockbox-sequence).

### Assets
- Flash drive (separate sprite from rubble)

## Interactions
### Moving
The drive has only one successful interaction. All others result in duds.
1. If the drive is moved atop the printer, it will be inserted and a page will be printed. 
2. Moved anywhere other than the printer, the drive will appear in the same spot in the present.

## Inspect text
### Past / Present
Any scenario
> This was hidden inside the vase for one reason or another, I should place it within the printer to see what it contains

## Pseudo Code
```
objectID = 8
isInspectable = true
isMoveable = true
isBreakable = false
```
