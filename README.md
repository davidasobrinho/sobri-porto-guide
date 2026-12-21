# City guide

**Our city through our own eyes: a map and our own reviews for the guests of our guest house in Porto.** Live at https://guide.sobri.pt/

<img src="docs/guide.png" alt="The guide in light and dark: a list of places with photos and walking times">

## The problem

We sent guests a Word document before each stay. On the street it didn't help: no map, no distances, and hard to keep current.

## What it does

- A map and a list, sorted by walking distance from the house.
- Our own photos and one line on why we like each place.
- Neighbourhoods, services like parking and luggage lockers, and light and dark.

## Result

A practical tool for guests on the go, which grows every year. The product needed no AI, just good content and a fast page. AI works behind it: places live in one file, so I update the guide by asking Claude Code.

## How it's built

| | |
|---|---|
| App | One static page, no framework |
| Map | Leaflet with OpenStreetMap |
| Content | `site/data/places.json`, separate from the code |
| Hosting | Cloudflare. Every push to `main` goes live |

## Run it

```bash
npx -y http-server@14.1.1 site -p 8765 -c-1
```

Then open http://localhost:8765. To add places: [docs/how-to-edit.md](docs/how-to-edit.md).

## Next

More places, and what's on this week at the places in the guide.
