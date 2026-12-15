# Server Launcher for Android • UI concept

177 design frames, not an APK, connected client or implementation. All hosts, credentials, logs, measurements, timestamps and user files are fictional examples. Frames illustrate independent states, not a single live session. The visual direction uses the existing charcoal/navy surfaces, soft depth and blue accent, adapted to portrait Android.

Extract the ZIP and open index.html to browse that volume without a server, account or internet connection. Open the matching file in png/ for a fixed reference or svg/ for editable text, vector icons, charts and grouped components. Each design uses a 412 × 892 logical canvas and a 1236 × 2676 PNG export. Install the bundled Inter and DM Mono fonts before editing if your editor substitutes fonts. This is a design canvas, not a physical-device density or accessibility test.

The shared manifest.csv maps all 177 numbered frames to their volume, section, mobile destination and target. Each ZIP has its own index, so keep the folders separate. The overview PNG is a six-screen sample. Contact sheets in each ZIP cover all of its designs at thumbnail size.

## Desktop to Android

The page inventory follows the supplied Server Launcher desktop project, reviewed against 49d56792. Desktop workspace tabs and large dialogs are grouped into five persistent destinations: Home, Servers, Console, Docker and More. A numbered frame is a distinct screen or workflow state, not necessarily a unique top-level page. Duplicate platform-specific panels, minor hover menus, generic confirmation dialogs and system-owned pickers are represented by their parent workflows.

### 01 • Core: 001–061
- 001–009: home, workspace switcher, quick launcher and More. This phone is a scoped Android workspace. Optional Termux and PRoot get separate consent and command review screens.
- 010–016: SSH hosts, general and SSH profile details, trust, power and listening ports. RDP/VNC profile pages are beside their viewer in 117–118.
- 017–028: server list, per-project overview, console, five server editor sections, saved actions, links, HTTP requests and private web preview.
- 029–035: SSH terminal, commands, scripts, execution review and sessions.
- 036–046: systemd unit status, files, dependencies, journal, creation, remote authorization, package inventory, detail, catalog and downloads.
- 047–061: sensors, top applications, process information, files and maps, CPU, memory, GPU, storage, Wi-Fi, data, power, Bluetooth and temperature.

### 02 • Docker: 062–109
- 062–073: engine health and setup, containers, logs, metrics, shell, create/review, resources and lifecycle.
- 074–083: images, layers, history, registry sign-in, pull, tag, push, import and export.
- 084–092: builds, Dockerfile and context review, Dockerize detection, generated files and build readiness. Saving files, building an image and running a container are separate operations.
- 093–103: Compose projects, services, configuration, logs, review, volumes, networks and endpoints.
- 104–109: jobs, Overview and Logs, compact Steps/Raw choice, Save log, Copy, Cancel job next to Running, disk usage and cleanup. The count includes cached steps. Zero reclaimable bytes uses a compact 0% label rather than a tall column.

### 03 • Remote, devices and settings: 110–177
- 110–115: SFTP, Android file picker access, transfer queue, metadata, permissions and upload confirmation.
- 116–132: desktop profiles, display, audio, sharing, service checks and setup, manual instructions, trust, RDP and VNC viewers, send keys, clipboard and captures. Frame 128 shows phone-to-host image progress below the clipboard icon. Frame 131 shows host-to-phone approval. VNC text sharing is distinct from RDP image support.
- 133–149: paired-device selection, overview, screen sharing, messages, calls, photos, notifications, diagnosis, hardware sensors, files, apps, clipboard, shell, wireless pairing, customization and read-only boot status.
- 150–162: appearance, startup, security, data and backup, quick actions and keyboard, desktop defaults, log storage and filters, About, activity and diagnostics.
- 163–177: encrypted vault onboarding, recovery key verification, app lock, recovery, password and key changes, backup creation and rotation, retained copies, encrypted restore review, safety copy, confirmation and return to lock.

## Non-root boundaries

- SSH hosts run their own Docker Engine, Compose, systemd, package manager, telemetry and remote desktop services. The phone is a client. No root, exposed Docker socket or system service on the phone is assumed.
- Local commands are optional, user-reviewed handoffs to Termux. The user grants Android permission and separately allows external apps in Termux. A PRoot Distro environment offers Linux user space, not elevated privileges, a security boundary, systemd or Docker Engine. Android may suspend work. No automatic local script relay is assumed.
- Device files go through the Android Storage Access Framework. Permissions are scoped, not unrestricted access to storage. Background backup rotation is an opportunity, not an exact-time guarantee. Never prune known-good copies before verifying a new one.
- Device tools assume explicit pairing to a secondary device using an approved ADB bridge on an SSH host. Pairing does not grant blanket access to messages, notifications, phone history, private files, the clipboard or recordings. A companion, permitted role, device support and active user consent may be required. Unsupported operations remain gated. No root, bootloader unlock or flashing workflow is proposed.
- Remote input, recording, audio, clipboard and folder sharing require the right protocol, individual approvals and available channels. Keyboard shortcuts accompany, not replace, touch. Sensitive frames should block previews and logs should redact secrets.
- Strings, configuration excerpts and commands shown inside the designs are illustrative, not installation instructions. This pack makes no claims about runtime compatibility, security implementation or device performance.

## References
- Termux command permission and opt-in: https://github.com/termux/termux-app/wiki/RUN_COMMAND-Intent
- PRoot Distro and limitations: https://github.com/termux/proot-distro/blob/master/README.md
- Android document picker: https://developer.android.com/training/data-storage/shared/documents-files
- Android permissions: https://developer.android.com/training/permissions/requesting
- Android Debug Bridge: https://developer.android.com/tools/adb

## Assets
Lucide icon paths, including icons from Feather, are covered by ICON-LICENSE.txt. Inter and DM Mono font files each include their SIL Open Font License in fonts/. The offline gallery uses local assets only.
