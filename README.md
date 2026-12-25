# Vinodham Telugu TV

A curated, metadata-first Telugu television channel catalogue for the **Vinodham** app.

This repository organises channel metadata by language and category. It does not host or re-broadcast television streams.

## Goals

- Build a broad, well-organised Telugu channel directory.
- Separate news, entertainment, movies, music, devotional, kids and sports channels.
- Keep channel metadata independent of any particular IPTV player or app.
- Track provenance, verification status and rights information for every entry.
- Make the catalogue easy for the Vinodham app to consume as JSON.

## Repository layout

```text
.
├── README.md
├── categories.json
├── CONTRIBUTING.md
├── channels/
│   ├── te.json
│   └── README.md
└── schema/
    └── channel.schema.json
```

## Language codes

| Language | Code | File |
|---|---|---|
| Telugu | `te` | `channels/te.json` |
| Hindi | `hi` | `channels/hi.json` (planned) |
| English | `en` | `channels/en.json` (planned) |
| Tamil | `ta` | `channels/ta.json` (planned) |
| Kannada | `kn` | `channels/kn.json` (planned) |
| Malayalam | `ml` | `channels/ml.json` (planned) |

## Channel record format

Each record follows [schema/channel.schema.json](schema/channel.schema.json). Include the channel name, language, category, country, source/provenance and verification status. A stream URL is optional and must only be included when its use and redistribution are authorised.

## Data quality

- A channel directory listing is not proof that a stream works.
- Do not add guessed, privately scraped, or unauthorised paid-channel URLs.
- Mark entries as `unverified` until checked against a reliable source.
- Re-check availability and metadata periodically.
- Keep channel names and categories consistent; use stable IDs.

## Current Telugu catalogue

The Telugu dataset currently contains **132 channel records**. Of these, 44 records have matching entries in the Tata Play and/or Airtel Digital TV channel listings. Seven records also include an official broadcaster or authorised-platform watch page. These figures describe metadata references, not verified direct stream endpoints. See [SOURCE_AUDIT.md](SOURCE_AUDIT.md) for the source notes.

## Categories

See [categories.json](categories.json) for the controlled category list.

## Disclaimer

This project is a metadata catalogue for channels and sources that are publicly listed or contributed with permission. It does not provide subscriptions, bypass access controls, or endorse unauthorised redistribution. Contributors are responsible for ensuring they have the right to submit any stream URL or logo.
