# mh_Tether v1.2.0 — Release

Camera tether, capture and photo review for Windows. mh_Tether fires the camera,
saves every photo on the PC and shows it at once with the tools to judge it --
histogram, clipping, focus peaking, zebra and false colour. It drives Nikon
and Canon EOS cameras over USB itself, with no other program to install, and
shows the photos from any other camera brand as its own tethering software
saves them.

mh_Tether is also a companion tethering app for
[mh_Motion_Control](https://github.com/MHeigan/mh_Motion_Control): every photo
of a motion-control run can be fired, saved and reviewed here.

## Download

**[Download the latest release](https://github.com/MHeigan/mh_Tether/releases/latest)** -- `mh_Tether_v1_2_0.zip`,
with the User Manual inside. Unzip anywhere and run the exe; no installer is
needed.

## Features

- **Camera on USB** -- Nikon and Canon EOS cameras on their USB cable, driven
  by mh_Tether itself: no camera-maker software, driver or other program to
  install. ISO, shutter speed, aperture and white balance are set from the PC
  (Nikon: image quality too), with every value the camera offers in its list.
- **Capture** -- CAPTURE with autofocus or CAPTURE (NO AF), and an interval
  timer for a set number of frames or until stopped. Photos go straight to the
  PC; RAW + JPEG saves both files under one name.
- **File names** -- a pattern with `{date}`, `{time}` and `{series}`; numbering
  carries on from the photos already in the folder, so nothing is overwritten.
- **Watch folder** -- any camera brand: point mh_Tether at the folder the
  camera's own tethering software saves into, and every new photo shows as it
  arrives, RAW files included.
- **Review tools on every photo** -- a red, green, blue and brightness
  histogram with clipping markers and figures; focus peaking judged on the
  full-size photo, in six colours with adjustable sensitivity; zebra stripes;
  a clipping warning; false colour exposure zones with a colour key.
- **100 % view** -- click the photo for full size at that point, drag to look
  around, click again to fit.
- **Photo history** -- step back through the session with Left / Right while
  new photos keep arriving (counted, so the view does not jump); End for the
  newest. File -> Open Photos reviews photos already on disk or a card.
- **Discipline presets** -- UVIVF, Cloud Chamber and Microscope set the file
  names, manual focus and RAW, with a short reminder for each.
- **Companion to mh_Motion_Control** -- from mh_Motion_Control v1.2.1,
  choose the camera "mh_Tether" there: every photo of a turntable, focus
  stack, panorama or timelapse run is fired, saved and reviewed here. The link
  works on this PC only.
- **Canon EOS** -- the camera saves to the PC while mh_Tether shoots, and to its
  card again a few seconds after the last photo, so its own shutter button
  still works as usual.

mh_Tether works with captured photos only; it has no live view.

## Distribution

The release zip holds:

| File | |
|---|---|
| `mh_Tether_Win_x64_v1_2_0.exe` | the program -- unzip and double-click |
| `mh_Tether_v1_2_0_User_Manual.pdf` | user manual |
| `License_Agreement.pdf`, `License.txt` | licence terms |
| `README.txt` | quick start |
| `THIRD_PARTY_NOTICES.txt` | open-source notices |
| `SHA256SUMS.txt`, `release_manifest.cat`, `manifest.json`, `release_info.txt` | checksums and signed catalogue |
| `_internal\` | runtime files -- do not modify |

No installer, Python, camera driver or other software is needed.

## Quick start

1. Close EOS Utility, Nikon Transfer, digiCamControl and any other program
   that uses the camera. Connect the camera with its USB cable and switch it
   on.
2. Unzip anywhere and double-click the exe. **Camera on USB** is chosen; the
   status line turns green and names the camera.
3. Choose a **Folder** and a **Name** under SESSION / OUTPUT and press
   **CAPTURE**.
4. Turn on the review tools: focus peaking (P), zebra (Z), clipping (C), false
   colour (F).

Other camera brands: choose **Watch folder** and the folder their software
saves into, then **START WATCHING**.

## System requirements

| Item | Requirement |
|---|---|
| Windows | 10 or 11, 64-bit |
| Camera on USB | Nikon or Canon EOS camera that offers remote capture over USB, with its USB cable |
| Watch folder | any camera whose software saves its photos into a folder on the PC |
| Screen | 1440 x 900 or larger |

## Supported formats

Photos are saved as the camera makes them: NEF, CR2, CR3 or JPEG (RAW + JPEG
saves both under one name). Review and File -> Open Photos: RAW files from
every major brand, shown from the preview inside them, JPEG, TIFF and PNG.
Nothing is converted.

## Companion to mh_Motion_Control

1. Start mh_Tether with **Camera on USB** and the camera connected.
2. Keep **Let mh_Motion_Control fire the camera** ticked (port 5514).
3. In mh_Motion_Control (v1.2.1 or later) choose the camera **mh_Tether**.

Set the exposure in mh_Tether; mh_Motion_Control can step it through the link
for HDR brackets. The link accepts requests from this PC only.

## Licence

Free software, (C) 2026 Martin P. Heigan, licensed
[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode). See [LICENSE.md](LICENSE.md).

Nikon, Canon, EOS, Windows, digiCamControl, EOS Utility, Nikon Transfer, Sony Imaging Edge, Fujifilm X Acquire, Panasonic Lumix Tether, OM Capture, Capture One, Lightroom and other names are the property of their owners and are used only to describe compatibility.

mh_Tether is not made or endorsed by Nikon, Canon or any other camera maker.

## Security

The exe is signed with a Certum code signing certificate, RFC 3161 timestamped, and was submitted to Microsoft (WDSI) and VirusTotal
before release. Each release carries `SHA256SUMS.txt` and a signed catalogue
(`release_manifest.cat`).

## Keyboard shortcuts

| Key | Action |
|---|---|
| Ctrl+O | open photos from disk |
| P | focus peaking on / off |
| Z | zebra on / off |
| C | clipping warning on / off |
| F | false colour on / off |
| Space | fit / 100 % |
| Left / Right | previous / next photo |
| End | newest photo |
| Ctrl+Q | exit |

## Help

The User Manual and the Help menu's setup pages -- Camera on USB, Watch
Folder, Review Tools and mh_Motion_Control Link -- answer most questions.

## More tools

<https://anti-matter-3d.com/tools/>
