* audio.<code>play(): void</code><br>
Starts playing the video as soon as the audio is loaded. In case the audio was previously paused, it continues to play from the position that had been paused.

* playlist.<code>next(): void</code>
Stops the current audio and starts playing the next one based in the list provided in the AudioPlaylist instance. In case the current audio is the last in the list, it starts playing the first one.

* playlist.<code>prev(): void</code>
Stops the current audio and starts playing the previous one based in the list provided in the AudioPlaylist instance. In case the current audio is the first in the list, it starts playing the last one. 

* audio.<code>pause(): void</code><br>
Pauses the audio and can be played again by calling the `play` method

* audio.<code>toggle(): void</code><br>
Plays or pause the current audio

* audio.<code>stop(): void</code><br>
Stops playback immediately.