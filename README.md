# OBX House Hunt

A family house-hunting map for the Outer Banks. Anyone can open it and look. Saving homes, notes and photos needs the family link, opened once on each phone. Email addresses and settings live elsewhere.

**Maintainers:** the full guide (how the refresh, emails and health checks work, the secrets, renewing keys and troubleshooting) is in the README of the private **obxhunt/obxhunt-data** repository.

## What's here

| Path | What it is |
|---|---|
| `index.html` | The site |
| `data/listings.js` | The listings the site shows, updated automatically several times a day |
| `data/family.json`, `photos/` | A copy of the family's lists, notes and photos, updated after each change |
| `data/listings.enc.js` | An encrypted copy of the listings, read by the email workflows |
| `data/key.enc.js` | Locked keys that the family link opens, for saving |
| `data/audit.json` | A rotating daily sample (~50 listings, public MLS facts only) used for a daily accuracy check |
| `tools/` | Scripts for the email workflows |
| `.github/workflows/` | Listing alerts, Weekly Top Picks email, Health alert |

## Credits

Listings: Outer Banks MLS via Coldwell Banker; listing photos courtesy of the listing brokers. Maps: Esri (World Imagery, World Street Map, Ocean and Light Gray Canvas basemaps). Map library: Leaflet.
