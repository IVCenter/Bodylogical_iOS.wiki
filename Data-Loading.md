# The Resources Directory
## Data files
[Assets/Resources](https://github.com/CalVR/Bodylogical_iOS/tree/master/Assets/Resources) holds all resources that need to be dynamically loaded. Specifically, they include:
- Archetype data
  - [Archetypes.csv](https://docs.unity3d.com/ScriptReference/Resources.Load.html) gives general information about the archetypes: id, gender, age, health status, and the filename of the 3D model to use. Note that name and occupation are not included in this file. The reason is that we need multi-language support. To fit the data into our localization system, names and occupations are recorded in localization files, by the localization id strings of `Archetyps.P[id]Name` and `Archetypes.P[id]Occupation` Others, like [gender](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Enums/Gender.cs) and [health status](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Enums/HealthStatus.cs), are first parsed into Enums and then sent to the localization system.

  - [P[id]Lifestyle.csv](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Resources/Data/P1Lifestyle.csv) specifies each archetype's lifestyle. Since we only have one set of data for now, there is only `P1Lifestyle.csv` (same for others). There are three lifestyle entries, each corresponding to a "path"/[Health Choice](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Enums/HealthChoice.cs). Each lifestyle includes food intake (calories), exercise (hours of exercise), sleep (hours of sleep), and prescription adherence (as a [status](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Enums/HealthStatus.cs)). These are regarded as the "input" to the Bodylogical simulator.

  - [P[id][Path].csv](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Resources/Data/P1Minimal.csv) specifies the detailed biomarkers of the archetype. They are regarded as the "output" to the Bodylogical simulator. **NOTICE** that the `age` field is not used and can be removed (along with the `age` field in the [Heatlh script](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Data/Health.cs).

  - [Ranges.csv](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Resources/Data/Ranges.csv) specifies the range of each biomarker. Each range has a "gender", since the criteria for different genders might be different. There is no "lower range" (for example, being underweight but not overweight). Values between `min` to `warning` are considered healthy, `warning` to `upper` moderate, and `upper` to `max` unhealthy.

- Localization files
  - Filename is formatted as "locale-[language].xml". [LocalizationManager](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Managers/LocalizationManager.cs) will look for localization files of this format in order to load the languages to the app.

- Archetype models
  - These are prefabs of 3D human models. When the app starts, it looks through the data file and selects the correct model for each archetype.
  - When the blend shapes are completed, the prefabs should be moved here for dynamic loading. See the [home page](https://github.com/CalVR/Bodylogical_iOS/wiki) for instructions on moving.

## Loading Assets from Resources

According to https://learn.unity.com/tutorial/assets-resources-and-assetbundles Section 3, the best practice of using Resources is to not use it. We are using it because everything in Resources except the 3D model files will go on the server in the future. The tutorial also covers AssetBundles as an alternative to Resources. You can try to move the 3D models from resources to AssetBundles.

We use the method `Resources.Load()` to load assets to resources. For usage, see https://docs.unity3d.com/ScriptReference/Resources.Load.html

Notice that when you load a file, you do not need to include its extension (`.csv`, etc.)

# Loading and Parsing Data
Scripts on data loading are stored in [Scripts/Data](https://github.com/CalVR/Bodylogical_iOS/tree/master/Assets/Scripts/Data). This section only covers archetype data. For information on parsing localization files, see [Localization System](https://github.com/CalVR/Bodylogical_iOS/wiki/Localization-System).

## The CSV Parser
The data is stored as csv files. Unity (or C#) has no native support for csv, so I wrote [one](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Data/CSVParser.cs) by myself. There is a bug with separaters such that would cause parsing errors on csv files containing multiple viable separators, so be careful with the data files being parsed.

There are two `LoadCsv()` method. The second one is buggy and is never used, and can be safely removed from the script. The usage for the first one is
```C#
CSVParser.LoadCsv<T>(string str);
```
where `str` is the csv string (NOT filename). For `<T>` pass in the type you want it to convert. For example, if you want to parse [Archetypes.csv](https://docs.unity3d.com/ScriptReference/Resources.Load.html), you need to do
```C#
TextAsset textAsset = Resources.Load<TextAsset>("Data/Archetypes");
List<Archetype> archetypes = CSVParser.LoadCsV<Archetype>(textAsset.text);
```
This is exactly what is done in [Archetype Container script](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Data/ArchetypeContainer.cs). Take a look at other container scripts to see what data classes are used in the app and how they are referred to across the scripts.

## Calculation
The [Health Range script](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Data/HealthRange.cs) includes a method for calculating a 0-100 score from a given biomarker. It does so by considering 60-100 as healthy (so min-warning), 30-60 as moderate (warning-upper), and 0-30 as unhealthy (upper-max).

The [Health Util Script](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Data/HealthUtil.cs) includes a method for converting a score to a status. Notice that it uses 40 instead of 30 as a breakpoint between moderate and unhealthy. This is for demo purpose; if it is set to 30, the wheelchair animation won't come out in Activities visualization (apparently the score for the last year is larger than 30). You can decide what breakpoints are ideal for the score.

### Overall Health
[Long Term Health](https://github.com/CalVR/Bodylogical_iOS/blob/master/Assets/Scripts/Data/LongTermHealth.cs) is a collection of health data for an archetype. It contains a method `CalculateHealth()` that calculates an overall health score at a specific time point. This data is used in Activity visualization for determining mobility and in Line Chart visualization.

### Organ Health
See `[Organ]Heath` scripts for more information. Each organ only uses part of the data to calculate a health status. Those scores are used in Prius visualization.

# Server
If we put everything in the Resources folder, each time PwC wishes to change some data, be it the biomarkers or localizations, it would require a complete recompile of the app. Our goal is that, once we ship the app to PwC, they would not ask us for rebuilds. The solution is to set up a server for storing data. 

Though the server has not been set up, I would expect that it stores all the text files mentioned above, along with a version number (e.g, version 1). When the app starts up in an environment with Internet connection, it would first check if the version of the data matches the one on the server. If not, it would download and save the data from the server and update its version number. Otherwise, it would keep using the data it saved.

The 3D model files should not be stored in the server because they rely on 3D models which would be too huge to download. Also, prefabs usually won't be modified outside of the Unity editor.