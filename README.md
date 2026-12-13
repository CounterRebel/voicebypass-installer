# UT4 Voice Client

Proximity/team voice chat client for Unreal Tournament 4.

## Download

Grab the latest release from the [Releases page](https://github.com/CounterRebel/voicebypass-installer/releases/latest), or download directly:

- **UT4 Voice Client V1.1.zip** — installer package

## Installation

1. Download and extract `UT4 Voice Client V1.1.zip`.
2. Run `UT4VoiceClient-GUI-Installer.exe` (right-click → *Run as administrator* if prompted).
3. If UT4 is installed in its default location, the installer will auto-detect the folder for you. If it isn't found automatically, you'll be asked to pick your UT4 installation folder manually.
4. Click **Set Up Account** and complete the login prompts.
5. After setup succeeds, use the **UT4 Voice Client** desktop shortcut to launch the game with automatic login.

## Logging in

This client requires logging into the master server to use the voice service:

- On first setup, you'll be prompted for your account credentials in a console window.
- Credentials are encrypted for your Windows user and used to refresh the game login automatically before each launch.
- When typing your password, **no characters or asterisks will appear** — this is expected, the input is intentionally hidden for privacy. Just type your password and press **Enter**.
- If automatic login can't complete (for example, saved credentials are missing or out of date), the **"UT4 Voice Client"** shortcut shows a warning explaining the problem and gives you the option to launch UT4 anyway.
- Run **"UT4 Voice Account Setup"** again if you change your password or automatic login fails.

## Notes

- Windows SmartScreen/Defender may flag the installer or DLLs as "unknown" or suspicious on first download. Review any security warning and install only if you trust the software and its source.
- The installer creates two desktop shortcuts for the signed-in Windows user: **"UT4 Voice Client"** launches the game with automatic login, and **"UT4 Voice Account Setup"** lets you repeat account setup. Your existing UT4 shortcut is left unchanged.

## Support

If voice chat isn't working, make sure you only have **one instance of UT4 running** at a time, then relaunch. Report other issues in the Discord.
