# Nexus USB HATS NX5.1

Choose **one** NX5.1 pack for your microSD card. All five support Switch firmware up to 23.6.0 with Atmosphère 1.12.3.

| Download | What you get |
| --- | --- |
| [Standard No-HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-Standard-No-HOC.zip) | Standard menus and splash. Choose this for USB and network play with the usual clock settings. |
| [Standard HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-Standard-HOC.zip) | Standard menus and splash, with Horizon OC clock controls. |
| [Nexus-themed HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-Nexus-Themed-HOC.zip) | Horizon OC with the Nexus Hekate menu, launch icons and full-screen purple splash. |
| [Nexus-themed HOC + Xenosphere](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-Nexus-Themed-HOC-Xenosphere.zip) | Adds Xenosphere and Vista on emuMMC. Keeps the usual HOME menu. |
| [Nexus-themed HOC + Xenosphere + CardsNX](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-Nexus-Themed-HOC-Xenosphere-CardsNX.zip) | Includes Xenosphere and Vista on emuMMC, plus the CardsNX HOME menu on both CFW entries. |

For Vista, open **Hekate → Launch → CFW (emuMMC)** in either Xenosphere edition. The sysMMC entry uses standard NX5.1.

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


[Report a problem](https://github.com/TR4UNEXUS/Nexus-USB-HATS/issues) · [Switch Manager](https://github.com/TechRepairs4U/Nexus-Manager/releases/tag/v0.2.93) · [Checksums](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/SHA256SUMS.txt)

The [NX5.1 firmware source changes](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5.1/Nexus-NX5.1-source.patch) apply to [the NX5 source](https://github.com/TR4UNEXUS/Nexus-Atmosphere/tree/7a3efa934342f01512ee1a37513f94562ff40189).

[Previous NX5 release](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/tag/vNX5)
