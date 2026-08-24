# Privacy and Data

Link Saver is designed as an offline-first desktop application.

## Network behavior

- The application makes no network requests of its own.
- Saved domains are not sent to a favicon or tagging service.
- Smart tags are generated locally from the URL's domain, top-level domain, and path.
- A saved URL leaves the application only when you explicitly open it in your browser.

## Storage locations

The primary database is `links.db` inside Electron's user-data directory:

- macOS: `~/Library/Application Support/linkssaver/`
- Windows: `%APPDATA%/linkssaver/`
- Linux: `~/.config/linkssaver/`

Link Saver uses SQLite when its native module is available and falls back to JSON storage if that module cannot load. Older installations may also contain the legacy `links.json` file used during migration.

## Back up data

The simplest portable backup is the application's JSON export. It can be imported into Link Saver later and is easier to inspect than the database.

For a full filesystem backup:

1. Close Link Saver completely.
2. Copy the entire `linkssaver` user-data directory to a secure backup location.
3. Keep the directory permissions private because saved URLs can contain sensitive information.

## Delete local data

Export a backup first if needed, close Link Saver, and remove its `linkssaver` user-data directory. This permanently removes the local library and settings; uninstalling the application may leave this directory in place.

## Security reports

Do not disclose vulnerabilities in a public issue. Follow the repository's [security policy](https://github.com/nikita9/LinkSaver/blob/main/SECURITY.md) for private reporting.
