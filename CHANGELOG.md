# Changelog

All notable changes to DeskLens. Versions follow `major.minor.patch`.

## 1.0.11

- Webcam effects, like NVIDIA Broadcast: blur the background, remove it (only you show, with an optional white outline), or replace it with a picture of your own.
- Face tracking: the webcam zooms in and follows your face as you move.
- Brightness, contrast and saturation sliders for the webcam.
- New webcam shapes: hexagon, heart, and no frame (with background removal, only you float over the screen).
- Edit the webcam on the preview like the screens: pull an edge to stretch it (a circle becomes an oval), a corner to resize it, and the round handle above it to turn it (hold Shift for 15° steps). Double-click puts it back straight in its own shape. It can now be as small as 5% or as wide as the whole picture.
- All of it runs on your PC. Nothing is downloaded or sent.

## 1.0.10

- Faster start: the camera shows your screen about twice as fast after DeskLens opens. The screen thumbnails in the picker load alongside instead of holding up the camera.
- DeskLens no longer falls back to your first screen when the screen or window you picked is missing at start. The camera stays black and asks you to pick again. Only a brand-new install starts on the first screen by itself.
- Several screens: a small screen sitting inside a bigger one is never hidden behind it any more. Clicking the big one keeps the small one on top.
## 1.0.9

- Updates no longer restart DeskLens in the middle of a call. If an app is using the DeskLens camera, the downloaded update waits until the camera is free (or until you quit DeskLens).
- Background update downloads are silent. The progress screen only shows when you press "Check for updates".
- If a window you are sharing is closed, or a screen is unplugged, DeskLens keeps showing the rest of what you picked. If nothing is left, the camera turns black and asks you to pick again, instead of a frozen picture. It never switches to your desktop on its own.
- The tray menu follows the app language.
- "Check for updates" now says when the check failed instead of "You are on the latest version".
- Arabic: the delay label on each quality tile no longer wraps onto two lines.
- New user guide, privacy note and this changelog.

## 1.0.8 (2026-12-05)

- Show up to 4 screens or windows at once in one camera picture.
- Free layout: drag each screen on the preview, stretch it from any edge, resize with the mouse wheel, double-click to fill the picture, and "Auto layout" to go back.
- Frame rate 15, 30 or 60 fps as a drop-down.

## 1.0.7 (2026-11-25)

- Webcam overlay: put your real webcam on top of the screen as a rounded box or a circle.
- Each quality tile shows its typical delay.
- Frames are sent on a steady clock for smoother video.

## 1.0.5 and 1.0.6 (2026-11-25)

- Lower delay and smoother video (about 30 to 50 ms at Full HD).
- Flip and rotate the picture.
- 720p removed.

## 1.0.4 (2026-11-25)

- Checks for updates every 30 minutes.

## 1.0.3 (2026-11-25)

- Quality presets: Full HD, 2K and 4K.
- New design and a GPU frame pipeline.

## 1.0.1 and 1.0.2 (2026-11-25)

- Fully automatic: the camera shows your desktop as soon as DeskLens opens.

## 1.0.0 (2026-11-24)

- First release: DeskLens camera driver (no OBS), installer and automatic updates.
