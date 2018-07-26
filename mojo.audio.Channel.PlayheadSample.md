_[[mojo:|mojo]]:[[mojo.audio|mojo.audio]].[[mojo.audio.Channel|Channel]].PlayheadSample_
##### Property PlayheadSample:[[monkey:monkey.types.Int|Int]]
Channel playhead sample offset.

Gets or sets the sample offset of the sound currently playing.

If the channel is playing when set, playback is immediately affected.

If the channel is not playing when set, the offset will be applied when the Play method is invoked.
