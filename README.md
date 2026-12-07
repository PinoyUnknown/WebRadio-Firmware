<center><img width="480" height="270" alt="webradio_firmware_demo_preview" src="https://github.com/user-attachments/assets/5c3e57bf-98cc-4da3-9e7a-4ae69660781a" /></center>


# WebRadio-Firmware (`v1.0.1`) — **FREE IoT Edition** (ESP32-S3 / ESP32)

**Folder:** `WebRadio-Firmware/` *(separate from `WebRadio/` phone app, `WebRadio-Extension/` Chrome/Edge extension & `WebRadio-For-SmartWatch/` Wear OS watch app)*  
**License / Price:** **100% FREE IoT Firmware** — Zero paywalls, zero license keys, zero ads, zero tracking!  
**DEVELOPER:** `PinoyUnknown x FuturisticSoftwares`  
**TITLE:** `WHITE HAT DEVELOPER`  

A futuristic, Sci-Fi HUD internet web radio, podcast player & offline ambient DSP synthesizer firmware built for **M5Stack Cardputer**, **Cardputer-Adv**, **Cardputer Mesh** (`ES8311` + `NS4150B` + `3.5mm` jack), **M5Stack CoreS3/Core2**, and **generic ESP32-S3 / ESP32 boards** with external I2S DACs.

---

<img width="1920" height="1080" alt="banner_1920x1080" src="https://github.com/user-attachments/assets/cd477aa5-4ea9-4461-ab14-087db95f9b3c" />

## Supported IoT Hardware

| Device / Target | Build Env | Auto-Detected Hardware | Ready `.bin` (`v1.0.1`) |
| :--- | :--- | :--- | :--- |
| **M5Stack Cardputer** *(v1.0 / v1.1)* | `m5stack-cardputer` | `240×135` ST7789V2 LCD · GPIO 56-key matrix · **NS4168** speaker · microSD | `dist/WebRadio-Cardputer-v1.0.1-*.bin` |
| **M5Stack Cardputer-Adv** | `m5stack-cardputer` | `240×135` ST7789V2 LCD · **TCA8418** I2C keyboard · **ES8311** codec (I2C `0x18`) + **3.5mm jack** | Same unified `.bin`! |
| **M5Stack Cardputer Mesh** *(Adv + LoRa Cap)* | `m5stack-cardputer` | Leaves SX1262 LoRa Cap untouched; reads optional microSD on boot then releases SPI | Same unified `.bin`! |
| **M5Stack CoreS3** *(ESP32-S3)* | `m5stack-cores3` | `320×240` IPS touchscreen + onboard speaker | Build with `pio run -e m5stack-cores3` |
| **M5Stack Core2** *(ESP32)* | `m5stack-core2` | `320×240` IPS touchscreen + onboard speaker | Build with `pio run -e m5stack-core2` |
| **Any ESP32-S3 + I2S DAC** *(MAX98357A / PCM5102A)* | `esp32s3-generic-i2s` | Headless + Wi-Fi Web Remote (`BCLK=41, LRCK=43, DOUT=42`) | `dist/WebRadio-ESP32S3-Generic-I2S-v1.0.1-*.bin` |
| **Any Classic ESP32 + I2S DAC** | `esp32-generic-i2s` | Headless + Wi-Fi Web Remote (`BCLK=26, LRCK=25, DOUT=22`) | Build with `pio run -e esp32-generic-i2s` |

---

## What's Inside `v1.0.1`
- **Animated Sci-Fi HUD Boot Screen + Chime:** Circulated `36`-tick radial gauge (`0% → 100%`), flashing neon **`WEB RADIO`**, `18`-segment horizontal progress bar, sweeping laser scanline, ascending 5-note boot chime, and **`DEVELOPER: PinoyUnknown x FuturisticSoftwares` / `[ WHITE HAT DEVELOPER ]`** branding plate.
- **Fixed Cardputer-Adv / Cardputer Mesh (`ES8311`) Audio Engine:** Explicit I2C `0x18` codec wake-up & DAC unmute (`0x31=0x00`, `0x32=0xCF`), `internal_mic = false`, `48 kHz` `I2S_NUM_1`, and buffer-release-synchronized DMA audio (`setBufferReleaseCallback`). Press **`X`** anytime for an instant audio beep check!
- **81 Live-Verified Direct Plain-HTTP MP3 Stations & Public Podcasts (40 Regions):** `55` international music radio stations + `26` public podcasts/news/talk feeds (tagged with violet **`[POD]`** badges) — engineered for rock-solid RAM stability on ESP32-S3 **without PSRAM**.
- **LIVE Global Radio & Podcast Scanner (`G` key & Web Remote):** Searches live `radio-browser.info` mirrors (`de2` + `de1` fallback) by any 2-letter country ISO code (`PH`, `JP`, `US`, `DE`...) or tag (`podcast`, `news`, `jazz`, `synthwave`, `kpop`, `comedy`, `talk`) — auto-detects and badges podcasts!
- **Upgraded 2.4 GHz Wi-Fi Scanner (`W` key & Web Remote):** Deduplicated, sorted by strongest RSSI, 4-bar signal meter, `OPEN`/`WPA` badge, hidden SSID manual input (`N`), password mask toggle (`TAB`), clear error reasons, plus automatic Captive Portal (`WebRadio-IoT-Setup`, `http://192.168.4.1`).
- **3 Real-Time PCM Visualizers (`V` / `Z` full-screen):** `BARS`, `WAVE`, `ORBIT`.
- **3 Zero-Wi-Fi Offline Ambient DSP Synths (`O`):** `Deep Space 432Hz`, `Cyber Rain Focus`, `Starship Cabin Hum` (`24 kHz`, 0 KB internet!).
- **Strict Channel Lock (`L`), Favorites (`F`), Sleep Timer (`T`), Screen Dim (`B`), microSD `/wifi.txt` + `/stations.txt`.**
- **Version-by-Version Backup Archive (`backups/v1.0.0/`, `backups/v1.0.1/`):** Every release `.bin` + SHA-256 `RELEASE_NOTES.md`, documented in `CHANGELOG.md` and `M5BURNER_GUIDE.md` with `store-assets/m5burner_cover.png`!

---

## Cardputer Keyboard Controls *(56-Key Matrix & Adv TCA8418)*

| Key | Action |
| :--- | :--- |
| **`SPACE`** / **`ENTER`** / **`G0` Btn** | Play / Pause (or select highlighted item) |
| **`,` (`<`)** / **`/` (`>`)** | Previous / Next Station |
| **`;` / `+` / `=`** · **`.` / `-`** | Volume Up / Volume Down *(scroll Up/Down in lists)* |
| **`S`** or **`TAB`** | **Station List** *(type letters directly to search/filter!)* |
| **`1`** *(in Station List)* | Cycle filter: **`ALL → RADIO → PODCAST → *FAV → SCANNED`** |
| **`G`** | **Live Global Radio & Podcast Scanner** (`1–8` presets or custom query) |
| **`X`** | **Speaker / Codec Test Beep** (`ES8311` / `NS4168`) |
| **`F`** | Save / Remove current station from **Favorites (`*`)** |
| **`V`** / **`Z`** | Switch Visualizer (`BARS` / `WAVE` / `ORBIT`) · Full-Screen Visualizer |
| **`O`** | **Offline Ambient DSP Synth** *(zero Wi-Fi!)* |
| **`L`** | Toggle **Channel Lock** (`LCK` vs `AUT`) |
| **`M`** / **`R`** / **`T`** / **`B`** | Mute · Reconnect · Sleep Timer (`15/30/60m`) · Screen-Off Hide Mode |
| **`W`** | **2.4 GHz Wi-Fi Scanner** (`R`: rescan · `N`: manual/hidden SSID · `TAB`: mask pass) |
| **`I`** | Hardware Info, **Codec (`ES8311`/`NS4168`)**, PCM Frames, **Web Remote IP** & Credits |
| **`` ` `` / `ESC`** | Back to Main Tuner |

---

<img width="1280" height="720" alt="thumbnail_youtube_1280x720" src="https://github.com/user-attachments/assets/2f7cface-784b-4414-ab06-e8a21f8d93ee" />

## Quick Rebuild & Docs
```powershell
cd WebRadio-Firmware
pio run -e m5stack-cardputer
```
- **`FLASHING_GUIDE.md`** — M5Launcher SD card, `flash_cardputer.ps1` (supports `-Version 1.0.0` / `1.0.1`), `esptool`, browser flasher.
- **`M5BURNER_GUIDE.md`** — Copy-paste listing metadata, flash offsets & cover graphic for your **M5Burner Developer Account**.
- **`CHANGELOG.md`** — Complete version-by-version patch history (`v1.0.0` → `v1.0.1`).
