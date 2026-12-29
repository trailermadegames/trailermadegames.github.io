<!-- How the Trailer Made Games site is put together and how to change its games. -->
# trailermadegames.com

The Trailer Made Games website: plain HTML and CSS with no build step, hosted on GitHub Pages.

## Change a game

Each game appears twice in `index.html`: a plank in `.signpost` and an `<article class="card">` in `.cards`. The plank's `href` must match the card's `id`.

To replace a placeholder:

1. Rename the plank and the card's `id`, title, and pitch.
2. Put the game's picture in `images/` (about 1100 pixels wide) and point the card's `<img>` at it, with alt text.
3. Remove `camper camper-2` (or 3, 4, 5) from the card's art so the picture fills it.
4. Add a button when there is somewhere to send people: `<a class="button red" href="...">Watch on YouTube</a>`.

To remove a game, delete its plank and its card. The cards rearrange themselves for two to five games.
