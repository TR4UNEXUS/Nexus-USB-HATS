# Nexus USB HATS NX5

Choose **one** NX5 pack for your microSD card. All five use the same NX5 version number.

| Download | What you get |
| --- | --- |
| [Standard No-HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-NX5-Standard-No-HOC.zip) | Standard menus and splash. Choose this for USB and network play with the usual clock settings. |
| [Standard HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-NX5-Standard-HOC.zip) | Standard menus and splash, with Horizon OC clock controls. |
| [Nexus-themed HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-NX5-Nexus-Themed-HOC.zip) | Horizon OC with the Nexus Hekate menu, launch icons and full-screen purple splash. |
| [Nexus-themed HOC + Xenosphere](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-NX5-Nexus-Themed-HOC-Xenosphere.zip) | Adds Xenosphere and Vista on emuMMC. Keeps the usual HOME menu. |
| [Nexus-themed HOC + Xenosphere + CardsNX](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX5/Nexus-NX5-Nexus-Themed-HOC-Xenosphere-CardsNX.zip) | Includes Xenosphere and Vista on emuMMC, plus the CardsNX HOME menu on both CFW entries. |

For Vista, open **Hekate → Launch → CFW (emuMMC)** in either Xenosphere edition. The sysMMC entry uses standard NX5.

### Changes in NX5

- NX5 supports Switch firmware **23.6.0** with Nexus Atmosphere **1.12.3** and Hekate **6.5.6**.
- All five packs start **SaltyNX 2.1.4 Games Only**. It uses a list of 9,703 game IDs and skips system applets, detected homebrew and unlisted titles. Games outside the list run without SaltyNX features.
- The filter is designed to prevent keyboard freezes when you press OK in apps like DBI. It passed automated checks. Please let us know how it works on your console.
- **Nexus Manager 0.2.89** adds NX5 support for PC imports and improves handling of game names and streamed installs. The Windows, Mac and Linux downloads include **PC Manager 0.1.48**.
- HOC editions include Horizon OC **2.6.2**. The themed editions use the full-screen purple **1280 × 720** splash in Atmosphère. All editions include NX-FanControl and the USB Content overlay.

Back up your microSD before updating. If you have custom SaltyNX exceptions, keep a copy of `SaltySD/exceptions.txt` before manually extracting the ZIP. Boot from **Hekate → Launch**. To update Manager on HOME, install `install/Nexus-Manager-0.2.89.nsp` as well.

**If the keyboard still freezes**, power off and rename `atmosphere/contents/0000000000534C56/flags/boot2.flag` to `boot2.flag.off` on the microSD, then restart. This disables SaltyNX and its plugins. Restore the filename and reboot to turn them back on.

[Report a problem](https://github.com/TR4UNEXUS/Nexus-USB-HATS/issues) with the pack name, firmware, app or game, and steps to reproduce it. For keyboard freezes include how you opened the app and whether turning off SaltyNX helped. Remove personal details and server addresses from logs before posting.

---

# Nexus USB HATS NX4

Choose **one** NX4 pack for your microSD card. All five use the same NX4 version number.

| Download | What you get |
| --- | --- |
| [Standard No-HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-NX4-Standard-No-HOC.zip) | Standard menus and splash. Choose this for USB and network play with the usual clock settings. |
| [Standard HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-NX4-Standard-HOC.zip) | Standard menus and splash, with Horizon OC clock controls. |
| [Nexus-themed HOC](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-NX4-Nexus-Themed-HOC.zip) | Horizon OC with the Nexus Hekate menu, launch icons and full-screen purple splash. |
| [Nexus-themed HOC + Xenosphere](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-NX4-Nexus-Themed-HOC-Xenosphere.zip) | Adds Xenosphere and Vista on emuMMC. Keeps the usual HOME menu. |
| [Nexus-themed HOC + Xenosphere + CardsNX](https://github.com/TR4UNEXUS/Nexus-USB-HATS/releases/download/vNX4/Nexus-NX4-Nexus-Themed-HOC-Xenosphere-CardsNX.zip) | Includes Xenosphere and Vista on emuMMC, plus the CardsNX HOME menu on both CFW entries. |

For Vista, open **Hekate → Launch → CFW (emuMMC)** in either Xenosphere edition. The sysMMC entry uses standard NX4.

### Changes in NX4

- Every pack includes **Nexus Manager 0.2.86** for Switch, **CyberFoil Nexus** and the **Nexus USB Content** overlay.
- Open **Ultrahand → NX-FanControl** to see the temperature and adjust the fan. The service retries when the fan controller is busy and the overlay tells you if a change fails.
- The three themed editions show the purple **1280 × 720** splash from Atmosphère. Public packs include the normal Hekate Launch entries for emuMMC, sysMMC and Stock.
- In **Nexus Manager → Direct Play**, select an SMB or NFS game folder to group the base, updates and DLC under one HOME icon. Save the link on microSD to play with USB unplugged. Give the server a fixed IP address or reserve its address in your router. Both CFW Launch entries include the network reader.
- Nexus Manager for PC 0.1.45 can browse the paired Switch’s network shares and link a folder from the desktop.

If something goes wrong, include the pack name, what you were doing, the error and the relevant Nexus logs. For Direct Play, also include the game and where you saved its link. Remove private server and account details before posting. [Report a bug](https://github.com/TR4UNEXUS/Nexus-USB-HATS/issues)

---

# Nexus USB HATS NX3

All three packs use NX3 and include Nexus Manager 0.2.70 for Switch.

### Changes and fixes

- Direct Play can now link trimmed XCI files that count one extra sector of padding at the end of the cartridge. This fixes the “could not read this game file from USB” error seen with ALICE＝ALICE ＆ BAD MEDICINE and other files with the same layout. Manager still checks that the game data is present.
- If the upload finished but the HOME icon was missing, you can use the copy already on USB. After updating HATS, fully restart the Switch, open **Nexus Manager → Install Games → Direct NSP Link**, open the game’s folder and press **L** to link it.
- During Wi-Fi Direct Play uploads, Switch Manager can now receive the next block while writing the previous one to USB. Windows Manager 0.1.36 shows when it is checking the file on the PC and when it is sending it over Wi-Fi. Actual transfer speed depends on your network and drive.

### Choose one pack

| Download | What you get |
| --- | --- |
| **Standard No-HOC** | Nexus USB support with the standard Hekate and Atmosphère appearance. Choose this if you use the usual clock settings. |
| **Standard HOC** | The standard appearance plus Horizon OC and its overlay for clock controls. |
| **Nexus-themed HOC** | Horizon OC with the Nexus Hekate menu, purple Atmosphère splash, and separate emuMMC and sysMMC launch icons. |

Update with the HATS installer for your platform or extract your chosen pack to the root of your microSD. If you start Manager from a HOME icon, install `install/Nexus-Manager-0.2.70.nsp` from the pack. The homebrew menu uses the included NRO.

Windows and Mac HATS installers for this release are 1.0.2 and 1.0.1 respectively. If the Mac installer skips CyberFoil, copy the `switch/CyberFoil-Nexus` folder from your pack to the same location on the microSD.

The XCI fix passed checks with the reported file and with other cartridge layouts. An on-console launch and Wi-Fi speed measurement for NX3 are still pending. Please [report any bugs](https://github.com/TR4UNEXUS/Nexus-USB-HATS/issues) with your pack edition, drive model, what happened, and the relevant Nexus logs.

---

# Nexus USB HATS — 24 October 2026

A ready-made toolbox for an already modified Nintendo Switch, bringing Nexus USB tools, homebrew apps and supporting files together in one pack.

## Download

- **Nexus-USB-HATS-2026.10.24.zip** — the Switch software pack.
- **Nexus-USB-Formatter-1.6.1.exe** — the separate Windows USB preparation utility (the supplied application identifies itself as a test build).
- **SHA256SUMS.txt** — checksums for verifying the downloads.

Select the named HATS ZIP under **Assets**. GitHub's automatic “Source code” ZIP and TAR.GZ downloads contain repository documentation.

## Included Nexus components

USB Loader 0.7.29, Nexus Manager 0.1.1, Goldleaf NEXUS USB 1.2.1-G2 and DBI 864, alongside the supplied Atmosphère/Hekate files and homebrew utilities.

## Public package preparation

Console backups, encryption key files, personal saves, account and connection settings, paired-device data, local USB preferences, logs, caches and old local backups have been excluded. Personal file-browser history was cleared. The USB content enabled setting was retained. Original private files were not changed.

The ZIP passed an archive integrity check, and SHA-256 checksums were generated. Programs were not run or rebuilt, and console compatibility was not tested during packaging. Back up your setup before making changes. The formatter's **Erase / Format** option deletes files on the selected USB drive.

See the [README](https://github.com/TR4UNEXUS/Nexus-USB-HATS#readme) for the plain-English overview and credits.
