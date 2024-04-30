The vase has the unique property of being able to hide one item if that item is small enough to be moved inside.

## Assets
1. Regular vase
2. Shattered vase pieces

## Interactions
### Moving
The vase appears in the same location in the present as moved in the past.

### Breaking
Breaking the vase drops the [flash drive](flash-drive) and all other objects hidden inside. Events for objects dropped occur as if they were never in the vase (e.g Alex will die from knife because it is left in the open).

The "break" interaction option is always visible to the player, but cannot be performed before the [strange machine](strange-machine) is upgraded. This is because the player is too weak in the past to destroy objects. Selecting the "break" interaction will present the following text:
> I don't feel strong enough to break this. The machine that sent me here must have some issues

## Inspect Text
### Past / Present
While empty
> It's a nice vase but there's nothing to do with it unless I hide something within

Containing [mousetrap](mousetrap)
> I've placed the mousetrap in here, I don't know why, but I have

Containing [knife](knife)
> Perhaps hiding the knife here will change the outcome of the murder 

Containing [cheese](cheese)
>  Maybe the smell of the gruyere will stop the murderer showing them Alex has good taste

While shattered
> Wait what is that? It seems like there was something inside the vase after all


## Pseudo Code

```
objectID = 7
isInspectable = true
isMoveable = true
isBreakable = true
```