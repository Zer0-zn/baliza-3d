# Baliza 3D: your squad's live map of Chernarus and Livonia

**A 3D and 2D fan map for DayZ on Windows. Drop a marker and your whole squad sees it in real time.** *Baliza* is Spanish for "beacon". Plan your route, mark your stash and share it with your friends. There are no ads, no subscription and no central account: your group's data lives in a project that you own, or on your own PC. Map still on development. This is an unofficial, non-commercial fan project, not affiliated with or endorsed by Bohemia Interactive.

## Get the app

- **Windows:** [Baliza3D-Windows.zip](https://github.com/Zer0-zn/baliza-3d/releases/download/v1.0.0/Baliza3D-Windows.zip). Windows 10 or later, 64-bit.
- **Android:** [Baliza3D-Android.apk](https://github.com/Zer0-zn/baliza-3d/releases/download/v1.0.0/Baliza3D-Android.apk). Android 8 or later. Open the file and allow the installation when Android asks.
- **iPhone and iPad:** [open the web app](https://zer0-zn.github.io/baliza-3d/) in Safari, then tap **Share > Add to Home Screen**. iOS 16.4 or later.

## Download

1. Open **Releases** and download `Baliza3D-Windows.zip`.
2. Unzip the whole folder.
3. Open `Baliza3D.exe`.

### Requirements

- 64-bit Windows 10 or later.
- A graphics card with WebGL 2 support. On a modest PC, set **Layers > Tree density** to low.

### Public 2D maps

Use the public 2D maps for the best experience and level of detail. I do not own the 2D maps; the links are public, and anyone can find them online. Credit for the maps goes to the authors.

- **Chernarus 2D MAP:** [open the image](https://i.imgur.com/pdGDN2T.jpeg)
- **Livonia 2D MAP:** [download the image](https://drive.usercontent.google.com/download?id=1OHniUrD_A5S1mV-NGysS2OnTiHq6eTTM&export=download&authuser=0&confirm=t&uuid=1343e227-b65f-4a13-a2e0-c265064f7ec9&at=AHZVoIN2Gd1qrpLL9GTsnL5Ka2A9%3A1798024705100)

## The map

- Chernarus (15.36 x 15.36 km) and Livonia (12.8 x 12.8 km), with relief, roads, tracks, railways, airfields, ports, forests, fields and power lines.
- More than 17,000 buildings, wrecks and structures at their official positions, with sizes measured on maps. The ten castles and the prison have their own models.
- 3D and 2D views, each with satellite-style, relief and topographic looks, plus dark mode.
- An opacity slider for roads, tracks, zones, buildings, vegetation, sea and your own image.

## Planning

- Shared markers with a name, note, color and icon. You can also draw lines and measure distances.
- Search by place name or by GPS coordinates.
- Loot finder: search for an item to see where it can spawn, or click a building to see what it can hold.
- Layers for wells, fuel stations, military areas, medical buildings, police, fire stations, vehicles, helicopter crashes, convoys, trains, player spawns, animals, infected, toxic gas and loot tiers.

## Extras

- English, Spanish, Russian and German, with optional Cyrillic place names.
- Load your own full-map image. The app fits it over the terrain and keeps it only on your PC.
- Road corrections, walls and fences that you draw are shared with your group.
- A big red break button with a countdown and an alarm, for when someone goes AFK. It's an inside joke that turned out to be useful.

## Set up an online group

One person does this once. It uses Firebase, Google's database service, which has a free plan. The project belongs to you, not to the author of this app.

1. In the **Markers** tab, click **Create online group**. The app shows these same steps.
2. Create a Firebase project at `console.firebase.google.com`. You don't need Analytics.
3. Open **Authentication**, click **Get started** and enable **Email/Password**.
4. Create a **Realtime Database** (not Firestore) in locked mode.
5. In the app, click **Copy rules**. Paste them in the database's **Rules** tab, replacing everything there, and click **Publish**.
6. In the project settings, register a web app and copy the `firebaseConfig` block. Paste it in Baliza 3D, enter your name, email and a password, and click **Create group**.

### Invite your friends

- Click **Invite teammates**, then **Copy invite**, and send it to them privately.
- They open the app, click **Join with an invite**, paste it and create their own account.
- Never post the invite or your Firebase configuration in this repository: anyone who has it can join your group.

### Manage the group

- The host can block a teammate with **Manage**, or replace the invite with **Change code**.
- Each marker can be set to **Only I can change it** or **Hide from teammates**.
- To sign in on another PC, use the access code under **Sign in from another PC**.

### No internet service? Use your PC as the server

- Click **Use this PC as the server** and allow private networks if Windows asks.
- Your friends open the address you send them in Chrome or Edge. It works on the same network, or over a VPN such as Tailscale, while your app is open.

## Controls

- **Move:** drag.
- **Rotate and tilt:** drag with the right button.
- **Zoom:** mouse wheel.
- **Add a marker:** double-click the map.
- **Face north:** N button.

## Accuracy

- **Official:** positions of buildings, loot, zones, vehicles, events and animals come from the public server files. A modded server can be different.
- **Measured on maps:** roads, tracks, coastline, forests, fields, power lines, castle walls, building sizes and about 70 buildings that hold no loot.
- **Estimated:** roof shapes, the finish of castles, rocks and pylons, the spacing of some pylons in Chernarus and the radius of dynamic gas zones.
- **Labels:** "possible" marks places where something can spawn, not where it is right now. "Made up" marks decoration.

This app is still in its first version and may contain bugs. If anything happens, just close and reopen the app. Please leave your suggestions for improvements and bug reports in the comments—thank you very much!

This project is ad-free, 100% free, and has no subscriptions.

## Credits and licenses

- Made by **el Drake**. The app's own code, textures and models are original. Please ask before reusing them.
- Game data adapted from [DayZ-Central-Economy](https://github.com/BohemiaInteractive/DayZ-Central-Economy), (c) Bohemia Interactive a.s., under the [ADPL-SA](https://www.bohemia.net/community/licenses) license: non-commercial use only, for Arma and DayZ only, and adapted data keeps the same license.
- Chernarus place names and coordinates: [Community Online Tools](https://github.com/Jacob-Mango/DayZ-CommunityOnlineTools), CC BY-SA 4.0.
- Livonia was measured on a map photo by Greenfist. Chernarus was measured on two maps whose author has not been identified. None of them is included. If you made them, please open an issue so that you can be credited.
- Built with [Three.js](https://threejs.org/) and [Electron](https://www.electronjs.org/), both MIT.
- DAYZ is a registered trademark of Bohemia Interactive a.s.

Map preview : <img width="1581" height="889" alt="Livonia map preview" src="https://github.com/user-attachments/assets/47dc380c-7d30-4b56-bfdc-ffe89e4e7e2e" />
