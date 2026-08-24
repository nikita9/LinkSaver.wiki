# Installation

Download Link Saver only from the official [GitHub Releases](https://github.com/nikita9/LinkSaver/releases/latest) page. The repository's [installation guide](https://github.com/nikita9/LinkSaver/blob/main/docs/INSTALLATION.md) is the canonical source for current commands and warnings.

## Choose a package

| System | Release asset |
| --- | --- |
| macOS, Apple silicon (M1 or newer) | `Link.Saver-<version>-mac-arm64.dmg` |
| macOS, Intel | `Link.Saver-<version>-mac-x64.dmg` |
| Windows 10/11 installer | `Link.Saver-Setup-<version>-x64.exe` |
| Windows 10/11 portable | `Link.Saver-Portable-<version>-x64.exe` |
| Debian, Ubuntu, or a derivative | `Link.Saver-<version>-linux-amd64.deb` |
| Other x64 Linux distributions | `Link.Saver-<version>-linux-x86_64.AppImage` |

Download `SHA256SUMS` with the application and verify the matching entry before running it. The [complete verification commands](https://github.com/nikita9/LinkSaver/blob/main/docs/INSTALLATION.md#verify-the-download) cover macOS, Windows, and Linux.

## macOS

1. Verify the downloaded `.dmg`.
2. Open it and drag **Link Saver** into **Applications**.
3. Eject the disk image and try to open Link Saver once.
4. For the unsigned v2.1.0 package, open **System Settings → Privacy & Security** and select **Open Anyway** for Link Saver.
5. Authenticate and select **Open**.

This creates an exception only for Link Saver. Do not disable Gatekeeper globally. See [Apple's official instructions](https://support.apple.com/en-us/102445).

## Windows

1. Verify the downloaded `.exe`.
2. Run the installer, or launch the portable version directly.
3. For the unsigned v2.1.0 package, SmartScreen may display **Windows protected your PC**. Select **More info**, verify the filename, then select **Run anyway**.

Do not disable Windows security globally. Smart App Control can block unsigned applications without offering an exception; [build locally](Build-from-Source) in that case.

## Linux

Install the Debian package:

```bash
sudo apt install ./Link.Saver-2.1.0-linux-amd64.deb
```

Or launch the AppImage:

```bash
chmod +x Link.Saver-2.1.0-linux-x86_64.AppImage
./Link.Saver-2.1.0-linux-x86_64.AppImage
```

Continue to [Troubleshooting](Troubleshooting) if the verified application does not start.
