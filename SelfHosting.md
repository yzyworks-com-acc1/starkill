# Self Hosting in starkill

## 1. Library
Whole app runs on non-interactive API type library (LVP v2). So to host it on your own server, you'll need:
- Server (reachable from outside)
- HTTP on server
- Python on server
- _Optional_:
  - Domain
  - SSL for HTTP server (for HTTPS)

Library needs to be on-server, current LVP v2 doesnt support remote files yet (so files could be split trough servers)

1. Download `lvp-index.py` from repo
2. Run collect on your library: `python3 lvp-index.py collect {path to lib}` _(execute everything inside path where HTTP server can serve the content, includes both library (audio) and output of indexer)_
3. Push library: `python3 lvp-index.py push-index .` _(same path where collect was run)_
And done! Now add your `index.md` inside starkill app

_(this is pretty compact guide, for HTTP server setup and everything other - on your own)_

## 2. Lib API
_not available yet_
