* files: <code>string[] | { [key: string]: number }</code><br>
If you pass files with a weighted structure, the playlist will be played in a loop and shuffled.
```js
import { AudioPlaylist } from 'ts-audio';
import songOne from './1.mp3';
import songTwo from './2.mp3';
import songThree from './3.mp3'; 

const playlist = AudioPlaylist({
 files: { [songOne]: 1, [songTwo]: 5, [songThree]: 1 },
});

playlist.play(); // `songTwo` will execute five times more often than `songOne` and `songTree`
```

* volume?: <code>number</code> (Range 0-1, <code>1</code> by default)

* loop?: <code>boolean</code> (<code>false</code> by default)

* preload?: <code>boolean</code> (<code>false</code> by default)

* preloadLimit?: <code>number</code> (<code>3</code> by default)
Defines the maximum number of files that will be requested concurrently

* shuffle?: <code>boolean</code> (<code>false</code> by default)<br>
Shuffles the order of all files passed by parameter before playing them.
