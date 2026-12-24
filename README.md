<img src="frontend/public/favicon.svg" alt="AnyTrack Converter musical-note logo" width="72" height="72">

# AnyTrack Converter

[![CI](https://github.com/synctune-music/anytrack-converter/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/synctune-music/anytrack-converter/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Quickstart](#quickstart) | [Documentation](docs/README.md) | [Report a bug](.github/ISSUE_TEMPLATE/bug_report.md) | [Request a feature](.github/ISSUE_TEMPLATE/feature_request.md)

![AnyTrack Converter's dark audio workbench, showing sample-tone.wav converted to MP3 at 192 kbps, the completed request, native audio preview, and Download file action](docs/images/anytrack-converter.png)

*The current app after a real conversion of a six-second synthetic tone. No personal recordings or mocked conversion results are shown.*

AnyTrack Converter is a self-hosted web app for converting audio, extracting audio from YouTube videos, and updating audio metadata. Process your files on your own machine instead of uploading them to a third-party conversion service.

It is intended for single-user, local or trusted-network use, not as a public conversion service. There are no accounts, cloud storage, or background job queues.

## Contents

- [Quickstart](#quickstart)
- [Why AnyTrack Converter](#why-anytrack-converter)
- [How it works](#how-it-works)
- [Get started and configuration](#get-started-and-configuration)
- [Features](#features)
- [Documentation](#documentation)
- [AI policy](#ai-policy)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

## Quickstart

Use macOS, Linux, or WSL2 with Git, current stable Rust/Cargo, Node.js 26.12.1 (recommended; 24+ or 22.13+ within the 22.x line remain supported), FFmpeg, and yt-dlp installed. The media tools must be on the backend's `PATH`; see [platform installation instructions](docs/user-guide.md#native-development-setup).

Clone the source and start the API:

```bash
git clone https://github.com/synctune-music/anytrack-converter.git
cd anytrack-converter/backend
cargo run --release
```

In a second terminal, from the cloned repository:

```bash
cd frontend
npm ci
npm run dev
```

Open **http://localhost:3000**, choose or drop a file in **Convert audio**, keep MP3 selected, then select **Convert file**. A successful request shows the preview and **Download file** button pictured above.

The API health check should return `{"status":"healthy","version":"0.1.0"}`:

```bash
curl --fail http://localhost:8080/health
```

Prefer containers? Follow the [Docker Compose quickstart](docs/user-guide.md#docker-compose-setup).

## Why AnyTrack Converter

- **Keep uploads under your control:** audio processing happens on the machine hosting your API.
- **Use one interface:** convert files, extract YouTube audio, and edit common tags without separate command-line workflows.
- **Choose a small deployment:** there is no account service or database to operate. The tradeoff is local storage maintenance and no multi-user isolation.

YouTube extraction still contacts the source service through yt-dlp. Only convert content you have permission to use.

## How it works

The [React](https://react.dev/)/[Vite](https://vite.dev/) interface calls a Rust/[Actix-web](https://actix.rs/) API. The API stores uploads locally and runs [FFmpeg](https://ffmpeg.org/) for conversion or metadata updates; [yt-dlp](https://github.com/yt-dlp/yt-dlp) downloads YouTube media before audio extraction.

Successful requests return a file ID for browser preview and download. Generated files remain on disk until you remove them. Processing runs inside the request, not in a job queue; see the [architecture and development guide](docs/development.md#setup-and-architecture).

## Get started and configuration

The browser uses `http://localhost:8080` by default. Set `VITE_API_URL` when starting Vite or building the frontend to change it; changing the static container's runtime environment does not rebuild its JavaScript.

| Task | Guide |
| --- | --- |
| Install media tools and run from source | [Native setup](docs/user-guide.md#native-development-setup) |
| Build and run containers | [Docker Compose setup](docs/user-guide.md#docker-compose-setup) |
| Configure the API URL and understand storage/network defaults | [Configuration](docs/user-guide.md#configuration) |
| Use conversion, YouTube extraction, and metadata editing | [User workflows](docs/user-guide.md#use-the-app) |
| Call the API directly or diagnose failures | [API reference](docs/development.md#api) and [troubleshooting](docs/user-guide.md#troubleshooting) |

## Features

- **Audio conversion:** upload audio readable by your FFmpeg installation and export MP3, WAV, FLAC, OGG, AAC, or M4A.
- **YouTube extraction:** submit a video URL and download its audio in one of the same six formats.
- **Conversion controls:** adjust lossy bitrate, MP3 constant/variable bitrate, sample rate, mono/stereo channels, fade-in, and reverse playback for uploaded files.
- **Metadata editing:** update artist, title, album, and genre without re-encoding the audio, where the file format supports those tags.
- **Preview and download:** listen where the browser supports the codec, then save `<normalized-name>_anytrack.<format>`.

See [known limitations](docs/user-guide.md#limitations-and-deployment-safety) for codec support, indeterminate processing feedback, fade-out behavior, and cleanup.

## Documentation

The [documentation index](docs/README.md) links the user and developer guides. See [accessibility guidance](ACCESSIBILITY.md) and [SUPPORT.md](SUPPORT.md), or [open an issue](https://github.com/synctune-music/anytrack-converter/issues) for help.

## AI policy

You are responsible for everything you contribute, including AI-assisted code, documentation, and assets. Review and test your contribution. You must be able to explain what the code does and why it is needed.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Coding agents must also read [AGENTS.md](AGENTS.md) before editing.

## Security

See [SECURITY.md](SECURITY.md) for private vulnerability reporting and [deployment safety guidance](docs/user-guide.md#limitations-and-deployment-safety) before exposing the API. This app is not hardened for public access.

## License

Licensed under the [MIT License](LICENSE). Created by [Matteo Bianchi](https://github.com/mbianchidev).

Bundled fonts retain their [SIL Open Font License notices](docs/development.md#frontend-design).
