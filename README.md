# Megin Focus

A browser lock for studying. Pick what you need, set a time, and it holds until the time is up: no early exit.

- **Only these sites** or **only these videos**
- **No Shorts**, **No Reels**, **No Explore**, **Hide comments**, **No music**
- **Smart filter**: YouTube shows only lessons, lectures and explainers, on any subject, judged by a small model that
  runs inside the extension
- **Block these sites**, and **always on** settings that work without a lock

No account, no server, no tracking. Settings stay in your browser.

This is a test version. Download it from **[Releases](../../releases/latest)**.

## Chrome, Brave, Edge, Opera, Vivaldi

1. Download `megin-focus-chrome-<version>.zip` and unzip it somewhere you'll keep (the browser loads it from that folder).
2. Open `chrome://extensions` (Brave: `brave://extensions`, Edge: `edge://extensions`).
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and pick the unzipped folder (the one with `manifest.json` in it).
5. Pin it from the puzzle-piece menu.

The browser may show a "developer mode extensions" notice when it starts. That's normal for a test version.

## Firefox

Download `megin-focus-firefox-<version>.xpi` and open it in Firefox (or drag it onto a Firefox window), then click **Add**.
It's signed by Mozilla, so it stays installed.

## Good to know

- Try a 5 minute lock first. Blocked tabs are replaced and come back when the lock ends, so save your work.
- In Chrome, Brave and Edge the extensions page is closed during a lock, so it can't be switched off.
- You can still close the browser and use another one. It's a lock for your own good intentions, not a jail.
- To update: download the new version, then replace the folder (Chrome) or open the new file (Firefox).

Built on [Holdfast](https://github.com/Assis-Mohanty/holdfast) (MIT). Model: bge-small-en-v1.5 (MIT).
