# MOODY MUSIC Lavalink v4 Source Plugin

[![Release v1.0.0](https://raw.githubusercontent.com/moodymusic-labs/.github/main/profile/assets/badge-release-v1.svg)](https://github.com/moodymusic-labs/MOODY-LAVALINK-PLUGIN/releases/tag/v1.0.0)
[![Lavalink v4](https://raw.githubusercontent.com/moodymusic-labs/.github/main/profile/assets/badge-lavalink-v4.svg)](https://lavalink.dev/)
[![License: MIT](https://raw.githubusercontent.com/moodymusic-labs/.github/main/profile/assets/badge-license-mit.svg)](LICENSE)

Official **Lavalink v4** Spring Boot `AudioSourceManager` plugin (`sourceName = "moodymusic"`) powered by **MOODY MUSIC Labs (`api.moodymusic.xyz`)** with `X-Moody-Api-Key` authentication and redirect-hardened streaming.

> This repository publishes precompiled plugin JARs and setup documentation. Download `moody-lavalink-plugin-1.0.0.jar` from [GitHub Releases](https://github.com/moodymusic-labs/MOODY-LAVALINK-PLUGIN/releases).

---

## Features

- **Automatic Spring Boot Discovery:** Registers `MoodyAudioSourceManager` into Lavaplayer's `AudioPlayerManager` cleanly via `@Service`.
- **Search & Recommendation Prefixes:**
  - `mdsearch:<query>` searches MOODY tracks (`GET /api/v1/search?type=songs`).
  - `mdrec:<trackId>` resolves MOODY Radio Mix tracks (`GET /api/v1/recommendations/next`).
- **Canonical MOODY URL Resolution:**
  - `https://player.moodymusic.xyz/track/<id>`
  - `https://player.moodymusic.xyz/playlist/<uuid>`
  - `https://player.moodymusic.xyz/playlists/shared/<slug>`
- **Secure Header Injection:** Dedicated Apache `HttpInterfaceManager` disables HTTP `3xx` redirects and attaches `X-Moody-Api-Key` on both metadata calls and `PersistentHttpStream` byte fetches.
- **Lazy Playback Resolution:** Calls `/tracks/<id>/play` right when the track starts playing so 15-minute expiring stream tokens (`mm_s_*`) stay fresh inside long queues.

> **Partner Requirement (`playback:stream`):** Direct audio streaming (`GET /api/v1/tracks/:id/play` and `/api/v1/stream/proxy`) requires an Admin-approved **`LABS_PARTNER`** API key via `https://labs.moodymusic.xyz`.

---

## Installation (Drop-In JAR from Release)

1. Download **`moody-lavalink-plugin-1.0.0.jar`** from [Release v1.0.0](https://github.com/moodymusic-labs/MOODY-LAVALINK-PLUGIN/releases/tag/v1.0.0).
2. Place `moody-lavalink-plugin-1.0.0.jar` into your Lavalink server's `plugins/` directory (or configure the direct release asset URL in `lavalink.plugins`).
3. Configure `application.yml`:

```yaml
plugins:
  moodymusic:
    enabled: true
    apiBaseUrl: "https://api.moodymusic.xyz/api/v1"
    playerOrigin: "https://player.moodymusic.xyz"
    apiKey: "${MOODY_API_KEY}"
    allowSearch: true
    allowRecommendations: true
```

4. Restart Lavalink (Java 17+) and query `/v4/loadtracks?identifier=mdsearch:Lambiyaan%20Si%20Judaiyaan` from your Discord client (Shoukaku, Kazagumo, Lavalink-Client, or JDA-Lavaplayer).

---

## Documentation

- [Lavalink Operator & Client Setup (`docs/LAVALINK_SETUP.md`)](docs/LAVALINK_SETUP.md)
- [AI Agent Integration Guide (`AGENTS.md`)](AGENTS.md)
- [Changelog (`CHANGELOG.md`)](CHANGELOG.md)
- [MOODY MUSIC Labs Portal](https://labs.moodymusic.xyz)

## License

[MIT](LICENSE)
