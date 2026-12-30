# D&D Adventures

[Open the adventure catalogue](https://madfolio.github.io/dnd/)

A collection of original homebrew tabletop adventures, one-shots and campaign resources.

## Published adventures

| Adventure | Style | Players | Level | Duration |
| --- | --- | --- | --- | --- |
| [The Hollow Bell](https://madfolio.github.io/the-hollow-bell/) | Folk horror | 3–6 | 3 | One evening |
| [Gold for the Grave](https://madfolio.github.io/gold-for-the-grave/) | Undead pirate raid · timed action | 3–6 | 4 | 2-hour mission |

[The Hollow Bell repository](https://github.com/madfolio/the-hollow-bell) — full adventure sources and DM material; contains spoilers.

[Gold for the Grave repository](https://github.com/madfolio/gold-for-the-grave) — full adventure sources, printable character sheets, and DM materials; contains spoilers.

## How to add another adventure

1. Create its own repository under `madfolio`. Keep player-facing and Dungeon Master materials clearly separated.
2. Publish its own spoiler-free GitHub Pages landing page with player briefing, character sheets (where applicable) and labelled DM resources.
3. Add an adventure entry to this README and copy the existing `li.adventure` card in `index.html`, updating its title, artwork, spoiler-free description, genre, level, recommended party size, estimated runtime and links. Use the `featured` class on at most one card.
4. Add a DM resource link to the Behind the Screen section if applicable. Link back to this hub from the new adventure's site.
5. Confirm that the artwork and links load, check the mobile layout and let GitHub Pages deploy from `main` at the root.

The hub is static HTML and CSS with no application dependencies. Artwork is served from the independent adventure sites. Publishing an adventure repository makes its DM files accessible; the site labels spoilers but does not restrict access.

## Structure

- `index.html` — public adventure catalogue
- `.nojekyll` — static publishing configuration
- `README.md` — catalogue and maintenance instructions

No new licence is specified here; original creative materials retain their applicable rights.
