# Overview

The Stage in MainScene is a huge container of everything needed for the visualization. It includes the control panels and all three visualization modules. It is primarily controlled by the [Stage Manager](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/StageManager.cs). Interactions with the archetypes are also controlled by the [Human Manager](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/HumanManager.cs).

# Stage Manager

## Calculating stage position

When a plane is determined, the manager calculates where to place the stage. It makes a ray cast from the center of the screen and sees if the ray hits the plane. If it does, then it places the stage (`UpdateStageTransform()`). It then calculates the rotation of the stage: if the user (Camera) is over 90 degrees from the stage's front, it would rotate the stage by 90 degrees (`AdjustStageRotation`).

After that, the characters will start waving hands at you, wishing to be selected. This is achieved by writing a [custom state machine](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Controls/IdleAnimationState.cs). For more information, see https://docs.unity3d.com/ScriptReference/StateMachineBehaviour.html.

## Switching Visualizations

The control panel buttons are hooked to StageManager's `Switch[Visualization]` methods. It then delegates to each individual visualization manager to set up and start the visualization.

The stage manager also monitors if the tutorial has been displayed for each visualization. We do not want to display the same tutorial over and over again -- once is enough. So a boolean is used to keep track of if the user has already watched the tutorial. It does not take into consideration if the user chooses to skip all tutorials; this is determined by [Tutorial Manager](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/TutorialManager.cs)

## Stage Transitions

When the use switches to a new visualization, a transition animation is played (`ChangeVisualization()`). This is an attempt to mimic the MineCraft transition with Hololens 2 (https://youtu.be/xgakdcEzVwg?t=151). This is achieved by creating a box with inside-facing meshes and cutting the top mesh into two.

# Human Manager

At the phase of selecting humans, `CheckHumanSelection()` is called to check selection. If so, it will move the selected character to the center (`MoveSelectedHumanToCenter()`), and will hide all other characters (`ToggleUnselectedHuman()`). It would then call `ExpandSelectedHumanInfo()` to summon the lifestyle panels. After the user clicks the "?" button, `PrepareVisualization()` will be called to hide the panels, and `MoveSelectedHumanToLeft()` will be called to move the character to the left of the stage for Activity visualization.