Both properties are `getter` and `setter`:

* audio.<code>volume: number</code>
* audio.<code>loop: boolean</code>

Read-only property:
* audio.<code>state: 'running' | 'suspended' | 'closed'</code>
  * `suspended`: the audio has been suspended.
  * `running`: the audio is running.
  * `closed`: the audio has been closed.
* audio.<code>audioCtx</code>: Returns the AudioContext object
  