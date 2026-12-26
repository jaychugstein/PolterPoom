# PolterPoom

<p align="center">
  <img src="screenshots/polter-poom-header-cropped.gif" alt="PolterPoom on a POOM, mid-alarm" width="100%">
</p>

<p align="center">
  <a href="https://jaychugstein.github.io/POOM-Apps/#PolterPoom"><img src="https://jaychugstein.github.io/POOM-Apps/images/install.png" alt="Install on your POOM" width="200"></a>
</p>

**Put it down in a dark room, walk away, and let it watch. If something is there, it sounds the alarm.**

PolterPoom is a ghost-hunting app for the [POOM](https://github.com/The-POOM/the_poom) handheld. It watches the room on its own with every sense it has, and it only sounds the alarm when those senses agree. Every hunt is saved to the SD card as a report, a spreadsheet and a colour graph you can open on any phone or computer.

It's entertainment, built honestly. Every reading comes from a real sensor on the POOM, nothing on screen or in the lights is ever made up, and the guide explains exactly where each reading comes from.

**Version 1.0.3** · [What's new](CHANGELOG.md) · [Your first hunt](#quick-start-your-first-hunt) · [Every tool](#every-tool-on-the-list) · [The lights](#the-lights) · [Saved hunts](#every-hunt-is-saved) · [Fix a problem](#when-something-isnt-working) · [Put it on your POOM](#put-it-on-your-poom)

## The device

The POOM is a small open-source handheld made by THE POOM. It's built around an Espressif
ESP32-C5 chip and runs the POOM firmware, a big collection of radio, maker and game tools.
PolterPoom is one of them. It turns the POOM's sensors into
ghost-hunting instruments:

| Part of the POOM | What it really is | What PolterPoom uses it for |
| --- | --- | --- |
| **Radio** (ESP32-C5) | Wi-Fi on 2.4 and 5 GHz, Bluetooth LE and IEEE 802.15.4 (Zigbee), sharing one antenna, so only one can listen at a time | New and unexplained signals (RF METER, SIGNALS, DISTANCE), raw radio energy (RF SWEEP), the SPIRIT BOX, and the Wi-Fi field |
| **Wi-Fi channel state (CSI)** | How a Wi-Fi signal's strength, shape and timing change as it crosses a room. A body moving through the room bends it | WI-FI FIELD: movement, someone keeping still, breathing rhythms |
| **Motion chip** (LSM6DS3TR-C) | An accelerometer, a gyroscope, a built-in tap detector and a thermometer in one chip | Knocks, footsteps through the floor, vibration, being moved or turned, the MOTION TRAP, and cold and hot spots |
| **Screen** | A 128 x 64 white OLED | Every meter, graph and message |
| **9 colour LEDs** | A strip of RGB lights | Strength and kind of every reading, each with its own colour and pattern |
| **Buzzer** | A small speaker for tones | A different sound for each kind of detection, the alarm, countdown beeps, the theme tune |
| **microSD slot** | A card reader | Saves every hunt and every piece of evidence as it happens |
| **Buttons** | UP, DOWN, LEFT, RIGHT, A and B | Everything (see [Buttons](#buttons)) |

PolterPoom only listens. It never transmits to find things, and it never uses infrared.

## Quick start: your first hunt

1. Put a microSD card in the POOM so the hunt is saved.
2. Turn the POOM on and open **THE GAMER > GAME SLOT > PLAY CURRENT GAME**. The title plays, then the clock shows.
3. Set the clock: UP / DOWN change the number, LEFT / RIGHT switch between hour and minutes,
   A sets it. (B skips it. The files then show the time since the hunt started instead.)
4. On the list, **START HUNT** is first. Press A.
5. Read the short card and press A again. Set the POOM down on a table or the floor.
6. Walk away. You have 15 seconds; the lights blink each second and it beeps for the last 10.
   Indoors, close the door and go at least 10 m (30 ft) away, ideally to another floor.
7. Stay away for the first 3 and a half minutes. It's learning the empty room, and if you're
   there it learns you as part of the room.
8. Leave it as long as you like (it stops by itself after 4 hours). If the alarm goes off you'll
   hear a rising siren and see the lights flash.
9. Come back and press A (**END HUNT**). The results open: a summary, a graph of the whole hunt
   and every event. LEFT / RIGHT flip between them.
10. On a computer, open the `polterpoom` folder on the card to see the same hunt as a colour
    picture (`hunt_1.png`), a spreadsheet (`hunt_1.csv`) and a report (`hunt_1.txt`).

**No Wi-Fi where you are?** It still hunts with its other senses. A phone hotspot is optional,
see [Indoors, outdoors and an optional phone hotspot](#indoors-outdoors-and-an-optional-phone-hotspot).

<p align="center">
<img src="screenshots/30-how-to-hunt.png" width="32%"> <img src="screenshots/06-hunt-watching.png" width="32%"> <img src="screenshots/08-alarm.png" width="32%">
<img src="screenshots/09-results-summary.png" width="32%"> <img src="screenshots/10-results-graph.png" width="32%"> <img src="screenshots/21-evidence.png" width="32%">
</p>

## Every tool on the list

The list opens in this order. The first time you open each tool, a short card explains it.

| Tool | What it does | How to use it |
| --- | --- | --- |
| **START HUNT** | The all-in-one. An unattended hunt: it learns the empty room, then watches with every sense at once, asks questions now and then, raises the alarm when the senses agree and writes a full report. | A starts. Set it down and leave. UP or DOWN marks a moment if you see or hear something. A ends it. |
| **SPIRIT BOX** | A real sweep across every 2.4 and 5 GHz Wi-Fi channel at P-SB7 speeds (50 to 350 ms a step). Each transmission that breaks through is a voice fragment and a letter, and the letters spell words. Each word shows how often plain radio noise would do as well (like `1 IN 15K`). | UP / DOWN change the speed. A switches between reverse, mute and play. |
| **MOTION TRAP** | A seismograph of every shake, and a trap. Armed, it alarms the moment the POOM is moved, turned (even slowly, even flat on a table) or feels a shake. Knocks are counted too. | A arms it. You have 3 seconds to let go. A again disarms. |
| **LAST RESULTS** | The last hunt's summary, graph and events. | LEFT / RIGHT flip pages. |
| **RF METER** | A needle and five lamps for new radio activity, plus how far the nearest unexplained signal is and the chip temperature. | Hold it and walk around. |
| **DISTANCE** | How far each unexplained Bluetooth signal is, as a likely range like 1-3 M. | Hold it and walk around. It shows how far, not which way. |
| **SIGNALS** | Live Bluetooth, Wi-Fi and Zigbee traffic. | Watch it. |
| **RF SWEEP** | Raw radio energy on 16 channels across the 2.4 GHz band, with spikes logged. | Watch it. |
| **WI-FI FIELD** | Watches one Wi-Fi signal for the bending a moving body causes: walking, shifting, someone still, breathing rhythms. | A starts. Set it down and keep still while it calibrates. |
| **EVIDENCE** | Everything logged, with times. It saves itself to the card as it happens. | UP / DOWN scroll. |
| **SET CLOCK** | The time of day, so files match your camera footage. | UP / DOWN, LEFT / RIGHT, A. |
| **CALIBRATE** | Learns the empty room for 3 minutes: every device already there and how busy every channel is. | A starts. Put it down and walk away. |

<p align="center">
<img src="screenshots/03-list.png" width="32%"> <img src="screenshots/20-spirit-box-word.png" width="32%"> <img src="screenshots/17-motion-trap.png" width="32%">
<img src="screenshots/12-rf-meter.png" width="32%"> <img src="screenshots/13-distance.png" width="32%"> <img src="screenshots/16-wifi-field.png" width="32%">
</p>

More screens are in [`screenshots/`](screenshots). They're drawn pixel for pixel by the app's own
code. The full guide to every screen, sound and rule is [`docs/POLTERPOOM.md`](docs/POLTERPOOM.md).

### How a hunt decides

- **It learns first.** Nothing counts until the room is learned. A hunt learns it for about
  3 and a half minutes after you leave.
- **Senses must agree.** Radio and the Wi-Fi field only count when a physical sense agrees within
  8 seconds: a temperature change, the POOM being moved, or a knock. Phones and smart gear make
  radio noise all day.
- **People are filtered out.** Footsteps through the floor, a phone arriving, walking in the Wi-Fi
  field and breathing are signs of a living person. When they line up it says HUMAN LIKELY and
  leaves that stretch out of the score.
- **Answers are checked against silence.** Every question has a matching quiet window, 8 seconds
  with no question asked. If the room "answers" the silence just as often, the answers count for
  less.
- **POOM never detects itself.** Its own beeps can't register as knocks, its own radio and lights
  warming the chip can't make a cold or hot spot, and it listens without transmitting.

## Buttons

| Button | What it does |
| --- | --- |
| **A** (the outer button) | The main thing on that screen: open, start, end the hunt, silence the alarm |
| **B** | Back to the list. From the list it leaves PolterPoom |
| **UP / DOWN** | Choose, scroll, set the time or the sweep speed, MARK a moment during a hunt |
| **LEFT / RIGHT** | Flip the pages of the results; on the clock, switch between hour and minutes |

The bottom line of every screen shows what each button does there.

## The lights

The 9 LEDs always follow the strength of what's being picked up: more lights and brighter means
stronger. The colour says which sense, and each kind of detection has its own short pattern, so
you can tell what happened from across the room.

| Pattern | Means |
| --- | --- |
| One violet pop in the middle | a knock (one pop per knock) |
| Three violet pulses | something answered a question |
| Pink steps, left, right, left | footsteps through the floor |
| Orange shaking side to side | the POOM was bumped or picked up |
| A white dot sweeping end to end | the POOM was turned (it sweeps back the other way for a tilt) |
| A pale wave rolling end to end | the Wi-Fi field moved or a breathing rhythm was found |
| Two cyan blips racing in from the ends | a new radio signal |
| Blue creeping in from the ends | a cold spot |
| Red pushing out from the middle | a hot spot |
| A yellow ring running out from the middle | your MARK |
| Flashing, between turns of a red comet | **definite presence**: the alarm (the only time they flash) |

And what they show the rest of the time:

| When | The lights |
| --- | --- |
| Looking for Wi-Fi before a hunt | a cyan dot gliding end to end |
| No Wi-Fi found | a slow amber breath |
| A hunt learning the room | a white glow growing out from the middle as it learns |
| Hunting, quiet | a slow heartbeat in the middle, so you can see it's working |
| A question is up | a thin violet bar shrinking to the middle over its 8 seconds |
| Something needs you | the last light blinks amber twice every 5 seconds: the card isn't saving, there's no motion chip, or a radio just failed. The screen says which |
| MOTION TRAP tripped | one full orange flash, then it stays orange until you disarm |
| Any countdown | blinks once a second, with a beep each second for the last 10 |

The full table for every screen is in [the guide](docs/POLTERPOOM.md#the-lights).

## Indoors, outdoors and an optional phone hotspot

PolterPoom works anywhere, from a house to an outdoor graveyard with no Wi-Fi at all. Indoors it
has more to read.

- **Every tool runs with no Wi-Fi or Bluetooth around.** Outdoors the radio tools honestly show
  little or nothing, because there's little to hear. A hunt then leans on motion, knocks,
  footsteps and temperature, which work the same everywhere.
- **The Wi-Fi field needs one Wi-Fi signal.** With none around it says **NO WI-FI HERE**.

**You never need a phone hotspot.** Indoors, PolterPoom uses whatever Wi-Fi is already nearby,
like your router. With no Wi-Fi, a hunt still runs on its other senses. A hotspot is only an
extra, for when you're somewhere with no Wi-Fi and want the Wi-Fi field too:

1. On your phone, turn on Personal Hotspot (iPhone) or Mobile hotspot (Android). You don't need
   to connect anything to it.
2. Put the phone 2 to 4 m (6 to 12 ft) from the POOM, on something that won't move. The space
   between them is the space being watched.
3. Start the hunt, or press A on WI-FI FIELD.

PolterPoom recognises a phone hotspot and picks it first. The hunt screen and the hunt's file say
**FIELD: PHONE**. During a hunt with no Wi-Fi, it looks again every 3 minutes, so a hotspot you
turn on later is picked up by itself (**WI-FI FOUND**).

<p align="center">
<img src="screenshots/27-no-wifi-hotspot.png" width="32%"> <img src="screenshots/26-hunt-phone-field.png" width="32%">
</p>

## Every hunt is saved

In the `polterpoom` folder on the microSD card:

| File | What's in it | Open it with |
| --- | --- | --- |
| `hunt_N.txt` | every event with its time, then the report | any phone or computer |
| `hunt_N.csv` | every sense, every 5 seconds | Excel, Numbers, Google Sheets |
| `hunt_N.png` | the whole hunt as a colour seismograph | any phone or computer |
| `case_N.txt` | everything on the EVIDENCE list, outside hunts too | any phone or computer |

<p align="center">
  <img src="examples/simulated-hunt/hunt_1.png" alt="An example hunt graph (simulated)">
</p>

*The example above comes from a simulated two-hour hunt in the test suite, not a real haunting.
Its `.txt` and `.csv` are in [`examples/simulated-hunt/`](examples/simulated-hunt).*

- **Only the hunt itself is recorded.** The countdown and the first 3 and a half minutes, while it
  learns the room, never go into the results. Outside a hunt, PolterPoom never sounds an alarm while
  the menu is showing or in the first 20 seconds after you open a tool.
- **Nothing on the POOM can delete a hunt,** so a wrong button press can't lose one.
- **If the battery dies mid-hunt,** nothing is lost: the next time PolterPoom opens, it rebuilds
  that hunt's report and graph from what it saved as it went.
- **If the card fills up or comes out mid-hunt,** the screen says **NOT SAVING: SD FULL** (or
  SD OUT) straight away. Put a card back and it carries on saving by itself (**SAVING AGAIN**).
  The report then says **PART SAVED**.

## When something isn't working

PolterPoom never fails quietly. If something stops working, it tells you and keeps hunting with
what still works.

| You see | What it means | What to do |
| --- | --- | --- |
| `NOT SAVING: NO SD` | no card, or it won't start | put a card in; the hunt still runs |
| `NOT SAVING: SD FULL` / `SD OUT` | the card filled up or came out mid-hunt | free space or put it back; it starts saving again by itself |
| `NO MOTION CHIP` | the motion chip didn't answer | knocks, movement, footsteps and temperature can't count; MOTION TRAP won't arm. Turn the POOM off and on again |
| `MOTION GONE` then `MOTION BACK` in EVIDENCE | the motion chip stopped mid-hunt and came back | nothing; it retries every 5 seconds |
| `WI-FI FIELD FAILED` (or BT, ZIGBEE, SWEEP) flashing | a radio wouldn't start | nothing; it's logged and the hunt carries on with the other senses |
| `NO WI-FI HERE` | no Wi-Fi to read the field from | carry on without the field, or use a phone hotspot if you want it |
| `FIELD RELEARN` in EVIDENCE | the POOM was moved while it learned the field | nothing; it learned it again once the POOM was still |

<p align="center">
<img src="screenshots/28-hunt-not-saving.png" width="32%"> <img src="screenshots/29-trap-no-motion-chip.png" width="32%">
</p>

## Put it on your POOM

<p align="center">
  <a href="https://jaychugstein.github.io/POOM-Apps/#PolterPoom"><img src="https://jaychugstein.github.io/POOM-Apps/images/install.png" alt="Install on your POOM" width="200"></a>
</p>

**You might already have it.** PolterPoom comes with POOM firmware 1.0.20 and newer: open **THE ZEN**, then **POLTERPOOM**. On older firmware, install it like this:

1. Open **[the install page](https://jaychugstein.github.io/POOM-Apps/#PolterPoom)** in **Chrome or Edge** on a computer.
2. Switch your POOM off and plug it in, using its right-side port. Hold **A** while you switch it on.
3. Click **Install** under PolterPoom, and pick **USB JTAG/serial debug unit**.
4. Switch the POOM off and on. PolterPoom starts.

To open it again later: **THE GAMER**, then **GAME SLOT**, then **PLAY CURRENT GAME**. Your POOM needs firmware 1.0.19 or newer.

**To keep it on your SD card**, click **Put it on my SD card** on the install page instead. It goes in the **JC Collection** folder. Then open **THE GAMER**, **GAME SLOT**, **LOAD NEW BIN**, then **JC Collection**, and pick it.

**Got an SD card reader?** [Download PolterPoom.bin](https://github.com/jaychugstein/POOM-Apps/raw/main/apps/PolterPoom.bin) and copy it into the card's `apps` folder, then open **THE GAMER**, **GAME SLOT**, **LOAD NEW BIN** and pick it.

<details>
<summary>Build it into the firmware yourself</summary>

PolterPoom is built into the POOM firmware (ESP-IDF v6.1, ESP32-C5). It's two source files, this
guide, and a 14-line change to the menu. The change applies cleanly to the firmware as of
December 12, 2026 (commit `7790420`).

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

4. Build and flash. To put the POOM in download mode, hold A (the outer button) while you turn it
   on, then plug it in by USB:

   ```sh
   idf.py set-target esp32c5
   idf.py build
   idf.py flash monitor
   ```

PolterPoom then appears under **THE ZEN > POLTERPOOM**.

**Updating from an older PolterPoom:** replace `menu_polterpoom.c` with the new one and build
again. The menu change and the header are the same as before, so step 3 is already done.

</details>

## Honest limits

- **No microphone,** so there's no voice recording (EVP). The spirit box turns radio into words
  instead.
- **No magnetometer,** so RF METER reads radio activity, not the mains magnetic fields a K-II
  reads.
- **The thermometer is inside the motion chip,** so it needs about 10 minutes lying still to
  settle, and it's slower than a probe in the air.
- **The Wi-Fi field watches one link,** so it needs Wi-Fi nearby, or a phone hotspot.
- **Nothing here can confirm a spirit.** PolterPoom finds changes it can't explain and is honest
  about the odds.

## Testing

Built for ESP-IDF v6.1 on the ESP32-C5. On a computer, the code passes a strict compile for the
POOM's chip with no warnings, and a host test suite run under AddressSanitizer and
UndefinedBehaviorSanitizer (which catch memory errors) with none found. The suite runs the app's
real main loop against a simulated POOM and covers:

- full hunts of 15 minutes to 4 hours, with Wi-Fi, with no Wi-Fi, and with a phone hotspot
- the card filling up, coming out and coming back; no card at all
- the motion chip missing, and stopping and coming back mid-hunt
- every tool opened and every button pressed
- knocks, footsteps, a steady hum, turns, tilts and bumps fed through the motion chip's memory
- hunts and how they're scored, questions against quiet windows, the HUMAN LIKELY filter
- rebuilding a hunt after the battery dies, and the PNG and CSV writers
- the spirit box against hours of simulated noise, including how accurate its odds are
- every LED pattern, and every screen checked to keep text off the display's border

On the POOM's chip, PolterPoom's own task uses about 1.7 KB of its 6 KB stack.

## Credits

PolterPoom builds on the POOM firmware by THE POOM, ESP-IDF by Espressif, a CSI motion model
adapted from ESP32 Marauder by JustCallMeKoko, and ideas from RuView / RuvSense by ruvnet. The
full list, with licences and sources, is in [CREDITS.md](CREDITS.md).

Made by **Jay Chugstein** ([@jaychugstein](https://github.com/jaychugstein)), with coding help
from Claude, an AI assistant made by Anthropic.

## Licence

MIT, copyright (c) 2026 Jay Chugstein. See [LICENSE](LICENSE) and [CREDITS.md](CREDITS.md).
