# Built-in Plugins

## Plugins for Editing Slides

It is recommended to edit slides in a new instance of Ched. (You can copy and paste into a new instance.)
Editing slides has the possibility of corrupting your file.

### Slide Splitter
Runs on: **All slides with step points at the selected position**

Splits the slide note at the step point at the selected position.

### Slide Merger
Runs on: **Slides that include start or end points within the selection**

Merges the start and end points of slides that are placed on top of each other. If an end point has an AIR or AIR-ACTION, then it is not combined.

### Slide Wiggle Generator (Technical name)
Runs on: Slides with **only two** step points (either visible or invisible). The two step points must be evenly spaced.

This will repeat the two step points for the duration of the slide, creating a wiggle / ripple motion.

[[images/wiggle-before.png]] [[images/wiggle-after.png]]

### Slide Reverser (Time-axis)
Reverses the selected slide in the time axis (vertically).
