The first few parts of the user interaction is based on a state machine: there are different [App States](https://github.com/IVCenter/Bodylogical_iOS/blob/master/Assets/Scripts/Enums/AppState.cs), and can switch among these states.

The [App State Manager](https://github.com/IVCenter/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/AppStateManager.cs) controls the state machine loop. There is a method `Run()` that would respond to different app states. Take a look at the methods to get an overall idea of what interaction is needed to switch states, and what is done while the between state changes.

After the user puts in the basic information about the avatar, the app is then dominated by user interactions (button clicks, etc.). 

> It might be a good idea to transform them into state changes for all interactions, as these user interactions are handled in different scripts and make the app hard to navigate.

The manager script also handles the reset functionality in `ResetAvatar()` and `ResetStage()`. When you add new code to the app, consider carefully what you have changed, and what is needed to revert it. You probably need to write this into the `Reset()` of the corresponding manager, and update `AppStateManager` accordingly.