1. When the blend shapes are completed, transform all human models to blend shapes, and set the blend shapes according to their health in Activity visualization.
- Blend shape: https://docs.unity3d.com/Manual/BlendShapes.html
- Also, see [Large Heart Display](https://github.com/RussellXie7/BodylogicalAR_iOS/blob/master/Assets/Scripts/Visualizer/Prius/LargeHeartDisplay.cs).

2. Discuss with PwC for real data. Replace the placeholder data with real data. Discuss with the team for a design to put the character's background stories in the "Input" panels (which displays food, sleep, exercise and adherence).

3. Set up a server for data/visualization/model fetching/caching.
- UnityWebRequest: https://docs.unity3d.com/Manual//UnityWebRequest.html
- Saving data on different platforms: https://answers.unity.com/questions/1296143/ios-file-path-for-saving-data.html

4. Discuss with the team about designs: control panels, color schemes, interaction logic (storyboard).
- New control panel design: https://docs.unity3d.com/ScriptReference/EventSystems.EventTrigger.html

5. Discuss with the team whether we want "pinch zoom" for a clearer view.

6. Further debug into canvas scaling. Specifically, the scroll bar in the tutorial panel might be scaled, making the text too small to see; a script might be needed to force font weight.
- General guide on UI element placement: https://docs.unity3d.com/Manual/HOWTO-UIMultiResolution.html
- Scroll view: https://answers.unity.com/questions/1142191/scroll-view-with-text.html

7. Changing to AR Foundation and taking advantage of new AR features: Human occlusion, pose tracking, multi-user
- Manual for AR Foundation: https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@2.2/manual/index.html
- Detailed documentation for AR Foundation: https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@2.2/api/UnityEngine.XR.ARFoundation.html
- Official samples: https://github.com/Unity-Technologies/arfoundation-samples
- Monitor here for information on debug options: https://forum.unity.com/threads/ar-remote-tool-alpha-preview.573229/

8. We *might* add pancreas to the Prius visualization. Discuss with PwC.

9. We *might* want a new visualization to show how Bodylogical works (how the simulator generates the output when we give lifestyle information). Discuss with PwC.

10. We *might* want more languages other than English and Japanese. This may require writing scripts to dynamically determine how many languages there are and adding buttons to the screen canvases (both welcome screen and settings screen). Discuss with PwC.