# Nexus USB HATS NX4

Open **Nexus Manager → Direct Play**, choose **SMB** or **NFS**, and select a game folder. Manager groups the base game with its matching updates and DLC under one HOME icon. Keep the server at a fixed IP address or reserve its address in your router.

- Save the HOME link on **microSD** to play from the server with the USB drive unplugged. The badge on the cover shows both the source and the link location.
- Boot from **Hekate → Launch → CFW (emuMMC)** or **CFW (sysMMC)**. Both entries load the network reader. It gives Wi-Fi time to reconnect at launch.
- Use **Nexus Manager for PC 0.1.45** to browse a paired Switch's network shares and link folders from the desktop. **Switch Manager 0.2.85** is included as an NRO and NSP in every pack.

**Choose one pack.** Standard No-HOC uses the standard look. Standard HOC adds Horizon OC clock controls. Nexus-themed HOC adds the Nexus boot menu, splash and icons as well as those clock controls. All three include the USB Content overlay and CyberFoil Nexus.

Please report bugs with the pack edition, the game, where its link is stored and the relevant Nexus logs. Remove server addresses, usernames and other private details before posting. [Report an issue](https://github.com/TR4UNEXUS/Nexus-USB-HATS/issues)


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
