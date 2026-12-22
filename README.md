# MTG Game Tracker website

The download page for MTG Game Tracker, a phone app for tracking life, poison, commander damage and commander tax in Magic games.

It's plain HTML and CSS, with no framework and no build step. Every path is relative, so it works at a GitHub Pages project URL such as `https://<user>.github.io/MTGGameTracker-website/`.

Unofficial fan-made tool. Not affiliated with or endorsed by Wizards of the Coast.

## Files

| Path | What it is |
|---|---|
| `index.html` | The page |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms of use |
| `styles.css` | All styles |
| `.editorconfig`, `.prettierrc.json` | Editor and formatter settings |
| `images/` | Favicon, and later the screenshots and QR codes |

## Preview locally

```sh
python -m http.server 8000
```

Then open http://localhost:8000.

## Formatting

Layout is set by [Prettier](https://prettier.io), with the same settings as the app
(`.prettierrc.json`, plus indents and line endings from `.editorconfig`). There's no
`package.json`, so run it with `npx` (needs Node.js):

```sh
npx prettier@3.10.3 --write .
```

## Filling in the placeholders

Every placeholder is marked with a `<!-- PLACEHOLDER: ... -->` comment in the HTML files, and the comment shows the code that replaces it. To list them all:

```sh
grep -n "PLACEHOLDER" *.html
```

- **Store links:** replace each `<span class="store-btn is-placeholder">` with an `<a class="store-btn" href="...">`.
- **QR codes:** save them as `images/qr-app-store.png` and `images/qr-google-play.png`. Each one should be square and high-contrast (black on white) with a white quiet-zone border. Before publishing, decode each image and check that it opens the right store URL. Each code is used twice on the page: small in the hero and large in the download section.
- **Screenshots:** save them in `images/` (for example `screen-game.png`) and replace each placeholder div with the `<img>` from its comment, including descriptive `alt` text.
- **Contact email:** `support@11thGuild.com` is in the footer of all three pages and in the Contact section of `privacy.html` and `terms.html`. Make sure it receives mail before publishing: people need it to ask for their account to be deleted.
- **Publication date:** this branch's `privacy.html` and `terms.html` cover the Statistics subscription. Publish them when subscriptions are turned on, not before, and fill in the date at the top of both.
- **Business name:** once the LLC exists, replace "Leif Hogue" in the footers and in the first paragraph of `privacy.html` and `terms.html`, and update their dates.

If the app ends up on only one store, delete the other store's QR card in the hero and the download section, along with its store button.

## Style

- Colors: ice blue `#dff1f7`, dark ink `#06222e`, hot pink `#ff2e7e`, white. Text on pink is always dark ink.
- Fonts: Space Grotesk for headings, Inter for body text (Google Fonts).
- No Magic: The Gathering logos, card art or mana symbols.
