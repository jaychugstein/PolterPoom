# PolterPoom

**A ghost-hunting app for the [POOM](https://github.com/The-POOM/the_poom) handheld.**
Set the POOM down, walk away, and it watches alone with every sense it has. When the senses
agree that something is there, it sounds the alarm. Every hunt is saved to the SD card as a
report, a spreadsheet and a colour graph you can open on any phone or computer.

![PolterPoom on a POOM, mid-alarm](screenshots/polterpoom-alarm-photo.jpg)

It's entertainment, built honestly: every reading comes from a real sensor on the POOM, nothing
is ever random, and the guide explains exactly where each reading comes from.

## What it does

| Tool | What it does |
| --- | --- |
| **START HUNT** | The all-in-one. An unattended hunt: it learns the empty room, then watches with every sense at once. It runs a presence engine, asks questions, raises an alarm and writes a full report. Ends by itself after 4 hours. |
| **SPIRIT BOX** | A real sweep across every 2.4 and 5 GHz Wi-Fi channel at P-SB7 speeds. Each break-through is a voice fragment and a letter; the letters spell words. |
| **MOTION TRAP** | A seismograph, and a trap that trips if POOM is moved or feels a vibration. Every motion reading is checked, about 100 a second. |
| **LAST RESULTS** | The summary, the seismograph-style graph and every event of the last hunt. |
| **RF METER** | A needle and five lamps for new radio activity, plus how far the nearest presence is and the chip temperature. |
| **DISTANCE** | How far each unexplained Bluetooth signal is, shown as the range it's most likely in (like 1-3 m). |
| **SIGNALS** | Live Bluetooth, Wi-Fi and Zigbee traffic. |
| **RF SWEEP** | Raw radio energy across the 2.4 GHz band, with spikes logged. |
| **WI-FI FIELD** | Movement and breathing rhythms in the Wi-Fi field (CSI), RuvSense-style. |
| **EVIDENCE** | Everything logged, with times, saved to the SD card by itself as it happens. |

<p>
<img src="screenshots/03-list.png" width="32%"> <img src="screenshots/06-hunt-watching.png" width="32%"> <img src="screenshots/08-alarm.png" width="32%">
<img src="screenshots/09-results-summary.png" width="32%"> <img src="screenshots/10-results-graph.png" width="32%"> <img src="screenshots/20-spirit-box-word.png" width="32%">
<img src="screenshots/17-motion-trap.png" width="32%"> <img src="screenshots/12-rf-meter.png" width="32%"> <img src="screenshots/16-wifi-field.png" width="32%">
</p>

More screens are in [`screenshots/`](screenshots). They're rendered pixel for pixel from the
app's own drawing code.

## Every hunt is saved

In the `polterpoom` folder on the microSD card:

| File | What's in it | Open it with |
| --- | --- | --- |
| `hunt_N.txt` | every event with its time, then the report | any phone or computer |
| `hunt_N.csv` | every sense, every 5 seconds | Excel, Numbers, Google Sheets |
| `hunt_N.png` | the whole hunt as a colour seismograph | any phone or computer |

![An example hunt graph (simulated)](examples/simulated-hunt/hunt_1.png)

*The example above comes from a simulated two-hour hunt in the test suite, not a real haunting.
Its `.txt` and `.csv` are in [`examples/simulated-hunt/`](examples/simulated-hunt).*

If the battery dies mid-hunt, nothing is lost. The next time PolterPoom opens, it rebuilds that
hunt's report and graph from the files it saved as it went.

## How it works, in short

- **It learns first, when you say so.** Nothing calibrates in the background. A tool that needs
  the place learned says so when you open it, and A starts one minute of calibrating ("put down
  and walk away"), then a tune plays and it says ALL SET. A hunt learns the empty
  room for about 3½ minutes after you leave. Nothing counts and nothing can alarm while it's
  learning.
- **Senses must agree.** Radio and the Wi-Fi field only count when a physical sense agrees
  within 8 seconds: temperature, being moved, or knocks. Phones and smart gear
  make radio noise all day.
- **People are filtered out.** When the signs of a living person line up (a phone or watch
  arriving, walking, footsteps, breathing), it's marked HUMAN LIKELY and left out of the score.
- **The spirit box never guesses.** Letters come only from real break-throughs. Each word shows
  how often plain radio noise would do as well (for example `1 IN 15K`), so you can judge it.
- **POOM never detects itself.** Its own beeps can't register as knocks, and its radios listen
  without transmitting.

The full guide, with every screen, button, sound and light, is in
[`docs/POLTERPOOM.md`](docs/POLTERPOOM.md).

## Indoors and outdoors

PolterPoom works anywhere, from a house to an outdoor graveyard with no Wi-Fi, no phones and
hardly any radio around. Indoors it has more to read. Outdoors every tool still runs, and the
radio tools honestly show little or nothing, because there's little to hear. A hunt outdoors leans
on motion, knocks and temperature. WI-FI FIELD is the one tool that needs a Wi-Fi network nearby;
with none around it says **NO WI-FI HERE** and every other tool carries on without it. During a
hunt with no Wi-Fi, the radios simply take turns listening instead.

## Controls

| Button | What it does |
| --- | --- |
| UP / DOWN | choose in the list, scroll, set the time or the sweep speed, MARK a moment during a hunt |
| A | the main thing on that screen: open, start, end the hunt, silence the alarm |
| B | back to the list; from the list it leaves PolterPoom |
| LEFT / RIGHT | flip the pages of the results; on the clock, pick the hour or the minutes |

## Add it to the POOM firmware

PolterPoom is built into the POOM firmware (ESP-IDF v6.1, ESP32-C5). It's three new files and a
14-line change to the menu. The patch applies cleanly to the firmware as of December 12, 2026
(commit `7790420`).

1. Get the firmware:

   ```sh
   git clone --recursive https://github.com/The-POOM/the_poom.git
   cd the_poom
   ```

2. Copy in the files, keeping their folders:

   ```text
   applications/poom_app_pack/src/menu_polterpoom.c
   applications/poom_app_pack/include/menu_polterpoom.h
   docs/POLTERPOOM.md
   ```

   `poom_app_pack` picks up new `.c` files by itself (it uses `file(GLOB)`), so its
   `CMakeLists.txt` doesn't need changing.

3. Add PolterPoom to THE ZEN menu:

   ```sh
   git apply path/to/patches/poom_menu.patch
   ```

   Or by hand, in `applications/poom_menu/src/poom_menu.c`:

   ```c
   #include "menu_polterpoom.h"            /* with the other menu includes */

   static void action_polterpoom_(void)   /* with the other action_..._ functions */
   {
       detach_menu_();
       vTaskDelay(pdMS_TO_TICKS(180U));
       menu_polterpoom_show();
   }

   {"POLTERPOOM", action_polterpoom_},     /* in s_apps_zen[], after MIDI */
   ```

4. Build and flash as the firmware's own README says:

   ```sh
   idf.py set-target esp32c5
   idf.py build
   idf.py flash monitor
   ```

PolterPoom then appears under **THE ZEN > POLTERPOOM**. It needs a microSD card to save hunts;
without one it still runs and says NOT SAVED.

## Honest limits

- **No microphone,** so there's no voice recording (EVP). The spirit box turns radio into words
  instead.
- **No magnetometer,** so RF METER reads radio activity, not the mains magnetic fields a K-II
  reads.
- **The thermometer is inside the motion chip,** so it needs about 10 minutes lying still to
  settle, and it's slower than a probe in the air.
- **The Wi-Fi field watches one link to one router,** so it needs Wi-Fi nearby.
- **Nothing here can confirm a spirit.** PolterPoom finds changes it can't explain and is honest
  about the odds.

## Testing

Built with ESP-IDF v6.1 for the ESP32-C5 and tested on a POOM. On the computer, the code passes a
strict compile with no warnings, plus a host test suite that covers:

- hunts and how they're scored
- the HUMAN LIKELY filter
- rebuilding a hunt after the battery dies
- the PNG and CSV writers
- the spirit box against hours of simulated noise, including how accurate its odds are
- every screen, checked to keep a 1-pixel gap inside the display's border

## Credits

PolterPoom builds on the POOM firmware by THE POOM, ESP-IDF by Espressif, a CSI motion model
adapted from ESP32 Marauder by JustCallMeKoko, and ideas from RuView / RuvSense by ruvnet. The
full list, with licences and sources, is in [CREDITS.md](CREDITS.md).

Made by **Jay Chugstein** ([@jaychugstein](https://github.com/jaychugstein)), with coding help
from Claude, an AI assistant made by Anthropic.

## Licence

MIT, copyright (c) 2026 Jay Chugstein. See [LICENSE](LICENSE) and [CREDITS.md](CREDITS.md).
