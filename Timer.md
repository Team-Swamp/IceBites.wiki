# Overview

A easy to use timer class. With multiple events that can be used. There is an editor script that inhance the usage of the timer class.

Writen by - Bas

# Usage

| Methods | Return | Description |
| ---------|----------|----------|
| + `ResetTimer` | `void` | Reset the timer to startingTime and calls the onReset event |
| + `SetCanCount(bool)` | `void` | Set the canCount property, when setting it to true it will start counting, otherwise is stops |
| + `SetTimerLenght(float)` | `void` | Set the timer lenght, when resetting it will use this number |
| + `GetCurrentTimerLenght` | `float` | Get the timer it's current lenght |
| + `GetCurrentTimerPercentage` | `float` | Calculates the percentage of the current timer relative to the progress. Return a number between 0-1 |
| + `ToggleTimerLengthPreference` | `void` | Toggles the current timer to the big lenght if previously was small, otherwise in reverse |
| - `Counting` | `void` | The function that counts the timer. Calls events when it's needs to |

| Events | Description |
| ---------|----------|
| `onTimerDone` | An event for when the timer is done with counting |
| `onTimerPassedThreshold` | An event for when the timer is has passed the threshold when counting up |
| `onStart` | An event for when starting counting |
| `onReset` | An event for when reseting the timer |

<details>
  <summary>Timer class Unity inspector</summary>
  
  ![image](https://github.com/Team-Swamp/Project-VooDoo/assets/70578065/5731afc7-c8e0-439f-ab91-4bfe691c0f0f)
  ![image](https://github.com/Team-Swamp/Project-VooDoo/assets/70578065/7cf18728-7e18-4d26-99f2-fec861d51c29)
</details>

# Source

You want to see how it works [Timer.cs](https://github.com/Team-Swamp/Project-VooDoo/blob/develop/Assets/Scripts/Framework/Timer.cs), there is also a custom [editor script](https://github.com/Team-Swamp/Project-VooDoo/blob/develop/Assets/Editor/TimerEditor.cs) for it. Also a sctruct for [timer data](https://github.com/Team-Swamp/Project-VooDoo/blob/develop/Assets/Scripts/Framework/Structs/TimerData.cs).