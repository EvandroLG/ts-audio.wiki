* playlist.<code>play(): void</code><br>
Starts to play first audio as soon as the first audio is loaded. Once the audio has finished playing, automatically it starts to play the next one.

* playlist.<code>next(): void</code><br>
Stops the current audio and starts playing the next one based in the list provided in the AudioPlaylist instance. In case the current audio is the last in the list, it starts playing the first one. 

* playlist.<code>prev(): void</code><br>
Stops the current audio and starts playing the previous one based in the list provided in the AudioPlaylist instance. In case the current audio is the first in the list, it starts playing the last one. 

* playlist.<code>pause(): void</code><br>
Pauses the Playlist and can be played again from the previous position by calling the `play` method.

* playlist.<code>toggle(): void</code><br>
Plays or pause the current audio.

* playlist.<code>stop(): void</code><br>
Stops playback immediately.