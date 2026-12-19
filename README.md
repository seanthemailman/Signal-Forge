# Signal Forge

**MEDIA SYSTEMS DIVISION**  
*Preserve | Create | Broadcast*

Formerly **NTV Forge**, Signal Forge is a locally hosted media production, library management, and broadcasting toolkit created for the NostalgiaTV community and anyone interested in building their own television experience.

What began as a way to organize custom NostalgiaTV channels has grown into a collection of interconnected tools for creating virtual broadcasts, managing media libraries, editing and preserving recordings, and getting more out of existing home media servers.

Signal Forge runs on a Windows host and is accessed through a browser. Its retro-inspired command center brings the different Forge divisions together with an integrated television monitor and conversational Resident Programs.

**Current release: 1.5.0 — Community Build.** This source package consolidates the final private-beta fixes and documents the available features in one place.

## At a glance

| Division | What it does |
| --- | --- |
| **Link Forge** | Build virtual television channels from authorized online and local-network sources; generate M3U and XMLTV feeds. |
| **Channel Forge** | Import and edit NostalgiaTV channel definitions using a Plex, Jellyfin, or Emby media library. |
| **Media Forge** | Trim, join, restore, rename, sample, and convert local media files. |
| **Companion Terminal** | Ask the Resident Programs for instructions, troubleshooting, media discussions, or hints. |
| **Forge Monitor** | Preview television channels and program guide information without leaving the application. |
| **Projects** | Back up configurations, manage shared tools, and export diagnostics. |

There is more within the system for curious operators to discover. The standard features work without discovering any secrets.

## Link Forge — Create and broadcast

Link Forge connects individual sources and playlists to a virtual television channel lineup. Unlike a collection of individual media links, a broadcast playlist can play a rotation of supported sources on one channel.

### Sources and channel creation

- Save reusable source URLs and check their availability.
- Assign saved sources to custom channel names and numbers.
- Choose an output resolution limit and playback/rotation preferences where supported.
- Configure source monitoring and inspect online, offline, and unverified states.
- Create M3U playlist and XMLTV program guide URLs for use with NostalgiaTV or other compatible clients.
- Download M3U and XMLTV files, or copy the server's LAN feed addresses.

### Mixed-source broadcast playlists

- Combine different supported sources into one playlist and assign it to one television channel.
- Arrange items in sequence or use shuffle/resume rotation.
- Set optional time limits for finite media and required durations for live entries.
- Choose a fixed output resolution and an independent broadcast encoder setting.
- Use a ready-media buffer of 4, 8, or 12 seconds to help smooth transitions.
- Share one encoding session among viewers tuning the same broadcast.
- Continue on a local standby signal when playable media is unavailable.
- Skip eligible failed sources without deleting their playlist entries.
- Apply progressively longer retry holds to repeatedly failing items.
- Preserve playlist rotation position when a viewer leaves and later returns; an interrupted item restarts rather than resuming at its exact playback timestamp.

### Source compatibility

| Source | Status in the current build |
| --- | --- |
| Direct HLS, compatible video URLs and tested direct streams | Supported for compatible sources |
| Twitch | Supported, including online/offline awareness |
| Unencrypted MPEG-DASH | Relay available; source compatibility varies |
| Dailymotion | Beta |
| PeerTube | Experimental |
| Private-network RTSP/RTMP sources | Experimental; requires an existing authorized broadcaster or server |
| YouTube videos and playlists | Experimental; may encounter provider verification or access restrictions |

Individual websites, stream formats, encoder configurations, and service policies can affect playback. Protected or authenticated streams are not generally supported by the relay. A webpage URL being reachable does not guarantee that its media is compatible.

YouTube automation can encounter verification challenges, rate limits or account restrictions. Forge pauses requests when applicable and requires cooldown/manual recovery. Do not repeatedly retry or attempt to bypass provider restrictions.

### Playback and Stream Health

- Select supported software or hardware-accelerated encoding options for compatible streams.
- Monitor active encoder sessions, per-channel delivery requests, output resolution, encoder speed and available host telemetry.
- Inspect broadcast playlist progress, current on-air item, upcoming/encoding item, buffer levels and recent item outcomes.
- Review upstream errors, paused sources and permitted retry/skip controls.
- End inactive HLS encoding sessions after approximately 60 seconds without requests.
- Export diagnostic information to help investigate playback and provider problems.

Multiple devices may share one encoder. Requester counts represent network endpoints, not verified individual devices. Higher output resolutions and multiple simultaneous encodes require more system resources.

For mixed-source playlists, start with **480p / Software encoding / 8-second buffer** and adjust after confirming stable playback on your hardware.

## Channel Forge — Organize your television lineup

Channel Forge edits the content definitions used by NostalgiaTV through an imported `channels.csv`. It is separate from Link Forge's M3U live feeds.

### Media library integration

- Connect to a Plex, Jellyfin, or Emby media server using its server URL and an authorized API token.
- Test the connection and scan the available movies and television series.
- Search and filter the scanned library by title, media type, genre, decade and server-reported media folder.
- Include subfolders when filtering.
- Inspect available media paths beneath titles, including multiple reported folders where available.
- Optionally remember connection details in the browser; remembered credentials are sensitive.

### Channel editing

- Import an existing NostalgiaTV channel CSV.
- Find channels by number or name and inspect their assigned titles.
- Compare existing CSV content with scanned media library titles in aligned, independently scrollable panels. CSV import and media-server setup are collapsible; channel search lives in the channel pane and media search/filters in the library pane.
- Inspect matching titles and missing library entries.
- Select multiple available titles and add them to a channel, remove assignments, clear selected channel content, or replace individual-title content.
- Hide titles already assigned to a channel.
- Review existing genre rules and possible library matches in a separate read-only area.
- Undo the last edit before exporting.
- Review and export a new CSV without overwriting the original imported file.

The editor operates on channel definitions, not the actual live playback schedule. It does not delete movies or television shows from your media server. Existing genre rules remain unchanged when exporting; the community release is focused on editing existing channels rather than creating arbitrary new NTV channel definitions.

## Media Forge — Edit and preserve your media collection

Media Forge brings local video editing, restoration, file organization, and storage management into the Forge interface. It is designed for working with recorded television, digitized VHS tapes, commercials, movies, and other authorized local media.

### Cutting Station

- Open compatible video files from the Forge host or accessible network storage.
- Preview video, move by time increments or individual frames, and mark precise IN/OUT selections.
- Review a selected range before exporting.
- Tag portions of a recording, including subject content, commercials, and dead air.
- Export selected ranges, separate files, or everything outside marked ranges.
- Use fast stream-copy cutting for minimal re-encoding when compatible, or precise encoding for greater cut accuracy.
- Export with H.264 or H.265 processing options using compatible software and hardware encoders.
- Configure quality, encoding presets, CPU thread limits, and output locations.
- Apply optional deinterlacing, noise reduction, and gentle color/contrast correction.
- Run a short test export and compare the original with the output before processing an entire recording.
- Join compatible recordings without re-encoding, or conform them to a common format before joining.
- Queue multiple exports with progress monitoring, cancellation, and pause-after-current controls.

Fast stream-copy cuts are constrained by keyframes. Conforming files for joins can omit secondary audio/subtitle tracks and chapters; keep the original recordings. Digital restoration can improve particular defects but cannot restore detail that was never captured.

### Library Tools: Name Cleanup

- Scan individual folders and optionally include subfolders.
- Preview suggested filenames before changing anything.
- Use available metadata titles and remove unwanted playlist indexes or bracketed video identifiers.
- Select, edit, or deselect individual proposed renames.
- Check for conflicts and apply only the selected changes.
- Undo the last rename operation where supported.

### Library Tools: H.265 Conversion

- Analyze individual files, a multi-file selection, or an entire folder.
- Choose MP4 or MKV and an encoder/quality profile.
- Select software or available Intel Quick Sync, NVIDIA NVENC, or AMD AMF encoders, depending on the host and selected output format.
- Adjust encoding speed, quality, thread limits, minimum estimated savings, and source size requirements.
- Skip files already using H.265 or AV1 if desired.
- Estimate possible savings by encoding short samples before committing to a full batch.
- Review before-and-after size totals, estimated or actual savings, per-file results and skip reasons.
- Convert to a separate folder or compatible beside-source output without intentionally overwriting the original media.
- Follow conversion progress and cancel when necessary.

H.265 is a video codec; MP4 and MKV are containers. An MP4 or MKV file may already contain H.265 video. Estimated size savings do not guarantee acceptable image quality. Verify converted files before removing any originals.

## Forge Monitor — Watch from the control center

The integrated television monitor lets you load a compatible M3U playlist and XMLTV guide and watch channels from within Signal Forge.

- Tune channels using the channel picker and previous/next controls.
- View channel and Now/Next program guide details where available.
- Adjust volume and mute playback.
- Dock the monitor in the banner or use the separate floating view.
- Select Clean, Classic CRT, or Heavy Retro picture modes.
- Access stream/monitor diagnostic tools and export diagnostic reports.

The monitor is a convenient preview and viewing environment, not an alternative media server. Compatibility depends on the browser and the supplied stream.

## Resident Programs — More than a help menu

Signal Forge's companion terminal is designed in the spirit of classic science-fiction computer terminals. The **Resident Programs** (RPs) have unique conversational styles, visual themes, interests, and text-rendering effects.

The companion can explain how Forge works, provide instructions about particular fields, describe error states, and help you navigate an operation. It can also discuss retro technology, film, television, and related topics. The current release uses a scripted conversation engine with a shared field manual, rather than a large language model or cloud AI account.

| Command | Purpose |
| --- | --- |
| `START` | Get a short guided introduction to the available workspaces. |
| `HELP` | Learn how to interact with the terminal. |
| `COMMANDS` | Open the searchable command reference, including explanations and examples. |
| `TOPICS` | See available conversation topics. |
| `MAN CRF` | Ask the field manual about a specific field, command or topic. |
| `SEARCH` followed by a topic | Search the manual for applicable features. |
| `BACK` / `MORE` | Navigate or continue a conversation. |
| `HOME` | Return to the default Forge program. |
| `HINT` | Request an available discovery clue. |
| `NOTE: your feedback` | Save an explicit tester note locally after confirmation. |

You can also ask in natural language. Not every request will be recognized, so try HELP or TOPICS if you get stuck. Companion commentary and visual motion can be adjusted; the support features do not require a cloud AI service.

The Ignition startup sequence brings the monitor, active module, resident program, navigation and workspace online in order. It plays on every document open or reload with motion enabled, can be skipped, and respects reduced-motion settings. Open Projects > Startup to replay the sequence or inspect its status. Forge remembers the last accessible module and workspace preferences in the same browser profile, without automatically starting media jobs or powering on the monitor. Additional visual secrets and resident program discoveries are intentionally not documented here.

<details>
<summary><strong>Optional discovery module — feature overview</strong></summary>

### Archive Forge — Preserve authorized digital media

Archive Forge is an optional division available through in-app discovery. No unlock instructions or solution are provided here.

- Analyze individual authorized YouTube video or playlist links.
- Select a resolution and supported output container.
- Choose a destination on the Forge host or accessible NAS.
- Organize output into folders or save directly where supported.
- Queue downloads and run them sequentially, with progress, activity and resume information.
- Inspect installed yt-dlp/Deno versions, test available video formats independently of a download, and access shared tool maintenance.
- Optionally use supported browser authentication only when permitted and appropriate.

Archive Forge currently focuses on YouTube videos and playlists. Download only content you have permission to download using authorized methods. Automation can cause verification challenges, access restrictions or account restrictions, even when downloads previously succeeded. Browser authentication is optional and is not a guarantee against provider restrictions.

</details>

## Projects — Backups, maintenance, and diagnostics

- **Project Backup:** export a unified project backup and import a saved configuration.
- Optionally include media-server credentials in a **private** project backup. Never publish such a backup.
- **System Maintenance:** expand this panel to check shared dependencies and update Forge-managed portable tools.
- Prevent tool updates during incompatible active operations.
- **System Diagnostics:** download the standard technical report for playback, conversion, library editing, companion routing, and other operations, or explicitly request a conversation-inclusive report.
- Record explicit tester notes using `NOTE:`, view the latest notes with `NOTES LIST`, or clear saved notes with `NOTES CLEAR` after confirmation.
- Preserve tester notes across local sessions. They are included in diagnostic exports; ordinary conversations are omitted by default.
- The Include Conversation option requires explicit confirmation and may contain sensitive prose. The standard report remains the recommended default.
- **Startup:** replay the startup sequence and view Ignition I3 status independently of diagnostics.

A project backup contains configuration, not the actual video files. Review every diagnostic and project backup before sharing, since technical data, paths, notes, or explicitly included credentials and conversations may be sensitive.

## Getting started

### Requirements

- A Windows PC that can run Python 3 and the Forge local server.
- A modern browser on the Forge host.
- Internet access to install portable dependencies and access authorized external sources.
- Enough CPU/GPU resources, storage and network throughput for your intended workloads.
- Optional NostalgiaTV installation or another compatible M3U/XMLTV client.
- Optional Plex, Jellyfin or Emby server for Channel Forge and accessible local/NAS media for Media Forge.

### Installation

1. Open this repository's **Releases** section and download the latest appropriate Signal Forge source release archive.
2. Extract it into a new writable folder. Read `START HERE.txt` inside the package.
3. Install Python 3 for Windows if needed, including the Python launcher. For the optional tray launcher, ensure Python is on PATH.
4. Run `Download Portable Tools.bat` to obtain the required external tools, or use an existing known-good portable tools folder from an earlier build.
5. Launch `Launch Signal Forge.bat`.
6. Open **http://localhost:8765** in a browser on the host.

Keep the console open during use. Stop the server with Ctrl+C in the console. To run through the optional tray, first run `Install Tray Dependencies.bat`, then use `Launch Signal Forge.vbs` instead of the console launcher. The optional Windows EXE build script is included; the source ZIP does not contain a prebuilt executable.

Only one local Forge server should run on port 8765 at a time.

### Choose your first project

- **Want to create live channels?** Open Link Forge, add a permitted source, assign it a channel, and use the Broadcast workspace to copy the M3U/XMLTV addresses.
- **Want to organize your existing NTV channels?** Open Channel Forge, import a copy of your CSV, scan your media library, edit the selected channel, then export a new CSV.
- **Want to trim or convert videos?** Open Media Forge and start with a small disposable copy of a recording. Sample the output first.
- **Need help?** Open the Companion Terminal and type `START`, `HELP`, or ask about a specific feature.

The source package includes continuous and finite local test-signal launchers for validating compatible relay and playlist behavior. See [TESTING-1.5.0.md](TESTING-1.5.0.md) for details.

## Upgrading from NTV Forge

Signal Forge is the continuation of NTV Forge, not a separate product. Stop the previous server, export a private project backup, preserve a copy of your CSV and original media, and extract the new source build into a separate folder. Keep the previous installation until the new version has been verified.

Not every browser preference, local history, or saved runtime file is transferred by a project backup. Use the same browser profile/address to retain workspace preferences; use a fresh browser profile for a clean test. The documentation packaged with the build explains migration and local state. Never share or overwrite your only backup.

## Important limitations and responsible use

- Signal Forge is a community-developed, locally hosted application. It does not guarantee support for all streaming websites or media formats.
- Do not expose the Forge server directly to the internet. It has no general-purpose authentication layer and is intended for a trusted private network.
- Use media you own, have permission to access, or are otherwise authorized to preserve and broadcast. Observe provider access restrictions and applicable terms.
- YouTube and other external adapters can fail when providers change their systems. Provider verification and rate-limit protection must be respected.
- Preserve original media and verify the output of editing, restoration, conversion, and renaming operations.
- This is a source build, not a precompiled Windows executable. Windows installation, hardware acceleration, and actual client playback vary by environment. See [Known Issues](KNOWN-ISSUES.md) and [validation notes](docs/VALIDATION-1.5.0.md).
- Embedded language-model integration, additional mini-game features and physical DVD authoring are not included in the current build.

## Help improve Signal Forge

Feedback from the community is invaluable. For a useful bug report, please include:

1. The Signal Forge version and Windows version.
2. The affected Forge division and steps to reproduce.
3. The expected result and what actually happened.
4. Relevant encoder/tool settings, when applicable.
5. A reviewed diagnostic report if it helps reproduce the problem.

The terminal's `NOTE:` command can capture deliberate tester feedback as you work. Standard reports include saved notes but omit ordinary conversation text. Please keep private credentials, project backups, personal file information, and unreviewed diagnostic reports out of public issues.

Use the GitHub Issues tab for bugs and feature suggestions. Check the known issues and release documentation included with your download.

## Credits

Project direction, design, and testing: **Sean**  
AI-assisted code collaboration: **Aether (ChatGPT)**

Thank you to the NostalgiaTV community and the testers who have helped Signal Forge grow from a small channel-building utility into a complete media control center.

Signal Forge uses external tools, including FFmpeg, FFprobe, Streamlink, yt-dlp and Deno. They are separate projects with their own licenses, notices and terms. The source release does not bundle their executables. Signal Forge is a community project, not an official product of NostalgiaTV or any third-party media provider.

**Licensing:** Refer to the repository's published license and applicable third-party notices, if provided. No additional licensing rights are implied by this README.

---

**SIGNAL FORGE / MEDIA SYSTEMS DIVISION**  
*Preserve the past. Create your lineup. Broadcast your signal.*

Before public redistribution, review [DISTRIBUTION-REVIEW.md](DISTRIBUTION-REVIEW.md) for asset rights, licensing, and package privacy.
