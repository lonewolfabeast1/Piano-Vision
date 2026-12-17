PIANO VISION — LIVE OVERLAY PROTOTYPE

WHAT IT DOES
- Opens the phone's rear camera.
- Lets you mark the four corners of the keyboard.
- Splits the marked area into 4–10 vertical key zones (default 6).
- Looks for a green flash in each zone and draws a green outline over the detected zone.
- Does not record, upload, or save video.

IMPORTANT LIMITATIONS
- This is an early prototype, not a finished or accuracy-tested app.
- The first calibration assumes the keys are arranged in roughly equal-width vertical zones.
- Keep the camera mostly still after calibration. If it moves enough for the overlay to drift, recalibrate. Automatic camera-motion compensation is not included yet.
- Green-light detection may need sensitivity adjustment and testing against the actual arcade display, reflections, and room lighting.
- The sample video appears to show six main white-key zones, so six is the default; change the count if your actual game layout differs.

HOW TO RUN ON ANDROID
1. Host this folder on an HTTPS static website (for example, a GitHub Pages site). Camera access generally requires HTTPS.
2. Open the HTTPS page in Chrome on your Android phone.
3. Allow camera permission.
4. Tap Start camera.
5. Tap Calibrate keyboard, then tap the keyboard's four outer corners in order: top-left, top-right, bottom-right, bottom-left.
6. Keep the full keyboard in frame. Adjust Green sensitivity if needed.
7. To make it feel like an app, use Chrome's menu > Add to Home screen / Install app.

PRIVACY
The page processes camera frames locally in the browser. It contains no recording feature, upload endpoint, or gallery-save function. Closing the page stops the camera stream.
