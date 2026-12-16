# UT4 Voice Client

Proximity/team voice chat client for Unreal Tournament 4.

## Download

Download the full installer: [UT4VoiceClient-GUI.zip](https://github.com/CounterRebel/voicebypass-installer/releases/latest/download/UT4VoiceClient-GUI.zip). You can also find it on the [Releases page](https://github.com/CounterRebel/voicebypass-installer/releases/latest).

**Do not download `UT4VoiceClient-update.zip` for installation.** That file is for the client's automatic updater. If you downloaded it by mistake, download the full installer above instead.

## Installation

1. Download and extract `UT4VoiceClient-GUI.zip`.
2. Run `UT4VoiceClient-GUI-Installer.exe` (right-click → *Run as administrator* if prompted).
3. If UT4 is installed in its default location, the installer will auto-detect the folder for you. If it isn't found automatically, you'll be asked to pick your UT4 installation folder manually.
4. After installation, choose **Yes** to open account setup and start UT4, or **No** to close the installer.
5. Use the **UT4 Voice Account Setup** desktop shortcut to set up or change accounts later, and **UT4 Voice Client** to launch the game.

## Logging in

This client requires logging into the master server to use the voice service:

- On first setup, you'll be prompted for your account credentials in a console window.
- Credentials are encrypted for your Windows user and used to renew both the voice ticket and game login automatically before each launch.
- When typing your password, **no characters or asterisks will appear** — this is expected, the input is intentionally hidden for privacy. Just type your password and press **Enter**.
- If automatic login can't complete (for example, saved credentials are missing or out of date), the **"UT4 Voice Client"** shortcut shows a warning and does not start UT4.
- Run **"UT4 Voice Account Setup"** again if you change your password or automatic login fails.

## Automatic updates

After installing this updater-capable client once, the **UT4 Voice Client** shortcut checks the latest stable release before each launch. New signed client packages install automatically; approve the Windows administrator prompt when required. Saved accounts are preserved. Updates never replace files while UT4 is running. If the check or installation fails, a warning lets you choose whether to start the installed version.

Release maintainers must build with an increasing package version using `tools\Build-VoiceClient.ps1` in the source repository and attach **UT4VoiceClient-update.zip** alongside the full installer ZIP. The updater verifies the publisher signature and every bundled file hash before installation; older clients without the updater need a one-time reinstall.

## Notes

- In deathmatch, players in the same match share voice and speaking indicators. Team modes remain team-scoped; push-to-talk and player mute still apply.
- Windows SmartScreen/Defender may flag the installer or DLLs as "unknown" or suspicious on first download. Review any security warning and install only if you trust the software and its source.
- The installer creates desktop shortcuts for the signed-in Windows user: **"UT4 Voice Client"** launches the game with automatic login, **"UT4 Voice Account Setup"** lets you repeat account setup, and **"UT4 Voice Client Uninstaller"** removes the client after confirmation.

## Support

If voice chat isn't working, make sure you only have **one instance of UT4 running** at a time, then relaunch. Report other issues in the Discord.
