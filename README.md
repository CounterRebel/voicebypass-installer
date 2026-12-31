# UT4 Community Convergence Launcher 1.5.0.43

An unofficial community launcher for Unreal Tournament 4 with friends and voice chat. It is not affiliated with or endorsed by Epic Games, Unreal Tournament, or Vivox.

## Download

Download the full installer: [UT4 Community Convergence Launcher 1.5.0.43.zip](https://github.com/CounterRebel/voicebypass-installer/releases/download/v1.5.0.43/UT4.Community.Convergence.Launcher.1.5.0.43.zip). Previous releases remain available on the [Releases page](https://github.com/CounterRebel/voicebypass-installer/releases/latest).

**Do not download `UT4VoiceClient-update.zip` for installation.** That file is for the client's automatic updater. If you downloaded it by mistake, download the full installer above instead.

## Installation

1. Download and extract `UT4.Community.Convergence.Launcher.1.5.0.43.zip`.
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

## How login and keys work

### Login

1. **First setup:** you type your UT4 master server username and password in the console window. They are encrypted with Windows DPAPI, so only your Windows user on that PC can decrypt them.
2. **Each launch:** the client sends them over HTTPS to the UT4 master server, which returns an access token.
3. **Voice enrollment:** the client uses that token to get a one-time exchange code and sends only the code to `voice.ut4convergence.com`.
4. **Verification:** the voice server redeems the code with the master server, gets your account ID and checks the ban list.
5. **Game login:** the client gets a second one-time code and passes it to UT4, so the game starts already logged in.

The voice server never receives your password. Redeeming the code does give it a temporary access token for your account, so you are trusting whoever runs the voice server.

### What you get

| Item | What it is | What it is for |
| --- | --- | --- |
| Ticket | Your account ID and an expiry time, signed with the server's secret ticket key | Proves who you are. Lasts 6 hours by default |
| Relay key | A 256-bit key calculated from the server's ticket key and your account ID | Connects to the voice relay and sets up encryption |

Both are saved encrypted with DPAPI. The server's ticket key never leaves the server.

When you connect, the relay recalculates your key from your account ID. Both sides prove they hold it without sending it, then derive new AES-256-GCM session keys for that connection. One player's key does not work for another account. While UT4 is running, the client gets a new ticket and relay key every 2 hours.

### Key rotation

The server installer schedules a daily check of the server's secret keys:

1. Every 30 days the server generates a new ticket key and relay key, keeps the old ones as "previous", and restarts the voice services.
2. For 48 hours both old and new keys are accepted.
3. After that the old keys are deleted and the services restart again.

Your relay key changes along with the ticket key. The client picks up the new one at its next launch or renewal, so you do not need to do anything. Voice disconnects briefly during each restart.

## Automatic updates

The **UT4 Community Convergence Launcher** shortcut checks the latest stable release before each launch. New signed client packages require confirmation; approve the Windows administrator prompt when required. Saved accounts are preserved. Updates never replace files while UT4 is running. If the check or installation fails, an error is shown and UT4 does not start.

The latest signed package is version 1.5.0.43. It connects to voice through `voice.ut4convergence.com` and keeps the microphone force-muted in the main menu, hub, lobby, and every other state outside a live game-server room. Once joined to a live room, the in-game Voice Chat checkbox and PTT state control capture; leaving the room mutes it again. It also starts fail-closed inside the room until an explicit microphone-unmute is observed, and a later session-add cannot bypass an unticked Voice Chat checkbox. It includes the verified HTTPS ticket-service endpoint, stale host repair, a signed updater contract covering the observer runtime and pinned roster reader, per-account relay transport keys, authenticated speaker identity, and hardened session credential handling. Existing installations receive this package through the signed updater attached to the latest stable release. Release maintainers build with an increasing internal package version using tools\Build-VoiceClient.ps1 in the source repository and attach **UT4VoiceClient-update.zip** alongside the full installer ZIP. The updater verifies the publisher signature and every bundled file hash before installation; older clients without the updater need a one-time reinstall.

## Latest release changes

- **1.5.0.43:** Fixed launcher voice connections. The relay transport now resolves the hostname before connecting, and launcher connections bind the cached ticket account to the relay handshake.
- **1.5.0.42:** The launcher now routes voice through `voice.ut4convergence.com`. Old numeric and sslip.io relay settings are repaired automatically, and games started from the launcher use the corrected relay address.
- **1.5.0.41:** Voice follows `voice.ut4convergence.com` instead of a fixed IP address, so a server move no longer breaks existing clients. Fixes microphone connectivity after the relay server relocation.
- Added a presence-only match verification mode (`-VerifyMatchPresence -WatchAccountId <id>`) that confirms a live match exists for an account using only the public master-server matchmaking API. It needs no running UT4 process and no dedicated observer machine or account. This is presence-only: it does not verify per-player team assignment (UT4's master server never exposes that outside the running game's own memory) and is not a substitute for the cryptographically verified `-ConfigureObserver` team-routing roster.
- Added opt-in automatic observer startup: the dedicated observer machine can wait for UT4, attach the observer to the detected process, and retry while the match remains open. The observer account ID remains an authenticated relay-side allowlist value and is not hardcoded into the client.
- Fixed the automatic updater crash when a legacy installer applies the seven-entry update archive: optional observer and legacy curl files are now staged only when present in the signed manifest.
- Preserved backward compatibility: the automatic update ZIP keeps the legacy seven-entry archive contract, while observer binaries remain in the full installer.
- Restored the normal not-implemented response for unsupported Vivox requests when synthetic test responses are disabled. The previous warning-suppression change accidentally compiled that fallback out of release builds.
- Fixed a regression where UT4's in-game Voice Chat checkbox could leave the microphone permanently muted: UT4's native Vivox plugin caches the requested mute state and silently skips re-sending it when the state hasn't changed, so the client now observes the native mute request before that cache suppresses it, instead of depending solely on the request being resent.
- Kept the UT4 mute/unmute request as a fallback signal so clients without the native hook still function.
- Added strict ticket-service host validation with automatic repair of stale sslip.io and numeric-IP overrides.
- Included `observer_client.exe` and `Get-UT4RosterSnapshot.ps1` in the full installer so a dedicated observer machine can be provisioned from the launcher package.
- Kept the automatic update archive compatible with existing installations; observer binaries are delivered by the full installer rather than changing the legacy update archive contract.
- Removed the unnecessary bundled curl payload after confirming the stale hostname was the enrollment failure's root cause.
- Forced standalone enrollment to use TLS 1.2 and added exact WinHTTP/Schannel diagnostics for remaining secure-channel failures.
- Added per-account relay transport credentials derived from the authenticated account.
- Rewrote routed speaker identity from the verified account ticket instead of trusting client-supplied identity.
- Disabled verbose voice tracing by default and retained bounded log cleanup.
- Added room-aware microphone lifecycle handling: mute outside live game-server rooms, start muted in-room until explicitly unmuted, and mute again after leaving.
- Made the Voice Chat checkbox a direct capture gate so session-add cannot reopen an unticked microphone.
- Fixed standalone voice startup to use its saved legacy ticket and transport key instead of the separate launcher's isolated session file.
- Hardened isolated per-launch voice session loading against expired tickets and non-absolute paths.
- Hardened friends-list handling for unresolved, duplicate, and malformed player ids.
- Kept compatibility with authoritative team routing, observer support, voice bans, ticket renewal, and the friends list.


## Notes

- In deathmatch, players in the same match share voice and speaking indicators. Team modes remain team-scoped; push-to-talk and player mute still apply. A trusted observer provides the live roster only when the relay operator supplies and enables it; the observer is not a public team-verification claim.
- Windows SmartScreen/Defender may flag the installer or DLLs as "unknown" or suspicious on first download. Review any security warning and install only if you trust the software and its source.
- The installer creates desktop shortcuts for the signed-in Windows user: **"UT4 Community Convergence Launcher"** launches the game, **"UT4 Convergence Account Setup"** manages account setup, **"UT4 Convergence Friends"** opens friends, and **"UT4 Convergence Uninstaller"** removes the client after confirmation.

## Support

If voice chat isn't working, make sure you only have **one instance of UT4 running** at a time, then relaunch. Report other issues in the Discord.
