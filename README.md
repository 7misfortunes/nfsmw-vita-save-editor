# NFS Most Wanted Vita Save Editor

**A save editor for the [Need for Speed: Most Wanted (2005) PS Vita port](https://github.com/germanalvarez15/nfsmw-vita).**

Edit your career progress, customize vehicles, manage your garage, and experiment with vehicles that were never intended to be driven by the player.

🌐 **[Launch Save Editor](https://7misfortunes.github.io/nfsmw-vita-save-editor/)**

📦 **[Download Standalone HTML Version](https://github.com/7misfortunes/nfsmw-vita-save-editor/blob/main/index.html)**

## Features

### 💰 Money & Progress
- Edit your cash balance.
- Change your total bounty.
- Modify your current heat level.
- Edit the number of pursuits escaped and arrests.
- Modify individual vehicle police records.

### 🎟️ Tokens & Bonuses
- Manage performance and visual upgrade tokens.
- Edit police tokens and additional bonuses.

### 🔧 Vehicle Tuning
- Customize each vehicle in your garage individually.
- Adjust all seven performance categories: Engine, Transmission, Suspension, Tires, Brakes, Nitrous, and Turbo.
- Support for installed Junkman upgrades.
- Vehicle-specific tuning restrictions are taken into account.

### 🚗 Garage & Vehicles
- Add vehicles to your garage.
- Replace existing vehicles.
- Remove vehicles from your garage.
- Choose from a wide range of vehicle models, including:
  - Standard race cars.
  - Blacklist boss cars and special variants.
  - Police vehicles.
  - Civilian traffic vehicles.
  - Emergency and service vehicles, such as fire trucks and ambulances.
  - Experimental vehicles, including a helicopter and a logging truck.

Some vehicles were never intended to be player-controlled. Their functionality and known issues are described in the **Known Issues & Limitations** section below.

### 👤 Profile
- Change your profile name.

---

## How to Use

The editor runs directly in your web browser. No additional software installation is required.

### Option 1: Online Version

1. Open the [Save Editor](https://7misfortunes.github.io/nfsmw-vita-save-editor/).
2. Click **Choose File** and select your profile from `ux0:data/nfsmw/save/`.
3. Edit the desired values.
4. Save and download the modified file.
5. Copy the modified file back to `ux0:data/nfsmw/save/`, replacing the original.

**Important:** Keep the original filename. If you change your profile name, remove or move the old profile from the save directory first. Make sure to back it up before doing so.

### Option 2: Standalone HTML Version

1. Download [`index.html`](https://github.com/7misfortunes/nfsmw-vita-save-editor/blob/main/index.html).
2. Open the file in any modern web browser.
3. Follow the same steps as with the online version.

The standalone version works without an internet connection once downloaded.

### ⚠️ Compatibility & Safety

- This editor is designed exclusively for save files from the PS Vita version of NFS Most Wanted.
- Supported profile size: **62,669 bytes**.
- PS2 save files (`.psu`, `.max`) and PC saves are not supported.
- All operations are performed locally in your browser. Your save data is never uploaded to a server.
- **Always create a backup of your original save before making any changes!**

---

## ⚠️ Known Issues & Limitations

1. **Tuning restrictions.** Adding a vehicle that does not support regular upgrades (such as the Camaro) and then attempting to install parts through the in-game shop may cause the game to crash. This is a game limitation and cannot be fixed by the save editor.

2. **Heat level restrictions.** If you set a heat level higher than the one currently unlocked in your career, the game will reset it to the highest level allowed by your progress when a pursuit starts. For example, if only Heat Level 3 is unlocked, setting Heat Level 5 will not let you play at Heat Level 5.

3. **Police helicopter.** The helicopter cannot be properly controlled. The game does not crash, and music and animations continue playing, but the helicopter does not respond to input. You also cannot return to the menu, so restarting the game is required. Included purely for fun.

4. **Fire truck, Cross's Corvette, and traffic vehicles.** These vehicles are drivable but have no engine sound. The same issue is present in their NPC versions in the original game.

5. **Logging truck.** Driving this vehicle may cause the game to crash. During testing, crashes occurred after varying amounts of driving. The issue may be related to detaching the trailer, but this has not been confirmed. The engine sound is also missing. Included purely for fun.

**Not all experimental vehicles have been tested.** Add them one at a time and always keep a backup of your save file.

---

## Credits & Sources

This project builds upon community research into the save file format, game decompilation, and existing open-source tools.

- [nfs-mw-save-editor](https://github.com/sprintstate/nfs-mw-save-editor) — by sprintstate and contributors. Parts database, tuning restrictions, and vehicle model identifiers. Data adapted for this project. Original project licensed under GPL-3.0.
- [NFSMW-CrossSave](https://github.com/ChatProductions/NFSMW-CrossSave) — research into the Vita save format and corresponding offsets.
- [NFS Most Wanted Decompilation](https://github.com/dbalatoni13/nfsmw) — game data structures and internal logic.

Special thanks to everyone researching the technical side of the game and sharing their work with the community.

## License

This project is distributed under the [GNU General Public License v3.0](LICENSE).

This software is provided **without any warranty**.
