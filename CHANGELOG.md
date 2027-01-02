# Changelog

## Hearts v0.2.4

Hearts is the new name for Dandelion. The Windows app keeps existing data paths and update settings.

- Manage servers, players, backups and settings from four main tabs.
- Pair an Android phone with Windows, join by server key or host a Vanilla world on a supported phone.
- Download the matching Java runtime on demand or let Hearts install it when you start a phone server. Starting Minecraft requires EULA acceptance.
- Change Online Mode for a stopped phone server. A Windows host requires a master key and owner approval. Disabling Online Mode allows username impersonation.

### Downloads

- **Windows x64** requires .NET Framework 4.8 or later. Use `Setup.exe` to install or the Windows ZIP for portable use. `Dandelion-Setup.exe` is the same installer under the name used by existing clients. The Windows builds are unsigned.
- **Android 0.1.4 preview** is a debug-signed APK for testing. Requires Android 8 or newer on ARM64 or x86-64. Local hosting requires 4 KB memory pages. Back up your worlds before changing installations.
- Check downloads against `SHA256SUMS.txt`. Java and Minecraft server software are downloaded separately.

Windows automated tests, simulated Android checks with cached Java packages, and local network loopback tests passed. Live downloads and physical Android hosting have not been verified for this build.

## v0.2.3

- Pass verified Fabric libraries directly to the Java class path to address loader startup failures.
- Keep existing server data and automatic update behavior unchanged.

Windows x64 and .NET Framework 4.8 or later are required. This release is unsigned.
Live Fabric gameplay still needs an EULA-approved test.

## v0.2.0

- Add Supabase account authentication, email verification, password recovery, protected sessions, device registration and owner-approved pairing.
- Add account synchronization for server metadata and selected desktop preferences. Worlds, server files, keys and backups remain local.
- Add local Supabase Auth and Mailpit templates for free OTP, password-recovery and email-change testing.
- Keep hosted email verification enabled with Supabase's built-in email service.

Windows x64 and .NET Framework 4.8 or later are required. This release is unsigned.
Minecraft and Java are not bundled. Minecraft EULA acceptance is required to host.

## v0.1.7

- Make running backups safer by preventing console commands from interleaving with save and copy operations.
- Show scheduled backup progress and status on the server dashboard.
- Audit server management features and document current support and gaps.

Windows x64 and .NET Framework 4.8 or later are required. This release is unsigned.
Minecraft and Java are not bundled. Minecraft EULA acceptance is required to host.

## v0.1.6

- Preserve custom server settings and make scheduled backups flush running worlds before copying.
- Add bounded crash recovery, verified Java updates while servers are idle, and less repeated work for unchanged backups.
- Add separate CPU-core allocation, Balanced defaults for new setups and optional checked crash restart.
- Add checkpointed Minecraft upgrades with downgrade protection and prior-version restore.
- Keep the PC awake while a server runs and copy verified checkpoints to another drive.
- Add official Paper and Fabric provisioning, plus a public Releases update notice with no automatic installer.
- Add a Windows build and test workflow and improve reliability across WPF and Rust components.

Windows x64 and .NET Framework 4.8 or later are required. This release is unsigned.
Minecraft and Java are not bundled. Remove managed mods and plugins before changing a server's Minecraft version.

## v0.1.5

- Automatically detect and install compatible Java runtimes.
- Add a shared Server JARs library with automatic downloads and manual imports.
- Provision Vanilla, Paper, Fabric, Forge and NeoForge software and dependencies.
- Cache compatible mods and plugins, review dependencies, and show download progress and retry options.
- Clean unused managed downloads while preserving referenced and user-supplied files.

Windows x64 and .NET Framework 4.8 or later are required. This release is unsigned.
Minecraft server JARs and Java are not bundled.

## v0.1.4

- Refresh the interface with smooth icons and a new dandelion logo.
- Add landscape artwork, clean typography and smooth falling effects in both themes.
- Update installer branding to match the desktop app.

Windows x64 and .NET Framework 4.8 or later are required. This release is unsigned.
Minecraft server JARs and Java are not bundled.

## v0.1.2

### Fixes
- Repair a stale Dandelion uninstaller during a verified upgrade.

### Requirements and limitations
- Windows x64 and .NET Framework 4.8 or later; a compatible Java runtime and Internet access are required for downloads and update checks.
- Minecraft EULA acceptance is required to host. Minecraft server JARs and Java are not bundled.
- This preview is unsigned; Windows may show a warning.

## v0.1.1

### Features
- Check GitHub Releases for new versions automatically once a day.
- Download newer installers in the background and verify their SHA-256 digest.
- Repair a stale Dandelion uninstaller during a verified upgrade.
- Choose Green or Pink themes with matching artwork and falling effects.
- Create and manage Minecraft Java servers, with a live console and player controls.
- Import and export worlds, create backups, restore saves, and manage supported mods and plugins.

### Requirements
- Windows x64 and .NET Framework 4.8 or later.
- A compatible Java runtime and Internet access for downloads and update checks.
- Minecraft EULA acceptance is required to host.

### Known limitations
- Updates download automatically. Close Dandelion and run the downloaded installer to install them.
- Network performance and availability depend on the connection and relay used.
- This preview is unsigned. Windows may show a warning when you open it.
- Minecraft server JARs and Java are not bundled.


## v0.1.0

### Features
- Create and manage Minecraft Java servers, with a live console and player controls.
- Import and export worlds, create backups and restore saves.
- Manage supported mods and plugins, resource limits and shared server access.
- Green pixel theme with optional falling leaves.

### Requirements
- Windows x64 and .NET Framework 4.8 or later.
- A compatible Java runtime and Internet access for downloads. Minecraft EULA acceptance is required to host.

### Known limitations
- Network performance and availability depend on the connection and relay used.
- This preview is unsigned. Windows may show a warning when you open it.
- Minecraft server JARs and Java are not bundled.

Download the installer or portable ZIP and verify it using the published SHA-256 checksums.
