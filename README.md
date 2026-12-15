# Sleigh Sounds

The computer version of Sleigh Sounds, the Christmas Eve sounds game: listen for rhymes,
beats and sounds, and send the right present down the chimney. It's the same game as the
Android tablet app, built as a web page that can be installed like an app and played offline.

**Play it:** https://amdelaney95-ux.github.io/Sleigh-Sounds/

It's set up the same way as Witchy Words: hosted on GitHub Pages, with `index.html` at the top
of the repo. That `index.html` isn't written by hand. It's built from the game's project folder
(`sleight-sounds`), and it has the whole game inside it: code, pictures and every recording.

---

## Install it on the computer

Open the site in **Chrome** or **Edge** and click the install icon at the right end of the
address bar (or the browser menu → *Install Sleigh Sounds* / *Apps → Install this site as an
app*). It gets its own window and a Start menu and taskbar icon, and works without internet
once it's been opened online once.

A big screen helps: the game scales to fill the window, and **F11** makes it full screen.

## Updating it

After the game changes (in the `sleight-sounds` folder), double-click **`build-pwa.bat`** in
**that** folder. The first time, it downloads this repo into a `Sleigh Sounds PWA` folder next to
the project. Each time, it rebuilds `index.html` there, shows what changed, and asks before
uploading to GitHub. The website updates a minute or two later, and an installed copy picks up
the new version the next time it's opened with internet.

Don't edit `index.html` here by hand; the next build replaces it. Everything else (manifest,
service worker, icons, this README) is kept as is.

## Things to know

- **Progress is saved in the browser** on that computer (each player, stars, treats, costumes
  and the reindeer team). It's separate from the tablet's progress, and separate between Chrome
  and Edge. Clearing the browser's site data for this site erases it.
- **Sound:** browsers don't allow sound until the page has been clicked once, so the title
  screen's greeting may be silent; everything after the first click talks normally. Anything not
  recorded yet is read by the browser's own voice.
- **Grown-ups screen** (hold the gear) and its settings work the same as on the tablet.

---

## How it's built

| File | What it is |
|---|---|
| `index.html` | The whole game, built by `npm run pwa` in the game project (Phaser 3 + Vite, one file with everything inlined). Its `<meta name="sleigh-sounds-version">` says which version it is |
| `manifest.webmanifest` | App name, colors and icons for installing |
| `sw.js` | Offline support: network first, falling back to the saved copy (same as Witchy Words) |
| `icon-*.png`, `apple-touch-icon.png` | App icons, made from the game's `assets/icon-*.png` |
