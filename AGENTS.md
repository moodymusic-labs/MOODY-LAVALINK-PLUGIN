# AGENTS.md

Guidelines for coding agents deploying and configuring the MOODY MUSIC Lavalink v4 plugin from official GitHub Releases.

## Pointers
- Precompiled JAR release: https://github.com/moodymusic-labs/MOODY-LAVALINK-PLUGIN/releases/tag/v1.0.0
- Setup & client guide: [docs/LAVALINK_SETUP.md](docs/LAVALINK_SETUP.md)
- Developer Portal: `https://labs.moodymusic.xyz`

## Rules
1. Require Lavalink v4.0.8+ on Java 17+.
2. Set `plugins.moodymusic.apiKey` to an Admin-approved `LABS_PARTNER` key for `playback:stream` access.
3. Keep redirect handling disabled and use canonical `mdsearch:`, `mdrec:`, or `player.moodymusic.xyz` URLs in bot clients.
