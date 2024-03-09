## First stage
At the beginning of the game, the player will only have access to two actions during the [interaction phase](gameplay-loop#interaction-loop):

### Move
This action is limited to smaller objects that the player can hold. Upon selecting the move action, an overlay snaps onto surfaces near the cursor. It will also snap to other objects that the held object can be moved to.

Example:
<br>The player clicks [cheese](cheese) and selects the move action. Moving the cursor, a pointer snaps and slides along surfaces nearby--floor, tables shelves. If the cursor is near the [mousetrap](mousetrap), the pointer snaps to the trap signaling that the cheese can be placed there. Clicking then results in the mouse trap being enabled.

### Inspect (no interaction cost)
Inspect is a generic word for the player character to look at an item and give a short [monologue](monologue-&-dialogue). If the object can't be described well with words, such as a newspaper, an overlay appears on the screen.

### Interaction (general term)
This is a generalized term for interacting with a single object. For example, rather than adding "button press" as an interaction for the [strange machine](strange-machine), it can simply be "interactable."

## Second stage
After completing the [mousetrap sequence](mousetrap-sequence), the player gains the second stage of interactions.

### Break
Certain objects can be destroyed by the player. This may reveal hidden items to the player.