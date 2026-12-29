# Text-on-video project: handoff (2026-12-29)

## Goal (Paul)
Text mapped onto surfaces in moving video, like the "INSANE" lettering on a cliff in a drone video
(youtube.com/watch?v=mmxPiKJtsjw). Target: iPad Pro 11-inch 3rd gen, Safari; he also tests on PC.
Not a product; he makes things with it. Separate from the Mask app.

## Current files
- Text_REV3.html: the app (flat surfaces, curved box edges, MP4 save). Same features as REV2.
- opencv.js: OpenCV.js 5.0 (@techstark/opencv-js), kept beside the page. Upload once.
- mp4-muxer 5.2.2 (MIT) is inside the HTML.

## How it works
- Frames held as greyscale, long side <= 1280 px, clips <= 15 s.
- Own Shi-Tomasi corner finder (this OpenCV.js build has no goodFeaturesToTrack).
- Track outward from the frame on screen: previous->current homography as a guess, then LK from the
  reference to the warped frame, forward-backward < 1 px, RANSAC homography.
- Smoothing: Savitzky-Golay on the tracking-area corners (Light = 7).
- Curves: perspective quad plus a quadratic bend per edge; text rasterised once in reference coords,
  then warped per frame.

## Measured
- Paul's Safari, speed test, 1280x720, 1000 points: OpenCV.js 72 ms/frame, jsfeat 902 ms/frame.
- REV1 tracking in Chrome on a synthetic clip: corner error under 0.05 px (Light).
- Curves and the REV3 split tested in Chrome only, not with touch or in Safari.

## Next
1. Paul tries the curves on his own footage.
2. Second text box (he wants it; one thing working well first).
3. Later: curved 3D surfaces, using the mesh method from the earlier Python CLIMB test (rev2.py, in the
   2026-12-28 handoff; keep that file).

## Paul's preferences
REV number on each new iteration, direct honest assessments, keep usage low. Likes opencv.js separate
from the file that changes.
