# Trader Joe's route builder

Sorts a grocery list into walking order for the Long Island City Trader Joe's (store 565), so you pick things up in one pass from the entrance to the registers.

## Use

Needs Node 18 or later. No dependencies.

```
node sort.js list.txt               # sorted list, original wording
pbpaste | node sort.js              # same, from the macOS clipboard
node sort.js --sections list.txt    # grouped under section names
```

The list is one item per line. Bullets, amounts like `x 2` and notes in brackets are fine:

```
- eggs
- frozen pizza
- bananas x 6
- olive oil (the big one)
```

Lines the store data has no shelf for are printed last.

From other code:

```js
const { sortList } = require("./sort.js");
const { lines } = sortList("eggs\nfrozen pizza\nbananas");
```

## How it works

1. **Match each line to a store section.** Amounts and bracketed notes are dropped, and the remaining words are scored against product names and section names. Close candidates vote, so a generic word like "yogurt" lands where most yogurt is.
2. **Order the sections.** The floor plan becomes a grid of walkable cells. Walking distances between sections are measured on it, around the fixtures, and the shortest order from the entrance to the registers is chosen: exact for up to 15 sections, a close approximation beyond that.
3. **Print the lines in that order.** A line that names two things goes at whichever of its sections comes first.

## Files

| File | What it is |
|---|---|
| `sort.js` | Command-line entry point and `sortList()` |
| `core.js` | Matching and routing |
| `items.json` | Products and the section each one is in |
| `store.json` | Floor plan: walls, fixtures, entrance, registers |
| `build_data.py` | Rebuilds the two data files from a download of the source site |
| `test.js` | Prints how a list file is matched and routed |

## Data

Shelf locations come from [ilovetraderjoes.com](https://ilovetraderjoes.com/), an unofficial fan map built from walkthrough recordings of this one store. About half the products have a filmed position; many of the rest are placed by product category, and some kinds (coffee, tea, paper goods) are not on the map at all. Products move, so treat the order as a strong hint.

To refresh the data, save the site's `index.html` and `finder.json` into a folder and run:

```
python3 build_data.py <that folder>
```

This project has no affiliation with Trader Joe's.
