# Changelog -- mh_Tether

## 1.2.0 -- December 2026

### New
- **Camera on USB: mh_Tether drives Nikon and Canon EOS cameras itself.**
  Connect the camera and shoot -- no other program and no driver to install.
  Photos go straight to the PC, RAW + JPEG saves both files under the same
  name, and ISO, shutter speed, aperture and white balance are set from
  mh_Tether. Canon EOS cameras save to the PC while mh_Tether shoots and to their
  card again a few seconds after the last photo.
- File names from a pattern: {date}, {time} and {series}; numbering carries
  on from the photos already in the folder.
- **Review tools on every photo.** A red, green, blue and brightness histogram,
  with markers that light up when anything reaches the very top or bottom, and
  the figures per colour beneath it.
- **Focus peaking**, judged on the full-size photo, so the fit-to-window view
  shows the same focus as 100 %. Choose the colour and the sensitivity.
- **Zebra stripes** at a level you set, a **clipping warning** (red at the top,
  blue at the bottom) and **false colour** exposure zones with a colour key.
- **100 % view**: click the photo (or press Space) to see it at full size at
  that point, drag to look around, click again to fit.
- **Photo history**: step back through the session's photos with Left / Right;
  End returns to the newest. While you look back, new photos are counted and
  wait for you.
- **File -> Open Photos...** to review photos already on disk or a card, RAW
  files included.
- **mh_Motion_Control can fire the camera through mh_Tether** (from
  mh_Motion_Control v1.2.1), so every photo of a turntable, focus
  stack, panorama or timelapse run shows here with the review tools. The link
  only accepts requests from this PC.
- Portrait photos from RAW files are shown upright.

### Changed
- **digiCamControl is no longer needed.** Camera on USB takes its place for
  Nikon and Canon EOS cameras, so the two camera choices are now Camera on
  USB and Watch folder. If you used digiCamControl with mh_Tether before,
  mh_Tether starts with Camera on USB. For other cameras, choose Watch folder
  and let the camera maker's software (or digiCamControl) save into a folder.

### Improved
- Dark teal look, to sit beside mh_Motion_Control.
- The window opens cleanly: it fades in once it is ready.
- Closing mh_Tether while it is still talking to the camera is quiet, and
  leaves the camera as it found it.

## 1.1.0 -- October 2026

- Watch-folder mode for every camera brand; RAW previews from any brand.
- The interval runs the number of frames asked for and then stops.
- The Capture button always comes back after a capture that did not succeed.
- Settings are remembered.

## 1.0.0 -- October 2026

- First version: tether and capture for Nikon and Canon through digiCamControl.
