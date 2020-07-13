To listen to an event, use the following method:

```js
playlist.on(eventType: string, callback: (param: { data: any }) => void)
```

## Event Types
* <code>start</code><br>
Triggered as soon as the audio is played for the first time.

* <code>end</code></br>
Fires when the playlist ends playing.