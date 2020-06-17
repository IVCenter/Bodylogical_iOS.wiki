# Overview

The Stage in MainScene is a huge container of everything needed for the visualization. It includes the control panels and all three visualization modules. It is primarily controlled by the [Stage Manager](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/StageManager.cs). Interactions with the archetypes are also controlled by the [Archetype Manager](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/Archetype.cs).

# Stage Manager

## Calculating stage position

When a plane is determined, the manager calculates where to place the stage. It makes a ray cast from the center of the screen and sees if the ray hits the plane. If it does, then it places the stage (`UpdateStageTransform()`). It then calculates the rotation of the stage: if the user (Camera) is over 90 degrees from the stage's front, it would rotate the stage by 90 degrees (`AdjustStageRotation`).

After that, the characters will start waving hands at you, wishing to be selected. This is achieved by writing a [custom state machine](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Controls/IdleAnimationState.cs). For more information, see https://docs.unity3d.com/ScriptReference/StateMachineBehaviour.html.

## Switching Visualizations

The control panel buttons are hooked to StageManager's `Switch[Visualization]` methods. It then delegates to each individual visualization manager to set up and start the visualization.

## Stage Transitions

When the user switches to a new visualization, a transition animation is played (`ChangeVisualization()`). It simulates a scanning effect, with a mesh plane sliding down and up, clipping the avatars and all the props. The mesh plane uses the imported wireframe shader, and I implemented a [custom shader](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Materials/CSTransparent.shader) for the objects being clipped. This shader is adapted from the imported Cross Section Shader. 

# Archetype Manager

Notice: The terms "Avatar" and "Archetype" are usually interchangeable. 

At the phase of selecting avatars, `CheckSelection()` is called. If so, it will move the selected avatar to the center (`MoveSelectedArchetypeToCenter()`), and will hide all other characters (`ToggleUnselectedArchetype()`). It would then call `ExpandArchetypeInfo()` to summon the lifestyle panels. After the user clicks the "Next" button, `PrepareVisualization()` will be called to hide the panels, and `MoveSelectedArchetypeToLeft()` will be called to move the character to the left of the stage for Activity visualization.