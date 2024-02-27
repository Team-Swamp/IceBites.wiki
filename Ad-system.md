# Overview
A simple ad system to satisfy the client.

Writen by - Bas

# Usage

| Ad system methods | Return | Description |
| ---------|----------|----------|
| + `ToggleAdVisibility` | `void` | Toggle the visibility of the ad, also sets a new ad. |
| - `SetRandomAd` | `Sprite` | Return a random ad sprite form the ads list |

| Cross button methods | Return | Description |
| ---------|----------|----------|
| + `SetLoad(bool)` | `void` | Set the load property and timer can count, if false then the button will disable |
| - `InitCrossButton` | `void` | Initialize the cross button |
| - `UpdateLoading` | `void` | Updates the loading of the cross button visibility |

# Source
You want to see how it works look at the following scripts:
* [Ad system](https://github.com/Team-Swamp/Project-VooDoo/blob/develop/Assets/Scripts/UI/Ads/AdSystem.cs)
* [CrossButton](https://github.com/Team-Swamp/Project-VooDoo/blob/develop/Assets/Scripts/UI/Ads/CrossButton.cs) - unused