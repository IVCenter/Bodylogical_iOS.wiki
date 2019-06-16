# Overview

There are three visualizations in general: [Activity](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/ActivityManager.cs), [Prius](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/PriusManager.cs), and [Line Chart](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/YearPanelManager.cs). There is also a [Time Progress Manager](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/TimeProgressManager.cs) to control the time and path selection.

Additionally, there are the [Visualizers](https://github.com/CalVR/Bodylogical_iOS/tree/master/Assets/Scripts/Visualizer) to help with Activity and Prius visualizations. The main class is the abstract [Visualizer](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Visualizer.cs) that handles the visualization process.

# Activity

Activity simulates the character's motion ability. The character will be performing some activities with a healthy [friend](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/CompanionController.cs) (who is always in good health). This companion is added in the app for comparison, so that the user would know what a healthy person should look like at the select archetype's age.

Currently there are two animations: [Jogging](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Activity/TreadmillVisualizer.cs) and [Soccer](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Activity/SoccerAnimationVisualizer.cs).

In Jogging, the character and the friend would jog on a street. The street has texture animations (https://www.youtube.com/watch?v=auVq3TSz20o) to create an illusion that the people are moving. The worse the health is, the slower the street will move. A Blend Tree (https://docs.unity3d.com/Manual/class-BlendTree.html) is used to control the character's animation from running to walking. When the character is in really bad shape, he/she will be unable to even walk, and will have to stay in a [wheelchair](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/WheelchairController.cs). Notice that the wheelchair is controlled by Activity Manager because this *might* be shared by different activities.

The soccer was the first activity added but the jogging is preferred over soccer. Discuss with PwC if they want to keep soccer and if they want more activities.

# Prius

There are three organs -- heart, liver, kidney -- for visualization. Each organ has a smaller version (displayed inside the transparent mannequin) and one larger version (displayed above the mannequin). Therefore, you can see six [Displays](https://github.com/CalVR/Bodylogical_iOS/tree/master/Assets/Scripts/Visualizer/Prius) in the Prius directory. Notice that these displays do not extend Visualizer; they extend [Organ Display](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Prius/PriusVisualizer.cs) and are managed by [PriusVisualizer](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Prius/PriusVisualizer.cs).

Clicking the label beside the small organs will trigger an animation, in which they leave the mannequin body and enlarges. This is designed as such because we do not want the user to "touch the body". Clicking the larger organs will trigger another animation where they shrink and return to the body.

There is also a panel to the right of the mannequin to display information about the organs. The information is stored in the organ display scripts.

[Small Heart](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Prius/SmallHeartDisplay.cs): pumping animation. The slower the heart pumps, the healthier the character is.

[Large Heart](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Prius/LargeHeartDisplay.cs): blood vessel circulation. Particle effect is used to demonstrate the flow of red cells, while a [Blend shape](https://docs.unity3d.com/2017.3/Documentation/Manual/BlendShapes.html) is used to simulate the stacking of fat onto the vessel walls.

[Small](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Prius/SmallLiverDisplay.cs)/[Large](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Prius/LargeLiverDisplay.cs) Liver: the stacking of bumps on the liver, causing fatty liver. This is also achieved with blend shapes.

[Small Kidney](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Prius/SmallKidneyDisplay.cs): the stacking of bumps on the kidney, causing diabetes. This is also achieved with blend shapes.

[Large Kidney](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Visualizer/Prius/LargeKidneyDisplay.cs): an animation of kidney filtering blood with particle effects. Blood would enter from the top, the bad thing gets filtered out as urine, and the pure blood is returned to the circulatory system. When one's health is bad, the kidney might have trouble filtering blood, causing the urine to become red (blood is mixed into it).

# Line Chart

The line chart consists of 5 separate [data charts](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/UI/ModularPanel.cs), each chart consisting of 6 [panels](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/UI/IndicatorPanelItem.cs). The markers on the panels are connected to their counterparts with ribbons, forming ribbon charts. The values are loaded to the panel once the user chooses an archetype (`LoadBounds()`, `LoadValues()`). When the user switches to the line chart for the first time, the ribbons will be drawn (`ConstructYearPanelLines()`). When the path is changed, the ribbons will be redrawn (`Reload()`). The ribbons are drawn with the [QuadLine](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/UI/QuadLine.cs) script: it directly create meshes that extends along the positions of the two markers.

While the line chart is in display, The user can:
- Pull a panel to the right (`PullBiometrics()`),
  - Notice that this is an animation and takes time. So a `Cooling()` IEnumerator is added to prevent more pullings while the panel is being pulled. The booleans to record these statuses are stored in `pulled` and `cooling`.
- Show/Hide ribbons to focus on the number (`ToggleRibbons()`),
- Show/Hide the background (`ToggleBackgroundTransparency()`),
- Dim/Light up the bar colors (`DimBarColors()`),
- Show/Hide that bars (`ToggleBarTransparency()`),

# Time Progress and Path Selection

This manager includes two functionalities: toggling time and toggling path/choice. They are put together because in an earlier version these two come together, but now that they are separated, they can be separated into two scripts.

Time is used in Activity and Prius, to simulate how the character would be like in the future. The main method is `UpdateYear()`, while the "music player" uses `TimePlayPause()` and `TimeStop()` which just wraps the original method. The Slider interactable will give a value of 0 to 1; the value first goes through the [adapter](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Data/SliderTimeAdapter.cs) to be converted to a year value, and then sent to the method. Updating the year in one visualization will affect the other as well.

To achieve a fluid year progression, `UpdateYear` accepts a float instead of an int. It will calculate the score of two nearest integer values and Lerp them to get an intermediate value (for example, given the index 4.3, the script will calculate the score at index 4 and index 5, and then lerp to get the score of index 4.3), which is used to update the visualizations. Although the slider handle moves each frame, the score is recalculated once a second to avoid consuming too much resource.

Path is used in Line Chart. There will be a panel floating to the right of the switcher showing the lifestyles of each path. The main method is `UpdatePath()`. Updating the path will affect Activity and Prius as well.