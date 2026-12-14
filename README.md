# RCA Photo Booth

A free photo booth that runs in a web browser. No subscription, no account, no cloud. Built for Richard's Career Academy events (Fun Friday 2026) with a Canon R50 used as a USB webcam.

**Live address:** https://cbchu18.github.io/RCAphotobooth/

## Files in this repository

| File | What it does |
|---|---|
| `index.html` | The whole photo booth. Everything is inside this one file. |
| `sw.js` | Lets the booth open without internet after one visit. Keep it next to `index.html`. |
| `README.md` | This guide. |

## Event day checklist

1. Charge the camera, or use a dummy battery or AC adapter. Set the camera to video mode.
2. On the R50: yellow wrench menu, 4th tab, "Choose USB connection app", pick **USB (UVC/UAC) streaming**.
3. Plug the camera into the Mac Mini with USB.
4. Open the address above in **Chrome** (or Edge). Allow the camera when asked.
5. Click the gear icon, check that the Canon camera is selected, and set the event title and theme.
6. If you want photos saved to a folder automatically, choose the folder in Settings (Chrome or Edge only).
7. Open the live photo wall (Settings, Slideshow) and drag that window to the TV.
8. Take a test strip and print one before guests arrive.
9. Visit the page once with internet before the event so offline mode is ready.

## Running the booth

- Click the big green camera button, or press **Space**, to start.
- On the result screen: **Enter** or Space is next guest, **R** retakes, **P** prints.
- A Bluetooth presentation clicker works the same way as the keyboard.
- Staff settings are behind the gear icon (and the PIN, if one is set).

## Settings worth knowing

- **Theme and font:** each theme has its own headline font. Change it under Event, or override with "Title font".
- **Props:** off by default. Turn on under "Props (stickers)".
- **Copies:** number of copies printed per tap.
- **Countdown voice or beeps:** under Camera and saving.
- **Ready check:** the top of Settings lists camera, save folder, sound, offline mode and full screen with checkmarks. Look at it before guests arrive.
- **Staff lock:** tick "Hide the gear button from guests". Staff then open Settings with **Shift + S**, or by tapping the event title 5 times. **F** toggles full screen.
- **Backup:** "Download settings file" saves your logo, frames, props and settings. Load it on another computer to copy the setup.

## Photo wall

Settings, Slideshow, "Open the live photo wall in a new window". It must be opened on the **same computer and same browser** as the booth. It cannot show photos from a different computer.

## Printing

Use Print on the result screen, choose the printer, and choose the 4x6 paper size with margins off and scale at 100%. If a printer does not appear, use Save / Share to save the image and print it from the printer's own app.

## Updating the booth

1. Go to the repository, then Add file, then Upload files.
2. Drop in the new `index.html` (and `sw.js` if provided). Commit.
3. Wait about a minute, then reload the booth page. If it still looks old, reload once more.

## Troubleshooting 

| Problem | Try this |
|---|---|
| Camera does not appear | Check the R50 is on and set to USB (UVC/UAC) streaming. Unplug and replug. Allow camera access in the browser address bar. Close other apps using the camera (Zoom, FaceTime). |
| Wrong camera is used | Gear icon, pick the Canon camera in the camera list. |
| Folder saving is missing | Use Chrome or Edge. Firefox and Safari do not support it. |
| Page will not load at school | Try a phone hotspot, or open the saved copy if offline mode was set up earlier. |
| Wall is empty | Make sure it is the same browser and computer as the booth. |
| Old version shows after an update | Wait a minute, then reload. |

## Good to know

- Photos and settings are stored in the browser on that computer. Clearing browser data erases them, so back up the settings file.
- The booth keeps the most recent 300 photos for the slideshow and wall. Saved files in your chosen folder are not affected.
- Email: the booth cannot send email by itself. It collects addresses and exports a list for you to send from.
- The camera needs a secure address (https), which GitHub Pages provides.
