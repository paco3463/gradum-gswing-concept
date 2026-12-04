# Gradum Gswing: 3D swing teaser and sample homepage (concept)

A concept by Paco Villafañe, December 2026, made for a website proposal to Gradum Gswing. **It is not the live site** (gradumgswing.com), and every page is marked `noindex, nofollow` so it never competes with it in Google.

**See it:** https://paco3463.github.io/gradum-gswing-concept/ (best on a phone).

## What happens on the page

1. A maple bat with the Gradum Gswing label waits over home plate on a regulation baseball diamond under the lights at dusk: real grass, the clay infield, chalk lines, the outfield wall with Gradum badges and six light towers.
2. Scroll, and the pitch arrives. The bat meets the ball, the ball squashes on the barrel and clay dust kicks up.
3. The camera follows the ball out over the open field, past the mound and the infield, until the Gradum stamp on the ball fills the screen.
4. The ball settles into a sample homepage: the headline, the two buttons, the Teach · Train · Transfer method, a finder for all 35 locations with the clean addresses I propose (`/locations/fl/south-miami/`), the franchise invite and a footer that lists every location.

Phones get their own tall cut of the 3D scene (720 x 1280); computers get the wide cut (1600 x 900).

## How it stays light

- It's a sequence of still frames drawn on a canvas as you scroll, not a video. 120 frames per cut, WebP.
- Only the first frame loads with the page. The rest wait for the first scroll, tap or key (or 3 seconds), then stream in by priority: every 32nd frame, then every 16th, down to every frame, so the scroll works early and sharpens as it loads.
- The headline, buttons and every location are plain HTML that Google and AI tools read without running any code.
- On phones: about 100 KB loads with the page (the tall first frame, fonts and the badge), the whole scroll is about 2.5 MB, and phones in data-saver mode get every fourth frame. The canvas follows the visible screen, so it doesn't stretch when the iPhone address bar moves, and the text over the scene sits on a soft dark fade so it reads over the bright field.

## The 3D scene

Built in Blender 5.2 (Cycles) from Python scripts, with real materials:

- **Bat:** turned from a profile, maple with lacquer and grain, black handle grip, red ring, and the Gradum Gswing label.
- **Ball:** leather with pores, a raised seam groove, 108 double stitches of waxed red thread, and the Gradum stamp.
- **The diamond:** regulation dimensions (90 ft bases, the mound 60 ft 6 in out, 330 ft down the lines and 402 ft to center). Real grass blade by blade near the bat and along the ball's flight, a mowed checkerboard beyond, the clay infield, chalk foul lines and batter's boxes, bases, the rubber, the outfield wall with Gradum badges, foul poles, six light towers and a treeline against the dusk sky.
- **Motion:** the swing accelerates into contact, then the ball leaves with backspin. Time slows near contact and returns to full speed after.

The wood, leather, thread, grass and clay textures were made with OpenArt. The Blender scripts, the .blend files and the full-size frames are in the delivery folder, not in this repository.

## Files

| Path | What |
|---|---|
| `index.html` | The page: the scroll scene, the sample homepage and its styles and script, all in one file |
| `assets/frames/wide/`, `assets/frames/tall/` | The 120 WebP frames of each cut |
| `assets/teach.webp`, `train.webp`, `transfer.webp` | Gradum's own facility photos, from gradumgswing.com |
| `assets/gradum-badge-*.png/.webp` | The Gradum Gswing badge, from gradumgswing.com |
| `assets/share.jpg` | The image that shows when the link is shared |

## Look at it on a Mac

```bash
python3 -m http.server 8840
```

Then open http://localhost:8840.
