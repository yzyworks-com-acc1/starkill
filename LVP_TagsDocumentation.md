# LVP Tags Documentation
### LVP Tags only work by having a metadata tag called `LVP_YZYWORKS_TAGS`
### Supported audio file formats for reading tag: FLAC _(most stable and recommended)_, M4A, MP3, OPUS

| LVP Short Tag | Description |
| --- | --- |
| LL | Audio is lossless quality |
| AI_V | Audio has AI vocals (mainly for albums like `BULLY [V1]` that introduced AI filter on top of original vocals (most of them are unlistenable due AI audio artefacts, like shown in `LOSING YOUR MIND [V1]` on `BULLY`)) |
| UR | Unreleased (track is not on streaming platforms (like AM, Spotify, Tidal), basically leaked or remix) |
| CC | Listening Party / Concert (sometimes artists play their unreleased music to tease or other) |
| SL | Studio Leak (recording or digital snippet) |
| LD | Leading track _(track is gonna be shown in main tracklist)_ |

## Tip to how to add/edit tag/s to audio metadata
- **Use Kid3 for editing metadata**
- **Use fixed tag `LVP_YZYWORKS_TAGS`**
- **Multiple LVP tags is supported by splitting each one by comma (`, `, example: `LL, SL`)**
