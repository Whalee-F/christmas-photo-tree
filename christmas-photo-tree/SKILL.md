---
name: christmas-photo-tree
description: Generate a single-file HTML 3D Christmas tree page made of silver-white particles, with webcam hand-gesture control (open palm scatters the tree with a swirling burst, fist gathers it, pinch views the next photo), user-uploadable photos hung as frames, and changeable background music. Use when the user asks for a Christmas tree webpage, 圣诞树/圣诞照片树 HTML, a gesture-controlled or particle Christmas tree, or a photo-wall tree they can add pictures and music to.
---

# Christmas Photo Tree

Delivers a ready-to-open `christmas-tree.html` (Three.js + MediaPipe Hands loaded from CDN, no build step).

## Workflow

1. Copy `assets/christmas-tree.html` to the user's working folder (keep the filename unless asked).
2. Apply any customization the user asked for by editing the copy (see "Customizing"). Do not rewrite the whole file for small changes.
3. Tell the user to open it in Chrome/Edge (double-click works). Gestures need camera permission and internet access for the CDN scripts and the hand model; mouse mode works without a camera.
4. If a local server is allowed, open the page and check the console for errors before reporting it works. If you could not run it, say so plainly.

## Features (already built in)

- **Tree:** ~14k particles, slim silver-white cone, bright star with a vertical light beam, three layers of big bokeh snow, blue-white fog ground, small-caps serif "Merry Christmas" title.
- **Scatter / gather:** particles burst into a large sphere while the whole tree spins up and the particles swirl around the axis; gathering is slower than scattering. While scattered, photos auto-cycle to the center in a large teal frame every ~3.4 s.
- **Gestures (button "Gesture"):** open palm = scatter, move hand left/right = rotate, fist = gather, thumb+index pinch = next photo. The camera preview is hidden; only a small status line shows.
- **Mouse/keyboard:** drag to rotate, wheel to zoom, click a photo to enlarge, Space toggles scatter/gather, Esc closes the enlarged photo.
- **Photos:** "Upload Photos" (multi-select) or drag images onto the page. Placeholder demo images are replaced on the first real upload. "Clear Photos" removes all.
- **Music:** default is a synthesized "Jingle Bells" (no audio file needed). "Change Music" or dragging an audio file onto the page replaces it with the user's own track (loops).

## Customizing (search these names in the HTML)

| Want | Change |
|------|--------|
| Tree size / shape | `TREE_H`, `TREE_R` |
| Particle count | `N` |
| Scatter radius | `const R = 7 + Math.random()*9` |
| Scatter spin strength | `sw * 3.2` in the vertex shader (swirl) and `spin = 7.5 * ...` in `animate()` (tree rotation) |
| Scatter / gather speed | the `3.2` / `1.5` rates in `mix += ...` |
| Photo auto-cycle interval | `AUTO_PERIOD` |
| Colors | `cols` array (particles), `#ground` CSS (fog), `makeFrame()` (frame colors) |
| Title text / font | `#title` element and CSS |
| Gesture sensitivity | `ext > 1.75` (open), `ext < 1.35` (fist), `pinch < 0.32` in `handleHand()` |
| Default tune | `melody` array in the Music section |
| Show the camera preview again | in the `#cam` CSS rule remove `opacity:0` and set a border |

## Notes

- All CDN URLs (jsdelivr, storage.googleapis.com model, Google Fonts) need internet; if the user is offline or blocked, vendor the files locally and update the import map.
- Uploaded photos and music stay in the browser; nothing is sent anywhere.
- Do not claim gesture thresholds are tuned for the user's lighting or camera; offer to adjust them after they try it.
