# Build from Source

Building locally is the best no-cost option when an operating-system policy blocks the unsigned prebuilt package.

## Requirements

- Git
- Node.js 22.13 or a newer supported even-numbered release
- npm 10 or newer

## Run in development

```bash
git clone https://github.com/nikita9/LinkSaver.git
cd LinkSaver
npm ci
npm run check
npm start
```

`npm ci` installs the exact dependency versions recorded in `package-lock.json`. `npm run check` runs linting and the test suite before launch.

## Create a local application

```bash
npm run pack
```

The unpacked application is created under `dist/` for the current platform and CPU architecture.

To create a local installer instead:

```bash
npm run build
```

Platform-specific packaging commands are also available:

```bash
npm run build:mac
npm run build:win
npm run build:linux
```

Cross-platform packaging may require platform-specific tools. For the most reliable result, build on the operating system that will run the application.

## Clean generated files

```bash
npm run clean
```

This removes the generated `dist/` directory without affecting source files or saved Link Saver data.

## Trusted public releases

Local builds do not require a paid signing certificate. Public macOS releases that open normally under Gatekeeper require Apple Developer ID signing and notarization; trusted Windows releases require an Authenticode certificate. Maintainers can review the [release process](https://github.com/nikita9/LinkSaver/blob/main/docs/RELEASING.md).
