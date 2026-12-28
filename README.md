# UT4 Community Convergence Launcher 1.5.0.23

An unofficial community launcher for Unreal Tournament 4 with friends and voice chat. It is not affiliated with or endorsed by Epic Games, Unreal Tournament, or Vivox.

## Download

Download the full installer: [UT4 Community Convergence Launcher 1.5.0.23.zip](https://github.com/CounterRebel/voicebypass-installer/releases/download/v1.5.0.23/UT4.Community.Convergence.Launcher.1.5.0.23.zip). Previous releases remain available on the [Releases page](https://github.com/CounterRebel/voicebypass-installer/releases/latest).

**Do not download `UT4VoiceClient-update.zip` for installation.** That file is for the client's automatic updater. If you downloaded it by mistake, download the full installer above instead.

## Installation

1. Download and extract `UT4.Community.Convergence.Launcher.1.5.0.23.zip`.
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

The latest signed package is version 1.5.0.23. It fixes process-specific Windows voice-enrollment TLS failures by bundling an official curl for Windows build that uses LibreSSL after the native WinHTTP and WinINet transports fail. The bundled transport is installed beside the voice client, so it works with default and custom UT4 installation folders without relying on Windows Schannel or disabling certificate validation. The bundled fallback uses TLS 1.2 and HTTP/1.1 for compatibility with the voice endpoint. The one-time enrollment code is piped through standard input, never written to disk or exposed in the process command line, while normal certificate and hostname validation remains enabled. It also includes per-account relay transport keys, authenticated speaker identity, compatibility with the hardened Convergence server deployment, hardened friends-list presence handling, and isolated per-launch credentials for the separate launcher. Existing installations receive this package through the signed updater attached to the latest stable release. Release maintainers build with an increasing internal package version using tools\Build-VoiceClient.ps1 in the source repository and attach **UT4VoiceClient-update.zip** alongside the full installer ZIP. The updater verifies the publisher signature and every bundled file hash before installation; older clients without the updater need a one-time reinstall.

## Latest release changes

- Bundled a signed official curl for Windows build using LibreSSL as the final /enroll fallback when process-specific Schannel or LSA failures affect WinHTTP, WinINet, and System32 curl.\n- Pinned the bundled fallback to TLS 1.2 and HTTP/1.1 and replaced the empty game-path PowerShell error with a clear launcher message.
- Forced standalone enrollment to use TLS 1.2 and added exact WinHTTP/Schannel diagnostics for remaining secure-channel failures.
- Added per-account relay transport credentials derived from the authenticated account.
- Rewrote routed speaker identity from the verified account ticket instead of trusting client-supplied identity.
- Disabled verbose voice tracing by default and retained bounded log cleanup.
- Fixed standalone voice startup to use its saved legacy ticket and transport key instead of the separate launcher's isolated session file.
- Restored the open-mic startup guard so VIVOX_FORCE_OPEN_MIC=1 prevents UT4's stale initial mute sync from suppressing capture.
- Hardened isolated per-launch voice session loading against expired tickets and non-absolute paths.
- Hardened friends-list handling for unresolved, duplicate, and malformed player ids.
- Kept compatibility with authoritative team routing, observer support, voice bans, ticket renewal, and the friends list.


## Notes

- In deathmatch, players in the same match share voice and speaking indicators. Team modes remain team-scoped; push-to-talk and player mute still apply. A trusted observer provides the live roster only when the relay operator supplies and enables it; the observer is not a public team-verification claim.
- Windows SmartScreen/Defender may flag the installer or DLLs as "unknown" or suspicious on first download. Review any security warning and install only if you trust the software and its source.
- The installer creates desktop shortcuts for the signed-in Windows user: **"UT4 Community Convergence Launcher"** launches the game, **"UT4 Convergence Account Setup"** manages account setup, **"UT4 Convergence Friends"** opens friends, and **"UT4 Convergence Uninstaller"** removes the client after confirmation.

## Support

If voice chat isn't working, make sure you only have **one instance of UT4 running** at a time, then relaunch. Report other issues in the Discord.
