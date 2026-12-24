# BetterHurtCam for Horizon

Tones down, changes or turns off the camera tilt when you get hurt.

This is an unofficial port of the Fabric mod **[BetterHurtCam](https://modrinth.com/mod/betterhurtcam)** by **uku3lig** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-better-hurt-cam/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/betterhurtcam> |
| Source code | <https://github.com/uku3lig/betterhurtcam> |

![Taking a hit with the softer tilt](screenshots/hurt.jpg)

## What it does

- **Set the strength** of the hurt tilt, or turn it off. It starts at 0.3 of the normal strength.
- **Two tilt types**: the modern one that follows the hit's direction, or the old straight one.
- **Stop the hearts from blinking** if that bothers you.
- **Keys**: F8 turns it on or off, F7 and F6 change the strength.

## How to use it

Open **Options > Mods > BetterHurtCam > Config**.

## Screenshots

All taken in game with this port.

| ![The settings screen](screenshots/config.jpg) |
| --- |
| The settings screen |

## Good to know

- The `/ukulib` menu isn't included. Use the Mods page instead.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `betterhurtcam-1.15.0.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-better-hurt-cam/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-better-hurt-cam`

## Credits and licence

- **BetterHurtCam** by uku3lig, MIT. 
- **ukulib** by uku3lig ([MPL-2.0](https://github.com/uku3lig/ukulib)), ported along with it.
- **Cloth Config** by shedaniel ([LGPL-3.0](https://github.com/shedaniel/cloth-config)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **MIT**, the original's licence: [LICENSE](LICENSE). Bundled libraries keep their own: [LICENSE-cloth](LICENSE-cloth), [LICENSE-ukulib](LICENSE-ukulib). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
