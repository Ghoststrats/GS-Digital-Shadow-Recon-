# GS Digital Shadow Recon (GS D.S.R)

![GS Digital Shadow Recon — GhostStrats](GSDSR-Artwork.webp)

**Recon • Analyze • Correlate • Expose**

**Generation 2.31 | Windows x64 | Public release**

GS Digital Shadow Recon is a local, post-collection wireless recording analysis application by GhostStrats. It turns completed Wi-Fi, Bluetooth and GPS recordings into a visual workspace for understanding recorded activity, reviewing unusual patterns and preparing reports.

You do not need to be a cybersecurity expert to use GSDSR. Import a completed recording, explore the results and review the available evidence at your own pace. GSDSR does not actively scan, transmit to nearby devices or perform live tracking.

## Download and installation

Download `GSDSR_231_Setup.exe` from the GitHub release assets.

1. Save your active recording and close any previous GSDSR instance using Settings → Exit Application.
2. Run the installer and confirm installation for your Windows account.
3. GSDSR creates desktop and Start menu shortcuts and opens automatically when installation succeeds.
4. The app requests full-screen startup in a dedicated Edge or Chrome window. Press F11 where supported to leave full-screen, or use Settings → Exit Application to close GSDSR. The default-browser fallback requests a maximized window. Browser and Windows policies can affect this behavior.
5. Load the fictional demo or choose Upload Your File → Upload File to begin.

Requirements: Windows 10/11 x64, Edge or Chrome recommended, and Windows PowerShell/COM support for installer integration. No separate Python, Go or cloud account is needed to run the compiled application. The installer is unsigned; do not disable Windows security protections. A portable executable is also available.

To uninstall, open Windows Settings → Apps → Installed apps → GS Digital Shadow Recon. The uninstaller removes application files and shortcuts but preserves local recordings, equipment lists and settings. Back up your data before upgrading.

## What is a digital shadow?

A possible digital shadow is a recorded pattern that meets GSDSR's rule-based review criteria. The review engine presents findings that deserve closer examination. A finding is not proof of surveillance, malicious intent, a person's identity or physical proximity. A recording with no findings does not guarantee that no risk exists.

## Main features

### Dashboard and Digital Shadows

- Black-and-purple GhostStrats command interface with recording totals and review findings.
- Plain-language explanations and review priorities, not threat probabilities.
- Currently Viewing panel for identifying the selected recorded entry, with evidence notes and Dog Tags.
- Ordinary recorded checkpoint filters are separated into Run Map for clarity.

### Run Map and offline atlas

- Animated receiver-route playback with timeline, speed, zoom, pan, previous/next checkpoint and full-route controls.
- Filter checkpoints by recorded detection counts; hover or select a checkpoint for available aggregate details.
- Bundled generalized world and regional boundaries without network map tiles.
- Imported maps show receiver locations, not transmitter positions. Individual geographic device markers and selection are available in the clearly labeled fictional demo only. The atlas is not a street-level navigation tool.

### Device inventory, Dog Tags and Flagged Devices

- Search and filter available displayed device records by radio type, category and review status.
- Inspect recorded names, identifiers, reported manufacturer, security and signal readings where present.
- Open Dog Tags for more detail, review automated findings and add session-scoped manual flags.
- Missing metadata is not guessed. Signal-strength labels describe reception, not measured distance. Large recordings may use sampled display data.

### Known Devices and Shadow Watch

- Save recognized equipment you own or are authorized to monitor to Known Devices.
- Use Shadow Watch to remember authorized equipment and receive an informational notice if a matching identifier appears in a different completed recording.
- Saved Dog Tag snapshots contain available names, radio type, manufacturer, category, security and signal summaries, not geographic encounter histories.
- A repeat identifier match does not establish the same physical device or that someone followed you.
- Remove equipment at any time. Clearing a recording does not erase saved equipment lists.

### Session Manager and Report Center

- Import supported completed CSV/JSON files; save and reopen parsed recordings; organize virtual folders, tags and notes.
- Compare aggregate saved recording summaries inside Report Center.
- Generate editable review summaries and print or use the browser's Save as PDF option.
- Save reviewed summaries locally. Redaction is enabled by default for reports; inspect all content before sharing, especially your own notes.

### Biscuit Connect

Transfer completed recordings from Biscuit Manager over a trusted private network. The receiver starts only when explicitly enabled.

1. Connect the phone and PC to the same trusted private network.
2. Open Biscuit Connect → Connect Biscuit API in GSDSR.
3. Scan the setup QR code and tap Copy API Address on the phone page.
4. In Biscuit Manager, open Settings → Wardrive APIs → Custom Endpoint. Paste the current address and follow the visual settings guide inside GSDSR.
5. Use Send test upload and confirm GSDSR reports API request verified. Opening the URL in a browser only verifies reachability.
6. Transfer a completed recording. If the active workspace is empty it can import automatically; otherwise it waits in the inbox to protect your work.
7. Disconnect when finished. Manual import and the separate phone upload page are alternatives.

Suggested settings: POST, WiGLE CSV, Raw body, no separate authentication (the private token is in the generated URL). Transfers use unencrypted local HTTP. Do not expose the receiver to the internet or share the token. The receiver expires after eight hours and accepts up to 10 MB per upload. Queued data is bounded and temporary. Keep your original recordings. Physical Biscuit synchronization has not been retested for this release.

### Appearance and settings

- GhostStrats animated boot artwork, optional skip and reduced-motion preferences.
- Community themes, custom accent, wallpaper and center logo options.
- CPU, memory and disk monitoring; unavailable readings are clearly marked.
- Desktop and Start menu shortcuts use the original boot artwork icon.

## Data, privacy and limitations

GSDSR is designed for local processing of authorized completed recordings. It does not require a cloud service. It does not provide live scanning, live device tracking, verified threat probabilities or transmitter geolocation.

Data is stored under `%LOCALAPPDATA%\GhostStrats\GSDigitalShadowRecon-Gen2`. Saved archives and settings rely on local file permissions and are not encrypted by GSDSR. The dedicated browser profile is stored below that directory as well. Back up the directory before upgrading. Clearing an active recording does not delete original source files or saved archives; deletion is not guaranteed secure erasure.

The manual parser supports files up to 120 MB and 120,000 accepted rows. Large recordings may be truncated or sampled for display (up to 5,000 displayed observation rows). Supported fields depend on the source format. Review findings are not independently validated threat assessments. Use only recordings and equipment you have permission to analyze, and protect personal data.

## Build from source

The source archive includes the Go application, bundled web interface, artwork, tests, installer source and third-party notices. Go 1.23 or later is required to build. On Windows x64, extract the archive and run `BUILD_SETUP.bat` to compile the application, uninstaller and setup executable. `BUILD_WINDOWS.bat` builds the portable application alone.

The scripts produce `GSDSR_231.exe` and `GSDSR_231_Setup.exe`. The installer embeds its payload; no additional download is required to install.

## Release verification

Generation 2.31 adds a full-screen startup request and dedicated browser profile to the existing 2.30 application and preserves automatic launch after installation. The tests cover application backend behavior, browser launch arguments, installer sequencing and existing JavaScript helpers. Windows executables are cross-compiled for x64. See `QUALITY_CHECK.txt` for the exact checks performed. Native Windows installation, full-screen rendering, uninstall, physical hardware, printing and real-world detection accuracy still require field testing.

## Credits and notices

Created by **GhostStrats**. Original GSDSR artwork is included in this repository. The fictional demo is for learning, not evidence of real activity. See `MAP_DATA_NOTICE.txt`, `map-source/`, `QR_LICENSE.txt` and `QR_VENDOR_LICENSE.txt` for bundled third-party data and notices. No new project-wide license is asserted by this README; check the repository for licensing terms before redistribution.

**Recon. Analyze. Correlate. Expose.**
