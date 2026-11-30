# Crash Live Collector — Chrome capture extension

This folder contains the optional Chrome Manifest V3 capture bridge for the private Crash Live Collector.

## Install
1. Download the repository ZIP from GitHub and extract it.
2. In Chrome, open `chrome://extensions`.
3. Enable Developer mode, choose Load unpacked, and select this `browser-extension` folder.
4. Open the game page and use the extension popup to start capture, then reload the game tab.
5. Keep the SSH tunnel open on the same Windows computer:
   `ssh -N -L 3039:127.0.0.1:3038 amir@100.91.140.35`

The extension forwards sanitized WebSocket event metadata (event name, local receive timestamp, round ID when present, capture version, and argument count) to `/api/events`; completed `OnCrash` results continue to be sent separately to `/api/rounds`. The event metadata endpoint deliberately excludes payload values, numeric fields, raw frames, cookies, credentials, account identifiers, and betting data. It does not place bets or predict future results. Review the ordered event metadata at `http://127.0.0.1:3039/api/events` through the private SSH tunnel.

If the SSH tunnel is unavailable, local capture remains stored in Chrome; forwarding is retried only when another completed round event arrives.


## Server event metadata
The collector stores metadata-only event records in `events.jsonl` beside the rounds file. `GET /api/events?limit=500` returns the newest event records and per-event counts. `POST /api/events` accepts up to 500 metadata records per batch. This supports timing/order analysis without uploading or decoding private WebSocket payload contents.
