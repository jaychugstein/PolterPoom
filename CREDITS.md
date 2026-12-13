# Credits

PolterPoom was written by Jay Chugstein for the POOM handheld. Its own code is under the MIT
licence (see `LICENSE`). It stands on the work below. Thank you to everyone listed.

## Code PolterPoom builds on

PolterPoom is an app for the POOM firmware and is built inside it. It calls these parts of the
firmware; none of their code is copied into PolterPoom's files.

| Part | By | Licence | What PolterPoom uses it for |
| --- | --- | --- | --- |
| [POOM firmware](https://github.com/The-POOM/the_poom): board, button driver, buzzer, I2C, SD card and WS2812 LED drivers | THE POOM | MIT | buttons, sounds, the motion chip, saving hunts, the lights |
| POOM modules `poom_ble_scan`, `poom_wifi_scanner`, `poom_wifi_csi`, `poom_imu_stream`, `poom_led_rainbow`, `poom_sbus` | THE POOM | MIT | Bluetooth and Wi-Fi scanning, the Wi-Fi field, motion and knocks, handing the lights back |
| POOM modules `poom_scanner_core`, `poom_wifi_ctrl`, `poom_arduboy_display` | THE POOM | part of the POOM firmware (these files carry no licence line of their own) | radio scheduling, Wi-Fi control, drawing the screen |
| [POOM NFC](https://github.com/The-POOM/poom_nfc) (`poom_nfc`) | THE POOM | GPL-3.0-or-later | watching the NFC trigger object |
| CSI motion model inside `poom_wifi_csi`, adapted by THE POOM from [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder) | JustCallMeKoko | MIT | the Wi-Fi field movement score |
| [ESP-IDF](https://github.com/espressif/esp-idf) (with FreeRTOS) | Espressif Systems | Apache-2.0 (FreeRTOS: MIT) | the framework the whole firmware runs on, including the IEEE 802.15.4 (Zigbee) radio's energy detect |

**A note on the NFC part.** `poom_nfc` is GPL-3.0-or-later. PolterPoom's own source is MIT,
which is compatible, but a POOM firmware built with the NFC part is shared under the GPL's terms,
as the POOM firmware already is.

The screen code follows the drawing style of the [Arduboy2](https://github.com/MLXXXp/Arduboy2)
library (BSD-3-Clause), through the POOM's own Arduboy2-style display module. The button labels
on screen follow the Arduboy's A and B scheme.

## Ideas PolterPoom borrows

No code was copied from these. Their ideas were worked out again from scratch for the POOM.

| Idea | From | Where it shows up |
| --- | --- | --- |
| Reading presence, activity (still, shifting, walking), a "thud then stillness" alert and a breathing rhythm out of Wi-Fi channel state information | [RuView / RuvSense](https://github.com/ruvnet/RuView) by ruvnet (MIT) | WI-FI FIELD, the presence engine, HUMAN LIKELY |
| The Goertzel algorithm, for finding one rhythm in a signal | Gerald Goertzel, 1958 | breathing detection |
| PNG pictures, written from the published specifications: [PNG](https://www.w3.org/TR/png/) (W3C / ISO 15948), zlib and deflate ([RFC 1950](https://www.rfc-editor.org/rfc/rfc1950) and [RFC 1951](https://www.rfc-editor.org/rfc/rfc1951)), CRC-32 and Adler-32 | W3C, IETF | `hunt_N.png` |
| Tap detection and the temperature sensor in the [LSM6DS3TR-C](https://www.st.com/en/mems-and-sensors/lsm6ds3tr-c.html) motion chip, from its datasheet | STMicroelectronics | knocks, cold and hot spots |
| Edit distance (Levenshtein, 1965), for reading the nearest word | Vladimir Levenshtein | the spirit box's "?" words |
| Trigger objects, sweep speeds (50 to 350 ms a step), temperature alert levels, leaving the room while a device watches, flagging a moment, graphing logger output | common ghost-hunting practice and the published specs of the gear named below | the hunt, the spirit box, the temperature alarm, MARK, the results |

## The spirit box's words

The 3,437-entry list was written for PolterPoom. It has:

- home, church and cemetery words
- short phrases
- the numbers 1 to 100 and every year from 1026 to 2026
- common American and Canadian first names of the last hundred years, in the spirit of the
  [US Social Security Administration's baby-name lists](https://www.ssa.gov/oact/babynames/)
  and Statistics Canada's

## Names of other products

K-II, REM-Pod, Mel-Meter, P-SB7, SB11, Ovilus, Onvoy, BooBuddy, Solus, EDI+ and SLS are named
in the guide only to compare what PolterPoom does with them. They are trademarks of their
owners. PolterPoom isn't connected with or endorsed by any of them, or by THE POOM.

## Help

PolterPoom was designed and tested by Jay Chugstein, with coding help from Claude, an AI
assistant made by Anthropic.

## Just for fun

PolterPoom is entertainment. It doesn't detect anything paranormal. Every reading comes from
the POOM's real radios and sensors, and `docs/POLTERPOOM.md` explains where each one comes from.
