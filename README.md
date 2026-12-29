<!-- How the Trailer Made Games site is put together and how to change its games. -->
# trailermadegames.com

The Trailer Made Games website: plain HTML and CSS with no build step, hosted on GitHub Pages.

## Change a game

Each game appears twice in `index.html`: a plank in `.signpost` and an `<article class="card">` in `.cards`. The plank's `href` must match the card's `id`.

To add a game, copy these two pieces and change the id, name, picture, alt text, and pitch.

The plank goes in `.signpost`:

```html
<a href="#game-id">Game name</a>
```

The card goes in `.cards`:

```html
<article class="card" id="game-id">
  <div class="card-art"><img src="images/game-picture.webp" alt="What the picture shows." width="1100" height="619"></div>
  <div class="card-body">
    <h3>Game name</h3>
    <p>One or two sentences about the game.</p>
    <a class="button red" href="https://...">Button text</a>
  </div>
</article>
```

Put the picture in `images/`, about 1100 pixels wide. Leave the button out until there is somewhere to send people.

A game that is announced before it has a picture uses `<article class="card soon">`: the string lights, the name, and one short line. When it has a picture and a pitch, replace that card with the one above and keep its `id`.

To remove a game, delete its plank and its card. The cards rearrange themselves for two to five games. The meta description and the About text also name the studio's games, so check them after any change.

## Game pages

Digsaster has its own page in `digsaster/index.html`, opened by the button on its card. Its pictures are `images/digsaster-*`, and its styles are the `.dig` rules in `styles.css`. The page is listed in `sitemap.xml`.
