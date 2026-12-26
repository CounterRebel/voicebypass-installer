# UT4 Community Convergence Launcher 1.5

An unofficial community launcher for Unreal Tournament 4 with friends and voice chat. It is not affiliated with or endorsed by Epic Games, Unreal Tournament, or Vivox.

## Download

Download the full installer: [UT4 Community Convergence Launcher 1.0.zip](https://github.com/CounterRebel/voicebypass-installer/raw/refs/heads/main/UT4.Community.Convergence.Launcher.1.0.zip). Previous releases remain available on the [Releases page](https://github.com/CounterRebel/voicebypass-installer/releases/latest).

**Do not download `UT4VoiceClient-update.zip` for installation.** That file is for the client's automatic updater. If you downloaded it by mistake, download the full installer above instead.

## Installation

1. Download and extract `UT4.Community.Convergence.Launcher.1.0.zip`.
2. Run `UT4VoiceClient-GUI-Installer.exe` (right-click → *Run as administrator* if prompted).
3. If UT4 is installed in its default location, the installer will auto-detect the folder for you. If it isn't found automatically, you'll be asked to pick your UT4 installation folder manually.
4. After installation, choose **Yes** to open account setup and start UT4, or **No** to close the installer.
5. Use the **UT4 Convergence Account Setup** desktop shortcut to set up or change accounts later, and **UT4 Community Convergence Launcher** to launch the game.

## Logging in

This client requires logging into the master server to use the voice service:

- On first setup, you'll be prompted for your account credentials in a console window.
- Credentials are encrypted for your Windows user and used to renew both the voice ticket and game login automatically before each launch.
- When typing your password, **no characters or asterisks will appear** — this is expected, the input is intentionally hidden for privacy. Just type your password and press **Enter**.
- If automatic login can't complete (for example, saved credentials are missing or out of date), the launcher shows a warning and does not start UT4.
- Run **"UT4 Convergence Account Setup"** again if you change your password or automatic login fails.

## Automatic updates

The **UT4 Community Convergence Launcher** shortcut checks the latest stable release before each launch. New signed client packages require confirmation; approve the Windows administrator prompt when required. Saved accounts are preserved. Updates never replace files while UT4 is running. If the check or installation fails, an error is shown and UT4 does not start.

Convergence 1.0 now publishes internal package version 1.5.0.8. This release includes the production relay compatibility fix, automatic monthly key rotation, 48-hour relay and ticket log rotation, cross-launcher voice-ban enforcement, authoritative team routing, production observer support, hardened friends-list presence handling, and a hardened per-launch session credential loader. Existing installations receive this package only after the updater is attached to the latest stable release. Release maintainers build with an increasing internal package version using `tools\Build-VoiceClient.ps1` in the source repository and attach **UT4VoiceClient-update.zip** alongside the full installer ZIP. The updater verifies the publisher signature and every bundled file hash before installation; older clients without the updater need a one-time reinstall.

## Latest release changes

- Hardened the isolated per-launch voice session loader: an expired ticket or a non-absolute session file path is now rejected on load instead of only failing later at the relay handshake.
- Hardened the friends list: a friend whose account no longer resolves, a friend id that appears in two listings, or any malformed player id is now skipped instead of failing the entire list.
- Restored compatibility between old and key-rotation-aware relay clients and servers.
- Added production roster observation and fixed the relay observer-slot leak.
- Added automatic ticket/key finalization and 48-hour log rotation for relay and ticket services.
- Enforced voice bans across Convergence and community-launcher paths.
- Added live-authoritative team routing and corrected spectator startup mute behavior.
- Preserved the standalone account setup, friends list, ticket renewal, and in-game player mute features.

## Notes

- In deathmatch, players in the same match share voice and speaking indicators. Team modes remain team-scoped; push-to-talk and player mute still apply. A trusted observer provides the live roster only when the relay operator supplies and enables it; the observer is not a public team-verification claim.
- Windows SmartScreen/Defender may flag the installer or DLLs as "unknown" or suspicious on first download. Review any security warning and install only if you trust the software and its source.
- The installer creates desktop shortcuts for the signed-in Windows user: **"UT4 Community Convergence Launcher"** launches the game, **"UT4 Convergence Account Setup"** manages account setup, **"UT4 Convergence Friends"** opens friends, and **"UT4 Convergence Uninstaller"** removes the client after confirmation.

## Support

If voice chat isn't working, make sure you only have **one instance of UT4 running** at a time, then relaunch. Report other issues in the Discord.
