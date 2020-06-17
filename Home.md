This is the home page for the documentation of Bodylogical iOS.

# Overview

This app is intended to demonstrate the functionalities of PwC's Bodylogical simulator. Bodylogical is a health data simulator where, given a person's lifestyle data (food intake, exercise/workload, sleep, prescription adherence), it will calculate different data to predict his/her future life. Users will be PwC's clients, and the app will be used in meetings where PwC staff demo the simulator to the potential buyers.

The main logic is as follows: user finds a plane large enough to place a stage -- user chooses an archetype to simulate -- user reads the character's background story, and examines her lifestyle data -- user observes the archetype's physical activities, such as jogging -- user discovers "surprises", such as an inability to keep jogging -- user goes to Internals to see the problem with the organs -- user goes to Ribbon Chart to see the numbers -- user changes paths to observe the updates to numbers -- user switches back to Activity/Internals to see how the avatar will become.

# Project Structure

This project is built on AR Foundation and ARKit XR Plugin. With AR Foundation, it should be easy to switch to other platforms such as Android or Hololens; just follow the instructions for [AR Foundation](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@3.1/manual/index.html).

All imported assets go to [Assets/Imported](https://github.com/CalVR/Bodylogical_iOS/tree/master/Assets/Imported), the only exception being modded assets, which goes into the regular directories. The main scene is [Scenes/MainScene](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scenes/MainScene.unity), and the others are for testing.

[Assets/Resources](https://github.com/CalVR/Bodylogical_iOS/tree/master/Assets/Resources) store data to be dynamically loaded at runtime, including localization files and avatar data. Currently, there is no plan for making the data remotely available through a server.
 
# Scripting Structure
- [Components](https://github.com/CalVR/Bodylogical_iOS/wiki/Components)
- [Localization](https://github.com/CalVR/Bodylogical_iOS/wiki/Localization-System)
- [Data Loading](https://github.com/CalVR/Bodylogical_iOS/wiki/Data-Loading)
- [Tutorial](https://github.com/CalVR/Bodylogical_iOS/wiki/Tutorial-System)
- [Interaction](https://github.com/CalVR/Bodylogical_iOS/wiki/Interaction-System)
- [App States](https://github.com/CalVR/Bodylogical_iOS/wiki/App-States)
- [Stages](https://github.com/CalVR/Bodylogical_iOS/wiki/The-Stage)
- [Visualizations](https://github.com/CalVR/Bodylogical_iOS/wiki/Visualizations)

# Other Reference
- [Debugging](https://github.com/CalVR/Bodylogical_iOS/wiki/Debugging)
- [TODO List](https://github.com/CalVR/Bodylogical_iOS/wiki/TODO-List)


# Implementation Tips

1. Do NOT arbitrarily switch the build target. Sometimes, when Unity crashes and you reopen it, it would complain about unsupported target and asks to switch target to PC standalone. In this situation, try restarting your computer. Depending on your computer specs, It usually takes about half an hour to switch back to iOS after you switch to PC, so please don't do this unless restarting does not work and it is the last resort.

2. Whenever a new text component is added, change
- Its font to Helvetica (or whatever font PwC agrees or we have experimented),
- Its color to white (white looks clearer in multicolored backgrounds),
- Its material to [Font](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Materials/Font.mat) so that it will not be rendered behind objects due to float precision issues,
- If this text requires localization, add [LocalizedText](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Localizations/LocalizedText.cs) script and set the key and parameters accordingly.
- Even if the content is determined at runtime (e.g., the localization key is dependent on user decision), still put placeholders to remind yourself what this text is for and to facilitate layout design.

3. Whenever you want to replace an avatar with another, in the prefab,
- Add a [PinModel](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Controls/PinModel.cs) to the model. This is because the animations we have will shift the avatar's position and rotation. To have better control of the model's `Transform`, we have to "freeze" her position and rotation, and then control her parent object's Transform.
- Set the animator to [Archetype](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Animations/Activities/Archetype.controller).