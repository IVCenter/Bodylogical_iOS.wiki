1. Discuss with Xu about TestFlight (Apple's platform for deploying apps for internal testing). For an app to be deployed for testing, we might need to shoot a video featuring a physical iOS device and a human finger interacting with the screen.

2. Redesign the ribbon charts so that the colors are independent of the path choices. We could have color gradient from status to status.

3. When the blend shapes are completed, transform all human models to blend shapes, and set the blend shapes according to their health in Activity visualization.
- Blend shape: https://docs.unity3d.com/Manual/BlendShapes.html
- Also, see [Large Heart Display](https://github.com/CalVR/BodylogicalAR_iOS/blob/master/Assets/Scripts/Visualizer/Prius/LargeHeartDisplay.cs).

4. Discuss with PwC for real data. Replace the placeholder data with real data. Discuss with the team for a design to put the character's background stories in the "Input" panels (which displays food, sleep, exercise and adherence).
- Probably get the API from PwC and run custom simulations.

5. Set up a server for data/visualization/model fetching/caching.
- UnityWebRequest: https://docs.unity3d.com/Manual//UnityWebRequest.html
- Saving data on different platforms: https://answers.unity.com/questions/1296143/ios-file-path-for-saving-data.html

6. Discuss with the team about designs: control panels, color schemes, interaction logic (storyboard).
- New control panel design: https://docs.unity3d.com/ScriptReference/EventSystems.EventTrigger.html
- Fonts: Georgia, the official PwC title font, is not free for commercial use. Try out different fonts that would make the app modern and dynamic. If this would require a license, send PwC an email to request one.

7. Discuss with the team whether we want "pinch zoom" for a clearer view.

8. Further debug into canvas scaling. Specifically, the scroll bar in the tutorial panel might be scaled, making the text too small to see; a script might be needed to force font weight.
- General guide on UI element placement: https://docs.unity3d.com/Manual/HOWTO-UIMultiResolution.html
- Scroll view: https://answers.unity.com/questions/1142191/scroll-view-with-text.html

9. Changing to AR Foundation and taking advantage of new AR features: Human occlusion, pose tracking, multi-user
- Manual for AR Foundation: https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@2.2/manual/index.html
- Detailed documentation for AR Foundation: https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@2.2/api/UnityEngine.XR.ARFoundation.html
- Official samples: https://github.com/Unity-Technologies/arfoundation-samples
- Monitor here for information on debug options: https://forum.unity.com/threads/ar-remote-tool-alpha-preview.573229/

10. We *might* add pancreas to the Prius visualization. Discuss with PwC.

11. We *might* want a new visualization to show how Bodylogical works (how the simulator generates the output when we give lifestyle information). Discuss with PwC.

12. We *might* want more languages other than English and Japanese. This may require writing scripts to dynamically determine how many languages there are and adding buttons to the screen canvases (both welcome screen and settings screen). Discuss with PwC.