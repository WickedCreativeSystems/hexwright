# Hexwright

Hex-crawl maps for tabletop games, drawn from a seed right in your Obsidian notes: terrain, rivers, roads and towns on a numbered hex grid, with something in every hex and a party that travels across it one day at a time.

![A Hexwright region with rivers, roads and towns, the party's town picked and its card below](docs/demo.png)

**Try it in your browser first:** [bulkhead.bananafest-destiny.com/hex-crawl-generator](https://bulkhead.bananafest-destiny.com/hex-crawl-generator/) runs the real plugin code, fog and travel included.

Put a `hexwright` block in a note and you get a region of plains, forest, hills, mountains, swamp and sea, with rivers running down to the coast, roads between the towns, and every hex numbered the old way (0101 is the top-left). The same seed always draws the same region, so a map in your campaign notes never changes under you.

Every hex is keyed. Click one to see what's there: a town or a village with a name, a ruined tower or barrow, a lair, a landmark, a resource worth money, or just the country itself with a line about it. Many hexes carry a rumour that points at another hex by number and days of travel, so the map hands your players their next lead. **Open its note** writes a note for that hex beside your map note, ready for your own writing.

Hexwright is free.

## Install

From Obsidian: open Settings → Community plugins. A new vault starts in Restricted mode, with no Browse button: press **Exit Restricted mode** (not **Turn on and reload**, which turns Restricted mode back on). Then press **Browse**, search "Hexwright", press **Install**, then **Enable**.

By hand: download `main.js`, `manifest.json` and `styles.css` from [the latest release](https://github.com/WickedCreativeSystems/hexwright/releases/latest) into `<your vault>/.obsidian/plugins/hexwright/`. Make the `plugins` and `hexwright` folders if they aren't there. `.obsidian` is a hidden folder, so turn on hidden files in your file manager to see it. Then open Settings → Community plugins, press **Exit Restricted mode** if it shows, press the reload button (the circular-arrow icon) next to Installed plugins, and switch Hexwright on.

Hexwright needs Obsidian 1.13.0 or later and works on desktop and mobile.

## Use

Open the command palette and run **Insert a hex crawl**. It puts a `hexwright` block with a new seed where your cursor is, and the map is drawn under it in reading view and live preview. Or type a block yourself:

````
```hexwright
seed: saltmarch
size: medium
terrain: mixed
fog: off
```
````

| Key | What it does |
| --- | --- |
| `seed` | Any word or number. The same seed draws the same map. |
| `size` | `small` (8 × 6), `medium` (12 × 10), `large` (20 × 16), or your own, like `16x12` (4 to 40 each way). |
| `terrain` | The lean of the country: `mixed`, `forest`, `steppe`, `mountains`, `swamp` or `coast`. |
| `start` | The party's first hex, like `0607`. Leave it out and the party starts in the town nearest the middle. If the map has no town, or the hex isn't on the map, it starts in the first land hex, reading left to right from the top row. |
| `fog` | `on` hides every hex the party hasn't seen. `off` (the default) shows the whole map. |
| `rations` | Days of food the party carries, like `rations: 14`. Leave it out and food isn't counted (see below). |
| `encounters` | A note with your own encounter list, like `[[Wild encounters]]` (see below). |
| `at` | Where the party is now, like `at: 0607`. Hexwright writes it after every move; edit it to move the party. If it names a sea hex or a hex that isn't on the map, the party goes back to its start. |
| `day` | Days the party has travelled, like `day: 4`. |
| `visited` | The hexes the party has been in, separated by spaces, like `visited: 0607 0608 0708`. With fog on, these are the hexes whose surroundings you can see. |

Lines starting with `#` are ignored, so you can leave yourself notes in the block.

On a phone or in a narrow pane, a big map keeps its hexes big enough to tap and scrolls sideways instead, starting with the party in the middle.

## Travel

![The same region under fog, after a day's travel into the swamp, with the day written under the map](docs/travel.png)

Click a hex next to the party and its card offers **Travel here**. Each move is one hex:

- Plains, forest and hills take a day; swamp and mountains take two, unless a road runs through both hexes.
- Off the road and away from the river, woods and swamp can get the party lost (2 in 6), hills and mountains less often (1 in 6). Lost, it comes out in a different hex next to where it started.
- Every move rolls the weather and a chance of meeting something, more often in forest, swamp and mountains.

**Rest a day here**, under the map, spends a day where the party is: the weather turns, something may come by in the night (half as often as on the road), and with food tracked the party eats a day's rations and forages where it stands. It writes a line like `- Day 4: Rested in 0607 (forest, river). Drizzle. Foraged a day's food. Food left: 3 days.`

![The map in a town, with Rest a day here and Buy food here under it and a day log: bought a week of food, then two days resting](docs/camp.png)

The day is written into your note as a list line under the map, like `- Days 1–2: 0909 to 0808 (swamp). Wind from the west. On the way: a bog that takes a pack animal. Found Clear Spring (resource).` The party's hex, the day count and the hexes it has been in are kept in the block as `at:`, `day:` and `visited:` lines, so the note is the save. Edit or delete those lines to move the party or start over.

With `fog: on`, the party sees the hexes around every hex it has been in, and two hexes out from hills and mountains. **Show the whole map** under the map lifts the fog for you only; it isn't saved.

The rolls come from the seed and the day, so the same move from the same place on the same day rolls the same.

### Food

Add `rations: 14` to the block and the party eats a day's food for every day of travel. Each day it may forage a day's food back: 2 in 6 in forest, 1 in 6 on plains, hills and swamp, and none in the mountains. A river in the hex adds 1 in 6 to those odds, so forest by a river is 3 in 6 and mountains by a river are 1 in 6. A move rolls once for each day it takes, in the hex the party moves into. The day line says what's left, like `Foraged a day's food. Food left: 9 days.`, and says when the food runs out. The count is kept in the block as the `rations:` line, and in a town or village **Buy food here** adds to it: a week in a town, three days in a village, with no day spent (the price is up to your game). Edit the line by hand for anything else. Food has its own rolls, so turning it on doesn't change the weather, the way or what the party meets.

![A day log where the food runs out: "Foraged a day's food. No food left." then "Out of food, and hungry."](docs/rations.png)

### Your own encounters

Add `encounters: [[Wild encounters]]` to the block and the party meets things from that note instead of Hexwright's list. Every list item in the note is one encounter. Items under a heading that names a terrain (`## Forest`, `## Swamp`, `## Hills`, `## Mountains`, `## Plains`; woods, marsh and the like work too) come up only there; every other item comes up anywhere that has no list of its own.

```markdown
# Wild encounters
- a pedlar who sells maps that are nearly right
- the baron's tax collectors
## Forest
- a green knight at a ford
```

How often something turns up stays the same. If the note can't be found, the map says so and travel uses Hexwright's own list.

## Hex notes and Mapsmith

**Open its note** writes `<seed> <hex>.md` next to the note that holds the map, with the hex's name, what's there and its rumour, and a Notes heading for you. Towns, villages and ruins also get a `mapsmith` block with a seed of their own, so with the free [Mapsmith](https://github.com/WickedCreativeSystems/mapsmith) plugin installed, the town's streets or the ruin's dungeon are drawn right there. Without Mapsmith the block just shows as text. [Mapsmith Pro](https://bulkhead.bananafest-destiny.com/go/pro/hexwright), $6 once, saves that town or dungeon for Foundry, Atlas VTT or Roll20 with its walls and doors (walls in Roll20 need a paid Roll20 plan).

## Save as picture

**Save as picture** writes the map as it's shown (with the fog, if it's on) as a PNG next to your note. Hexes are flat-topped, 100 pixels from flat side to flat side, and the grid starts at the top-left corner of the picture, so a virtual tabletop's hex grid can be laid over it.

- **Foundry VTT:** pick one of the **Hexagonal Columns** grid types (Foundry's flat-topped ones) and line it up with the Grid Alignment Tool, the angled ruler next to Grid Type.
- **Owlbear Rodeo:** pick **Hex Horizontal** (Owlbear's flat-topped grid, point to the right) and set the columns to the map's width in hexes, which the save notice tells you.

## The party's map on the players' phones

With [DM Screen](https://github.com/WickedCreativeSystems/dm-screen) installed, the map gets a **Show the party's map to players** button. It puts the map on your players' phones through DM Screen's shared table: only the hexes the party has seen (even with `fog: off` on your screen), the party's hex marked, and the day. After each move, rest or purchase the new map goes to their phones by itself, so they watch the region open up as they travel. If you show them something else, Hexwright stops sending until you press the button again.

![The party's map on a player's phone](docs/party-phone.png)

**DM Screen is paid.** It costs $12 once [on itch.io](https://bulkhead.bananafest-destiny.com/go/dm-screen/hexwright). Without a key a shared table is a free trial that closes after an hour. Hexwright itself is free and needs no key.

## Privacy

Hexwright on its own works offline. It reads and writes only the note the map is in and the hex notes and pictures you ask it for, and sends nothing anywhere. The one exception is the button above: when you press it, Hexwright hands a picture of the party's map (only the hexes they've seen) and the day line to DM Screen, which uploads it to its server so the players' phones can show it. DM Screen's README says what that server keeps and for how long. Without DM Screen installed the button doesn't appear.

## License

MIT

## All four paid tools for $20

[The Tabletop Toolkit](https://bulkhead.bananafest-destiny.com/go/bundle/hexwright) on itch has DM Screen, Mapsmith Pro, Solo Oracle Pro and Bulkhead (a starship deck-plan maker). Bought one by one they cost $36. Together they are $20 until 1 January.
