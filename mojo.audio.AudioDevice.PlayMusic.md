_[[mojo:|mojo]]:[[mojo.audio|mojo.audio]].[[mojo.audio.AudioDevice|AudioDevice]].PlayMusic_
##### Method PlayMusic:[[mojo:mojo.audio.Channel|Channel]]( path:[[monkey:monkey.types.String|String]],finished:Void()=Null,paused:[[monkey:monkey.types.Bool|Bool]]=false )
Starts streaming audio playback.

PlayMusic starts a piece of audio streaming from a file in the background.

When the audio finishes, the optional `finished` function is invoked.

The returned [[Channel]] instance is automatically discarded when the audio stops, so should not be discarded by your code.

The audio file must be in .ogg format.
