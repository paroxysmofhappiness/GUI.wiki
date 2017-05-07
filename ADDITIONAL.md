**GUI.SetTimeout(script_identity, callback_action, time_in_seconds (can be double))**

Calls the function after a while

```lua
GUI.SetTimeout(SE.Identity, CountDown, 1)
```

**GUI.Subscribe(script_identity, game_state, callback_action)**

Calls functions when game state changed, return in function 2 values oldstate, newstate

```lua
GUI.Subscribe(SE.Identity, GUI.GameStates.OnGameStateChanged, NewGameState)
```

**GUI.Sleep(identity, time_in_seconds)**

```lua
GUI.Sleep("auto_midas_cast", 1)
```

**GUI.SleepReady(identity)**

Return true / false

```lua
GUI.SleepReady("auto_midas_cast")
```

**EXAMPLE**

Triggers once per second

```lua
if GUI.SleepReady("auto_midas_cast") then 
	GUI.Sleep("auto_midas_cast", 1)
end
```

## DEBUG

Debug allows you to get the value of a variable in real time.

To begin, you must enable DEBUG

```lua
GUI.DEBUG.Enabled = true 
```

Secondly, you must add a function that will return a variable to display

```lua
GUI.DEBUG.Add(name, callback_action)
```