# Lighthouse releases

Firmware releases for **Lighthouse**, a detector for surveillance devices and
trackers on the ESP32 "Cheap Yellow Display" board (2.8 in, ST7789 screen).

A Lighthouse board checks this repository for updates itself:
**Settings → Device → Updates → Check for updates**. It reads
`cyd-serious-version.txt`, and if that version is newer it downloads the
files in that version's folder. It installs only a file signed with
Lighthouse's own key, and never an older version than the one it is running.

Each version folder holds:

| File | What it is |
| --- | --- |
| `cyd-serious-firmware.bin` | the app the board installs over Wi-Fi |
| `cyd-serious-firmware.sig` | its signature |
| `cyd-serious-updater.bin` | the updater, for installing over USB only |

Lighthouse is based on [SquachWatch-CYD](https://github.com/skizzophrenic/SquachWatch-CYD)
by skizzophrenic, and is free software under the GNU General Public License
v3.0 (see `LICENSE`).
