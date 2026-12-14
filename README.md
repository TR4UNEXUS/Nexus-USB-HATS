# Nexus USB HATS

Play from external USB storage or an SMB or NFS share on a compatible modified Nintendo Switch.

**Nexus Atmosphere 1.12.3 NX5 · Switch firmware 23.6.0 support · Hekate 6.5.6 / Nyx 1.9.5 · Nexus Manager 0.2.89**

[Download the latest release](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/latest) · [What's changed](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/tag/vNX5) · [Report a problem](https://github.com/TR4UNEXUS/Nexus-USB-HATS/issues)

Keep a larger game library on an external HDD, SSD or USB flash drive. Your microSD card still holds the console setup and the information that connects your USB library to the system.

## Choose a pack

Select **one** NX5 pack for your microSD card. Every edition includes the Nexus USB firmware, Manager as an NRO and installable NSP, CyberFoil Nexus, and the USB Content overlay with coloured notifications.

| Download | What you get |
| --- | --- |
| [Standard No-HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-NX5-Standard-No-HOC.zip) | Standard menus and splash. Choose this for USB and network play with the usual clock settings. |
| [Standard HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-NX5-Standard-HOC.zip) | Standard menus and splash, with Horizon OC clock controls. |
| [Nexus-themed HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-NX5-Nexus-Themed-HOC.zip) | Horizon OC with the Nexus Hekate menu, launch icons and full-screen purple splash. |
| [Nexus-themed HOC + Xenosphere](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-NX5-Nexus-Themed-HOC-Xenosphere.zip) | Adds Xenosphere and Vista on emuMMC. Keeps the usual HOME menu. |
| [Nexus-themed HOC + Xenosphere + CardsNX](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-NX5-Nexus-Themed-HOC-Xenosphere-CardsNX.zip) | Includes Xenosphere and Vista on emuMMC, plus the CardsNX HOME menu on both CFW entries. |

For Vista, open **Hekate → Launch → CFW (emuMMC)** in either Xenosphere edition. The sysMMC entry uses standard NX5.

## Install or update from Switch, Windows or Mac

The installers download the latest packs from this repository. Select your pack and follow the app's installation steps.

| Installer | Download and use |
| --- | --- |
| **Switch — HOME menu** | [Nexus HATS Installer 1.0.5 NSP](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-HATS-Installer-1.0.5.nsp). Install it with your usual NSP installer. |
| **Switch — homebrew menu** | [Nexus HATS Installer 1.0.5 ZIP](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-HATS-Installer-1.0.5.zip). Extract onto the SD card and keep the support files together. |
| **Windows** | [Nexus HATS Desktop 1.0.2](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-HATS-Desktop.x64.exe). Run the standalone 64-bit EXE; no separate .NET installation is needed. |
| **Mac** | [Nexus HATS Desktop 1.0.1 DMG](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-HATS-Desktop-Universal.dmg). Supports Apple Silicon and Intel Macs on macOS 14 or later. Drag the app to Applications. |

**Update the installer before upgrading your pack.** The installers preserve the USB mappings in `atmosphere/usb_content`, HOME badge data in `atmosphere/usb_badges`, and related repair/recovery files. They also prevent a downloaded pack from replacing these with another card's library data. HOC and supported system modules remain updateable.

Windows and Mac use the same [protection file](hats-exclusions.json); the Switch installer includes matching USB-library protections. These protections preserve existing data and do not recreate files that were already deleted.

The Mac app is not notarised. On first launch, macOS may require approval in **System Settings > Privacy & Security**.

## What's new in NX5

- NX5 supports Switch firmware **23.6.0** with Nexus Atmosphere **1.12.3** and Hekate **6.5.6**.
- All five packs start **SaltyNX 2.1.4 Games Only**. It uses a list of 9,703 game IDs and skips system applets, detected homebrew and unlisted titles. Games outside the list run without SaltyNX features.
- The filter is designed to prevent keyboard freezes when you press OK in apps like DBI. It passed automated checks. Please let us know how it works on your console.
- **Nexus Manager 0.2.89** adds NX5 support for PC imports and improves handling of game names and streamed installs. The Windows, Mac and Linux downloads include **PC Manager 0.1.48**.
- HOC editions include Horizon OC **2.6.2**. The themed editions use the full-screen purple **1280 × 720** splash in Atmosphère. All editions include NX-FanControl and the USB Content overlay.

Back up your microSD before updating. If you have custom SaltyNX exceptions, keep a copy of `SaltySD/exceptions.txt` before manually extracting the ZIP. Boot from **Hekate → Launch**. To update Manager on HOME, install `install/Nexus-Manager-0.2.89.nsp` as well.

**If the keyboard still freezes**, power off and rename `atmosphere/contents/0000000000534C56/flags/boot2.flag` to `boot2.flag.off` on the microSD, then restart. This disables SaltyNX and its plugins. Restore the filename and reboot to turn them back on.

[Report a problem](https://github.com/TR4UNEXUS/Nexus-USB-HATS/issues) with the pack name, firmware, app or game, and steps to reproduce it. For keyboard freezes include how you opened the app and whether turning off SaltyNX helped. Remove personal details and server addresses from logs before posting.

**Nextendo users:** after updating HATS, reopen Prelude, reapply Nextendo mode and follow its restart instructions. A pack update can replace the network settings it needs. The relevant DNS and mod-loading paths are retained, but Nextendo's own firmware restrictions still apply. See [Prelude's source and setup information](https://git.nextendo.network/NextendoNetwork/Prelude-Nextendo).

## Included versions

| Component | Current pack |
| --- | --- |
| Nexus Atmosphere | **1.12.3 NX5**, targeting Switch firmware **23.6.0** |
| Hekate / Nyx | **6.5.6 / 1.9.5**, official or custom Nexus appearance |
| CyberFoil Nexus | **1.5.1** (Nexus revision 2), included in all five packs |
| Nexus Manager | **0.2.89**, NRO and native NSP |
| Horizon OC | **2.6.2**, separate from Nexus USB, all HOC editions |
| Nexus USB Content overlay | **1.3.3**, drive information, coloured notifications and safe eject |
| SaltyNX | **2.1.4 Games Only**, enabled at startup |
| NX-FanControl | **1.1.0**, service and Ultrahand overlay |
| sys-patch | **1.6.3.0** |
| HATS installers | **1.0.5** for Switch, **1.0.2** for Windows and **1.0.1** for Mac |

## Getting started

You need a compatible modified Switch, a microSD card and either a powered USB drive or a reachable SMB or NFS share. Keep the drive connected while installing or playing its games. The pack does not install a Switch system firmware update or create an emuMMC for you.

1. Use an installer above, or shut down the Switch and extract **one** pack to the microSD root, replacing matching files. Preserve your Nintendo and emuMMC folders, USB mappings, saves, mods and cheats.
2. Boot through **Hekate > Launch** and choose your normal CFW entry. Use the included `payload.bin` for RCM injection. The emuMMC entry requires an existing emuMMC setup.
3. Open Nexus Manager from the homebrew menu. For its HOME-menu version, install **`install/Nexus-Manager-0.2.89.nsp`** from the pack. Copying the pack updates the NRO; it does not automatically reinstall the HOME-menu NSP.

When switching from an older HOC pack to No-HOC, disable the old HOC module's `atmosphere/contents/00FF0000636C6BFF/flags/boot2.flag`. If an old custom background remains, rename or remove `bootloader/res/background.bmp`. Extracting a new ZIP does not remove leftover modules or theme files.

The release packs do not include games, personal console keys, saves, backups or another user's USB mappings. GitHub's automatic **Source code** archives contain repository documentation, not the Switch pack.

## Other downloads

- [Nexus Manager for PC 0.1.48](https://github.com/TR4UNEXUS/Nexus-Manager-PC/releases/tag/v0.1.48) for Windows, macOS (Intel and Apple Silicon), and Linux (x64 and ARM64).

- [Nexus Manager 0.2.89 — NSP and NRO](https://github.com/TechRepairs4U/Nexus-Manager/releases/tag/v0.2.89) for updating the app separately.
- [Nexus USB Formatter 1.6.1 for Windows](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-USB-Formatter-1.6.1-Windows.zip). Formatting erases the selected drive.
- [SHA-256 checksums](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/SHA256SUMS.txt) for the current release downloads.

## Source and contributions

Help with building, testing and improving Nexus is welcome. Bug reports, documentation, code contributions and ideas for making the apps easier to use are appreciated.

| Project | Repository |
| --- | --- |
| Nexus Atmosphere firmware | [Nexus-Atmosphere](https://github.com/TR4UNEXUS/Nexus-Atmosphere) |
| Nexus USB driver and integration | [Nexus-USB-Firmware](https://github.com/TR4UNEXUS/Nexus-USB-Firmware) |
| Switch HATS Installer | [Nexus-HATS-Installer](https://github.com/TR4UNEXUS/Nexus-HATS-Installer) |
| Windows and Mac HATS Installer | [Nexus-HATS-Desktop](https://github.com/TR4UNEXUS/Nexus-HATS-Desktop) |

[Nexus Manager releases](https://github.com/TechRepairs4U/Nexus-Manager/releases) use a separate auto-update feed. Manager 0.2.89 is included in this HATS release and its standalone download above. The [Manager source repository](https://github.com/TR4UNEXUS/Nexus-Manager-Source) is maintained separately.

For a problem report, include the pack version, Switch firmware, HOC or No-HOC, whether the game is on SD or USB, and the exact error. Share relevant logs after removing personal information.

## Support Nexus

If Nexus has been useful to you, consider [buying me a coffee](https://www.buymeacoffee.com/TechRepairs4u). Your support gives me more time to build new features and test fixes. Thanks for supporting my work!

<a href="https://www.buymeacoffee.com/TechRepairs4u"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="217" height="60"></a>

## Credits

Maintained by **TR4UNEXUS / TechRepairs4U**. Thanks to the [Atmosphere team](https://github.com/Atmosphere-NX/Atmosphere), [CTCaer and Hekate contributors](https://github.com/CTCaer/hekate), and the authors of the included HOC, overlay, sys-patch and homebrew components.

Third-party authorship and licence notices are retained in the packs and installer projects.
