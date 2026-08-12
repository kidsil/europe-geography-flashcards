# Europe Geography Flashcards

Interactive flashcard app for learning the 44 countries of Europe and their capital cities.

### ▶ [Play it live](https://kidsil.github.io/europe-geography-flashcards/)

No install, no signup. It runs entirely in the browser.

## What it covers

All 44 countries, grouped into five regions: Western, Northern, Southern, Central, and Eastern Europe. Each country also carries a famous landmark (Eiffel Tower, Blue Lagoon, Atomium) to anchor the memory.

## Game modes

| Mode | What you do |
|---|---|
| **Flashcards** | Flip a card to reveal the capital, at your own pace |
| **Quiz** | Multiple choice, with a running streak counter |
| **Match** | Pair each country with its capital against the clock |
| **Type It** | Type the answer from memory, with no options to pick from |
| **Map** | Click the right country on an interactive map of Europe: *Find the Country* or *Name the Capital* |

## Progress tracking

Sessions are saved to `localStorage`, so progress survives a page reload and nothing leaves your machine. The stats bar tracks:

- **Best score** across all sessions
- **Session history** of your recent runs
- **Weak spots**: the countries you keep missing, shown in a "Review these" list

## Running locally

It's a single self-contained `index.html` with no build step and no dependencies.

```bash
git clone https://github.com/kidsil/europe-geography-flashcards.git
cd europe-geography-flashcards
xdg-open index.html   # or just drag the file into a browser
```

## Sibling project

[canada-geography-flashcards](https://github.com/kidsil/canada-geography-flashcards) runs the same engine over Canada's provinces and territories. [Play it live](https://kidsil.github.io/canada-geography-flashcards/).

## Credits

The embedded Europe map is adapted from [Blank map of Europe (with disputed regions)](https://commons.wikimedia.org/wiki/File:Blank_map_of_Europe_(with_disputed_regions).svg) on Wikimedia Commons, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Country paths are identified by ISO 3166-1 alpha-2 codes.

## License

Code: MIT. Embedded SVG map: CC BY-SA 3.0 (see Credits).
