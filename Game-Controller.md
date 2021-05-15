The game controller object modifies the state of the game using the game object **GameController**
```
UnityInstance.send("GameController", "MyFunction");
```
### Functions
**Pause()**: This will pause the game

**Resume()**: This will pause the game

**FocusCanvas(string p_focus)**: This will enable or disable keyboard input to the Unity instance. An input of "0" will disable input. Any other string will enable it.
