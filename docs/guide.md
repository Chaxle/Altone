# User guide

This guide describes every window, tool, and setting in Altone 1.0.3d. If you are new, start with [Make a song from start to finish](first-song.md).

On a Mac, use **⌘** where this guide says **Ctrl**, and **Option** where it says **Alt**.

**Contents**

- [Words used in Altone](#words-used-in-altone)
- [The window](#the-window)
- [Simplified and Advanced](#simplified-and-advanced)
- [Library](#library)
- [Timeline](#timeline)
- [Write notes](#write-notes)
- [Chords](#chords)
- [Pickup: notes before bar 1](#pickup-notes-before-bar-1)
- [Your own drum kit](#your-own-drum-kit)
- [Record notes](#record-notes)
- [Record with a microphone](#record-with-a-microphone)
- [Edit a recording](#edit-a-recording)
- [Extract a part of a recording](#extract-a-part-of-a-recording)
- [Mixer](#mixer)
- [Effects](#effects)
- [Settings of the song](#settings-of-the-song)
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
| Pickup | Notes that start before bar 1 and lead into it |
| Pad | One row of a drum kit, with one sound on it |
| Piece | A part of a recording that you can move, trim and change by itself |
| Take | One of several recordings of the same part |

**Editing a sample changes every copy of it.** To change one copy only, right-click its clip and choose **Make unique** first.

## The window

![Altone in Advanced](images/advanced.png)

- **Library** on the left holds instruments, your samples, loops, and effects.
- The **Editor** is in the middle. Its **Notes** tab is for samples made of notes, and its **Audio** tab is for recordings.
- **Song**, **Track**, **Sample**, and **Sound** on the right hold the settings of the song and of what you selected.
- **Timeline** at the bottom is your song. The tools are on its left. The volume of the whole song is on its right, with a button above it that opens the [mixer](#mixer).
- The line at the very bottom tells you what you can do with the thing under the pointer.

Drag the edges between the panels to resize them. **View > Reset layout** puts them back. Press the `` ` `` key for a taller timeline, and again to go back.

Blue numbers are controls. Drag them sideways to change them, or click to type a number. Right-click almost anything to see everything you can do with it.

**Ctrl+Z** undoes the last step, and **Ctrl+Shift+Z** brings it back.

## Simplified and Advanced

Altone starts in Simplified. The **Advanced** button at the top right shows every control, and you can switch at any time without changing your song. A setting you made in Advanced keeps working in Simplified.

These are in Advanced only:

- turning snapping off, triplets, and exact lengths in beats
- **Slip**, **Quantize**, **Double length**, and **Halve length**
- **Lock** on tracks
- the pan and pitch of a track, and the stopwatches beside the settings of samples, sounds, and effects
- the row of stems that shows how loud each note is
- all scales (Simplified shows four)
- section tempo
- putting the best parts of several takes together, and the finer choices in **Chop**, **Tune**, and **Extract**
- the **Editing**, **Sound**, and **Export** pages of Preferences

## Library

![The Loops tab of the Library](images/loops.png)

**Instruments** has 88 sounds in families such as Keys, Guitars, Strings, and Drums. "Recorded" marks recordings of real instruments. The others are made by Altone. Click a name to hear it. Press **+** to use it in the sample that is open in the Editor, or drag it onto a track to start a new sample with it. Previews stay silent while the song plays.

**My samples** lists the samples in this song. Drag them into folders to sort them. **+** adds one to the timeline at the playhead. The sounds from your [Sounds folder](#songs-and-files) are here too, in every song.

**Loops** has 41 ready-made pieces in five groups: Beats, Bass, Chords, Melody, and Textures. Pick a key at the top and they play in that key. They are made of notes, so you can edit them.

**Effects** has 30 effects in seven groups. Click one to hear what it does, and drag it to where you want it. See [Effects](#effects).

To pick several samples, hold **Ctrl** or **Shift** and click them. You can then drag them together, or right-click them to export each as a file, make a drum kit with them, or delete them.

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

- **Shift+Space** plays and pauses the song. **Space** plays the window you clicked last, the Editor or the Timeline.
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
- **Volume line:** drag the thin line across a clip up or down to make that clip louder or quieter. Hold **Ctrl** and click the line to add a node, or click it with the Pen. Then drag the nodes to change the volume inside the clip.
- **Edit:** double-click it.
- **Select several:** Shift-click them, or drag a box.
- **Split** at the playhead with **Ctrl+K**.
- **Delete** with **Del**. **Shift+Del** also closes the gap.
- Double-click an empty place to start a new sample there.

When you drop a clip on top of another, it cuts away only the part that it covers.

### Tracks

Each track has **M** (mute), **S** (solo, to hear only this track), a volume number, and a diamond that opens its node lane. In Advanced, the lock protects it from edits. Double-click the name to rename it, and drag it up or down to reorder.

Select several tracks with **Ctrl+click**, or a range with **Shift+click**. Volume, mute, solo, color, height, and delete then apply to all of them.

To make a group, right-click a track and choose **Group in a new group**. Drag other tracks into it by their names. Click its arrow to fold it. A folded group still shows the clips of its tracks. The group's volume and effects change everything in it.

### Sections

Drag across the song with the Section tool to make a section. Drag a section to move that part of the song with its music, on all tracks. Right-click it to repeat it, move it earlier or later, give it its own signature, or play only this section. In Advanced, a section can also have its own tempo, which changes at once or little by little.

### Nodes: change a setting over time

1. Select a track and open **Track** on the right.
2. Click the stopwatch beside a setting. The first node appears at the playhead, and a lane opens under the track.
3. Move the playhead and change the setting. That adds another node.
4. Drag the nodes in the lane to adjust them. Double-click the line to add a node, and double-click a node to remove it.

Right-click a node to choose how the value moves to the next one: **Linear**, **Bezier**, **Ease in**, **Ease out**, or **Hold**. Click the stopwatch again to remove all nodes and keep the current value.

In Advanced, the settings of samples, sounds, and effects have stopwatches too. Nodes in a sample repeat with it.

## Write notes

![The Notes tab with sliding notes](images/editor.png)

Click the grid to place a note, or drag right for a longer one. Drag a note to move it and drag its ends to change its length. Double-click it to remove it. To select several notes, hold **Shift** and drag a box. Drum kits show the name of each drum in place of piano keys. Click a key or a name to hear it. They light up as they play.

- **Key** and scale: the lighter rows sound right together. With **Stay in key** on, the notes you place or move land on them.
- **Length** makes the sample 1, 2, or 4 bars long. You can also drag the end marker in the ruler.
- **Snap to** is the note length that notes jump to.
- **Slide** bends notes: drag the start, middle, or end of a note up or down. Click a bent note to add a node. Holding **Alt** does the same.
- **Velocity** is how loud a note is. In Advanced, drag the stems at the bottom. In both modes, you can right-click a note and pick a velocity.
- **Generate** fills the sample with a new beat, bassline, chords, or melody. Undo brings your notes back.
- **More** changes many notes at once: quantize to the grid, humanize, double or halve the length, move by an octave, straighten slides, or clear.
- **Slip** (key **Y**, in Advanced) moves all notes earlier or later when you drag. Notes that leave one end come back at the other.

## Chords

![Three notes, each with its chord](images/chords.png)

Press **Chord** and pick one. Every note you place or record then brings the chord along. The chord notes look fainter and follow your note when you move or stretch it.

- **Fits the key** picks the chord that belongs to the key. The others, such as **Major**, **Minor 7th**, or **Power**, are the same on every note.
- The arrows beside **Chord** go through the chords and play each one.
- Select a note to change only its chord.
- Click a faint note to make it a normal note, or press **Delete** to leave it out of the chord.

## Pickup: notes before bar 1

![A sample with a pickup in the Notes tab](images/pickup.png)

Many melodies start a little early, before the first strong beat. Such a start is called a pickup. To add one to a sample of notes, drag the start marker in the ruler of the Notes tab to the left, or set **Pickup** in the **Sample** tab. Then place notes in the new space.

- Bar 1 stays where it is on the timeline. The pickup plays just before it, over whatever is there, and the timeline shows it in a lighter shade.
- When the sample repeats, its pickup leads into every round. In Advanced, turn off **Pickup before every round** to play it only once.
- A pickup at the very start of the song needs room. Set **Pickup** in the **Song** tab, or right-click the ruler and choose **Add a pickup before bar 1**. The song then starts there, and bar 1 is still called bar 1. **Repeat from** decides whether the pickup plays again when the song repeats.

Recordings have no pickup. Put them where you want them on the timeline.

## Your own drum kit

![A drum kit with its pads](images/kit.png)

Press **New drum kit** in **Instruments**. The Editor shows one row for each pad. Drop sounds on the rows, one or several at a time, from **My samples** or from a folder on your computer. Then place notes as with any other kit.

You can also select several recordings in **My samples**, right-click them, and choose **New drum kit with these**. To change a kit that came with Altone, open its **Sound** tab and press **Change the pads**.

Click a pad in the **Sound** tab to set its name, volume, pitch, and length. **Stopped by** lets one pad cut another off, the way a closed hat stops an open one.

**Cut a recording into a kit:**

1. Open the recording in the **Audio** tab and choose **Chop > At every sound**.
2. Move the cuts by dragging the edges of the pieces. Delete the pieces you don't want.
3. Choose **Chop > Put the pieces on drum pads**, or **Make separate samples**.

## Record notes

Open the **Notes** tab and press **Record** or **Shift+R**. Play the lettered keys on your computer keyboard. **Z** and **X** change the octave, **C** and **V** the loudness. A MIDI keyboard connects by itself when you choose it from the input list.

1. Move the playhead to where the recording should start.
2. Press **Record** or **Space**. Altone counts one bar in.
3. Play.
4. Press **Space** to stop and keep it. Press **Space** again to hear it.

What you record lands on the timeline, where the playhead was when you started. It never covers another clip. **Add notes** plays the open sample round and round and adds what you play on every pass, which is good for building a beat. **Keep what I just played** saves notes that you played before you pressed Record.

## Record with a microphone

![The recording controls, with the level meter at the top](images/recording.png)

Open the **Audio** tab and press **Record** or **Shift+R**. Altone counts in and starts. Press **Space** to stop. The recording is on the timeline and in the Audio tab, ready to play and edit. It can last ten minutes.

- **The level meter:** your loudest notes should reach the green part. Quieter is fine. If it reaches the red end, move back a little.
- **Comfort reverb** is a soft reverb that only you hear while you sing. It is not in the recording.
- **Hear yourself** plays your voice back while you record. Wear headphones, so that the microphone does not hear the speakers.
- **Keep what I just sang** keeps the last minute, for when you forgot to press Record. It works while the microphone is on.
- **Backing track** sets how loud the song is while you record. It does not change the song.

The small arrow beside **Record** starts a new sample, records the open one again, or opens all recording choices.

### Takes

Press **Record** again to record the open sample once more. Every take is kept. The **Takes** button appears once there are two. Click a take to use it and hear it.

With **Loop** on, every round becomes a take. In Advanced, choose **Takes > Use the best part of each take** and drag across the best part of each one to put them together.

**Record this part** records only the selected piece again. Everything around it stays.

### Line recordings up with the song

If your recordings sit a little late, open **Preferences > Recording** and press **Test the timing**. Altone plays five beeps, listens for them, and corrects later recordings. Hold the microphone near the speaker, or near your headphones. You can also type the number yourself.

## Edit a recording

![A recording in the Audio tab, cut into pieces](images/audio.png)

Nothing you cut or trim is lost. Drag an edge outward to bring the sound back, or choose **More > Bring the whole recording back**.

### Pieces

- **Cut:** choose **Razor** and click, or press **Ctrl+K** at the playhead.
- **Move** a piece by dragging it. **Trim** it by dragging an edge.
- **Delete** leaves a gap. **Shift+Delete** closes it.
- **Copy** with **Ctrl+C** and **Ctrl+V**, or **Ctrl+D**.
- Click a piece to change its pitch, volume and fades, or to play it in reverse.

### Chop

**Chop** cuts the whole recording at once: at every sound, or at every beat. Then it offers to put the pieces on the beat, so that they loop in time. The same menu puts the pieces on [drum pads](#your-own-drum-kit) or makes a sample of each. **Surprise me** makes a new loop from them every time.

### Try this

The buttons under the recording change it with one click. **With chords** puts soft chords under your singing, on a track of their own. **In tune**, **Chopped**, **Deep**, **Radio** and **Echo** do what they say, and **Original** takes you back.

### Tune

![Tune, with lines for what was sung and what it became](images/tune.png)

Turn on **Tune** in the **Sound** tab. It moves each sung note to its pitch and plays the result. One line shows what you sang, the other what it became. Switch between **What you sang** and **After Tune** to hear the difference.

- **How much?** has **A little**, **In tune**, and **Robot**. Advanced has two exact settings.
- **Which notes can it use?** With **Any note**, each note goes to the closest one. You don't need to know the key.

Tune works on one voice or one instrument at a time, not on chords.

### Length and tempo

Set a length in bars or beats to fit the recording to the song. It stretches, and its pitch stays the same. With **Follow tempo** on, it also keeps up when the tempo of the song changes. After an import, Altone offers to match the recording to the song if it hears a steady beat with another tempo. You can also give the song the tempo of the recording.

**Words and notes** in the Sound tab is a place for lyrics, or for what an idea is for.

## Extract a part of a recording

Open a recording in the **Audio** tab and select the pieces you want, or nothing for all of it. Open **More** and choose what to keep. It becomes a new sample, and the recording stays as it is. To take something out of your own song, press **Use my current song** in the empty Audio tab.

| Extract | What it keeps |
| --- | --- |
| Drums and hits | Short, sharp sounds |
| Notes and chords | Sounds that hold a pitch |
| Center | What is the same left and right, often the vocal or bass |
| Sides | What differs between left and right |
| Lows, Mids, Highs | Below 250 Hz, 250 Hz to 4 kHz, above 4 kHz |
| Custom range | What lies between two limits you set (Advanced) |

It works on up to 60 seconds at a time. It separates by frequency and by stereo position. It can't take a finished song apart into a clean vocal and clean drums.

**Make a playable instrument**, in the same menu, lets you play the sound as notes.

Only use recordings that you made or are allowed to use.

## Mixer

![The mixer beside the timeline](images/mixer.png)

The mixer shows every track side by side, so you can balance a song while it plays. Open it with the button above the volume at the bottom right, with **View > Show mixer**, or by dragging the left edge of the volume panel.

Each track has a list of its effects, a control for left and right, a volume slider with a level meter, and **M** and **S**. Click a track to see its settings on the right. Tracks in a group have a line in the color of the group above them. The last strip is the whole song.

## Effects

![The Effects tab of the Library, and the effects of a track](images/effects.png)

An effect changes how something sounds. Where you put it decides what it changes:

| Put it on | What it changes |
| --- | --- |
| A sample, on the timeline or in **My samples** | That sound, in every copy |
| A track, or its strip in the mixer | Everything on the track |
| The song volume, or the **Song** tab | Everything you hear, and every export |

Drag an effect from the Library, press its **+**, or press **Add effect** in the settings on the right. Each effect there has a switch to turn it off and on, a list of ready-made versions, and its own settings. Drag an effect up or down to change the order. The sound goes through them from top to bottom.

| Group | Effects |
| --- | --- |
| Space | Reverb, Echo, Shimmer, Stereo width |
| Movement | Chorus, Phaser, Flanger, Tremolo, Vibrato, Auto-pan, Rotary speaker |
| Grit | Drive, Guitar amp, Lo-fi, Bitcrusher, Ring modulator |
| Tone | EQ, Auto-filter, Exciter |
| Loudness | Compressor, Ducking, Limiter, Punch |
| Clean-up | Noise gate, Noise reduction, De-esser |
| Pitch and rhythm | Pitch shift, Harmony, Stutter, Rhythm gate |

- **Reverb** has six rooms, a length, a brightness, and a delay before it starts.
- **Echo** repeats in time with the song, or after a number of milliseconds. It can bounce between left and right.
- **EQ** makes the bass, mids, and treble louder or softer.
- **Compressor** brings loud and quiet notes closer together. Start with **Even out**, **Punchy**, or **Squash**.
- **Ducking** makes a track quieter for a moment whenever another track plays. A bass that ducks under the drums leaves room for the kick. It works on tracks only.

## Settings of the song

Click the song volume at the bottom right, or open **Song**. It holds the volume of the whole song, its effects, and its [pickup](#pickup-notes-before-bar-1). Double-click the volume for 0 dB.

## Settings of a track

Select a track and open **Track**.

- **Track:** volume, and in Advanced also pan and pitch. Click a stopwatch to [change a setting over time](#nodes-change-a-setting-over-time).
- **Looks:** ready-made settings. **Clean**, **Warm**, **Spacious**, **Lo-fi**, **Far away**, and **Radio**.
- **Tone:** makes the bass, mids, and treble louder or softer. In Advanced it is the EQ effect, and you also choose where each of them begins.
- **Effects:** everything you put on this track. See [Effects](#effects).

## Settings of a sample

![The Sample tab](images/sample.png)

Select a clip and open **Sample**.

- **Key** and **Swing** belong to the sample, so every copy changes. Swing plays every second step a little late. The notes stay where they are on the grid.
- **Time** sets where the clip starts, how long it is, and where in the sample it begins.
- **Pickup** makes [room for notes before bar 1](#pickup-notes-before-bar-1).
- **Effects** change this sample, in every copy.
- **This copy** has the volume, pitch, fades, and mute of this clip only.

When several clips are selected, a change applies to all of them. You can also give all of them the same sound from here.

## Settings of a sound

**Sound** shapes the instrument of the open sample. **Try it** plays it. **Save** keeps it under your own name, in **Instruments > My instruments**, for all your songs.

In Simplified you see the settings that change the sound the most, such as brightness, attack, and release. **Show all sound settings** opens the rest, and Advanced always shows them. They depend on the kind of sound:

- **Synth:** three oscillators, custom wave, thickness, FM amount, envelope, filter, and vibrato
- **Plucked strings:** how bright the string is, how fast it fades, and how much the body of the instrument adds
- **Drum kits:** tuning, length, and snap
- **Your own drum kits:** [the pads](#your-own-drum-kit)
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

- **Part** exports the whole song, one section, or the part between the in and out points. The file name follows the part you pick. **Several sections, a file for each** exports as many sections as you tick, in one go.
- **Tracks** makes one file, or a file for each track.
- **Ending** lets the last sound fade, stops at the end, or makes a [loop](#make-a-loop-that-repeats-without-a-gap).
- **More options** has the sample rate, mono or stereo, loudness, which tracks to include, and the title, artist, album, and year. **As loud as it can go** raises the volume until the loudest moment reaches the limit. Tick **Same as file** to use the file name as the title.

Exports go to `Music/Altone/Exports` unless you choose another folder. Altone never replaces an export that is already there. It adds a number to the name.

### Make a loop that repeats without a gap

Set **Ending** to **Loop smoothly** when the file will repeat, for example in a game or behind a video. What still sounds at the end goes on at the beginning, so you don't hear where it starts over. Play the preview to check it. It repeats until you stop it.

Choose WAV for loops. MP3 always adds a short silence. A WAV from Altone also holds the loop points that some game engines and samplers read.

With a pickup, or when you tick **Intro and loop as two files**, you get one file to play once and one to repeat after it. The window shows both names before you export. **Preferences > Export** sets the words in them.

### Export many sounds at once

Select several samples in **My samples**, or several clips on the timeline. Right-click one of them and choose **Export each as a file...**. You can change each name, listen to each sound, and untick the ones you don't want.

## Songs and files

**File > Open song** shows your songs. **Ctrl+S** saves. A `*` beside the name at the top means that the song has changes you have not saved. Altone also keeps the open song while you work, so it is still there after a crash or a restart.

Everything is in the `Altone` folder inside your computer's Music folder:

| Folder | Contents |
| --- | --- |
| `Songs` | One `.altone` file for each song, with its recordings inside |
| `Sounds` | Sound files you put here show up in **My samples** in every song |
| `Exports` | The files that Export makes |
| `Safety copies` | How each song was before you last saved it. Altone keeps three for each song |

To open a song, you can also double-click its `.altone` file, or drop it on Altone. A zip with one song in it works too.

To move a song to another computer, copy its `.altone` file. To go back to a safety copy, choose **File > Open song**, press **Open a file...**, and pick the copy.

Altone makes a new safety copy only when the last one is at least five minutes old. Copy the whole folder somewhere else from time to time, because safety copies don't help when a disk breaks.

## Preferences

![The Appearance page of Preferences](images/preferences.png)

![Altone in Light mode](images/light-mode.png)

Open **Edit > Preferences** or press **Ctrl+,**. On a Mac it is also in the **Altone** menu. Every change counts at once.

| Page | What you can set |
| --- | --- |
| General | Language, the starting mode, and the welcome screen |
| Appearance | Light mode or how dark the panels are, one of 15 accent colors, the scale of everything, and the height of new tracks |
| Editing | What Space plays, snapping, Stay in key, the key of new songs, and the length and key of new samples |
| Sound | Speakers, preview volume, and the playback latency |
| Recording | Microphone, mono or stereo, count-in, metronome, and the timing test |
| Export | Folder, file type, quality, your artist name, and the names of intro and loop files |
| Files | Where songs and sounds are, and how many safety copies to keep |

**Reset to defaults** resets the page you are on.
