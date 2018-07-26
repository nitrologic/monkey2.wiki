_[[mojo:|mojo]]:[[mojo.audio|mojo.audio]].Channel_
##### Class Channel Extends [[std:std.resource.Resource|std.resource.Resource]]

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new audio channel. |

| Properties | |
|:---|:---|
| [[Flags|Flags]] |  _(read only)_ |
| [[Pan|Pan]] | Channel pan in the range -1 (left) to 1 (right). |
| [[Paused|Paused]] | True if channel is paused. |
| [[PlayheadSample|PlayheadSample]] | Channel playhead sample offset. |
| [[PlayheadTime|PlayheadTime]] | Channel playhead time offset. |
| [[Playing|Playing]] | True if channel is playing audio. _(read only)_ |
| [[Rate|Rate]] | Channel playback rate. |
| [[Volume|Volume]] | Channel volume in the range 0 to 1. |

| Methods | |
|:---|:---|
| [[Play|Play]] | Plays a sound through the channel. |
| [[Stop|Stop]] | Stops channel. |
