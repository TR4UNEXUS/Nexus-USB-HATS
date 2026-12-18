# Nexus USB HATS

Play from external USB storage or an SMB or NFS share on a compatible modified Nintendo Switch.

**Nexus Atmosphere 1.12.3 NX5.1 · Switch firmware 23.6.0 support · Hekate 6.5.6 / Nyx 1.9.5 · Nexus Manager 0.2.93**

[Download the latest release](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/latest) · [What's changed](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/tag/vNX5.1) · [Report a problem](https://github.com/TR4UNEXUS/Nexus-USB-HATS/issues)

Keep a larger game library on an external HDD, SSD or USB flash drive. Your microSD card still holds the console setup and the information that connects your USB library to the system.

## Choose a pack

Select **one** NX5.1 pack for your microSD card. Every edition includes the Nexus USB firmware, Manager as an NRO and installable NSP, CyberFoil Nexus, and the USB Content overlay with coloured notifications.

| Download | What you get |
| --- | --- |
| [Standard No-HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-Standard-No-HOC.zip) | Standard menus and splash. Choose this for USB and network play with the usual clock settings. |
| [Standard HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-Standard-HOC.zip) | Standard menus and splash, with Horizon OC clock controls. |
| [Nexus-themed HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-Nexus-Themed-HOC.zip) | Horizon OC with the Nexus Hekate menu, launch icons and full-screen purple splash. |
| [Nexus-themed HOC + Xenosphere](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-Nexus-Themed-HOC-Xenosphere.zip) | Adds Xenosphere and Vista on emuMMC. Keeps the usual HOME menu. |
| [Nexus-themed HOC + Xenosphere + CardsNX](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-Nexus-Themed-HOC-Xenosphere-CardsNX.zip) | Includes Xenosphere and Vista on emuMMC, plus the CardsNX HOME menu on both CFW entries. |

For Vista, open **Hekate → Launch → CFW (emuMMC)** in either Xenosphere edition. The sysMMC entry uses standard NX5.1.

## Install or update from Switch, Windows or Mac

The installers download the latest packs from this repository. Select your pack and follow the app's installation steps.

| Installer | Download and use |
| --- | --- |
| **Switch — HOME menu** | [Nexus HATS Installer 1.0.7 NSP](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-HATS-Installer-1.0.7.nsp). Install it with your usual NSP installer. |
| **Switch — homebrew menu** | [Nexus HATS Installer 1.0.7 ZIP](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-HATS-Installer-1.0.7.zip). Extract onto the SD card and keep the support files together. |
| **Windows** | [Nexus HATS Desktop for Windows](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-HATS-Desktop.x64.exe). Run the standalone 64-bit EXE. It includes the required .NET files. |
| **Mac** | [Nexus HATS Desktop for Mac](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-HATS-Desktop-Universal.dmg). Supports Apple Silicon and Intel Macs on macOS 14 or later. Drag the app to Applications. |

**Update the installer before upgrading your pack.** The installers preserve the USB mappings in `atmosphere/usb_content`, HOME badge data in `atmosphere/usb_badges`, and related repair/recovery files. They also prevent a downloaded pack from replacing these with another card's library data. HOC and supported system modules remain updateable.

Windows and Mac use the same [protection file](hats-exclusions.json). The Switch installer includes matching USB-library protections. These protections preserve existing data and do not recreate files that were already deleted.

The Mac app is not notarised. On first launch, macOS may require approval in **System Settings > Privacy & Security**.

## What changed

- NX5.1 adds an optional check for rebuilt network games. It targets an issue where some LZ4-compressed NSPs worked from USB but failed to launch over SMB. **The launch fix still needs confirmation on a real Switch.**
- Each NX5.1 pack includes **Nexus Manager 0.2.93** for the homebrew menu and HOME. [PC Manager 0.1.52](https://github.com/TR4UNEXUS/Nexus-Manager-PC/releases/tag/v0.1.52) recognises the new version number.
- **RoomCircuit 0.9.21** starts when you choose Start RoomCircuit. NX-FanControl is no longer bundled in NX5.1. Extracting a ZIP over an existing card can leave older modules in place.

## How to update

Back up your microSD card. Choose one pack, merge it into the card root and restart through **Hekate → Launch**. Keep your Nintendo, emuMMC and USB library folders. If you use Manager on HOME, run its app update or install the included `install/Nexus-Manager-0.2.93.nsp`. Copying the ZIP updates the homebrew app only.

## Trying a rebuilt game over SMB

1. Open Nexus Manager **0.2.93**. If you trust your own files, open **Install games** and enable **Allow modified game headers** and **Verify rebuilt network games**. Leave these options off for normal games.
2. Choose **Direct Play → SMB**, save the link on **microSD** and link the game folder again, even if it already appears on HOME.
3. The first check can read the entire game. It stays on your server. Keep the server online when launching. File checks cannot confirm who made a package.

If a game still fails, include the edition, game, update version and the stage that failed. Share the relevant lines from `/switch/nexusmanager/nexus.log` and any matching crash report after removing personal details, server addresses and passwords.

### RoomCircuit 0.9.21

If you use `ldn_mitm`, back up `atmosphere/contents/4200000000000010` before updating. RoomCircuit uses this folder.

#### Before you play

1. Connect both consoles to the internet and use the same game update. Close the game before starting RoomCircuit.
2. Open the homebrew menu, select **Start RoomCircuit** and press **A**. If needed, hold **R** while launching a game to open the full homebrew menu. If the starter says the service is on but the lobby doesn’t open, select **RoomCircuit** from the menu.
3. Host or join a room, then open the game and choose **Local Wireless**. During a game, press both sticks together (**LS + RS**) to open Ultrahand and select **RoomCircuit**. If you changed your shortcut, use your own.

**To turn it off**, restart the Switch. Closing the app or using sleep mode keeps the service running. If typing still freezes, restart and try DBI or Sphaira before starting RoomCircuit. Please report which app you used and whether RoomCircuit was running.

#### Host a game

1. In the RoomCircuit lobby, press **Y** beside **Hosting line**. Pick a server with a low ping and press **A**.
2. Start your game, choose **Local Wireless** and create a room.
3. If you set a password, open RoomCircuit again and press **Y** beside **My room**. You can share it in the lobby or keep it hidden and tell your friends privately.

#### Join a friend

1. Select your friend’s room in the RoomCircuit lobby and press **A**. If your game is already open, you can use **Ultrahand → RoomCircuit → Join room**.
2. Return to the game, open **Local Wireless** and search for the room. Enter the password if prompted.

**Using a link code?** Both players should choose the same RoomCircuit server, enter the same code in the game and start local matchmaking.

If a room doesn’t appear, check that both players are on the same server and game update. See the [RoomCircuit guide](https://github.com/SEc-123/Roomcircuit_lanywhere-selfhost#play) for more help. Installing a separate RoomCircuit update may replace the Nexus patch.

## Included versions

| Component | Current pack |
| --- | --- |
| Nexus Atmosphere | **1.12.3 NX5.1**, targeting Switch firmware **23.6.0** |
| Hekate / Nyx | **6.5.6 / 1.9.5**, official or custom Nexus appearance |
| CyberFoil Nexus | **1.5.1** (Nexus revision 2), included in all five packs |
| Nexus Manager | **0.2.93**, NRO and native NSP |
| Horizon OC | **2.6.2**, separate from Nexus USB, all HOC editions |
| Nexus USB Content overlay | **1.3.3**, drive information, coloured notifications and safe eject |
| RoomCircuit | **0.9.21**, started on demand |
| sys-patch | **1.6.3.0** |
| HATS installers | **1.0.7** for Switch and the standalone Windows and Mac installers |

## Getting started

You need a compatible modified Switch, a microSD card and either a powered USB drive or a reachable SMB or NFS share. Keep the drive connected while installing or playing its games. The pack does not install a Switch system firmware update or create an emuMMC for you.

1. Use an installer above, or shut down the Switch and extract **one** pack to the microSD root, replacing matching files. Preserve your Nintendo and emuMMC folders, USB mappings, saves, mods and cheats.
2. Boot through **Hekate > Launch** and choose your normal CFW entry. Use the included `payload.bin` for RCM injection. The emuMMC entry requires an existing emuMMC setup.
3. Open Nexus Manager from the homebrew menu. For its HOME-menu version, install **`install/Nexus-Manager-0.2.93.nsp`** from the pack. Copying the pack updates the NRO. It does not automatically reinstall the HOME-menu NSP.

When switching from an older HOC pack to No-HOC, disable the old HOC module's `atmosphere/contents/00FF0000636C6BFF/flags/boot2.flag`. If an old custom background remains, rename or remove `bootloader/res/background.bmp`. Extracting a new ZIP does not remove leftover modules or theme files.

The release packs do not include games, personal console keys, saves, backups or another user's USB mappings. GitHub's automatic **Source code** archives contain repository documentation. Download the ZIP for your edition from the table above.

## Other downloads

- [Nexus Manager for PC 0.1.52](https://github.com/TR4UNEXUS/Nexus-Manager-PC/releases/tag/v0.1.52) for Windows, macOS (Intel and Apple Silicon), and Linux (x64 and ARM64).

- [Nexus Manager 0.2.93 — NSP and NRO](https://github.com/TechRepairs4U/Nexus-Manager/releases/tag/v0.2.93) for updating the app separately.
- [Nexus USB Formatter 1.6.1 for Windows](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-USB-Formatter-1.6.1-Windows.zip). Formatting erases the selected drive.
- [SHA-256 checksums](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/SHA256SUMS.txt) for the current release downloads.

## Source and contributions

The [NX5.1 firmware source changes](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-source.patch) apply to [the NX5 source](https://github.com/TR4UNEXUS/Nexus-Atmosphere/tree/7a3efa934342f01512ee1a37513f94562ff40189).

Help with building, testing and improving Nexus is welcome. Bug reports, documentation, code contributions and ideas for making the apps easier to use are appreciated.

| Project | Repository |
| --- | --- |
| Nexus Atmosphere firmware | [Nexus-Atmosphere](https://github.com/TR4UNEXUS/Nexus-Atmosphere) |
| Nexus USB driver and integration | [Nexus-USB-Firmware](https://github.com/TR4UNEXUS/Nexus-USB-Firmware) |
| PC Manager | [Nexus-Manager-PC](https://github.com/TR4UNEXUS/Nexus-Manager-PC) |
| Switch HATS Installer | [Nexus-HATS-Installer](https://github.com/TR4UNEXUS/Nexus-HATS-Installer) |
| Windows and Mac HATS Installer | [Nexus-HATS-Desktop](https://github.com/TR4UNEXUS/Nexus-HATS-Desktop) |

[Nexus Manager releases](https://github.com/TechRepairs4U/Nexus-Manager/releases) use a separate auto-update feed. Manager 0.2.93 is included in this HATS release and its standalone download above. The [Manager source repository](https://github.com/TR4UNEXUS/Nexus-Manager-Source) is maintained separately.

For a problem report, include the pack version, Switch firmware, HOC or No-HOC, whether the game is on SD or USB, and the exact error. Share relevant logs after removing personal information.

## Support Nexus

If Nexus has been useful to you, consider [buying me a coffee](https://www.buymeacoffee.com/TechRepairs4u). Your support gives me more time to build new features and test fixes. Thanks for supporting my work!

<a href="https://www.buymeacoffee.com/TechRepairs4u"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="217" height="60"></a>

## Credits

Maintained by **TR4UNEXUS / TechRepairs4U**. Thanks to the [Atmosphere team](https://github.com/Atmosphere-NX/Atmosphere), [CTCaer and Hekate contributors](https://github.com/CTCaer/hekate), and the authors of the included HOC, overlay, sys-patch and homebrew components.

Third-party authorship and licence notices are retained in the packs and installer projects.
