# Spectrum — Bring Color Back

**A gentle, Pride- and Juneteenth-themed browser game for the June Solstice
Game Jam 2026.** Move a mote of light through a gray world, bloom dormant
plants, and restore color to the canvas.

**Status:** Game-jam prototype; repository is public and not archived. The
latest commit on `main` is dated 2026-06-08, and no open pull requests were
found as of 2026-11-30.

**Play:** [Open Spectrum on GitHub Pages](https://dacameragirl.github.io/Spectrum/).
The page and its declared PWA assets returned HTTP 200 on 2026-11-30.

## Screenshot

![Spectrum title screen](screenshots/spectrum-live-title-screen.png)

Captured from the live GitHub Pages application on 2026-11-30 at 1365 × 900.
This shows the title screen, not a gameplay session.

## Features

- Explore the full-screen HTML5 Canvas world using a mouse, touch input, WASD,
  or the arrow keys.
- Paint glowing color trails as the light moves; color remains painted for the
  current play session.
- Glide over dormant buds to bloom them, reveal color, and play a musical note.
- Fill the on-screen color meter to trigger a rainbow finale; start another
  session with the replay button.
- Toggle sound using the on-screen music button or the `M` key.
- Provides a web-app manifest, install icons, and a service worker that caches
  the game files for offline use when supported by the browser.

The game is intentionally calm and non-combat. It does not save gameplay
progress between page reloads.

## Technology and architecture

Spectrum is a dependency-free static web app:

- `index.html` contains the game markup, inline styles, Canvas rendering,
  movement, bloom logic, meter, finale, and Web Audio behavior.
- `manifest.webmanifest` and `icons/` provide install metadata and icons.
- `sw.js` registers a service worker and caches the game shell and icons.

There is no package manager, build step, backend, or application API.

## Requirements and installation

Use a modern browser with JavaScript and HTML Canvas enabled. Sound requires
Web Audio support; offline/PWA features require service-worker support and a
secure context such as HTTPS or localhost.

For basic local play:

```bash
git clone https://github.com/DaCameraGirl/Spectrum.git
cd Spectrum
```

Open `index.html` in a browser. To use the install/offline features, open the
HTTPS GitHub Pages link and use the browser's install option. Opening the file
directly may not enable service-worker or PWA functionality.

## Controls and usage

1. Select **Bring the light** to start a session and enable audio.
2. Move the pointer, touch the screen, or use WASD/arrow keys to guide the
   light and paint the world.
3. Glide near dormant buds to bloom them and advance the color meter.
4. Toggle sound with the music button or `M`; use **Color it again** after the
   finale to reset the world.

## Screenshots and links

The screenshot above is a direct capture of the live title screen. The
published page is configured through GitHub Pages from the `main` branch root.
The page and referenced manifest, service worker, and icon assets were checked
for successful HTTP responses on 2026-11-30. Offline operation and gameplay
were not separately tested during this documentation review.

## Testing and verification

No automated test suite, build script, or CI workflow is present. On
2026-11-30, the inline game JavaScript and `sw.js` passed a Node syntax check.
The live title screen was captured as shown above. These checks do not replace
browser testing across devices or verification of offline behavior.

## Security and privacy

The game does not request personal information, call an application backend,
or store gameplay progress. Its service worker caches static game assets in
the browser for offline use. The app does not intentionally send gameplay
input to a remote service.

## Known limitations

- Gameplay progress and painted color are held in memory and reset on reload
  or when starting a new session.
- Canvas-based play has not been accessibility-audited; keyboard controls are
  available, but visual feedback is central to the game.
- Browser/device compatibility, audio behavior, and offline operation have not
  been comprehensively tested.
- There is no published development roadmap; the implemented features above
  should not be read as commitments to future work.

## Deployment

GitHub Pages is configured to publish the `main` branch from the repository
root. The repository has no automated deployment workflow; updates to the
published branch are served through the configured Pages source.

## License and attribution

The [LICENSE](LICENSE) states that the software is proprietary and all rights
reserved; it does not grant permission to use, modify, or redistribute it.

The existing project README credits Angela Hudson, while the license names
Angela Nelson as copyright holder. This attribution discrepancy remains
unresolved and should be confirmed by the project owner. The existing license
terms have not been changed.
