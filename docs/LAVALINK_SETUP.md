# Lavalink v4 Setup & Shoukaku / Kazagumo Examples

## 1. Discord Bot Usage (Shoukaku / Kazagumo / Node.js)

```js
// Track search
const res = await player.search('mdsearch:Arijit Singh', { requester: interaction.user });

// Share URL
const trackRes = await player.search('https://player.moodymusic.xyz/track/Otl9gukS', {
  requester: interaction.user,
});

// Shared playlist URL
const plRes = await player.search('https://player.moodymusic.xyz/playlists/shared/x5IuhGP_Agkd', {
  requester: interaction.user,
});
```

## 2. Security Behavior Inside `MoodyAudioSourceManager`

- `disableRedirectHandling()` and `setRedirectsEnabled(false)` guarantee Lavaplayer never follows external redirects.
- `HttpRequestInterceptor` injects `X-Moody-Api-Key` cleanly onto every metadata lookup and `PersistentHttpStream` audio fetch.
- Because stream resolution occurs inside `MoodyAudioTrack.process(...)` rather than at `loadItem(...)` queue time, queued songs remain playable even after 15 minutes.
