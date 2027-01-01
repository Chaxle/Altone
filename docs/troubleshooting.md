# Fix a problem

## Altone does not install or open

**Windows says "Windows protected your PC", or macOS says that it can't check Altone.**
This is expected, because Altone is not signed with a paid certificate. Follow [Install Altone](install.md).

**The browser deletes the file or refuses to keep it.**
Open the browser's list of downloads and choose to keep the file. If a virus scanner removes it, you can report that in **Issues**.

**The installer says "Altone is open".**
Close Altone, then press **Retry**.

**Altone worked before and no longer starts.**
Install the same version again. Your songs are not touched.

**The Mac version does not open at all.**
Check that you have the file for your chip, and macOS 13 or later.

## I hear nothing

1. Look at the meter to the right of the timeline while the song plays. If it moves, Altone makes sound, and the problem is after Altone.
2. Check the volume of your computer and which speakers it uses.
3. Turn on Advanced, open **Edit > Preferences > Sound**, and pick your speakers.
4. If the meter does not move, check whether a track is muted (**M**), or whether another track is set to solo (**S**).

**One instrument is silent when I click it in the Library.** Previews are silent while something plays. Stop the song first.

## The sound crackles or stops

1. Close other programs that use a lot of the processor.
2. Turn on Advanced, open **Edit > Preferences > Sound**, and set **Playback** to **Safest, if you hear crackles**.
3. Close Altone and open it again.

Altone makes all sound on one processor core. Songs with around 30 tracks and many effects can be too much for some computers. The export is not affected and always comes out complete.

## The microphone does not work

- **Windows:** open **Settings > Privacy & security > Microphone**, and allow apps and desktop apps to use it.
- **Mac:** open **System Settings > Privacy & Security > Microphone**, and turn on Altone.
- Close other programs that use the microphone, such as video calls.
- Check that **Preferences > Recording** shows the right microphone.

**My recordings are late.** Run the timing test, described in the [Recorder part of the guide](guide.md#recorder). Bluetooth headphones add a delay of their own, so use a cable if you can.

**I hear the song in my recording.** The microphone hears your speakers. Use headphones.

## My MIDI keyboard is not found

Connect it before you open the Recorder. Then choose it from the input list, which says **Computer keyboard** at first. On Windows, another music program may hold the keyboard. Close that program and try again.

## A song is missing or damaged

- Open **File > Open song**. The list shows every song in your Songs folder.
- Look in `Music/Altone/Safety copies`. Open a copy with **File > Open song > Open a file...**
- A song you deleted is in the Recycle Bin or the Trash.
- If Altone says that a song was made with a newer version, [update Altone](install.md#update).

## A sound file does not open

Try a WAV, MP3, OGG, or M4A file. Files with copy protection, such as downloads from streaming services, can't be opened.

## My problem is not here

Open the **Issues** tab of the project page and choose **New issue**. The [README](../README.md#report-a-bug-or-suggest-something) says what to include.
