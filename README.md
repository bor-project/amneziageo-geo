# amneziageo-geo

Geo lists of AmneziaGeo that close gaps in the public ones.

## Use

Add a geo source of kind `geoip` with the address

```
https://raw.githubusercontent.com/bor-project/amneziageo-geo/release/geoip.dat
```

and a geo source of kind `geosite` with the address

```
https://raw.githubusercontent.com/bor-project/amneziageo-geo/release/geosite.dat
```

Mirrors: `https://cdn.jsdelivr.net/gh/bor-project/amneziageo-geo@release/geoip.dat` and
`https://cdn.jsdelivr.net/gh/bor-project/amneziageo-geo@release/geosite.dat`

## Keys

| Key | Holds |
|---|---|
| `geoip:ag-youtube` | YouTube for clients that route by address: Google front ends and the video caches of our servers |
| `geoip:ag-tiktok` | TikTok for clients that route by address: the networks its names answer with from our servers and from Russia |
| `geosite:ag-tiktok` | Names of TikTok hosts (API, images, video, live) for a template to resolve |
| `geoip:ag-discord-voice` | Discord voice for clients that route by address: the address space Discord holds itself, where the voice servers of its sites stand |
| `geoip:ag-google` | Google service networks and all networks from `geoip:ag-youtube` |
| `geosite:ag-google` | Exact Chrome Variations and Gemini in Chrome hostnames |

Every key starts with `ag-`, so it never replaces a key of another source.

After refreshing the project's geo sources, add `geoip:ag-google` to a Google routing rule.
The panel combines IP ranges and names that share a key. For an existing Gemini-only rule,
replace `geosite:ag-google-gemini` with the exact hostnames in `src/site/ag-google.txt`.

The Google service ranges are an address-space difference of [`goog.json`][goog] and
[`cloud.json`][cloud]. The build adds the ranges from `ag-youtube` to that result.

## Lists

One file per key, named after the key: `src/ip/ag-youtube.txt` is `geoip:ag-youtube`, `src/site/ag-tiktok.txt` is
`geosite:ag-tiktok`. `#` starts a comment.

- `src/ip`: a line holds one global network. `include:ag-key` adds another IP list.
- `src/site`: a line holds one name, asked as it is; `domain:` before a name takes its subdomains too.

A push to `master` builds `geoip.dat` and `geosite.dat` and publishes them with their `.sha256sum` files to the
`release` branch. Build by hand: `python3 tools/build.py src out`.

`src/ip/ag-discord-voice.txt` is written by `python3 tools/discord_voice.py`, which asks the RIPE database for the
networks registered under the maintainer of Discord; `python3 tools/test_discord_voice.py` checks the collector
without the network.

The names of `geosite:ag-tiktok` come in part from [rekryt/iplist](https://github.com/rekryt/iplist) under the MIT
License, see `NOTICE.md`.

[goog]: https://www.gstatic.com/ipranges/goog.json
[cloud]: https://www.gstatic.com/ipranges/cloud.json
