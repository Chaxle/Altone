# User guide

This guide describes every window, tool, and setting in Altone 1.0.1. If you are new, start with [Make a song from start to finish](first-song.md).

On a Mac, use **⌘** where this guide says **Ctrl**, and **Option** where it says **Alt**.

**Contents**

- [Words used in Altone](#words-used-in-altone)
- [The window](#the-window)
- [Simplified and Advanced](#simplified-and-advanced)
- [Library](#library)
- [Timeline](#timeline)
- [Editor for notes](#editor-for-notes)
- [Editor for recordings](#editor-for-recordings)
- [Recorder](#recorder)
- [Extractor](#extractor)
- [Settings of a track](#settings-of-a-track)
- [Settings of a sample](#settings-of-a-sample)
- [Settings of a sound](#settings-of-a-sound)
- [Copy settings and paste settings](#copy-settings-and-paste-settings)
- [Import](#import)
- [Export](#export)
- [Songs and files](#songs-and-files)
- [Preferences](#preferences)

## Words used in Altone

| Word | Meaning |
| --- | --- |
| Sample | A piece of music that you can use many times: either notes with an instrument, or a recording |
| Clip | One place on the timeline where a sample plays |
| Copy | A clip that uses the same sample as another clip |
| Track | A row on the timeline, with its own volume and effects |
| Group | A track that holds other tracks and changes their sound together |
| Section | A named part of the song, such as a verse |
| Node | A point that sets a value at one moment, so that the value can change over time |
| Slide | A note that bends to another pitch |

**Editing a sample changes every copy of it.** To change one copy only, right-click its clip and choose **Make unique** first.

## The window

![Altone in Advanced](images/advanced.png)

- **Library** on the left holds instruments, your samples, and loops.
- **Editor**, **Recorder**, and **Extractor** share the middle.
- **Track**, **Sample**, and **Sound** on the right hold the settings of what you selected.
- **Timeline** at the bottom is your song. The tools are on its left. The volume of the whole song is on its right.
- The line at the very bottom tells you what you can do with the thing under the pointer.

Drag the edges between the panels to resize them. Press the `` ` `` key for a taller timeline, and again to go back.

Blue numbers are controls. Drag them sideways to change them, or click to type a number. Right-click almost anything to see everything you can do with it.

**Ctrl+Z** undoes the last step, and **Ctrl+Shift+Z** brings it back.

## Simplified and Advanced

Altone starts in Simplified. The **Advanced** button at the top right shows every control, and you can switch at any time without changing your song. A setting you made in Advanced keeps working in Simplified.

These are in Advanced only:

- turning snapping off, triplets, and exact lengths in beats
- **Slip**, **Quantize**, **Double length**, and **Halve length** in the Editor
- **Lock** on tracks
- the pan, low cut, drive, pitch, compressor, and ducking of a track
- the row of stems that shows how loud each note is
- all scales (Simplified shows four)
- section tempo, microphone channels, and the timing test
- exact start and end, **Custom range**, **Slice at every hit**, and **Save as playable instrument** in the Extractor
- the **Editing**, **Sound**, and **Export** pages of Preferences

## Library

![The Loops tab of the Library](images/loops.png)

**Instruments** has 82 sounds in families such as Keys, Guitars, Strings, and Drums. "Recorded" marks recordings of real instruments. The others are made by Altone. Click a name to hear it. Press **+** to use it in the sample that is open in the Editor, or drag it onto a track to start a new sample with it. Previews stay silent while the song plays.

**My samples** lists the samples in this song. Drag them into folders to sort them. **+** adds one to the timeline at the playhead. The sounds from your [Sounds folder](#songs-and-files) are here too, in every song.

**Loops** has 41 ready-made pieces in five groups: Beats, Bass, Chords, Melody, and Textures. Pick a key at the top and they play in that key. They are made of notes, so you can edit them.

**Show copies**, in the right-click menu of a sample, marks every place where the song uses it.

## Timeline

![The timeline, with sections, tracks, and a node lane](images/timeline.png)

### Tools

| Tool | Key | What it does |
| --- | --- | --- |
| Selection | V | Selects, moves, trims, and loops clips |
| Select Ahead | A | Selects every clip from the click on. Shift-click does it for one track |
| Razor | C | Cuts a clip where you click. Shift-click cuts all tracks |
| Pen | P | Adds nodes, and draws notes in the Editor |
| Section | G | Names and colors a part of the song when you drag across it |
| Hand | H | Moves the view |
| Zoom | Z | Zooms in when you click, out when you right-click |

### Play

- **Shift+Space** plays and pauses the song. **Space** plays the window you clicked last: Editor, Timeline, or Extractor.
- Click the ruler to move the playhead.
- **I** and **O** set an in point and an out point. Then only the part between them plays. **Ctrl+Shift+X** clears them.
- **Ctrl+L** plays the song or that part again and again.
- **View > Metronome** ticks on every beat while the song plays. It is never part of an export.
- **M** adds a marker. Double-click a marker to rename it.

**Tempo** is the speed of the song in beats per minute. **Signature** is how many beats a bar has. **Snap to** is the grid that clips and nodes jump to. Hold **Ctrl** while you drag to ignore the grid.

### Clips

- **Move:** drag it. **Copy:** hold **Alt** and drag it.
- **Loop:** drag its right edge past the end. It repeats for as long as you pull.
- **Trim:** drag an edge inward.
- **Fade:** drag the small squares in the top corners of a selected clip.
- **Edit:** double-click it.
- **Select several:** Shift-click them, or drag a box.
- **Split** at the playhead with **Ctrl+K**.
- **Delete** with **Del**. **Shift+Del** also closes the gap.
- Double-click an empty place to start a new sample there.

When you drop a clip on top of another, it cuts away only the part that it covers.

### Tracks

Each track has **M** (mute), **S** (solo, to hear only this track), a volume number, and a diamond that opens its node lane. In Advanced, the lock protects it from edits. Double-click the name to rename it, and drag it up or down to reorder.

Select several tracks with **Ctrl+click**, or a range with **Shift+click**. Volume, mute, solo, color, height, and delete then apply to all of them.

To make a group, right-click a track and choose **Group in a new group**. Drag other tracks into it by their names. The group's volume and effects change everything in it.

### Sections

Drag across the song with the Section tool to make a section. Drag a section to move that part of the song with its music, on all tracks. Right-click it to repeat it, move it earlier or later, give it its own signature, or play only this section. In Advanced, a section can also have its own tempo, which changes at once or little by little.

### Nodes: change a setting over time

1. Select a track and open **Track** on the right.
2. Click the stopwatch beside a setting. The first node appears at the playhead, and a lane opens under the track.
3. Move the playhead and change the setting. That adds another node.
4. Drag the nodes in the lane to adjust them. Double-click the line to add a node, and double-click a node to remove it.

Right-click a node to choose how the value moves to the next one: **Linear**, **Bezier**, **Ease in**, **Ease out**, or **Hold**. Click the stopwatch again to remove all nodes and keep the current value.

## Editor for notes

![The Editor with sliding notes](images/editor.png)

Click the grid to place a note, or drag right for a longer one. Drag a note to move it and drag its ends to change its length. Double-click it to remove it. To select several notes, hold **Shift** and drag a box. Drum kits show the name of each drum in place of piano keys.

- **Key** and scale: the lighter rows sound right together. With **Stay in key** on, the notes you place or move land on them.
- **Length** makes the sample 1, 2, or 4 bars long. You can also drag the end marker in the ruler.
- **Snap to** is the note length that notes jump to.
- **Slide** bends notes: drag the start, middle, or end of a note up or down. Click a bent note to add a node. Holding **Alt** does the same.
- **Velocity** is how loud a note is. In Advanced, drag the stems at the bottom. In both modes, you can right-click a note and pick a velocity.
- **Generate** fills the sample with a new beat, bassline, chords, or melody. Undo brings your notes back.
- **More** changes many notes at once: quantize to the grid, humanize, double or halve the length, move by an octave, straighten slides, or clear.
- **Slip** (key **Y**, in Advanced) moves all notes earlier or later when you drag. Notes that leave one end come back at the other.

## Editor for recordings

A recording opens as a waveform.

- Drag the edges to trim it. Drag across it to select a part, then keep only that part, cut it out, silence it, or make a new sample from it.
- Set a length in bars or beats to fit the recording to the song. It stretches, and its pitch stays the same. With **Follow tempo** on, it also keeps up when the tempo of the song changes.
- Volume, pitch, fades, and reverse are in the bar above the waveform. Volume and fades show in the waveform.
- **Slip** (key **Y**, in Advanced) moves the recording under its trimmed edges. Its length and place in the song stay the same.

After an import, Altone offers to match the recording to the song if it hears a steady beat with another tempo. You can also give the song the tempo of the recording.

## Recorder

![The Recorder, set to play notes on the computer keyboard](images/recorder.png)

Open the **Recorder** tab or press **Shift+R**. What you record lands on the timeline, where the playhead was when you started. It never covers another clip.

1. Choose **Instrument** or **Microphone**.
2. Move the playhead to where the recording should start.
3. Press **Record** or **Space**. Altone counts one bar in.
4. Play or sing.
5. Press **Space** to stop and keep the take.

The Recorder stays open, so you can go again right away. **Ctrl+Z** removes a take you don't want.

**With an instrument**, play the lettered keys on your computer keyboard. **Z** and **X** change the octave, **C** and **V** the loudness. A MIDI keyboard connects by itself when you choose it from the input list. **Add to** plays the open sample round and round and adds what you play on every pass, which is good for building a beat. **Keep what I just played** saves notes that you played before you pressed Record.

**With a microphone**, watch the level and aim for the green part. A recording can last ten minutes. Wear headphones, so that the microphone does not hear the song. **Hear yourself** plays your voice back while you record.

By default, Altone records in stereo when the two sides differ, and in mono when you have one microphone on one input. In Advanced, or in **Preferences > Recording**, you can choose this yourself.

If your recordings sit a little late, turn on Advanced and press **Test** beside **Timing**. Altone plays five beeps, listens for them, and corrects later recordings. Hold the microphone near the speaker for this.

**Backing track** sets how loud the song is while you record. It does not change the song.

## Extractor

![The Extractor with a song loaded](images/extractor.png)

The Extractor takes a part out of a recording and makes a sample of it. It opens audio and video files. **Use my current song** opens your own song.

1. Drop a file on the Extractor or press **Open audio file**.
2. Choose how much to use: **All**, **1 bar**, **2 bars**, or **4 bars**. Drag the marked part to where you want it. In Advanced you can drag its edges freely.
3. Under **Isolate**, choose what to keep.
4. Press **Save as sample**, or **Save and add to timeline**.

| Isolate | What it keeps |
| --- | --- |
| Everything | The recording as it is |
| Drums and hits | Short, sharp sounds |
| Notes and chords | Sounds that hold a pitch |
| Center | What is the same left and right, often the vocal or bass |
| Sides | What differs between left and right |
| Lows, Mids, Highs | Below 250 Hz, 250 Hz to 4 kHz, above 4 kHz |
| Custom range | What lies between two limits you set (Advanced) |

Isolate works on up to 60 seconds at a time. It separates by frequency and by stereo position. It can't take a finished song apart into a clean vocal and clean drums.

**Match song tempo** makes the recording faster or slower to fit your song. In Advanced, **Save as playable instrument** lets you play the sound as notes, and **Slice at every hit** saves up to 32 pieces.

Only use recordings that you made or are allowed to use.

## Settings of a track

Select a track and open **Track**.

- **Effect controls:** volume, pan, brightness, low cut, reverb, echo, drive, and pitch. Click a stopwatch to [change a setting over time](#nodes-change-a-setting-over-time).
- **Looks:** ready-made settings. **Clean**, **Warm**, **Spacious**, **Lo-fi**, **Far away**, and **Radio**.
- **Tone (EQ):** makes the bass, mids, and treble louder or softer. In Advanced you also choose where each of them begins.
- **Compressor:** brings loud and quiet notes closer together. Start with **Even out**, **Punchy**, or **Squash**.
- **Ducking:** makes this track quieter for a moment whenever another track plays. A bass that ducks under the drums leaves room for the kick.

The slider beside the timeline sets the volume of the whole song, in the export too. Double-click it for 0 dB.

## Settings of a sample

![The Sample tab](images/sample.png)

Select a clip and open **Sample**.

- **Key** and **Swing** belong to the sample, so every copy changes. Swing plays every second step a little late. The notes stay where they are on the grid.
- **Time** sets where the clip starts, how long it is, and where in the sample it begins.
- **This copy** has the volume, pitch, fades, and mute of this clip only.

When several clips are selected, a change applies to all of them. You can also give all of them the same sound from here.

## Settings of a sound

**Sound** shapes the instrument of the open sample. **Try it** plays it. **Save** keeps it under your own name, in **Instruments > My instruments**, for all your songs.

In Simplified you see the settings that change the sound the most, such as brightness, attack, and release. **Show all sound settings** opens the rest, and Advanced always shows them. They depend on the kind of sound:

- **Synth:** three oscillators, custom wave, thickness, FM amount, envelope, filter, and vibrato
- **Plucked strings:** how bright the string is, how fast it fades, and how much the body of the instrument adds
- **Drum kits:** tuning, length, and snap
- **Recorded instruments:** envelope, filter, and vibrato

## Copy settings and paste settings

![The Paste settings window](images/paste.png)

1. Select a clip or a track and press **Ctrl+Alt+C**, or right-click it and choose **Copy settings**.
2. Select one or more others and press **Ctrl+Alt+V**.
3. Tick what should come over and press **Paste**.

Clips can share their sound, volume, pitch, fades, swing, key, and color. Tracks can share their volume, pitch, effects, and color. Altone remembers your ticks.

To give a whole track one sound, right-click a clip and choose **Use its sound on the whole track**.

## Import

Press **Import** in the Library or **Ctrl+I**, or drop files and folders on the Library or the timeline. You can import many files at once.

- **Audio:** WAV, MP3, OGG, M4A, FLAC, and most other common types. Altone can also use the sound of video files.
- **MIDI:** the notes come in as new tracks.

If a file can't be opened, Altone names it and imports the rest.

## Export

![The Export window](images/export.png)

Press **Export** or **Ctrl+M**.

| Type | Choose it for |
| --- | --- |
| MP3 | Sharing. Small, and plays everywhere |
| WAV | Video editing and other music programs. Full quality, large |
| FLAC | Full quality in a smaller file than WAV |
| MIDI | Going on in another music program. Only the notes, no sound |

- **Part** exports the whole song, one section, or the part between the in and out points. The file name follows the part you pick.
- **Tracks** makes one file, or a file for each track.
- **More options** has the sample rate, mono or stereo, loudness, the ending, which tracks to include, and the title, artist, album, and year. **As loud as it can go** raises the volume until the loudest moment reaches the limit. Tick **Same as file** to use the file name as the title.

Exports go to `Music/Altone/Exports` unless you choose another folder. Altone never replaces an export that is already there. It adds a number to the name.

## Songs and files

**File > Open song** shows your songs. **Ctrl+S** saves. A `*` beside the name at the top means that the song has changes you have not saved. Altone also keeps the open song while you work, so it is still there after a crash or a restart.

Everything is in the `Altone` folder inside your computer's Music folder:

| Folder | Contents |
| --- | --- |
| `Songs` | One `.altone` file for each song, with its recordings inside |
| `Sounds` | Sound files you put here show up in **My samples** in every song |
| `Exports` | The files that Export makes |
| `Safety copies` | How each song was before you last saved it. Altone keeps three for each song |

To move a song to another computer, copy its `.altone` file. To go back to a safety copy, choose **File > Open song**, press **Open a file...**, and pick the copy.

Altone makes a new safety copy only when the last one is at least five minutes old. Copy the whole folder somewhere else from time to time, because safety copies don't help when a disk breaks.

## Preferences

![The Appearance page of Preferences](images/preferences.png)

Open **Edit > Preferences** or press **Ctrl+,**. On a Mac it is also in the **Altone** menu. Every change counts at once.

| Page | What you can set |
| --- | --- |
| General | Language, which mode Altone opens in, and the welcome screen |
| Appearance | How dark the panels are, the accent color, the size of everything, and the height of new tracks |
| Editing | What Space plays, snapping, Stay in key, and the length and key of new samples |
| Sound | Speakers, preview volume, and safer playback if you hear crackles |
| Recording | Microphone, mono or stereo, count-in, metronome, and the timing test |
| Export | Folder, file type, quality, and your artist name |
| Files | Where songs and sounds are, and how many safety copies to keep |

**Reset to defaults** resets the page you are on.
