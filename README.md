# Nexus USB HATS

Play from external USB storage or an SMB or NFS share on a compatible modified Nintendo Switch.

**Nexus Atmosphere 1.12.2 NX4 · Switch firmware 23.5.0 support · Hekate 6.5.5 / Nyx 1.9.5 · Nexus Manager 0.2.86**

[Download the latest release](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/latest) · [What's changed](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/tag/vNX4) · [Report a problem](https://github.com/TR4UNEXUS/Nexus-USB-HATS/issues)

Keep a larger game library on an external HDD, SSD or USB flash drive. Your microSD card still holds the console setup and the information that connects your USB library to the system.

## Choose a pack

Select **one** NX4 pack for your microSD card. Every edition includes the Nexus USB firmware, Manager as an NRO and installable NSP, CyberFoil Nexus, and the USB Content overlay with coloured notifications.

| Download | What you get |
| --- | --- |
| [Standard No-HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-NX4-Standard-No-HOC.zip) | Standard menus and splash. Choose this for USB and network play with the usual clock settings. |
| [Standard HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-NX4-Standard-HOC.zip) | Standard menus and splash, with Horizon OC clock controls. |
| [Nexus-themed HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-NX4-Nexus-Themed-HOC.zip) | Horizon OC with the Nexus Hekate menu, launch icons and full-screen purple splash. |
| [Nexus-themed HOC + Xenosphere](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-NX4-Nexus-Themed-HOC-Xenosphere.zip) | Adds Xenosphere and Vista on emuMMC. Keeps the usual HOME menu. |
| [Nexus-themed HOC + Xenosphere + CardsNX](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-NX4-Nexus-Themed-HOC-Xenosphere-CardsNX.zip) | Includes Xenosphere and Vista on emuMMC, plus the CardsNX HOME menu on both CFW entries. |

For Vista, open **Hekate → Launch → CFW (emuMMC)** in either Xenosphere edition. The sysMMC entry uses standard NX4.

## Install or update from Switch, Windows or Mac

The installers download the latest packs from this repository. Select your pack and follow the app's installation steps.

| Installer | Download and use |
| --- | --- |
| **Switch — HOME menu** | [Nexus HATS Installer 1.0.5 NSP](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-HATS-Installer-1.0.5.nsp). Install it with your usual NSP installer. |
| **Switch — homebrew menu** | [Nexus HATS Installer 1.0.5 ZIP](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-HATS-Installer-1.0.5.zip). Extract onto the SD card and keep the support files together. |
| **Windows** | [Nexus HATS Desktop 1.0.2](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-HATS-Desktop.x64.exe). Run the standalone 64-bit EXE; no separate .NET installation is needed. |
| **Mac** | [Nexus HATS Desktop 1.0.1 DMG](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-HATS-Desktop-Universal.dmg). Supports Apple Silicon and Intel Macs on macOS 14 or later. Drag the app to Applications. |

**Update the installer before upgrading your pack.** The installers preserve the USB mappings in `atmosphere/usb_content`, HOME badge data in `atmosphere/usb_badges`, and related repair/recovery files. They also prevent a downloaded pack from replacing these with another card's library data. HOC and supported system modules remain updateable.

Windows and Mac use the same [protection file](hats-exclusions.json); the Switch installer includes matching USB-library protections. These protections preserve existing data and do not recreate files that were already deleted.

The Mac app is not notarised. On first launch, macOS may require approval in **System Settings > Privacy & Security**.

## What's new in NX4

- Every pack includes **Nexus Manager 0.2.86** for Switch, **CyberFoil Nexus** and the **Nexus USB Content** overlay.
- Open **Ultrahand → NX-FanControl** to see the temperature and adjust the fan. The service retries when the fan controller is busy and the overlay tells you if a change fails.
- The three themed editions show the purple **1280 × 720** splash from Atmosphère. Public packs include the normal Hekate Launch entries for emuMMC, sysMMC and Stock.
- In **Nexus Manager → Direct Play**, select an SMB or NFS game folder to group the base, updates and DLC under one HOME icon. Save the link on microSD to play with USB unplugged. Give the server a fixed IP address or reserve its address in your router. Both CFW Launch entries include the network reader.
- Nexus Manager for PC 0.1.45 can browse the paired Switch’s network shares and link a folder from the desktop.

If something goes wrong, include the pack name, what you were doing, the error and the relevant Nexus logs. For Direct Play, also include the game and where you saved its link. Remove private server and account details before posting. [Report a bug](https://github.com/TR4UNEXUS/Nexus-USB-HATS/issues)

**Nextendo users:** after updating HATS, reopen Prelude, reapply Nextendo mode and follow its restart instructions. A pack update can replace the network settings it needs. The relevant DNS and mod-loading paths are retained, but Nextendo's own firmware restrictions still apply. See [Prelude's source and setup information](https://git.nextendo.network/NextendoNetwork/Prelude-Nextendo).

## Included versions

| Component | Current pack |
| --- | --- |
| Nexus Atmosphere | **1.12.2 NX4**, targeting Switch firmware **23.5.0** |
| Hekate / Nyx | **6.5.5 / 1.9.5**, official or custom Nexus appearance |
| CyberFoil Nexus | **1.5.1** (Nexus revision 2), included in all five packs |
| Nexus Manager | **0.2.86**, NRO and native NSP |
| Horizon OC | **2.6.1**, separate from Nexus USB, all HOC editions |
| Nexus USB Content overlay | **1.3.3**, drive information, coloured notifications and safe eject |
| NX-FanControl | **1.1.0**, service and Ultrahand overlay |
| sys-patch | **1.6.3.0** |
| HATS installers | **1.0.5** for Switch, **1.0.2** for Windows and **1.0.1** for Mac |

## Getting started

You need a compatible modified Switch, a microSD card and either a powered USB drive or a reachable SMB or NFS share. Keep the drive connected while installing or playing its games. The pack does not install a Switch system firmware update or create an emuMMC for you.

1. Use an installer above, or shut down the Switch and extract **one** pack to the microSD root, replacing matching files. Preserve your Nintendo and emuMMC folders, USB mappings, saves, mods and cheats.
2. Boot through **Hekate > Launch** and choose your normal CFW entry. Use the included `payload.bin` for RCM injection. The emuMMC entry requires an existing emuMMC setup.
3. Open Nexus Manager from the homebrew menu. For its HOME-menu version, install **`install/Nexus-Manager-0.2.86.nsp`** from the pack. Copying the pack updates the NRO; it does not automatically reinstall the HOME-menu NSP.

When switching from an older HOC pack to No-HOC, disable the old HOC module's `atmosphere/contents/00FF0000636C6BFF/flags/boot2.flag`. If an old custom background remains, rename or remove `bootloader/res/background.bmp`. Extracting a new ZIP does not remove leftover modules or theme files.

The release packs do not include games, personal console keys, saves, backups or another user's USB mappings. GitHub's automatic **Source code** archives contain repository documentation, not the Switch pack.

## Other downloads

- [Nexus Manager for PC 0.1.45](https://github.com/TR4UNEXUS/Nexus-Manager-PC/releases/tag/v0.1.45) for Windows, macOS (Intel and Apple Silicon), and Linux (x64 and ARM64).

- [Nexus Manager 0.2.86 — NSP and NRO](https://github.com/TechRepairs4U/Nexus-Manager/releases/tag/v0.2.86) for updating the app separately.
- [Nexus USB Formatter 1.6.1 for Windows](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-USB-Formatter-1.6.1-Windows.zip). Formatting erases the selected drive.
- [SHA-256 checksums](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/SHA256SUMS.txt) for the current release downloads.

## Source and contributions

Help with building, testing and improving Nexus is welcome. Bug reports, documentation, code contributions and ideas for making the apps easier to use are appreciated.

| Project | Repository |
| --- | --- |
| Nexus Atmosphere firmware | [Nexus-Atmosphere](https://github.com/TR4UNEXUS/Nexus-Atmosphere) |
| Nexus USB driver and integration | [Nexus-USB-Firmware](https://github.com/TR4UNEXUS/Nexus-USB-Firmware) |
| Switch HATS Installer | [Nexus-HATS-Installer](https://github.com/TR4UNEXUS/Nexus-HATS-Installer) |
| Windows and Mac HATS Installer | [Nexus-HATS-Desktop](https://github.com/TR4UNEXUS/Nexus-HATS-Desktop) |

[Nexus Manager releases](https://github.com/TechRepairs4U/Nexus-Manager/releases) use a separate auto-update feed. Manager 0.2.86 is included in this HATS release and its standalone download above. The [Manager source repository](https://github.com/TR4UNEXUS/Nexus-Manager-Source) is maintained separately.

For a problem report, include the pack version, Switch firmware, HOC or No-HOC, whether the game is on SD or USB, and the exact error. Share relevant logs after removing personal information.

## Support Nexus

If Nexus has been useful to you, consider [buying me a coffee](https://www.buymeacoffee.com/TechRepairs4u). Your support gives me more time to build new features and test fixes. Thanks for supporting my work!

<a href="https://www.buymeacoffee.com/TechRepairs4u"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="217" height="60"></a>

## Credits

Maintained by **TR4UNEXUS / TechRepairs4U**. Thanks to the [Atmosphere team](https://github.com/Atmosphere-NX/Atmosphere), [CTCaer and Hekate contributors](https://github.com/CTCaer/hekate), and the authors of the included HOC, overlay, sys-patch and homebrew components.

Third-party authorship and licence notices are retained in the packs and installer projects.
