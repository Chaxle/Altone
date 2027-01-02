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
2. Turn on Advanced, open **Edit > Preferences > Sound**, and set **Playback** to **High latency, stability**.
3. Close Altone and open it again.

Altone prepares heavy tracks in the background while you work, and then plays the finished sound. When the sound has gaps, it prepares more tracks and lets fewer notes ring at once until it is calm again. After you change a heavy track, it takes a few seconds until that one is ready again. If a song still crackles, wait a moment and play it again. The export is not affected and always comes out complete.

## The microphone does not work

- **Windows:** open **Settings > Privacy & security > Microphone**, and allow apps and desktop apps to use it.
- **Mac:** open **System Settings > Privacy & Security > Microphone**, and turn on Altone.
- Close other programs that use the microphone, such as video calls.
- Check that **Preferences > Recording** shows the right microphone.

**My recordings are late.** Open **Edit > Preferences > Recording** and press **Test the timing**. The [guide](guide.md#line-recordings-up-with-the-song) describes it. Bluetooth headphones add a delay of their own, so use a cable if you can.

**I hear the song in my recording.** The microphone hears your speakers. Use headphones.

**Tune finds no notes.** It listens for one voice or one instrument at a time. It can't tune a chord or a whole song.

## My MIDI keyboard is not found

Connect it, press **Record** in the **Notes** tab, and choose it from the input list, which says **Computer keyboard** at first. On Windows, another music program may hold the keyboard. Close that program and try again.

## A song is missing or damaged

- Open **File > Open song**. The list shows every song in your Songs folder.
- Look in `Music/Altone/Safety copies`. Open a copy with **File > Open song > Open a file...**
- A song you deleted is in the Recycle Bin or the Trash.
- If Altone says that a song was made with a newer version, [update Altone](install.md#update).

## A sound file does not open

Try a WAV, MP3, OGG, or M4A file. Files with copy protection, such as downloads from streaming services, can't be opened.

## My loop has a gap

Export it as WAV with **Ending** set to **Loop smoothly**. MP3 files always have a short silence, and so do many players between two rounds. Use the preview in the Export window to hear the loop itself.

## I can't hear the first notes of my song

A sample at bar 1 that has a pickup needs room before bar 1. Open the **Song** tab and set **Pickup** there.

## My problem is not here

Open the **Issues** tab of the project page and choose **New issue**. The [README](../README.md#report-a-bug-or-suggest-something) says what to include.
