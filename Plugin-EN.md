The plugin fucntion has been updated as of v2.4.0.

You can create plugins by implementing interfaces in the `Ched.Plugins` namespace.

## Plugin Type

  * `IScorePlugin`
    + A plugin for modifying the notes in the NotePane.
  * `IScoreBookImportPlugin`
    + A plugin for importing notes.

## Creating a Plugin

Get `Ched.Plugins` from Nuget.

Create a class that implements the interface and build as a DLL.
Place the DLL in the `Plugins` folder and Ched should load it on startup.

## Plugin Samples

|Plugin Name|Source|Link|
|:-----------|:----:|:----:|
|Combo Calculation|[Source](https://github.com/paralleltree/Ched/blob/develop/Ched/Plugins/ComboCalculator.cs)|Built-in Plugin|
|Seaurchin Combo Counter|[Source](https://github.com/paralleltree/Seaurchin/blob/develop/Cheddeaurchin/SeaurchinComboCounter.cs)|[Link](https://github.com/paralleltree/Ched/releases/tag/v2.4.0.0)|
|Sus File Import|[Source](https://github.com/paralleltree/sus2img/blob/master/SusImportPlugin/SusImportPlugin.cs)|[Link](https://github.com/paralleltree/Ched/releases/tag/v2.5.0.2)|
|割るぜぇ～超割るぜぇ～|[Source](https://gist.github.com/paralleltree/b0302a2d7d745c586ebc9e1f872bcc81)|[Link](https://github.com/paralleltree/Ched/releases/tag/v2.6.0.0)|
