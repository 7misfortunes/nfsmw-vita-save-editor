# NFS Most Wanted Vita Save Editor

**A save editor and vehicle customization tool for the [Need for Speed: Most Wanted (2005) PS Vita port](https://github.com/germanalvarez15/nfsmw-vita).**

Edit your career data, manage your garage and Blacklist progress, fine-tune vehicle performance and handling, and customize almost every aspect of your cars — from body kits and paint to vinyls, decals, and dashboard gauges.

🌐 [**Launch Save Editor**](https://7misfortunes.github.io/nfsmw-vita-save-editor/)

📦 [**Download Standalone HTML Version**](https://raw.githubusercontent.com/7misfortunes/nfsmw-vita-save-editor/main/index.html)

The interface is available in **English and Russian**. English is selected by default; use the language switch in the top-right corner to change it.

## Interface

The editor is styled after the in-game **Rap Sheet**: a player record, a main menu, and separate sections for Profile, Tokens, Garage, Unlock in Game, Blacklist, Statistics, and Tools. It works on both phones and desktop browsers.

The idea for this design is not original: it was inspired by [x07x08/nfsmw-save-editor](https://github.com/x07x08/nfsmw-save-editor), a save editor styled after the Rap Sheet screen from the game.

## Features

### 💰 Career & Profile

- Edit your cash balance.
- Change your profile name.
- Modify individual vehicle bounty.
- Adjust vehicle heat levels.
- Edit pursuit escapes, arrests, and vehicle strike counts.
- View your Blacklist position and bounty accumulated from sold vehicles.

**Note:** The editor modifies bounty values for individual vehicles. The sold-vehicle bounty is displayed separately. Overall career bounty is calculated by the game.

### 🎟️ Tokens & Bonuses

Manage all three token categories:

- **Junkman Performance:** Engine, Transmission, Suspension, Nitrous, Tires, Brakes, and Turbo.
- **Junkman Visual:** Body Kits, Spoilers, Rims, Hoods, Roof Scoops, Paint, Vinyls, Decals, and Gauges.
- **Police Tokens:** Jail Release, Extra Strike (Impound), and Impounded Car Return.

### 🚗 Garage Management

- Add vehicles to your career garage.
- Replace existing vehicles with other models.
- Make any career vehicle the current one.
- Remove vehicles from your garage.
- Optionally preserve a removed vehicle's bounty and police record, as if it had been sold in-game. No money is awarded.

The vehicle catalog includes:

- Standard race cars.
- Blacklist boss cars.
- Bonus and special vehicle variants.
- Police vehicles.
- Civilian traffic vehicles.
- Emergency and service vehicles.
- Hidden and experimental vehicles.
- Vehicles never intended to be player-controlled, including a helicopter and a logging truck.

The current vehicle and the last remaining vehicle cannot be removed.

**Quick Race Garage**

A separate list of up to 20 cars that does not use career slots.

- Add vehicles from the catalog directly.
- Copy a career car to Quick Race, or a Quick Race car to the career garage. Parts and tuning are copied, and the original stays in place.
- Remove Quick Race cars.

### 🔧 Performance Tuning

Customize each supported vehicle individually.

Seven performance categories are available:

1. Engine
2. Transmission
3. Suspension
4. Nitrous (NOS)
5. Tires
6. Brakes
7. Turbo

- Adjust upgrade levels within vehicle-specific limits.
- Enable or disable installed Junkman upgrades.
- Apply maximum available upgrade levels with one click.

Vehicles that do not support regular performance upgrades have their tuning controls disabled.

### 🎚️ Tuning Sliders

- Three tuning sets per car, plus a choice of the active set.
- Seven sliders: Steering, Handling, Brakes, Ride Height, Aerodynamics, Nitrous, and Turbo, each with an explanation of what it does.
- Values beyond the in-game range of −5 to +5 are allowed.
- Presets for regular races: Circuit and Sprint, Speedtrap, Tollbooth, and Drag.
- Experimental presets: Bigfoot, Vacuum, and Glider.
- Reset a set to zero with one button.

### 🎨 Vehicle Customization

The editor provides extensive visual customization options.

**Styling**

- Body kits: Stock and Body 1–5.
- Spoilers: Multiple spoiler sets, including standard, hatchback, Porsche, and Carrera variants.
- Rims: 164 available options, including stock wheels.
- Hoods: 35 options.
- Roof scoops: 67 options.

A checkmark identifies spoiler sets confirmed to fit a particular vehicle. Other combinations are experimental and may not fit correctly.

**Finishes**

- Paint: 200 options across Gloss, Metallic, Pearl, Matte, and Chrome finishes.
- Vinyls: 155 designs, including Blacklist boss vinyls, country flags, and hidden variants.
- Two independently adjustable vinyl colors, plus two experimental ones (3 and 4).
- Rim paint: Factory finish and 60 color options.
- Window tint: Stock and 30 color options.
- Door numbers: Choose any number from 00 to 99, or remove the number.

**Decals**

- 103 decal brands, available in black and white.
- Windshield and rear window decals.
- Six decal slots on each door.
- One decal slot on each rear quarter panel.
- Experimental extra slots for the windshield, rear window, and rear quarters.

**Dashboard Gauges**

- 11 gauge styles.
- Independent colors for the gauge face, needle, and markings.

**Experimental**

- Hide parts such as the driver, cabin, lights, hood, or wheels.
- Write raw values to any of the 139 part slots. **Dangerous:** a wrong value can break the car or crash the game.

Some visual options may not work correctly on every vehicle. Experimental vinyls and incompatible parts may fail to display as intended.

### 💾 Builds

- Copy styling, tuning, and finishes from one career car to another.
- Save a build to a file and load it on any car or profile. Settings the target car does not support are skipped.

### 🏴 Blacklist

- View races, milestones, speed traps, and boss races, and mark unlocked events as completed or reset them.
- Meet the boss requirements with one button. Any missing bounty is added to your current car.
- Jump forward to any rival or go back to a beaten one.
- Claim rival rewards, including the rival's car. The cash reward is not included.

Once the career is completed, Blacklist progress is view-only.

### 🔓 Unlock in Game

- All parts and Junkman parts in the tuning shop, or shop items for the current rival.
- Bonus cars in the dealership.
- All Quick Race and online tracks, and all career races.
- Junkman parts in Quick Race (Burger King challenge reward).
- The "career completed" flag.

### 📊 Statistics & Hall of Fame

Edit the odometer, race, pursuit, online, and drag statistics, and the five pursuit Hall of Fame records. These values are display-only and do not affect gameplay.

### 🛟 History, Backups & Comparison

- Undo and redo applied changes, and download the action log.
- Automatic backups in your browser: the loaded original and each downloaded result (last 30).
- Compare the current save with the original or another file, and download the report.

## How to Use

The editor runs directly in your web browser. No additional software installation is required.

### Option 1: Online Version

1. Open the [Save Editor](https://7misfortunes.github.io/nfsmw-vita-save-editor/).
2. Click **Choose File** and select your profile from `ux0:data/nfsmw/save/`.
3. Edit the desired values and vehicle settings.
4. Click **Download Modified Save**.
5. Copy the modified file back to `ux0:data/nfsmw/save/`, replacing the original.

**Important:** Keep the original filename. If you change your profile name, remove or move the old profile from the save directory first. Always keep a backup of your original save.

### Option 2: Standalone HTML Version

1. Download [`index.html`](https://raw.githubusercontent.com/7misfortunes/nfsmw-vita-save-editor/main/index.html).
2. Open the file in any modern web browser.
3. Follow the same steps as with the online version.

The standalone version works without an internet connection once downloaded.

## Compatibility & Safety

- Designed exclusively for save files from the PS Vita version of NFS Most Wanted.
- Supported profile size: **62,669 bytes**.
- PS2 save files (`.psu`, `.max`) and PC saves are not supported.
- All save processing happens locally in your browser. Your save data is never uploaded to a server.
- **Always create a backup of your original save before making any changes!**

## ⚠️ Known Issues & Limitations

1. **Performance upgrade restrictions.** Some vehicles, such as the Camaro, are not designed to support regular performance upgrades. Attempting to install unsupported parts through the in-game shop may cause the game to crash.

2. **Heat level restrictions.** If you set a heat level higher than the one currently unlocked in your career, the game will reset it to the highest level allowed by your progress when a pursuit starts.

3. **Police helicopter.** The helicopter cannot be properly controlled. It does not respond to input, and you cannot return to the menu. Restarting the game is required.

4. **Missing engine sounds.** The Fire Truck, Cross's Corvette, and Logging Truck have no engine sound. This has been observed during testing.

5. **Logging truck instability.** Driving the Logging Truck may cause the game to crash. The issue may be related to detaching its trailer, but this has not been confirmed.

6. **Experimental visual parts.** Some spoilers, vinyls, and other customization options may not fit or display correctly on certain vehicles. Parts marked as compatible have been tested; other combinations are experimental.

7. **Tuning sliders.** The game was not designed for values beyond ±5, and the car may become uncontrollable. The in-game menu clamps a slider back to ±5 as soon as you touch it.

8. **Career changes.** Unlocking all career races may break the progression order. The final fight against Razor has not been tested.

**Not all experimental vehicles and customization combinations have been tested.** Experiment at your own risk and always keep a backup of your save file.

## Credits & Sources

This project builds upon community research into the save file format, game decompilation, and existing open-source tools.

- [nfs-mw-save-editor](https://github.com/sprintstate/nfs-mw-save-editor) — by sprintstate and contributors. Parts database, tuning restrictions, and vehicle model identifiers. Data adapted for this project. Original project licensed under GPL-3.0.
- [NFSMW-CrossSave](https://github.com/ChatProductions/NFSMW-CrossSave) — research into the Vita save format and corresponding offsets.
- [NFS Most Wanted Decompilation](https://github.com/dbalatoni13/nfsmw) — game data structures and internal logic.
- [nfsmw-save-editor](https://github.com/x07x08/nfsmw-save-editor) — by x07x08. Inspiration for the Rap Sheet interface design.

Special thanks to everyone researching the technical side of the game and sharing their work with the community.

## License

This project is distributed under the [GNU General Public License v3.0](LICENSE).

This software is provided **without any warranty**.
