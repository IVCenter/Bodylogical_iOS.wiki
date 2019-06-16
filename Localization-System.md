# Overview

PwC will be promoting Bodylogical to other countries (Japan, etc.), so a localization system is required to store, display and switch to different languages. Also, we wish to have the language text as separate files such that PwC can make changes without opening Unity or recompiling the project.

All localization scripts are located in the [localization directory](https://github.com/CalVR/BodylogicalAR_iOS/tree/master/Assets/Scripts/Localizations). Also, there is the [Localizeation Manager](https://github.com/CalVR/BodylogicalAR_iOS/blob/master/Assets/Scripts/Managers/LocalizationManager.cs) that does overall control. The actual localization files are located at [Assets/Resources/Localizations](https://github.com/CalVR/Bodylogical_iOS/tree/master/Assets/Resources/Localizations).

Currently only English and Japanese are added, and the Japanese localization consist largely of placeholders. We would expect PwC professionals to do the actual translation.

# File Format

The localization data files are XML files. I chose this format over JSON because XML supports comments, which is useful in determining what a specific field is about.

The files will be parsed into [Localization](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Localizations/Localization.cs) objects. Fortunately, C# has official support for parsing XML files into classes. There are many inner classes inside the script for the dirty parsing job; if you are interested in how it is done, just search for the different methods and attributes (`[XmlRoot]`, etc.).

A Localization object consists of several sections, each section represented as a `Dict`. 

# Params and Groups

Sometimes we want to insert some text inside a localized text. For example, when we want to display age, we might have:

Age: 25

年齢：25

Notice that the parameter (age) is just a number; it does not need to be localized.

As another example, if we want to display name, we might have:

Name: Barney

名前：バーニー

As is discussed in [Data Loading](https://github.com/CalVR/Bodylogical_iOS/wiki/Data-Loading), names are stored in localization files. So the parameter (name) also needs to be localized.

And there might be more than one parameters, for example, when we want to display the current year and the character's age:

Year: 2025, 30 Years Old

2025年、30歳

[Localized Param](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Localizations/LocalizedParam.cs) and [Localized Group](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Localizations/LocalizedGroup.cs) are used to resolve this issue. A Localized Param is a parameter for a localized text; it contains a boolean to specify if this parameter is localized as well. A Localized Group consists of an id and a list of Localized Params.

# ID Format and Dicts

The id format is [section].[field]. For example, to get the name of the archetype with id number 1, the localized id string would be "Archetypes.P1Name".

There is a static class [Localized Dicts](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Localizations/LocalizationDicts.cs) that allows you to store some general correspondence. You can see that the [Health Status](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Enums/HealthStatus.cs) enums are mapped to their respective id strings. This would reduce code size and memory, for the individual scripts no longer need to store a private dict within themselves.

# Localized Text and Localization Manager

Finally we are about to see the last piece of the puzzle -- [Localized Text](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Localizations/LocalizedText.cs) and [Localization Manager](https://github.com/CalVR/BodylogicalAR_iOS/blob/master/Assets/Scripts/Managers/LocalizationManager.cs).

The Localized Text is basically a Localized Group and can be simplified by using a Localized Group. However, it is a `MonoBehaviour` and should be attached to a Text game object. When you need to set the localized text, use `SetText()`. The script will hold the parameters passed in in case the user switches language midway through the app (if we don't store the parameters, the script doesn't know what id to look up in the Localization dictionary!). There is also the `Clear()` to clear the text.

The Localization Manager is the controller of everything above. At start, it will load the localization files, find all LocalizedText instances, and set up the texts. There is also `ChangeLanguage()` method that would switch among different languages, and `FormatString()` that would give out the actual string given the id and parameters.