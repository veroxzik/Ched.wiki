# Screen Overview

![image](https://user-images.githubusercontent.com/7324519/37137936-5d4e9184-22eb-11e8-964c-8e8107cca1a3.png)

# Editing Tools
There are three editijng tools: a pen tool, a selection tool, and an eraser tool.
The active tool can be switched from the main toolbar.

![image](https://user-images.githubusercontent.com/7324519/37137910-42ae4414-22eb-11e8-8f2c-cf9a6a7b953a.png)

# Editing Notes
# About Divisions
In this editor, all notes are placed on divisions (quantizations in musical terms). You can change the division from the dropdown box shown below.

![image](https://user-images.githubusercontent.com/7324519/37137885-2aabe45c-22eb-11e8-9d0b-d27d840c6476.png)

You can also select "Custom" which will allow you to use divisions not specified in the dropdown.

![image](https://user-images.githubusercontent.com/7324519/37137895-34373ee0-22eb-11e8-9b8f-724f1c1ef085.png)

## Short Notes (TAP, ExTAP, Flick, Damage)
Click in the NotePane with the pen tool to place a note at the position (specified by the division).

![image](https://user-images.githubusercontent.com/7324519/37137950-71acca88-22eb-11e8-8d2f-9de812650b1f.png)

You can move the note by dragging in the middle and adjust the width by dragging either edge of the note.

![image](https://user-images.githubusercontent.com/7324519/37138011-b7c70010-22eb-11e8-88f0-b651cc609b27.png)
![image](https://user-images.githubusercontent.com/7324519/37138021-c2f31546-22eb-11e8-9b69-dd8fc6ab86a6.png)

Erase the note by clicking on it with the eraser tool.

## Long Notes (Hold, Slide)
Clicking on the NotePane will place the start of the long note. Drag the end point (while the mouse button is still held) to set its length.

![image](https://user-images.githubusercontent.com/7324519/37264078-d4888e66-25ee-11e8-91ac-fdac15089bd9.png)

After placing the note, you can adjust its length by dragging the end point. As with short notes, you can move and change the width by dragging the start note.
Erase the note by clicking on **the start note** with the eraser tool. You cannot delete the note by clicking on its background or the end note.

Place and edit Slide notes using the same method.
Clicking on the background of a Slide note with the SLIDE button enabled will add an invisible step point.
Clicking on the background of a Slide note with the SLIDE (STEP) button enabled will add a visible step point.

![image](https://user-images.githubusercontent.com/7324519/37264121-162981f4-25ef-11e8-8a74-91bad69d40d8.png)
![image](https://user-images.githubusercontent.com/7324519/37264134-23069df8-25ef-11e8-9381-3cdc1f9661ca.png)

All step points can be moved and resized like short notes.

## AIR
AIR notes must be linked to a parent note.
To insert an AIR note, click on the **parent note**(Short note or long note end point).
To erase an AIR note, click on the **AIR note itself**.

To add AIR-ACTIONs, click and hold on a parent note and drag to determine the end point.
After placed, the end point can be dragged like a long note.
Click on the green guide line to add additional AIR-ACTIONs.

## Selecting Notes
After selecting a range of notes using the selection tool, you can move them by dragging the range.
Only notes within the selection are affected. The **entirety** of long notes must be selected to move them. **You cannot move AIR notes or AIR-ACTIONs on their own, only their parent note**. 

# Menu Bar
## File
These should be self-explanatory.

## Edit
### Copy and Paste
Select notes using the selection tool first, then you may use cut / copy / paste.

### Flip Selected Notes
This will flip the notes around the center of the play area.

### Remove Selected Events
This will delete events (BPM change, High Speed, Time Signature change) at the selected measure. You cannot delete the first measure's events.

## View
### Score Preview
Switch to [Preview Mode(http://sdvx.in/chunithm.html).
Notes cannot be added while in Preview Mode.

![image](https://user-images.githubusercontent.com/7324519/36303391-5f361d1a-134f-11e8-93f4-3e68f7a371d9.png)

## Insert
Insert an event at the current cursor position (highlighted in red).
Move the cursor by clicking with the selection tool.

### BPM
Change the BPM.
To modify the entire song, change the BPM in the first measure.
While decimals are not displayed, you can still enter them into the popup.

### High Speed
Change the scroll speed.

### Time Signature
Change the time signature.
Insert these events at the beginning of a measure (it will not function properly otherwise).

## Help
### Official Wiki
This will open the official GitHub wiki.

### Version Info
Displays the current version information.
Please include the version number when reporting bugs.

# Simple Preview
By selecting a source file using File->Score Properties, you can play back the song and notes at the same time.
The offset value corresponds to the beginning of the first measure.
Song previews will begin at the selected measure.

# Export
Export to a *.sus file using File->Export or the Export button. Be sure to specify an output destination.

Using the Export button will reuse the same settings if you have already entered them.
