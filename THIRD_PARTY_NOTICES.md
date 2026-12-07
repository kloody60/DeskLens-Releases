# Third-party notices

DeskLens itself is freeware under its own license (see `LICENSE`). It includes these components, each under its own license:

| Component | Version | License | Where |
| --- | --- | --- | --- |
| [softcam](https://github.com/tshino/softcam) by tshino | 1.8.1 (patched, `driver/desklens-softcam.patch`) | MIT | `driver/desklens-cam64.dll`, `driver/desklens-cam32.dll`; full text in `driver/LICENSE-softcam.txt` |
| [Electron](https://www.electronjs.org/) | 45.4.1 | MIT | the app runtime; its license is installed as `LICENSE.electron.txt` |
| Chromium and its dependencies (inside Electron) | bundled with Electron | BSD-3-Clause and others | listed in `LICENSES.chromium.html` next to `DeskLens.exe` |
| [koffi](https://koffi.dev/) | 3.3.8 | MIT | loads the camera driver from JavaScript |
| [electron-updater](https://www.electron.build/auto-update) | 6.8.11 | MIT | automatic updates |
| [MediaPipe Tasks Vision](https://github.com/google-ai-edge/mediapipe) by Google | 1.3.0 (usage logging to Google switched off in `vision_bundle.js`) | Apache-2.0 | webcam effects: person segmentation, in `renderer/vendor/mediapipe`; full text in `renderer/vendor/mediapipe/LICENSE.txt` |
| MediaPipe selfie segmenter model by Google | float16 | Apache-2.0 | `renderer/vendor/mediapipe/selfie_segmenter.tflite` |
