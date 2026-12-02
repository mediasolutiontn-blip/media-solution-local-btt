MEDIA SOLUTION LOCAL BTT - FIRST PREVIEW

1. Extract this ZIP.
2. Open index.html in Chrome or Edge while connected to the internet.
3. Click a channel on the left to change the live stream.
4. The four supplied advertisement banners appear below the player and rotate every 5 seconds.

Important:
- MS TV currently uses the temporary Cloudflare Quick Tunnel URL supplied in the earlier setup:
  https://hit-yet-currently-neil.trycloudflare.com/mystream/index.m3u8
  This URL may change when the Cloudflare tunnel is restarted. Update the data-url in index.html if it changes.
- HLS.js is loaded from jsDelivr CDN, so the browser needs internet access.
- Some streams may be blocked by browser CORS policy or mixed-content rules. If a stream does not play, the streaming server must allow browser HLS access/CORS, or the site must be served via HTTPS.
- Replace the three advertisement placeholders with actual banner images when supplied.
\nBanner assets: assets/banner-01.webp through assets/banner-04.webp (1920 x 400 each).\n
Player overlay: 25 subtle MEDIA SOLUTION logos move slowly across the video preview area. This is a browser overlay and does not alter the original source stream.

Player watermark updated: one larger stationary MEDIA SOLUTION logo only; the other 24 copies have been removed.

Two YouTube channels added:
- TIRUPATTUR 360+: https://www.youtube.com/@tirupattur360plus/live
- RPT 360+: https://www.youtube.com/@rpt360plus/live

For now, clicking these YouTube channel cards opens their /live pages in a new browser tab.
To play YouTube inside the same preview player, replace the channel URLs later with direct live video/embed URLs or provide channel IDs and configure a supported embed URL.

FIXED BUILD - SIX CHANNELS
The left channel list now includes all six cards:
1. MS TV
2. PALAAR TV
3. NILA TV
4. CTN CHANNEL
5. TIRUPATTUR 360+
6. RPT 360+

The two YouTube cards open their supplied /live links in a new browser tab for now.
To embed them in the same video preview, direct live video/embed URLs are still needed.
