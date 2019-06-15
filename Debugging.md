It is rather tedious to build the app to the mobile device every time you change some code and wish to test. Instead, there are tools to run the app within the Unity editor.

# ARKit Plugin

The older ARKit plugin contains a tool called ARKit Remote. For more details, see https://blogs.unity3d.com/2017/08/03/introducing-the-unity-arkit-remote/

The [documentation](https://github.com/CalVR/BodylogicalAR_iOS/blob/master/Assets/Imported/UnityARKitPlugin/ARKitRemote/ARKITREMOTE.txt) contains detailed steps for debugging in the editor. Basically, you need to
- Build [UnityARKitRemote scene](https://github.com/CalVR/BodylogicalAR_iOS/blob/master/Assets/Imported/UnityARKitPlugin/ARKitRemote/UnityARKitRemote.unity) to your iOS device (remember to set a different display name and bundle identifier to not get mixed up with the main app),
- Include [ARKitRemoteConnection prefab](https://github.com/CalVR/BodylogicalAR_iOS/blob/master/Assets/Imported/UnityARKitPlugin/ARKitRemote/ARKitRemoteConnection.prefab) to your scene of testing (which is already included in the main scene),
- Connect your device to your computer, and run the connection scene on your device,
- Hit "play" in the editor, and at the top of the console window, select your device from the "Connected Players" dropdown,
- Click the black button in the "Game" window,
- And move your device around. The game window should render what the camera has taken.

# ARFoundation

- ARFoundation is Unity's official AR package that supports both ARCore (Android) and ARKit (iOS). This would allow us to switch between the two systems relatively quickly.

- ARKit Unity Plugin has been deprecated (see https://bitbucket.org/Unity-Technologies/unity-arkit-plugin/src/default/). This means we are unable to try some of the features of ARKit 3.

- However, ARFoundation is still a preview package. See https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@2.2/manual/index.html for instructions on how to install them. One thing to notice that is when you open Package Manager, remember to select "Show Preview Packages" in settings.

- This means that there might be unexpected errors. The error that I encountered is similar to this: https://forum.unity.com/threads/error-when-building-samplescene-from-arfoundation-to-iphone-6s.545338/ However, I have found no solution to the problem.

- This also means that no editor debugging tool is available for ARFoundation. There is one for alpha preview, but it does not work with Unity 2019. Please check https://forum.unity.com/threads/ar-remote-tool-alpha-preview.573229/ for more updates.