# Overview
Our advertising system is straightforward and effective, ensuring client satisfaction with minimal hassle. It's designed to meet the needs of our clients efficiently, providing them with the exposure they seek without unnecessary complexity. With simplicity at its core, our system streamlines the advertising process for a seamless experience.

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
* [Ad system](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/UI/Ads/AdSystem.cs)
* [CrossButton](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/UI/Ads/CrossButton.cs) - unused