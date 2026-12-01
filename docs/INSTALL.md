# Installing a ValeoCapture development build

Copyright (c) 2026 Oakman Industries. Licensed under CC BY-NC-SA 4.0.

Drag **ValeoCapture** into **Applications**. The app contains its capture service, transport,
licenses and — in an owner-built functional package — that owner's own Leaf presets and
per-back calibration. No Java runtime or vendor software is required.

This is a locally ad-hoc signed development build, not Developer ID-signed or notarized. If macOS
asks for approval, use its normal per-app Open / Privacy & Security controls. Do not disable
Gatekeeper to run it.

## FireWire on your Mac

- **macOS 10.15.7–15:** ValeoCapture uses macOS's own FireWire stack. There is nothing extra to
  install. Hardware-tested on Intel macOS 15.7.9; other versions are build targets only.
- **macOS 26 and later:** Apple's FireWire stack is gone. ValeoCapture uses the SCSI device
  published by the [ASFW](https://github.com/mrmidi/ASFireWire) DriverKit driver. The fixes the
  Valeo 11 needed are merged into ASFW
  ([#254–#257](https://github.com/mrmidi/ASFireWire/pulls?q=is%3Apr+author%3AOakman-Dev),
  10 November 2026). Install the current signed ASFW build from
  [asfw.net](https://www.asfw.net/install/) first; System Integrity Protection stays enabled.
  Hardware-tested with the signed build on Apple Silicon macOS 26. Building ASFW yourself is not
  needed: local builds use its development signing path, which requires disabling System
  Integrity Protection.

The colour metadata in a functional build is matched to one specific Valeo 11; another back needs
its own calibration. No firmware update is included or performed.

## Using it

Close other camera software. Connect and power the Valeo 11, open ValeoCapture and press **Check
Connection**. Choose the capture folder, software gain (1×/2×/4×/8×, equivalent to ISO
25/50/100/200), orientation and Leaf preset. Press **Start Listening**, then fire the camera's
shutter. The tested Hasselblad 501CM uses the lens-to-back sync cable; the app does not move a
mechanical shutter.

On the Valeo 11 the higher ISO settings are digital amplification of the base ISO 25 signal. The
app does not program analogue gain or add noise. A gain change during a transfer applies to the
next image; Stop is not needed.

Each exposure keeps the original light frame and a fresh dark frame with their status records,
exports an editable DNG and optionally a 16-bit TIFF rendered through the selected preset. The DNG
keeps the unamplified corrected mosaic and records the gain as BaselineExposure (0/+1/+2/+3 EV);
the TIFF applies the gain before the preset and embeds the actual output sRGB profile. Keep the raw
planes: factory gain/defect equivalence is still being verified. Timing details are saved beside
each capture.

If the body fires while the sync cable is disconnected, the back beeps four times and records no
exposure. The app then shows an orange warning, finishes the back's image cycle so the next shot
works, writes `<name>.failed-exposure.json` (the back's status and capture-parameter bytes, no
image data) beside your captures and keeps listening. Reconnect the sync cable and fire again.

Each listening session also writes a plain-text log to `~/Library/Logs/ValeoCapture/`: the back's
status bytes, frame announcements and timings, no image data. Attach it and any
`.failed-exposure.json` when you report a problem. Error messages in the log can contain folder
paths, so review it before sharing.

**Stop** finishes an in-flight image and its export before closing; wait for the stopped state
before disconnecting. A frame already pending when you connect is preserved rather than
overwritten. Files are never overwritten.

## Uninstalling

Stop, quit, and delete ValeoCapture.app. Photographs, capture folders and imported presets and
preferences stay where they are. ValeoCapture installs no system driver, startup item or
privileged helper. (An ASFW driver, if you installed one for macOS 26, is removed with ASFW's own
app.)
