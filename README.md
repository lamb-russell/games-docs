# games-docs

Public documentation and the App Store-required privacy/support pages for the
family's iOS games. Served with GitHub Pages.

Game source code lives in separate private repos — only documentation belongs
here.

## Layout

```
index.html            landing page linking every game
<game>/support.html   how to play + FAQ (Apple's required Support URL)
<game>/privacy.html   privacy policy      (Apple's required Privacy Policy URL)
.nojekyll             serve files as-is, no Jekyll processing
```

## Adding a new game

1. `mkdir <game>` and copy another game's `privacy.html` / `support.html` as a
   starting point — the privacy policy is identical for every app that
   collects nothing.
2. Update the game name, the how-to-play section, and the date.
3. Add a card for it in `index.html`.
4. Use the resulting URLs in App Store Connect:
   `https://lamb-russell.github.io/games-docs/<game>/privacy.html`

## What not to put here

This repo is public. Keep out:

- Game source, art, and audio assets
- Family recordings, photos, or the kids' names
- Anything from an App Store Connect account (keys, certificates, team info)
