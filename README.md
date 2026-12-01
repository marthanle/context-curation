# postcards from places i love

An interactive postcard collection made from my own trip photos and notes, with AI doing the writing and me doing the curating.

**Live site:** https://travelpostcard-77f44.web.app
(also on GitHub Pages: https://marthanle.github.io/context-curation/)

![the postcard site](readme/home.jpg)

---

## What it is

Every photo from a trip becomes a postcard. You pick a trip, flip through each city's postcards in a carousel, and click one to turn it over and read a handwritten note about that moment. Right now it has 8 trips and 78 postcards: Banff, Switzerland, Cancun, France (Chamonix, Annecy, Paris), Japan, Los Angeles, New York, and Utah.

You can also:

- **Filter by continent** (asia, europe, north america)
- **Explore a map** at the bottom with a pin for every trip. Tap a pin to jump to that trip.
- **Send a postcard.** Write your own "dear...", note, and "love..." on the back, then share a link that opens that exact card with your note, or download it as a 6x4 image of the front and back.

| The back of a postcard | Sending one |
|---|---|
| ![postcard back](readme/back.jpg) | ![send a postcard](readme/send.jpg) |

![the map](readme/map.jpg)

## Why I built it

I travel a lot, and my photos just sit in my camera roll. I wanted something more personal than an album, where each photo feels like a small memory you can hold and pass along. Postcards felt right because they're small, a little nostalgic, and each one is about a single moment.

It's also the natural place this course was heading. The whole semester was about curating context so AI stops being generic and starts sounding like *you*. A postcard is the perfect test of that. Gemini can't write a note about my afternoon in Annecy unless it knows what I actually did there.

It also had to look like me: soft, minimal, editorial, a cream and sage palette, lots of empty space, and a pink wax seal with my initials.

## How it works

```
my trip folders                        the AI                           the site
-----------------                      ------                           --------
photos + notes.md        LLaVA (runs on my laptop)
+ itinerary       --->   describes every photo      --->  context file
+ style guide                                               |
                                                            v
                         Gemini, through the Level 1  --->  postcards.json  --->  build_site.py  --->  live site
                         context stuffing script            (my content)          (checks it)          (Firebase)
                         writes a note for each photo
```

1. **I gather the content.** One folder per trip, one folder per city, with my photos and a `notes.md` about what we did, what we ate, and favorite moments.
2. **`make_web_photos.py`** shrinks the photos for the web and strips hidden GPS location data before anything goes public.
3. **`update_context.py`** has LLaVA describe each photo locally, so my actual photos never get sent to a cloud model. It remembers photos it already described, so adding a trip takes minutes instead of half an hour.
4. **`write_postcards.py`** uses the class's Level 1 context stuffing script to send Gemini everything (my notes, itineraries, style guide, and photo descriptions) plus a short brief. Gemini answers with the postcard content as JSON: a note per photo, plus a caption, coordinates, and stamp for each new city. It only writes for photos that don't have a postcard yet, so it never touches what's already there.
5. **`build_site.py`** checks every photo exists (with exact capital letters, since the live site cares about `.JPG` vs `.jpg`) and writes the data file the page reads.
6. **`docs/index.html`** is a fixed template that draws everything from that data: the carousel, the flip, the stamps and postmarks, the filter, the map, and the send feature.
7. **Firebase Hosting** serves the `docs` folder.

### The three AI tools and what each one does

| Tool | Job |
|---|---|
| **LLaVA** (local, through Ollama) | Looks at each photo and describes it. Keeps my photos private. |
| **Gemini Flash-Lite** | Writes every postcard note from my curated context. |
| **Claude** | Helped me write the briefs, debug, build the helper scripts, and design the fixed template and the wax seal. |

## Adding a trip

```
mkdir -p postcards/trips/utah-2026/01-utah        # then add photos + notes.md
python make_web_photos.py
python update_context.py
python write_postcards.py
open docs/index.html                               # check it, edit any note in postcards/postcards.json
firebase deploy --only hosting
```

To pick which photo a city opens on: `python reorder.py utah-2026/01-utah=3`

## How the semester built up to this

This repo started as the class's ContextCuration starter and grew week by week.

**Context curation (Levels 1 and 2).** I compared a local small model (Phi-4 Mini) against Gemini, with and without a vector database. With only a few short notes, plain context stuffing worked as well as a VectorDB, and the model choice mattered more than the retrieval method. Gemini connected ideas across files; Phi-4 Mini summarized each one. [comparison.md](comparison.md)

**Graph, hybrid, and MCP (Levels 3 to 5).** I expanded my notes so they referenced each other and tested a knowledge graph, hybrid retrieval, and Claude connected through an MCP server. The VectorDB alone only saw 3 of my 8 notes. The graph found connections across files but dropped nuance, like a disagreement between two weeks. Hybrid gave longer answers but got citations wrong. Claude through MCP was the best by far, because it could search, notice a gap, and search again. [comparison-week7.md](comparison-week7.md)

**AI-assisted art.** I started with a p5.js matcha poster, stuffing in my style guide and a list of things I never want. The difference between the plain prompt and the one with my taste was huge, and the "dislikes" file helped the most. I liked the idea but wanted something more personal, so I moved to postcards.

**The postcard site.** At first, Gemini wrote the entire webpage from a long design brief on every run. It worked, but it was fragile (more on that below), so for the final version I split it: a fixed template for the design, and Gemini writes only the content.

Screenshots from each stage are in [screenshots/](screenshots/), and the detailed process notes are in [build-notes.md](build-notes.md).

## Successes

- **It actually sounds like me.** The notes come from my own trip notes, so they mention real things like canoeing at Moraine Lake or eating uni in Japan.
- **Adding a trip is now a few commands**, and it can't break the design.
- **Privacy held up.** Photos are described locally, GPS data is stripped, itineraries are cut down to just the relevant pages, and the brief tells Gemini never to include names, bookings, or anything about school.
- **People can use it**, not just look at it. Sending a postcard turns a gallery into something you can share.
- **It works on phones**, with swiping, tap-to-flip, and the share sheet.

## Failures and what I learned

**When AI regenerates everything, anything you don't lock down is up for grabs.** When Gemini rebuilt the whole page each time, fixing one thing kept breaking another. The cards turned into squares, the photos came out tinted green because I'd asked for a "risograph look," and captions read "banff, banff." I kept adding rules to the brief until it was the biggest file in the project. The real fix was changing the architecture: Gemini only writes content now, and the design never changes unless I change it.

**Being specific beats being descriptive.** "Risograph look" got me green photos. "aspect-ratio: 3 / 2" got me exactly a postcard. A good and bad example ("we got soft serve in the snow and it was so worth it" vs "savoring delicious ice cream cones in a cozy casual setting") fixed the notes better than any adjective.

**AI will confidently make things up.** Gemini invented photo filenames, added folders to paths that didn't exist, and once named a variable differently than I asked, which crashed the page and made every photo disappear. I learned to read the browser console and to build small checks, which is now what `build_site.py` does.

**Not everything should be AI.** Gemini kept drawing its own dark red circle instead of my seal, so the seal became a fixed file. Photo order, the map, and the layout are plain code because they need to be exactly the same every time. The AI is best at the part that should feel personal: the writing.

**Even helper scripts can be wrong.** An early script I used to reorder photos moved the photos but left their notes behind, so Lake Louise said "we went rafting." I only caught it by looking at the postcards closely. I fixed the data, and the new `reorder.py` keeps each note attached to its photo.

**Slow steps add up.** LLaVA was re-describing every photo from every trip each time I added one, which took over 20 minutes. Caching the descriptions brought it down to a few minutes.

**Cloud models are flaky.** Gemini Flash kept failing with 503 and 504 errors, so I switched to Flash-Lite.

## What's in the repo

| Path | What it is |
|---|---|
| `docs/` | The live site: the template, the data file, the map outline, and web-sized photos |
| `postcards/postcards.json` | Every postcard's note, caption, and location. Edit this to change a note. |
| `postcards/trips/` | My notes and itineraries per trip (original photos and PDFs stay off GitHub) |
| `postcards/style/` | My style guide and dislikes |
| `write_postcards.py` | Gemini writes postcards for new photos |
| `update_context.py` | LLaVA describes new photos, reusing ones it already did |
| `build_site.py` | Checks the data and builds the site |
| `make_web_photos.py`, `reorder.py` | Photo prep and first-photo order |
| `level1_raw_context.py` to `level6_auto_update.py` | The class's context curation levels I worked through |
| `comparison.md`, `comparison-week7.md`, `build-notes.md` | My write-ups from each stage |
| `postcards_brief.md`, `extract_html.py`, `add_seal.py`, `check_photos.py` | The older "Gemini writes the whole page" pipeline, kept for history |

## What's next

- A **passport page** where each trip stamps a page, with countries and continents counted up
- An **"ask my travels"** search that uses the VectorDB and MCP work from class to find postcards by topic, like "best food" or "lakes"
- Printing a few real postcards from the site

## Credits

Built on the class ContextCuration starter. Map shapes from Natural Earth through the world-atlas package. Fonts are Cormorant Garamond and Caveat from Google Fonts. Photos and notes are my own.
