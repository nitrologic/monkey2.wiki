_[[std:|std]]:[[std.audio|std.audio]].AudioData_
##### Class AudioData Extends [[std:std.resource.Resource|Resource]]
The AudioData class.

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new AudioData object |

| Properties | |
|:---|:---|
| [[Data|Data]] | The actual audio data. _(read only)_ |
| [[Duration|Duration]] | The duration, in seconds, of the audio. _(read only)_ |
| [[Format|Format]] | The format of the audio. _(read only)_ |
| [[Hertz|Hertz]] | The playback rate of the audio. _(read only)_ |
| [[Length|Length]] | The length, in samples, of the audio. _(read only)_ |
| [[Size|Size]] | The size, in bytes of the audio data. _(read only)_ |

| Methods | |
|:---|:---|
| [[GetSample|GetSample]] | Gets a sample at a given sample index. |
| [[SetSample|SetSample]] | Sets a sample at a given sample index. |

| Functions | |
|:---|:---|
| [[Load|Load]] | Loads audio data from a file. |
