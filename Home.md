# Link Saver Wiki

Link Saver is a fast, offline desktop bookmark manager with local smart-tag suggestions, search, filtering, bulk import, and JSON/CSV portability.

## Start here

- **[Install Link Saver](Installation)** — choose a download, verify it, and follow the operating-system steps.
- **[Build from Source](Build-from-Source)** — run or package the application locally.
- **[Troubleshooting](Troubleshooting)** — resolve common launch and installation problems.
- **[Privacy and Data](Privacy-and-Data)** — understand storage, backups, and network behavior.
- **[Contributing and Security](Contributing-and-Security)** — help with development or report a vulnerability.

## Current release status

> [!WARNING]
> The macOS and Windows packages in v2.1.0 are unsigned. Always download from the official release page and verify `SHA256SUMS` before using an operating-system exception. Never disable Gatekeeper, SmartScreen, or Smart App Control globally.

[Download the latest release](https://github.com/nikita9/LinkSaver/releases/latest)

## What Link Saver provides

- Local SQLite storage with a JSON fallback
- Smart tags generated from the URL without sending saved domains to a remote service
- Library search, tag filters, sorting, and pagination
- OneTab, CSV, and plain-URL bulk import
- JSON import and JSON/CSV export
- Sandboxed Electron renderer with validated IPC and external links

The application makes no network requests of its own. A URL leaves Link Saver only when you explicitly open it.

## Application tour

### Library

![Library view with saved links, search, filters, and smart tags](https://raw.githubusercontent.com/nikita9/LinkSaver/main/docs/images/link-saver-library.png)

### Smart tag suggestions

![Add Link view showing smart tag suggestions](https://raw.githubusercontent.com/nikita9/LinkSaver/main/docs/images/link-saver-smart-tags.png)

### Stats and data portability

![Manage view with statistics, import, export, and local storage details](https://raw.githubusercontent.com/nikita9/LinkSaver/main/docs/images/link-saver-manage.png)

## Project links

- [Source repository](https://github.com/nikita9/LinkSaver)
- [Releases](https://github.com/nikita9/LinkSaver/releases)
- [Changelog](https://github.com/nikita9/LinkSaver/blob/main/CHANGELOG.md)
- [Issue tracker](https://github.com/nikita9/LinkSaver/issues)
- [MIT License](https://github.com/nikita9/LinkSaver/blob/main/LICENSE)
