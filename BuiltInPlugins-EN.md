# Built-in Plugins

## Plugins for Editing Slides

It is recommended to edit slides in a new instance of Ched. (You can copy and paste into a new instance.)
Editing slides has the possibility of corrupting your file.

### Slide Splitting
Runs on: **All slides with step points at the selected position**

Divides the slide note at the step point at the selected position.

### Slide Combination
Runs on: **Slides that include start or end points within the selection**

Combines the start and end points of slides that are placed on top of each other. If an end point has an AIR or AIR-ACTION, then it is not combined.

### Slide Wiggle Plugin (Technical name)
Runs on: Slides with **only two** step points (either visible or invisible). The two step points must be evenly spaced.

This will repeat the two step points for the duration of the slide, creating a wiggle / ripple motion.

[[images/wiggle-before.png]] [[images/wiggle-after.png]]

### Slide Flip (Time-axis)
Flips the selected slide in the time axis (vertically).
