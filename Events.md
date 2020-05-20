To listen to an event, use the following method:

```js
audio.on(eventType: string, callback: (param: { data: any }) => void)
```

## Event Types
* <code>ready</code><br>
Triggered after the audio file has been loaded and decoded.<br>
`data` returns a `AudioBuffer` with the following properties:
  * `duration`
  * `length`
  * `numberOfChannels`
  * `sampleRate`

* <code>start</code><br>
Triggered as soon as the audio is played for the first time.

* <code>state</code></br>
Fires when the audio context's state changes.
`data` returns the possible values:
  * `suspended`: The audio has been suspended
  * `running`: The audio is running
  * `closed`: The audio has been closed