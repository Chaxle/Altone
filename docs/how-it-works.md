# How Altone works

This page is for people who want to know what happens under the surface, or who want to read Altone's files with another program. You don't need it to make music.

## Technology

Altone is written in JavaScript, HTML, and CSS, and runs in [Electron](https://www.electronjs.org), which brings its own copy of the Chromium browser. The panels are drawn on canvas. Sound is made with the Web Audio API.

There are four kinds of instruments:

- **Synth:** three oscillators with a filter and envelope
- **String:** a calculated model of a plucked string
- **Drums:** kits made by calculation
- **Recorded:** short recordings of real instruments, played faster or slower to reach the notes between them

Export calculates the song again from the start instead of recording what you hear, so a slow computer gives the same file as a fast one.

## Internet and permissions

The window can only load files that came with Altone. It blocks every connection to the internet. A link in **Credits** opens in your normal browser.

Altone uses the microphone only while the microphone is chosen in the Recorder. It does not use the camera.

## Where files are

| What | Windows | Mac |
| --- | --- | --- |
| The program | `%LOCALAPPDATA%\Programs\Altone` | Where you put it, usually `Applications` |
| Songs, sounds, exports, safety copies | `Music\Altone` | `~/Music/Altone` |
| Settings, own instruments, and the open song with its unsaved changes | `%APPDATA%\Altone` | `~/Library/Application Support/Altone` |

The program folder is replaced with every update. The other two are never changed by the installer.

A save writes the new file beside the old one and then swaps them, so a crash while saving can't leave half a song.

## The song format

An `.altone` file is JSON text in UTF-8:

```json
{
	"loopline": 1,
	"app": "1.0.1",
	"project": { "v": 1, "name": "My song", "bpm": 100, "sig": [4, 4], "samples": {}, "tracks": [] },
	"audio": { "<id>": "<WAV file as base64>" }
}
```

- `loopline` was the working title of Altone. It marks the file as a song.
- `app` is the version that saved it. Files from 1.0.0 don't have it.
- `project.v` is the version of the format. Altone does not open a file with a higher number than it knows, and says that the song needs a newer Altone.

All times are in quarter notes, called beats here, and not in seconds. A tempo change therefore moves nothing.

| Part of `project` | Contents |
| --- | --- |
| `samples` | Samples by id. `type` is `notes` or `audio` |
| `tracks` | Tracks in order. Each has `clips`, `params` for its settings, and `group` when it is in one. A track with `bus: true` is a group |
| `sections`, `markers` | Named parts and markers |
| `folders` | Folders in My samples |
| `key` | The key for new samples |
| `in`, `out` | The in and out points, or `null` |
| `master` | Volume of the whole song in dB |

A note is `{ "id", "t", "d", "p", "v", "keys" }`: start, length, pitch as a MIDI number, velocity from 0 to 1, and the nodes of a slide or `null`.

A clip is `{ "id", "sample", "t", "d", "off", "gain", "semi", "fi", "fo", "mute" }`: which sample, start, length, where in the sample it begins, volume in dB, pitch in semitones, fade in, fade out, and mute. A clip that is longer than its sample repeats it.

A setting in `params` is `{ "v", "keys" }`: its value, and its nodes or `null`.

## Limits

- One recording can last ten minutes.
- Isolate in the Extractor works on up to 60 seconds.
- Slice at every hit saves up to 32 pieces.
- Tempo goes from 40 to 220 bpm.
- Recordings stay in memory without compression. One minute of mono at 48 kHz takes about 11.5 MB, and stereo takes twice that.
