# <img src="app/OpenFilm.png" width="54" alt=""> OpenFilm 135i

![OpenFilm 135i showing four photographs from a completed 3600 DPI scan](docs/openfilm-135i.webp)

**Scan a strip of 35 mm negatives in one pass.** OpenFilm 135i is a portable Windows app for the Plustek OpticFilm 135i. Load up to six negatives, choose a destination and click **Scan**. OpenFilm finds the individual frames, shows previews, saves numbered photographs and ejects the holder.

[Windows downloads](https://github.com/mogrinz/OpenFilm-135i/releases) · [Quick start](START-HERE.txt) · [Build instructions](BUILD.md) · [MIT license](LICENSE)

## Why I built it

I wanted to spend less time waiting between negatives. Other scanning software I tried on my 135i moved the tray back into position for each frame. OpenFilm reads the selected strip continuously. At 3600 DPI it can process earlier frames while the scanner reads later ones.

Three four-frame jobs on my Windows PC took **110 to 111 seconds each**, including export, at 3600 DPI with JPEG output and infrared off. That is about 28 seconds per negative.

In separate six-slot tests at 3600 DPI, I timed another application at 12 minutes 5 seconds and logged an OpenFilm job at 2 minutes 50 seconds. That works out to roughly **4.25× the throughput per selected slot** in those runs.

## Post-Processing

I’ve kept processing in OpenFilm 135i to the basics. For JPEGs and positive TIFFs, OpenFilm converts the negative to a positive, adjusts contrast and balances color. JPEGs get a light crop. If you prefer to do the conversion yourself, choose **TIFF (Original Negative)** to keep the full frame.

For editing after the scan, [download OpenFilm Darkroom for Windows](https://github.com/mogrinz/OpenFilm-Darkroom/releases/latest). You can check a whole roll for rotated or mirrored photos, crop individual images and compare each edit with the original. Darkroom also works with JPEGs and TIFFs from other scanners and digital cameras.

## Start scanning

1. **Install the scanner driver.** On a new Windows x64 PC, download and run the [Plustek OpticFilm 135i Windows installer](https://plustek.com/us/products/film-photo-scanners/opticfilm-135i/support.php). It sets up the USB driver OpenFilm needs. You can leave QuickScan Plus closed. Close any other scanning software before starting OpenFilm.
2. On the [Releases page](https://github.com/mogrinz/OpenFilm-135i/releases), choose the **Windows-x64.zip** asset. Extract the whole folder to a writable location. Keep the app and runtime folders beside the executable. No separate Python installation is needed.

   > **Windows SmartScreen** may flag `OpenFilm.exe` as an unrecognized app because this release is unsigned. Before running it, compare the ZIP’s SHA-256 hash with `SHA256SUMS.txt` on the same GitHub release. If the hashes differ, stop. If they match and you trust the source, select **More info** → **Run anyway** if Windows offers that option.

3. Run **Check-OpenFilm.bat** for a first-time offline check. It should finish with a PASS. Double-click **OpenFilm.exe**.
4. Select an output folder and a base filename. Choose color or black-and-white negatives and the number of frames. Try **3600 DPI**, **JPEG**, infrared off for your first strip.
5. Fill consecutive slots starting at **slot 1**. The frame count includes every selected slot, even an empty one. Click **Scan**, follow the insertion prompt and wait for release before removing the holder. Never force a latched holder.

## Output and controls

| Setting | What it does |
| --- | --- |
| JPEG | Cropped positive image for viewing and sharing |
| TIFF (Original Negative) | Full-frame 16-bit negative for later work |
| TIFF (Positive Image) | Full-frame positive conversion |
| JPEG + Original TIFF | A JPEG and its original negative |
| JPEG + Positive TIFF | A JPEG and its positive TIFF |

- Choose 600, 1200, 2400, 3600 or 7200 DPI. For everyday scans, start with 3600 DPI.
- At **7200 DPI** OpenFilm captures the entire strip and attempts ejection before it starts previews and exports. Wait for the saved count before starting another job. Cancelling during capture skips all exports for that strip. Allow at least 12 GB free for six JPEGs and more for TIFFs.
- Infrared dust cleanup is optional for compatible color negatives and disabled for black-and-white.
- A new base name starts at 0001 when unused. Check the next filename before scanning.
- Clicking Cancel does not abort the current movement of the tray (which must complete for technical reasons). It prevents processing additional negatives after clicking. Any currently processed negatives are still saved.

## Files and troubleshooting

**“Windows has no available 135i USB interface”**

Check that the scanner is powered on and connected by USB. Windows may list it as **Film Scanner(A81)** even when the driver is missing. If Device Manager shows Code 28, run the [Plustek Windows installer](https://plustek.com/us/products/film-photo-scanners/opticfilm-135i/support.php), close QuickScan Plus and try scanning again. A PASS from `Check-OpenFilm.bat` only checks the app installation.

### Files and logs

Photos default to `%USERPROFILE%\Pictures\OpenFilm`. Diagnostic logs, including `package-check.log`, are written **beside OpenFilm.exe**. Settings and clean-session state remain under `%LOCALAPPDATA%\OpenFilm135i`. Keep the app in a writable folder.

If you [report a problem](https://github.com/mogrinz/OpenFilm-135i/issues), include the version, scan settings and steps to reproduce. Remove personal paths and device IDs from logs before sharing.

## Credits

OpenFilm is an independent project by [Mike Ogrinz](https://www.ogrinz.com/). This scanner app uses Christian Gillinger’s [of135i driver](https://github.com/cgillinger/opticfilm135i-linux) and contributions from its community. See [third-party notices](THIRD-PARTY.md). OpenFilm is unaffiliated with Plustek.
