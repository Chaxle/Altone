# Install, update or remove Altone

Download the file for your computer from the **Releases** section of the project page. If you are not sure which file you need, see the table in the [README](../README.md#download).

## Install on Windows

You need a 64-bit Windows 10 or Windows 11, and about 350 MB of free space.

1. Open `Altone-1.0.3d-windows.exe`.
2. If you see **Windows protected your PC**, click **More info**, then **Run anyway**.
3. Click **Next** or **Install** until Altone is installed, then click **Finish**.

You will find Altone in the Start menu and on the desktop. It is installed for your user account only, so it does not ask for an administrator password.

Windows shows the warning because the installer is not signed with a paid certificate. If your browser says that the file is not commonly downloaded, choose to keep it.

If **Smart App Control** is on in Windows 11, it may block the installer without a **Run anyway** button. Altone can't be installed while Smart App Control blocks it.

## Install on a Mac

You need macOS 13 Ventura or later, and about 300 MB of free space.

The zip has no installer in it. What you unpack is Altone itself.

1. Double-click the `.zip` file to unpack it. If the Mac names it **Altone 2**, an older Altone is in the same folder. Rename the new one to **Altone**.
2. Drag **Altone** to your **Applications** folder. If your Mac asks, choose **Replace**.
3. Open Altone from **Applications**. macOS says that it can't check the app. Close the message, and don't move Altone to the Trash.
4. Open **System Settings > Privacy & Security** and scroll down to **Security**.
5. Next to the message about Altone, click **Open Anyway**. The button stays there for about an hour after you tried to open the app.
6. Confirm with your password.

If you open Altone from another folder, it offers once to move itself to **Applications** and to replace the older version there.

You only do this once for each version. Apple describes the same steps in [Open a Mac app from an unidentified developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac).

The first time you record, macOS asks whether Altone may use the microphone.

## Update

Altone does not look for updates by itself, because it never uses the internet. When there is a new version:

1. Choose **Help > Check for Updates**. It opens the project page in your browser. Your version is in **Help > Credits**.
2. Download the new version and close Altone.
3. **Windows:** open the new installer. It tells you which version you have and asks whether to update. **Mac:** unpack the zip, drag Altone to **Applications**, and choose **Replace**.

Your songs, sounds and settings stay as they are. After an update, Altone shows once what is new. **Help > What's new** shows it again, and **More details** there lists everything.

## Go back to an older version

Install the older version the same way. The Windows installer warns you first, because an older Altone may not open a song that a newer one saved. Copy your `Music/Altone` folder before you do this.

## Remove Altone

- **Windows:** open **Settings > Apps > Installed apps**, find Altone, and choose **Uninstall**. On Windows 10 the page is called **Apps & features**.
- **Mac:** move Altone from **Applications** to the Trash.

Your songs and exports in `Music/Altone` stay. Altone also keeps its settings and the open song in a folder of its own:

- Windows: `%APPDATA%\Altone`
- Mac: `~/Library/Application Support/Altone`

Delete that folder too if you want no trace of Altone left. A song you never saved exists only there.
