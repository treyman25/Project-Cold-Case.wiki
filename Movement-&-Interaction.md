### Movement
The player must be able to move to an object to interact with it, so he must be able to walk. Movement is based on that of graphic adventure games. Clicking on an object, you will walk up to it and be presented with interaction options. You can also click on a section of the floor to walk to that spot. If the player clicks an inaccessible spot, such as outside the house, they will stay still. For simplicity, there is no option to run.

### Interaction
In these docs, there is a distinction between interactions and actions. As put in the [time travel mechanic](https://github.com/treyman25/Project-Cold-Case/wiki/Time-Travel-Mechanic) page:
> Interactions are actions that could affect the present; reading a note is not an action, but moving the note is

There are multiple actions to be used on objects. The player will be presented with the specific options for an object upon clicking it. These options will likely appear in plain text near the object. These actions could be "move", "destroy", "read", or more generally, "interact." The functions of each object must be programmed, but the limited interaction options can allow for the reuse of much code.

The player will not have an inventory like most Point & Click games, but the player will be able to grab some objects. Bigger objects will be moved immediately without being pocketed, but smaller objects like a screwdriver can be pocketed to be used in the scene.

### Monologue / Dialogue
The player will have pieces of dialogue to say after actions or key plot moments. These will be short lines of text (not voice-acted) to be clicked through by the player. There are also very rudimentary dialogue chains to be had with the other investigator on the scene.

<br><img width=500 alt="Dialogue in Monkey Island 2: LeChuck's Revenge" src="https://i.ytimg.com/vi/HTrdxik9mF8/maxresdefault.jpg"/>
<br>*Monkey Island 2: LeChuck's Revenge (1991)*