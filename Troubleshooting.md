# Troubleshooting

## Start with integrity verification

Download `SHA256SUMS` from the same [release](https://github.com/nikita9/LinkSaver/releases/latest) as the application and verify the matching file. Do not run a download whose checksum does not match.

The exact commands are in the [installation guide](https://github.com/nikita9/LinkSaver/blob/main/docs/INSTALLATION.md#verify-the-download).

## macOS says the app is damaged or cannot be opened

The v2.1.0 Mac packages are unsigned and unnotarized.

1. Confirm that the checksum matches.
2. Copy Link Saver from the disk image into **Applications** and eject the disk image.
3. Try to open the copied application once and dismiss the warning.
4. Open **System Settings → Privacy & Security → Security**.
5. Select **Open Anyway** for Link Saver.

The option is generally available for about an hour after the failed launch. Organization-managed Macs may prohibit unsigned applications. Do not disable Gatekeeper globally; [build from source](Build-from-Source) instead.

If macOS reports an architecture error, download `arm64` for Apple silicon or `x64` for Intel.

## Windows displays “Windows protected your PC”

The v2.1.0 executables are unsigned.

1. Confirm that the checksum matches.
2. Select **More info** in the SmartScreen dialog.
3. Confirm the verified filename and select **Run anyway**.

If Smart App Control blocks the file without an override, do not disable the protection globally. [Build from source](Build-from-Source).

## Linux AppImage does not start

Confirm that the AppImage is executable:

```bash
chmod +x Link.Saver-2.1.0-linux-x86_64.AppImage
```

Then launch it from a terminal to capture the exact error:

```bash
./Link.Saver-2.1.0-linux-x86_64.AppImage
```

Use the `.deb` package on Debian or Ubuntu when AppImage support is unavailable.

## Saved links or settings

Link Saver stores data in the operating system's application-data directory. See [Privacy and Data](Privacy-and-Data) for paths and backup guidance.

## Report a reproducible problem

Open a [bug report](https://github.com/nikita9/LinkSaver/issues/new?template=bug_report.yml) and include:

- Operating system and version
- CPU architecture
- Exact downloaded filename or source commit
- Exact error message
- Minimal steps that reproduce the problem

Do not attach passwords, private bookmark collections, authentication tokens, or other sensitive information.
