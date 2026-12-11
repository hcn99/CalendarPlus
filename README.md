<p align="center">
  <img src="docs/assets/calendarplus-icon.png" width="96" height="96" alt="CalendarPlus icon">
</p>

<h1 align="center">CalendarPlus</h1>

<p align="center">
  A native, offline-first Windows calendar written in Rust, with a Minecraft
  1.21.11 Fabric companion.
</p>

[English](README.md) · [Português (BR)](README.pt-BR.md) · [Português (PT)](README.pt-PT.md) · [Español (ES)](README.es-ES.md) · [Español (AR)](README.es-AR.md) · [简体中文](README.zh-CN.md)

CalendarPlus keeps personal events, tasks, and reminders in a local SQLite
database. It works without an account or an internet connection. The Minecraft
mod shows upcoming events in-game over a loopback connection.

There is no Electron, JavaScript, TypeScript, web view, telemetry, or hosted
CalendarPlus service.

## Features

### Desktop calendar

- Eight views: month, day, week, agenda, upcoming, year, tasks, and statistics.
- Events and tasks with all-day support, time zones, notes, locations, local
  attachments, colors, categories, and priorities.
- Recurring events (daily, weekly, monthly, yearly) with intervals, weekday
  selection, and end-by-count or end-by-date.
- Multiple reminders per entry, including custom minute offsets.
- Search, calendar/category/status/priority filters, and drag-and-drop
  rescheduling.
- Native Windows toast notifications and an in-app notification center.
- Light, dark, and system themes; six accents; three densities.
- Six interface locales with instant switching and locale-aware dates, times,
  week starts, and number formatting.
- JSON backup/restore, ICS import/export, change history, and database size
  information.
- Optional run-at-login and offline mode.
- All data stored locally at `%APPDATA%\CalendarPlus`.

### Minecraft integration (optional)

- Client-side Fabric mod for Minecraft 1.21.11, Java 21.
- HUD with the next events: position, count, scale, all-day and location
  toggles.
- In-game reminder cards delivered from desktop reminders.
- Paginated calendar overview screen.
- One-time pairing code (`CAL-XXXX-XXXX`, ten-minute lifetime).
- Local-only HTTP/WebSocket API on `127.0.0.1:48765`; device tokens are stored
  hashed on the desktop.
- Custom settings screen, with Mod Menu integration when Mod Menu is installed.

See [Minecraft integration](docs/minecraft.md) and the
[protocol reference](docs/protocol.md).

## Components

| Component | Technology | Artifact |
| --- | --- | --- |
| Desktop app | Rust, `eframe`/`egui`, SQLite | `calendarplus.exe` |
| Installer | Rust, `eframe`/`egui` | `CalendarPlus-Setup.exe` |
| Minecraft mod | Java 21, Fabric | `calendarplus-1.0.0.jar` |

## Requirements

**Desktop:** Windows 10 or 11, x86-64. No administrator rights are needed for
the installer.

**Build:** Rust 1.85+ and Git. Building the mod requires Java 21; the Gradle
wrapper is included.

**Mod runtime:** Minecraft 1.21.11, Fabric Loader 0.20.1+, Fabric API, Java 21,
and optionally Mod Menu 17.0.1+. See
[Minecraft integration](docs/minecraft.md) for exact versions.


## Install

When the maintainer publishes a GitHub release, it contains the setup program,
the portable executable, the mod jar, and `SHA256SUMS.txt` at
<https://github.com/hcn99/CalendarPlus/releases>. No release is implied by this
source tree.

1. Run `CalendarPlus-Setup.exe`.
2. Choose the optional desktop shortcut and select **Install CalendarPlus**.
3. Start CalendarPlus from the Start Menu.
4. Add events locally.

The installer places the app in `%LOCALAPPDATA%\CalendarPlus` and adds a Start
Menu shortcut, a per-user uninstall entry, and optionally a desktop shortcut.
Calendar data lives separately in `%APPDATA%\CalendarPlus` and survives updates
and uninstalls unless explicitly deleted.

For portable use, run `calendarplus.exe` directly. See
[Installation](docs/installation.md) for silent flags, uninstall steps,
SmartScreen notes, and troubleshooting.

## Build from source

```powershell
# Desktop
cd desktop
cargo build --release
New-Item -ItemType Directory -Force ..\dist | Out-Null
Copy-Item target\release\calendarplus.exe ..\dist\calendarplus.exe -Force

# Installer (embeds dist\calendarplus.exe)
cd ..\installer
cargo build --release
Copy-Item target\release\calendarplus-installer.exe ..\dist\CalendarPlus-Setup.exe -Force

# Minecraft mod
cd ..\minecraft-mod
.\gradlew.bat build --no-daemon --console=plain
Copy-Item build\libs\calendarplus-1.0.0.jar ..\dist\ -Force
```

Run the checks:

```powershell
cd desktop
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
```

See [Development](docs/development.md) for the full workflow and
[Releasing](docs/releasing.md) for packaging, checksums, tagging, and GitHub
release commands.

## First steps

1. Create a calendar or use the seeded local calendars.
2. Add an event or task with the **New event** button.
3. Set a reminder and leave the app running to receive a Windows toast.
4. Open **Settings → Appearance** to change theme, accent, density, language,
   week start, and time format.
5. Open **Settings → Minecraft** to pair the mod.

## Languages

The desktop interface ships in:

| Locale | Language |
| --- | --- |
| `en-US` | English (United States), default |
| `en-GB` | English (United Kingdom) |
| `en-AU` | English (Australia) |
| `pt-BR` | Português (Brasil) |
| `pt-PT` | Português (Portugal) |
| `zh-CN` | 简体中文 |

Language changes apply immediately without a restart. Every catalog contains
the same message keys; missing or raw identifiers are treated as a test
failure.

Documentation is available in English, Portuguese (Brazil and Portugal),
Spanish (Spain and Argentina), and Simplified Chinese. Spanish is a
documentation language; the desktop UI itself does not currently ship a Spanish
catalog.

## Data and privacy

| Path | Contents |
| --- | --- |
| `%APPDATA%\CalendarPlus\calendarplus.db` | Calendars, events, tasks, settings, paired-device hashes, sync metadata |
| `%APPDATA%\CalendarPlus\logs\calendarplus.log` | Rotating diagnostic log |
| `%USERPROFILE%\Documents\CalendarPlus` | Default folder for backups and ICS exports |
| `%LOCALAPPDATA%\CalendarPlus` | Installed application and uninstaller |

- No telemetry, analytics, crash upload, or cloud account is used.
- The Minecraft server binds to loopback only.
- Exported backups and ICS files contain private calendar data; store and share
  them carefully.
- The app reads local attachment paths you add; it does not upload them.

## Repository layout

```text
desktop/          Rust desktop application, Fluent locales, tests
installer/        Rust per-user installer and uninstaller
minecraft-mod/    Fabric mod for Minecraft 1.21.11
docs/             Installation, architecture, protocol, development, release
docs/assets/      Project icon
dist/             Locally built release artifacts (ignored by Git)
```

## Documentation

- [Installation](docs/installation.md)
- [Architecture](docs/architecture.md)
- [Minecraft integration](docs/minecraft.md)
- [Local sync protocol](docs/protocol.md)
- [Development](docs/development.md)
- [Releasing](docs/releasing.md)

## Contributing

Bug reports, translations, and pull requests are welcome. Read
[CONTRIBUTING.md](CONTRIBUTING.md) before starting. Do not include OAuth
credentials, tokens, databases, or personal calendar exports in issues or
commits.

## License

MIT. See [LICENSE](LICENSE). Minecraft is a trademark of Mojang Studios.
CalendarPlus is not affiliated with Mojang, Microsoft, or Google.
