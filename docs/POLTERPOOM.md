# THE ZEN > POLTERPOOM

A ghost-hunting toy for the POOM. Open `THE ZEN > POLTERPOOM`. A title card plays with its
theme (pol-ter-poom, then ding-ding-ding), you set the clock, and the list of tools opens.
Nothing calibrates on its own.

**The list:** UP / DOWN choose a tool, A opens it, B leaves PolterPoom. `CALIBRATE` at the
bottom of the list learns the empty room for three minutes.

**In a tool:** B goes back to the list. LEFT / RIGHT are only used on the hunt RESULTS, to flip
between their pages, and on the clock, to pick the hour or the minutes.

## Zero means zero

PolterPoom is built to sit at 0 and do nothing until something unexplained happens:

- **Nothing goes off while you're setting up.** Outside a hunt, it never sounds an alarm while the
  menu is showing or in the first 20 seconds after you open a tool. A hunt's countdown and its
  learning time never go into its results.
- **It learns the room before anything counts, when you say so.** A tool that needs it says so
  when you open it, and A starts its calibration. `CALIBRATE` on the list does the full version:
  for three full minutes (a countdown shows on screen) it listens to Bluetooth,
  Wi-Fi and Zigbee and learns the room: every device already there, how busy every Wi-Fi and
  Zigbee channel normally is (the busiest each channel gets more than once, so one burst while it
  listens can't spoil it), and how much the spot shakes on its own (fridges, fans, a road),
  so only movement beyond that counts. Three minutes is long enough to hear the gear that only
  wakes now and then (phones syncing, cameras uploading, smart plugs and bulbs checking in), so it
  becomes part of the room. `CALIBRATE` in the list runs it again (A = START, then REDO).
- **Phones, watches and personal gear are always ignored**, wherever they are and whenever they
  arrive: iPhones, Apple Watches, AirPods, AirTags, Macs, Android phones and earbuds (Google Fast
  Pair), Samsung and Google gear, Windows PCs, Garmin/Amazfit/Xiaomi bands, Tile trackers and
  heart-rate straps. `SIGNALS` shows how many it is ignoring.
- **Address changes don't count as new devices.** Phones and many gadgets change their Bluetooth
  address every few minutes. PolterPoom fingerprints what each advertisement looks like, so a
  calibrated device under a new address is still recognised as part of the room.
- **Radio never sets off the alarm on its own.** A busy house can have dozens of Wi-Fi and
  Bluetooth things, and any of them can burst at any moment. So radio (new signals, spikes,
  wobbles) and the Wi-Fi field only count toward the alarm when a sense that isn't radio agrees
  within 8 seconds: a temperature change, the POOM being moved, or a knock.
  Radio is still logged, shown on the meters and drawn on the graph either way.
- **Steady sources fade into the room** over time; sudden bursts do not.
- **Steady radios versus bursty radios.** Most gear sends on a steady beat, and PolterPoom times
  each Bluetooth device's beat. A steady device whose signal suddenly jumps means something passed
  between it and the POOM, and that counts fully. A device bursting back after a silence is the
  gear waking up, and doesn't count. One that never keeps a beat counts for half. On Wi-Fi and
  Zigbee, a channel that keeps bursting (a smart plug checking in, a camera uploading) has its
  line raised a little with each burst, so its usual bursts stop counting and only an unusual one
  does.
- Until calibration finishes, the meters read 0. Moving POOM in your hand never moves the RF
  meter (movement only counts during a hunt or with the motion trap armed). The spirit box
  only "speaks" on traffic above a channel's learned level. Nothing random ever happens: every
  sound, light and log entry comes from a real reading, and the presence meter shows 0% at rest.

## Opening PolterPoom

1. **The clock, then the list.** After the logo comes the clock: UP / DOWN change the number,
   LEFT / RIGHT pick the hour or the minutes, A sets it (B skips it; times then run from when it
   opened). It
   gives your files and graphs real times. Then the list of everything PolterPoom can do: UP / DOWN
   choose, A opens, B leaves. Nothing calibrates in the background, so the list's header stays
   clear. The chip thermometer still needs 10 minutes to warm up after PolterPoom opens, so the
   cold-spot alarm can't go off before then.
2. **START HUNT** doesn't need calibrating first: a hunt learns the room itself once you've left.
3. **Each hand tool asks before it calibrates.** When you open RF METER, SIGNALS, RF SWEEP or
   SPIRIT BOX before the room is learned, its screen says what it needs: it learns the room for
   1 minute, so press A, put POOM down and walk away. Nothing starts until you press A, and
   B goes back to the list; a calibration never carries on in the background. After A comes
   **CALIBRATING** and a one-minute countdown. In the last 10 seconds it beeps each second to call you back.
   Then a little tune plays and **ALL SET** shows: pick POOM up and press A to open the tool. It
   stays calibrated until you leave PolterPoom, so the other tools open straight away.
   **WI-FI FIELD** shows its card every time you open it: A starts its own calibration, so set
   POOM down and keep still. **CALIBRATE** on the list does the full three-minute version
   (better at catching gear that only wakes now and then) whenever you want it.
4. **A hunt is different:** you don't come back after it learns. You start it, walk away,
   and it learns the empty room for about 3 and a half minutes and then keeps watching on its
   own while you stay away. You come back when you're done hunting.

**How-to cards:** the first time you open each tool after starting PolterPoom, a short card
explains how to use it. A (GOT IT) opens the tool; B goes back. Each card shows once per session,
except WI-FI FIELD's, which shows every time because its A (START) starts the field's calibration.

## How the spirit box turns radio into words

**Every break-through is a letter.** The sweep steps through every 2.4 and 5 GHz Wi-Fi channel,
showing the real frequency. When a transmission breaks through on a channel (above what that
channel normally carries), you hear a short voice fragment, and at that same moment a letter
appears. A whole pass of the dial with nothing ends the word.

**Which letter.** Wi-Fi crowds onto a few channels (1, 6 and 11 above all), so "the letter is
where the dial is" would spell mostly A, D and G. Instead, each burst is placed by how usual it
is for this room: its channel, its size (how many packets came on top of that channel's normal)
and the loudest signal heard on that channel so far, among all the bursts heard so far
(starting from what calibration heard). That gives a place from 0 (the most usual kind) to 1
around a ring of A to Z, and that is its letter; repeats of one kind step evenly along their
stretch. In testing, ordinary traffic gives every letter about equally often within a few
minutes, the most common letter within 2 to 1 of the least. (The radio only reports the loudest
signal per channel, not each burst's, so a burst's size is what's measured burst by burst.)

**The word.** The letters are looked up in a list of 3,437: 2,336 home, church and cemetery
words, the most common American and Canadian first names of the last 100 years and short
phrases, plus the numbers 1 to 100 and every year from 1026 to 2026 (numbers and years come
through the EMF words below).

- **Spelled exactly:** the word shows.
- **One letter off, 5 or more letters long:** the nearest word shows with a `?`. Shorter
  near-misses aren't allowed; noise makes them far too easily.
- **A real word of 3 or more letters inside the letters** (`QCATZ` holds CAT): that word shows,
  the way people pick words out of a real spirit box's noise.
- **Anything else:** the letters show as they came (`~` in the evidence log).

How often words come depends on how busy the room's radio is. In a simulated busy room it gave a
word every few minutes at the 100 ms default; a faster sweep (UP) gives more, a slower one fewer.
Calibrate first: without it every packet counts and it spells far more, and means far less.

**The odds.** Next to each word, `1 IN ...` is how often random letters of the same length would
match a word that well (or hold one), using the letters the box has actually been producing this
session. It is an estimate: in long noise tests it came within a few times of what really
happened. Rough guide on pure noise: a 2 or 3 letter word is about 1 in 100, 4 letters about
1 in 1,000, 5 letters about 1 in 20,000. Short words will come through by chance; a long exact
word almost never does.

**Outside the spirit box,** a sharp EMF spike says a word the Ovilus way: the height of the spike
picks it from the list, so the same reading always gives the same word. It speaks once per spike
and waits for the field to settle. These words carry no odds.

## Before you hunt

1. Turn off the breaker for the area if you can, and clear phones, smart plugs, speakers and
   other electronics out of the room (or switch them off).
2. Put a microSD card in the POOM if you want the hunt saved (see What a hunt saves).
3. Everything that was there when PolterPoom calibrated is ignored from then on. Only new
   signals, movement, knocks and temperature changes move the meters, light the LEDs and get
   logged as evidence.

## The presence engine and the alarm

While a hunt watches, a presence engine adds up every clue as evidence that fades back to
"nobody" within seconds unless more arrives. The clues come in two kinds.

Physical clues count on their own:

- the POOM itself being moved, a knock, a cold or hot spot.

Radio clues count only when a physical clue happened within the same 8 seconds (otherwise
they're logged but don't push the engine), because phones and smart gear make radio noise all day:

- the Wi-Fi field moving (CSI motion), or a steady breathing-rate rhythm in it (6-30/min);
- new Bluetooth, Wi-Fi or Zigbee signals above the learned level of their channel;
- a known signal wobbling (something passing in front of it).

The Wi-Fi field counts as radio here: it's read by the same Wi-Fi radio, so traffic from the
other Wi-Fi gear in the house moves it too.

It asks one of 36 questions every 40 to 90 seconds, never the same one twice in a row.
Anything happening while one of its questions is on screen ("KNOCK IF YOU'RE HERE") is taken as
an answer: a knock or the POOM moving always counts; a radio burst counts only with a physical
clue beside it.

**Questions are checked against silence.** For every question, the hunt also keeps one quiet
window: 8 seconds at an unannounced time between questions, with nothing asked. Whatever happens
then is what the room does anyway. If the quiet windows "answer" as often as the questions do,
answers count for less in the presence engine, and in the encounter score only answers beyond
that rate count. The report shows both (`Answers 2 of 9 questions, against 0 of 9 quiet windows`)
and the summary screen shows `ANSWERED 2 OF 9`.

At 85% it sets off the alarm: a rising siren at full volume, the lights flashing (the only time
they ever flash) between turns of a red comet, and `PRESENCE DETECTED` with the strongest clue.
It lasts as long as the presence does: while PolterPoom stays 70% sure or more it keeps going,
and it ends 3 seconds after it fades (5 seconds at the least). If it turns out to be a person
(`HUMAN LIKELY`) it stops at once.

**A silences it**, even if the screen had gone dark to rest. After you silence it during a hunt,
it stays quiet for a minute (you're the presence in the room now), so press A again for
**END HUNT**. Everything stays logged.

## When senses agree

Investigators trust a reading far more when a second, unrelated instrument catches something at
the same moment. PolterPoom has five independent senses: radio (new signals, the RF meter, radio
energy spikes), temperature, touch (the POOM was picked up or tilted), the Wi-Fi field (movement,
breathing, someone still) and knocks (taps and tremors felt through the table or floor). When two
or more fire within 8 seconds, it's logged as `CONF 2 SENSES` (or 3, 4 or 5) and the presence engine
gets a big push, as long as at least one of them is temperature, moved or knocks. Radio and the
Wi-Fi field agreeing with each other don't count, since one busy device can move both. A single
sense on its own rarely sets off the alarm; two agreeing often does.

## Set it up and leave it (HUNT)

1. Choose **START HUNT**, press A, set the POOM down and walk away. Indoors, close the door behind you, and
   if you can, go to another floor or at least 10 m (30 ft) away. You have 15 seconds. Stay away
   for the first 3 and a half minutes while it learns the empty room: if you're there, it learns you as normal.
   Before the countdown it looks for a Wi-Fi signal to watch, and picks a phone hotspot first if
   one is close (see Indoors and outdoors). With none around it carries on without one, and looks
   again every 3 minutes once it's watching. Then the lights drain away and blink once a second,
   and it beeps each second for the last 10.
2. For about the first 3 and a half minutes it learns the empty room (a countdown shows on screen),
   then it watches with every sense. While it's learning, nothing it hears counts: no evidence
   is logged, the meter stays at rest and the alarm can't go off. The same goes for the
   countdown and for CALIBRATE.
3. While it watches, one dim green light shows it's on. Every detection makes its own short
   sound and its own light pattern in that sense's colour (see The lights): radio = two high
   blips, temperature = a falling pair, moved = a low double thud, field = a wobble, knock = a soft
   tock. When it's sure
   something is there, the full alarm goes off (siren, all lights).
4. If you're in the room and see or hear something, press UP or DOWN (**MARK**) on the hunt, WI-FI
   FIELD or MOTION TRAP screen. It's logged with the time, glows yellow and is drawn on the graph,
   so you can check later whether the sensors caught it too.
5. When you come back, press A (**END HUNT**); if the alarm is going, the first A silences it.
   The hunt's files are finished and its results open straight away. Every hunt is kept:
   nothing on the POOM can delete one, so a wrong button press can't lose a hunt.
6. The **RESULTS** have three pages; LEFT / RIGHT flip between them (the header shows 1/3, 2/3, 3/3):
   - **SUMMARY**: in plain words, top to bottom: the verdict (like PRESENCE DETECTED), the
     strength out of 100 with a word and a bar, the peak presence and when it happened, how many
     alarms went off, how many of the 5 senses fired (`SENSES 3 OF 5`), how many questions were
     answered (`ANSWERED 2 OF 9`), how long the hunt lasted, and the file it's saved in;
   - **GRAPH**: the whole hunt on one screen, when it ran in the header. Presence (PRES) is a filled
     shape across the top with its peak under the name and a dotted line at 50%: an alarm is
     wherever the shape rises past that line. Under it, one thin row for each sense that caught
     something (TEMP, RADIO, MOVED, FIELD, KNOCK), with a solid block wherever it did; senses that
     caught nothing get no row and are named on a `NOTHING ON` line instead. Your marks are little
     triangles under the time line, which has a tick every 10 minutes (every 30 for a hunt over
     1.5 hours);
   - **EVENTS**: everything it logged, with times (UP / DOWN scroll).
   A (DONE) goes back to the list. **LAST RESULTS** in the list opens them again any time.

### HUMAN LIKELY

Nothing can know for certain that something is a living person, but some signs line up the way
a person does. PolterPoom watches for:

- a phone or watch that wasn't in the room at calibration turning up (someone carried it in);
- the Wi-Fi field showing someone walking;
- footsteps through the floor: four evenly spaced thuds about a step apart (0.33 to 0.85 seconds),
  logged as `STEP FOOTSTEPS` (see Footsteps and steady hums);
- a breathing rhythm in the Wi-Fi field.

One sign alone proves nothing. A new phone plus any other sign, walking plus footsteps, or
breathing plus footsteps, and it logs `HUMAN LIKELY`. For 30 seconds after the last sign:

- what's picked up is still logged, but left out of the presence engine, the alarm and the
  encounter score (real investigators rule people out, they don't count them);
- the watch screen shows `HUMAN LIKELY`;
- the graph on the POOM shows that stretch as a light checker and `hunt_N.png` with diagonal
  stripes, so you can see what to set aside.

It can also be a pet. The report and `hunt_N.txt` say how many times it happened.

### What a hunt saves

The SD card is started as soon as PolterPoom opens, before the radios, and stays ready. If a
hunt can't be saved (no card, or the card won't start), the watch screen says `NOT SAVING: NO SD`
and the report says `NOT SAVED`.

**If the card fills up or comes out mid-hunt,** PolterPoom notices on the very next write. The
watch screen says `NOT SAVING: SD FULL` or `NOT SAVING: SD OUT`, the last light blinks amber, and
EVIDENCE logs `SD FULL` or `SD OUT`. Every 15 seconds it tries to bring a pulled card back. When
writes work again it logs `SAVING AGAIN` and carries on in the same files. The report then says
`PART SAVED`, and `hunt_N.txt` notes that some lines are missing.


Each hunt writes three files to `polterpoom/` on the SD card, all named after the hunt number:

| File | What it is | Open it with |
| --- | --- | --- |
| `hunt_N.txt` | Every event as it happened (clock time, time into the hunt, type, reading), then the report | Any phone or computer |
| `hunt_N.csv` | Every sense every 5 seconds, all hunt long: presence %, temperature change, radio spike dB, POOM moved, Wi-Fi field, knocks, and which events happened | Excel, Numbers, Google Sheets |
| `hunt_N.png` | The colour seismograph picture: six traces in the same colours as the lights, clock times along the bottom, the alarms, your marks, answers and cold spots drawn across them, HUMAN LIKELY stretches striped, plus the verdict and strength | Any phone, computer or browser, like a photo |

The `.txt` and `.csv` are written as the hunt goes, so nothing is lost if the battery dies. The
picture is drawn when you press A for END HUNT (or leave PolterPoom mid-hunt).

**A hunt ends by itself after 4 hours,** so its report and graph are always saved before the
battery runs low; the results are waiting when you come back, and the `.txt` notes
`4 HOURS: DONE`. **If the battery dies anyway,** the next time PolterPoom opens it finds the
unfinished hunt (a `.txt` with no report), rebuilds its report and graph from the `.txt` and
`.csv`, and tells you (HUNT SAVED). The rebuilt report says so at the top, the graph's title
says REBUILT, and it shows under LAST RESULTS. However long the
hunt, the graph fits it: the POOM keeps 480 columns and, when they fill, merges neighbours
keeping the biggest reading. On a long night the picture keeps up to 24 moments (alarms first,
then your marks, then cold spots), spread across the whole hunt; the `.txt` keeps every one.

**On a computer:** switch the POOM off, take out the microSD card and put it in a card reader.
Open the `polterpoom` folder: double-click `hunt_N.png` to see the graph, `hunt_N.csv` to open
every reading in Excel, Numbers or Google Sheets, and `hunt_N.txt` for the events and the report.

If the clock wasn't set, the files show times into the hunt (`+1:02:40`) and no date.

**Every hunt is saved.** There is no delete on the POOM. To clear old hunts, delete their files
from the card on a computer.

**Case files:** `EVIDENCE` saves itself. Each entry goes into `case_N.txt` in the same folder
the moment it happens, one case file each time PolterPoom opens, so readings from the spirit box,
RF meter and motion trap are kept even outside a hunt. Case files have their own numbers, so they
never take a hunt's number. With no SD card it tries again every 30 seconds.

B during a hunt takes you back to the list and the hunt keeps running: the header says
`HUNTING 3:12` and the first line says `HUNT RUNNING`. Open it (or `LAST RESULTS`) to see it or
end it. Leaving PolterPoom from the list ends the hunt and keeps it.

`LAST RESULTS` shows the last hunt since PolterPoom was opened. Older hunts are on the
SD card.

During a hunt the radio is shared: it opens with a 2-minute round of Bluetooth, Wi-Fi, Zigbee
and the radio energy sweep (so each learns the empty room, including gear that only wakes now
and then), then about 2.5 minutes of Wi-Fi field
sensing, then a 40-second round, and so on. If there's no Wi-Fi to sense, it just keeps doing rounds.

After 2 minutes without a button press the screen rests: it goes dark and Poom drifts slowly
about with the time watched (asleep when quiet, listening, or wide-eyed). The lights and sounds
carry on. The first button press only wakes the screen; an alarm wakes it by itself.

Now and then a question appears with its own three-note call, and a thin violet bar on the
lights shrinks over its 8 seconds; anything picked up then is logged as its answer. Each question
gets a matching quiet window (see The presence engine and the alarm).

### Encounter strength

The report leads with a verdict and a strength score from 0 to 100. The score adds up six
different things, so one event isn't counted twice:

| Part | Points | What it measures |
| --- | --- | --- |
| Peak presence | 35 | how high the presence engine (which already blends the senses) went |
| Breadth | 20 | how many of the 5 senses fired: radio, temperature, moved, field, knocks |
| Agreement | 15 | times 2 senses fired together; 3 or more together count double |
| Magnitude | 15 | the two biggest of: temperature swing, radio spike, knocks, field movement |
| Persistence | 10 | how long presence stayed at 50% or more (5 minutes = full) |
| Answers | 5 | responses straight after a question, beyond what the quiet windows got anyway |

FAINT 1 to 24, MODERATE 25 to 49, STRONG 50 to 74, INTENSE 75 and up. The verdict is PRESENCE
DETECTED at 50 or more (or if the alarm went off), POSSIBLE PRESENCE at 25 to 49, FAINT ACTIVITY
below that, and NOTHING DETECTED at 0. The hunt's report lists each part's points.

## Controls

Every screen shows its buttons the same way at the bottom: a small white key with the button on
it, then what it does on that screen, always in the same order: UP/DOWN (or LEFT/RIGHT), then A,
then B.

| Button | What it does |
| --- | --- |
| A | the main thing on that screen: open, start, end the hunt, done, silence an alarm |
| B | back to the list; from the list it leaves PolterPoom |
| UP / DOWN | choose in the list, scroll, set the time or the sweep speed, MARK a moment during a hunt |
| LEFT / RIGHT | on the RESULTS, flip summary, graph and events; on the clock, pick the hour or the minutes |

A and B follow the POOM's own menus, where A selects and B goes back.

## The list

PolterPoom opens to one plain list. UP / DOWN choose, A opens, B comes back to it.

| Line | What it opens |
| --- | --- |
| START HUNT | set it down, leave the room, it watches alone (`HUNT RUNNING` while one is going) |
| SPIRIT BOX | the radio sweep |
| MOTION TRAP | the seismograph and the trap |
| LAST RESULTS | the results of the last hunt |
| RF METER | needle, lamps, chip temperature, nearest presence |
| DISTANCE | how far each unexplained Bluetooth signal is |
| SIGNALS | live Bluetooth, Wi-Fi and Zigbee traffic |
| RF SWEEP | raw radio energy on 16 channels |
| WI-FI FIELD | movement in the Wi-Fi field |
| EVIDENCE | everything logged, with times |
| SET CLOCK | the time of day for the logs |
| CALIBRATE | learn the empty room again |

The first time you open each one, a short how-to card explains it (A = GOT IT).

## Screens

| Screen | What it does | A button |
| --- | --- | --- |
| `CALIBRATE` | Listens to every radio for three full minutes and learns the empty room. | START / REDO |
| `START HUNT` | Countdown, leave the room, unattended watch with the presence engine, questions and the alarm. UP / DOWN mark a moment while it watches. | START, END HUNT; silences the alarm |
| `RF METER` | A needle and five lamps for **radio** signals: new Bluetooth, Wi-Fi and Zigbee activity and radio energy spikes. It does not read the mains-frequency magnetic fields a K-II or Mel-Meter reads; the POOM has no magnetic sensor. Also shows the chip temperature (`WARM 8M` while settling, `HELD` while paused) and how far the nearest presence is (`NEAR 1-3M`). | ZERO (re-zero the meter) |
| `SPIRIT BOX` | POOM's own Wi-Fi radio is the receiver (no add-on needed). The frequency scrolls as it sweeps every 2.4 and 5 GHz channel, with a click per step; when a transmission breaks through you hear a voice fragment (higher for a bigger burst) and see a letter, and the letters spell the word (see below). Nothing is picked at random. While a word shows, the top right says how often noise would do as well (`1 IN 24K`). UP / DOWN: sweep speed, 50-350 ms a step (the P-SB7's speeds), starting at 100 ms. | REVERSE, MUTE, PLAY in turn |
| `DISTANCE` | A range scope. Each unexplained Bluetooth presence sits on its own lane at its estimated distance (1 m, 3 m and 10 m marked), with a line through it showing the range it's most likely in; the top right shows the nearest one's range (`NEAR 1-3M`). Each distance uses the middle of that device's last 5 readings, so one odd reading can't throw it, and a device that says how strongly it transmits is placed a little closer if it's a quiet one and a little further if it's a loud one. A ping travels out from the POOM and lights each one as it passes. It shows how far, not which way: one antenna can't tell direction. | - |
| `SIGNALS` | Live Bluetooth devices, Wi-Fi packets per second (2.4 + 5 GHz) and Zigbee packets per second, with an arrow on the radio listening right now. | - |
| `WI-FI FIELD` | Locks onto the strongest Wi-Fi signal and watches its channel state information (CSI) for the bending caused by something moving through the room. A on its card starts calibrating; keep everything still. Needs one Wi-Fi network nearby, or a phone hotspot 2 to 4 m away (picked first when it's close); with none it says NO WI-FI HERE and the other tools carry on. | RECALIBRATE / RETRY |
| `RF SWEEP` | Raw radio energy on the 16 Zigbee channels (11-26, 2405-2480 MHz), measured by the Zigbee radio's energy detect, so it sees anything in the 2.4 GHz band: Wi-Fi, Bluetooth, microwaves, baby monitors. A bar per channel, a dotted tick at the calibrated room's level, a falling peak line, and the loudest channel's number. A jump of 10 dB over the room is a `SPIKE`, logged as `RFSP`. Each channel is listened to for 384 microseconds a pass, enough to catch short bursts. Takes the radio to itself while open. | - |
| `SET CLOCK` | The POOM has no clock battery, so it only knows the time of day if it was set since it was switched on. Set it here and every evidence entry shows the real time (on screen as 21:14; in the saved files as 9:14:05 PM plus the time since it started), so you can match the files to your camera footage. If another POOM tool already set the clock, PolterPoom uses it automatically. Without it, entries show the time since PolterPoom opened. | DONE; UP / DOWN change it, LEFT / RIGHT pick the hour or the minutes |
| `MOTION TRAP` | A seismograph of every shake and vibration. Every reading the motion chip takes is checked (208 a second), so a quick bump between screen updates still counts, here and in a hunt. A steady hum (a fan, a fridge) is learned and left out. The gyroscope adds up every turn, so a turn of 5 degrees counts even when it's slow or POOM is turned flat on the table (which shaking alone can't feel). Arm the trap, set POOM down, and it alarms and logs the moment it is moved, turned or feels a vibration: `TRIPPED` for a shake, `TURNED` or `TILTED` for a slow turn. The lights flash orange once and stay orange until you disarm. With no motion chip it says `NO MOTION CHIP` and won't arm (a low beep), since it couldn't feel anything. | ARM / DISARM (3 s to let go after arming) |
| `EVIDENCE` | Everything logged since PolterPoom opened: RF meter peaks, radio energy spikes, spirit-box words, new signals, field disturbances, cold spots, knocks, footsteps, tremors, trap trips, turns, notes (like `FIELD: PHONE` or `SAVING AGAIN`) and your marks. UP / DOWN scroll. | Nothing: every entry saves itself to `polterpoom/case_N.txt` as it happens, with its time. |

**LEDs:** how many light and how bright = how strong; the colour = which sense (see The lights).

## When something stops working

PolterPoom never fails quietly. It says what stopped and keeps hunting with what still works.
During a hunt, the last light blinks amber twice every 5 seconds while something needs you.

| You see | What it means |
| --- | --- |
| `NOT SAVING: NO SD` | no card, or it won't start. The hunt still runs |
| `NOT SAVING: SD FULL` / `SD OUT` | the card filled up or came out. It tries a pulled card again every 15 seconds and logs `SAVING AGAIN` when it works |
| `NO MOTION CHIP` | the motion chip didn't answer when PolterPoom opened. Knocks, movement, footsteps and temperature can't count, and MOTION TRAP won't arm. Turn the POOM off and on |
| `MOTION GONE`, later `MOTION BACK` | the chip stopped answering mid-hunt (nothing new for 2 seconds). Its readings stop counting, an armed trap disarms, and it's retried every 5 seconds |
| `BLUETOOTH FAILED`, `WI-FI FAILED`, `ZIGBEE FAILED`, `WI-FI FIELD FAILED`, `SWEEP FAILED` | a radio wouldn't start during a hunt. It flashes for 4 seconds and is logged (at most once a minute each), so a quiet result isn't mistaken for a quiet room |
| `NO WI-FI HERE` | nothing to read the field from: carry on without it, or use a phone hotspot if you want it |
| `FIELD RELEARN` | the POOM was moved while it learned the field, so it learned it again |

## POOM never detects itself

- **Its own sounds:** a beep shakes the case a little, so while POOM is making any sound and for a
  quarter second after, the motion chip (knocks, shake) isn't listened to.
- **Its own radio:** it listens without transmitting while it scans, and the radios take turns,
  so it never hears itself as a new signal.
- **Its own warmth:** the radios and the lights warm the chip the thermometer is in, so
  temperature isn't judged straight after either (see Temperature alarm).
- **While it's learning** (CALIBRATE, the hunt countdown and the hunt's learning time) nothing
  counts at all.

## Indoors and outdoors

PolterPoom is built to work anywhere: a house, a cellar, or an outdoor graveyard with no Wi-Fi,
no phones and hardly any radio around. It works best indoors, where there's more to read.

- **Every tool runs with no Wi-Fi or Bluetooth around.** RF METER, SIGNALS, DISTANCE, RF SWEEP
  and the SPIRIT BOX show what they really hear, which outdoors is often nothing: the needle
  stays low, DISTANCE says NOTHING NEW, and the spirit box stays quiet. That's an honest reading,
  not a fault.
- **Calibrating works anywhere.** It learns whatever is there, even nothing, so anything new
  that turns up afterwards (someone's phone walking past) stands out clearly.
- **WI-FI FIELD needs a Wi-Fi network nearby.** It listens twice; with none around it says
  **NO WI-FI HERE**, says the other tools still work, and mentions a phone hotspot as an option.
- **A phone hotspot is optional.** You never need one. If you're somewhere with no Wi-Fi and
  want the Wi-Fi field too, turn on Personal Hotspot (iPhone) or Mobile hotspot (Android); nothing needs to connect to it.
  Put the phone 2 to 4 m (6 to 12 ft) from the POOM on something that won't move: the space
  between them is what's watched. PolterPoom recognises a hotspot (its name, or the made-up
  address phones use) and picks it first when it's close. The hunt screen shows `FIELD: PHONE`
  and the hunt's file notes it. If the Wi-Fi radio itself won't start (not
  enough free memory), it says **WI-FI WOULDN'T START** with the free memory, and A tries again.
- **The spirit box doesn't need Wi-Fi nearby;** it listens on every channel either way. If its
  radio won't start after about 5 seconds of trying, it says **THE RADIO WOULDN'T START** with
  the error code, the free memory now and the free memory when PolterPoom opened, and A tries
  again. B always goes back. If you see this, the two numbers say where the memory went.
- **A hunt with no Wi-Fi** skips the Wi-Fi field and lets the radios take turns instead. It
  leans on motion, knocks, footsteps and temperature, which work the same everywhere. Every
  3 minutes it listens for Wi-Fi again (about 3 seconds, with the motion chip still watching), so
  a hotspot turned on later, or Wi-Fi that comes back, becomes the field (`WI-FI FOUND`).

## Radios

Bluetooth, Wi-Fi and IEEE 802.15.4 share the antenna, so POOM takes turns: Bluetooth 8 s,
Wi-Fi 6 s (hopping every 2.4 and 5 GHz channel), Zigbee 4 s, radio energy sweep 2 s.
`WI-FI FIELD`, `SPIRIT BOX` and `RF SWEEP` take a radio to themselves while open and hand it back
when you leave. When you leave PolterPoom everything stops, the POOM's LED rainbow comes back
and the POOM menu returns.

## Temperature alarm

**What it reads.** The POOM's thermometer is inside its motion chip, so it reads the chip, not the
air. It lags behind the room and warms up from the radios and from your hand. So PolterPoom:

- **Settles for 10 minutes** after you open it before temperature can count (the REM-Pod manual
  asks for the same). The RF METER shows `WARM 8M` meanwhile.
- **Only judges while the POOM lies still.** Once it's picked up, tilted or carried, temperature
  pauses (`HELD`) until it has lain still for 2 minutes again.
- **Doesn't judge while the POOM warms itself.** The radios sending, and the lights at full,
  warm the chip. So during a hunt's radio round, for 30 seconds after the radios change over, and
  for 20 seconds after an alarm's lights, temperature isn't read; the minute it compares then
  spans the gap.
- **Alarms on a quick change, not slow drift:** 2 C colder or warmer than it was a minute
  earlier. The chip's own slow warm-up or cool-down (the trend over the minutes before that) is
  taken out first, so the POOM warming itself doesn't read as a change. Gear like the REM-Pod and Mel-Meter alarm at about 5 F (2.8 C).

**How it alarms.**

- The bigger the change, the bigger the alarm: at 2 C it beeps about every 0.7 s; by 5 C it beeps
  about every 0.15 s at full volume.
- Cold = falling tones and blue lights. Hot = rising tones and red lights.
- The screen shows COLD SPOT or HOT SPOT, the change in big numbers and the chip temperature now.
- The "before" reading is held while it alarms, so a cold spot keeps showing until the
  temperature really comes back. Like a REM-Pod, the beeping stops by itself after 20 seconds;
  the screen and lights stay. If the new temperature holds for 2 minutes, it's taken as the
  room's new normal (heating, a door left open) and the alarm ends. A silences it straight away;
  picking the POOM up ends it.
- Smaller changes (0.6 C or more in a minute) still count as a small clue and get logged.

## How it compares with name-brand gear

PolterPoom was checked against the gear investigators actually buy. What each does, and what
PolterPoom does in its place:

| Gear | What it does | PolterPoom |
| --- | --- | --- |
| P-SB7 / SB11 spirit box (about $150 to $200) | Sweeps AM/FM radio, 50 to 350 ms a step, forward or reverse; ±5 F temperature alert | SPIRIT BOX sweeps real Wi-Fi channels at the same speeds, forward or reverse, starting at 100 ms |
| REM-Pod (up to about $290) | Its antenna senses things coming near; 5 coloured lights, each with its own tone; ±5 F temperature alert; re-baselines by itself; mutes after 20 s | Nine lights that climb with strength, each sense with its own sound and colour; temperature alarm at 2 C that mutes after 20 s and accepts a new normal after 2 minutes. (POOM has no antenna it can use to sense things coming near.) |
| K-II (about $40 to $70) | Five lights for mains-frequency magnetic fields; used for yes/no questions | RF METER: five lamps, but for radio (the POOM has no magnetic sensor). Questions during a hunt |
| Mel Meter (about $100 to $275) | Exact readings, temperature, min/max hold to leave and come back to | The report keeps the biggest temperature change, radio spike and field movement |
| BooBuddy bear (about $320) | Asks questions when nothing is happening; reacts to EMF, motion, temperature, vibration | HUNT asks questions on its own and logs what answers; it reacts to radio, temperature, being moved, the field and knocks |
| Ovilus / Onvoy (about $600) | Turns readings into words from a fixed word list | SPIRIT BOX spells words letter by letter from real break-throughs and shows how often noise would do as well. Outside the spirit box, an EMF spike picks a word Ovilus-style |
| Solus graphing logger (about $400), EDI+ | Logs every sensor to SD, draws a timeline graph, button to flag a moment, spreadsheet export | the RESULTS graph on the POOM, `hunt_N.png` colour picture, `hunt_N.csv` spreadsheet, MARK button |
| Geophone footstep sensors | Feel vibration through the floor | Knocks and tremors through the motion chip |
| SLS camera | Kinect body tracking | Not possible: no camera (and no IR, by design) |

## Knocks

The motion chip has its own tap detector. With the POOM lying on a table or floor, knocks on that
surface are felt and counted, grouped as `KNOCK x3` when they come within 1.5 seconds of each
other. Each one plays a soft tock and glows violet. A knock right after a question (`KNOCK IF
YOU'RE HERE`) is logged as its answer. Taps within a second of a button press are ignored (that's
your finger), and nothing counts until the POOM has lain still for 5 seconds. If the gyroscope
felt the POOM itself rock with the taps, something hit the POOM rather than knocking through the
table or floor, so it's logged as `BUMP BUMPED` instead. The total shows on `MOTION TRAP`.

## Footsteps and steady hums

The motion chip keeps 208 readings a second in its own memory, and PolterPoom reads every one.
From them it builds a vibration fingerprint of the floor:

- **Footsteps** come as separate thuds, evenly spaced about a step apart. Four thuds in a row,
  each 0.33 to 0.85 seconds after the last, with the longest gap no more than 40% longer than
  the shortest, are logged as `STEP FOOTSTEPS`, with pink stepping lights. Footsteps are a sign of
  a living person: they feed HUMAN LIKELY and never the presence score. They aren't looked for
  while the trap is armed, in the first seconds after the POOM is handled, or straight after a
  knock.
- **A steady hum** (a fan, a fridge, a washing machine, a road) is slow to come and go. When the
  average shake over about 10 seconds sits well above the usual level, PolterPoom raises its line
  for movement and tremors to 2.5 times the hum, so the hum can't set off the trap or a hunt, and
  notes `STEADY HUM` (at most once a minute).

## Turns (the gyroscope)

The motion chip has a gyroscope as well as its accelerometer. PolterPoom adds up every turn it
measures, so it notices a slow turn, and a turn flat on the table, which the accelerometer can't
feel. Every gyroscope reads slightly off zero while still; PolterPoom learns that from the first
half second the POOM lies dead still and takes it off every reading after.

The gyroscope now reads 208 times a second too. When the POOM has lain still for 5 seconds and turns 5 degrees or more with no button pressed,
`EVIDENCE` logs a `TURN` entry: `TURNED 12` (turned flat, in degrees; `SPUN 180` for a big
turn), `TILTED 7` (tipped a little), or `PICKED UP` (tipped or shaken as well). In a hunt, a
turn counts as the POOM being moved.

## The lights

The lights always follow the strength of whatever it's picking up. Every sense gives a strength
from 0 to 1, and the strongest one wins. More strength means more of the 9 LEDs are lit and they
shine brighter: faint at a whisper, blazing at full. The colour says what it is:

Each sense has one colour, and it's the same everywhere: the lights, the graph on the POOM and
the colour graph picture.

| Colour | Means |
|---|---|
| Green, then yellow, then red | the presence meter: how sure PolterPoom is that something is there (and the RF METER's lamps, like a K-II) |
| Cyan | radio: an unexplained device nearby, new signals, a radio energy spike |
| Blue | cold spot |
| Red | hot spot |
| Orange | the POOM was moved, or the motion trap tripped |
| White | the Wi-Fi field is moving: the air in the room is being disturbed |
| Violet | a knock was felt |
| Yellow | your MARK |

**Flashing means a definite presence.** The lights flash only for the presence alarm, about
twice a second (under the 3-a-second safety line for flashing lights). Otherwise they blink only
for a countdown (once a second, the whole way down), when the MOTION TRAP trips (one full orange
flash), and when something needs you during a hunt (the last light, amber, twice every 5
seconds). Everything else fades, breathes or moves.

**Every kind of detection has its own pattern,** about a second long, drawn over whatever the
lights are showing, so you can tell what happened from across the room:

| Pattern | Means |
| --- | --- |
| One violet pop in the middle three lights | a knock (one pop per knock felt) |
| Three violet pulses | something answered a question |
| Pink steps: left, right, left | footsteps through the floor |
| Orange shaking side to side, twice | the POOM was bumped, picked up, or felt a jolt |
| A white dot sweeping end to end | the POOM was turned (back the other way for a tilt) |
| A pale wave rolling end to end | the Wi-Fi field moved, or a breathing rhythm was found |
| Two cyan blips racing in from the ends | a new radio signal or a radio energy spike |
| Blue creeping in from the ends | a cold spot |
| Red pushing out from the middle | a hot spot |
| A yellow ring running out from the middle | your MARK |

While HUMAN LIKELY is showing, detections are logged without a light pattern.

**Every countdown sounds the same way:** the hunt's 15 seconds, the motion trap's 3 seconds to
let go, CALIBRATE and a tool's one-minute calibration, and a hunt's learning time. The lights
blink once a second the whole way down, and it beeps each second for the last 10 (a higher beep
for the last 3).

What the lights do, screen by screen:

| When | The lights |
| --- | --- |
| Setting the clock | a soft glow moves round like a clock hand: violet for the hour, cyan for the minutes |
| Calibrating | a cyan scanner glides end to end, listening |
| Looking for Wi-Fi before a hunt | a cyan dot glides end to end; with no Wi-Fi found, a slow amber breath while it waits for you to leave |
| A hunt learning the room | a white glow grows out from the middle as it learns |
| The list | the tool you're on breathes in its own colour (START HUNT green, SPIRIT BOX violet, MOTION TRAP orange, LAST RESULTS orange, RF METER and DISTANCE amber, SIGNALS, RF SWEEP and CALIBRATE cyan, WI-FI FIELD white, EVIDENCE yellow, SET CLOCK pale blue) |
| The countdown | the lights drain away, sliding from green to red, blinking once a second |
| Any other countdown | whatever the lights show blinks once a second until it ends |
| Hunting, quiet | a slow heartbeat in the middle, so you can see it's working |
| A question is up | a thin violet bar shrinks to the middle over its 8 seconds |
| Something needs you | the last light blinks amber twice every 5 seconds: not saving, no motion chip, or a radio just failed |
| Something picked up | the meter fills smoothly in that sense's colour (the top light fades in between steps) |
| A detection, a knock, your MARK | its own pattern (see the table above) |
| Cold or hot spot alarm | the blue (or red) creeps along the lights in a slow wave |
| MOTION TRAP tripped | one full orange flash, then it stays lit orange until you disarm |
| Definite presence | flashing, between turns of a red comet with a white-hot head |
| SPIRIT BOX | a violet light rides the sweep and flares when a voice breaks through |
| RF SWEEP | a mini spectrum of the 16 channels, white-hot at a spike |
| EVIDENCE | a soft yellow lamp to read by |
| The report | the verdict: a slow red heartbeat for PRESENCE DETECTED, amber for possible, green for quiet |

Before the room has been calibrated, nearby devices don't move the lights (everything looks
"new" until then).

**Brightness looks after itself.** Everyday glows stay soft (about a fifth); the lights get
brighter the stronger the reading, and a definite presence runs them at full brightness.

## Reading the Wi-Fi field (RuvSense-style)

This borrows the ideas of RuvSense, the sensing part of RuView (github.com/ruvnet/RuView), worked
out from the POOM's once-a-second Wi-Fi motion scores instead of RuView's trained models (those
were trained on a different ESP32 and need several boards plus a computer).

- **Presence (PRES on the WI-FI FIELD screen):** 0 to 100%. From 30% up, something is there.
  It counts even when the thing isn't moving, if a breathing rhythm is found. The lights follow it
  in white.
- **Activity:** ALL CALM, SOMEONE STILL, SHIFTING (short bursts) or WALKING! (steady movement for
  most of the last 10 seconds). Each goes in the evidence log.
- **Thud:** a sharp burst and then 8 seconds of dead stillness (RuView calls this a fall alert).
  It's logged as THUD+STILL and pushes the presence engine hard.
- **Picking the Wi-Fi:** it watches the best Wi-Fi nearby: a close phone hotspot first, then the
  strongest, with 5 GHz a little ahead (more detail in each reading). If that gives a weak picture
  for 20 seconds, it moves to the next best, up to the top three. If it goes quiet (switched off,
  or the phone carried away), it listens for Wi-Fi again.
- **When the field counts:** a change only counts toward the presence engine when two of its
  three readings (the signal's strength, shape and timing) agree, the change lasts 2 seconds (so
  one-off blips don't count, after RuSense), and it isn't within 3 seconds of the last change it
  counted, so one movement counts once. It's weighed by how clean the picture is: a weak, gappy
  signal counts for less.
- **Moved while it learns:** if the POOM is picked up or moved while the field is being learned,
  it learns it again once the POOM has been still for 3 seconds (`FIELD RELEARN`), so your hand
  isn't part of "the empty room".
- **Breathing** uses the signal's strength and timing together, which is steadier than strength
  alone.

What it can't do: body shapes, heart rate or seeing through walls. Those need RuView's
multi-board setup.

## Breathing detection

Borrowed from the idea behind RuView (github.com/ruvnet/RuView): breathing moves the Wi-Fi
field 6-30 times a minute. POOM keeps 20 s of the CSI amplitude feature at 20 Hz, removes the
average and drift, runs a Goertzel filter for every rate from 6 to 30 per minute, and reports a
rate only when one rhythm holds more than 35% of all the variation in two checks in a row.

## Where the readings come from

POLTERPOOM is entertainment. It does not detect anything paranormal:

- **Presences** are Bluetooth LE devices advertising nearby. Signal strength (and the transmit
  power a device advertises, when it does) decides how close they look.
- **Signals** are Wi-Fi and Zigbee packets: bursts above the swept room's level count as
  unexplained.
- **The Wi-Fi field** is the POOM firmware's experimental CSI motion estimate: RF change
  relative to calibration, which moving people, objects, interference and the access point's
  own behaviour can all cause.
- **Radio energy** is the Zigbee radio's energy detect: raw power on each channel, whatever
  is transmitting.
- **Movement, knocks and cold** come from the motion chip (LSM6DS3TR-C): its accelerometer,
  gyroscope, built-in tap detector and temperature sensor (the chip's temperature, not the
  room air).
- **The RF meter** reads radio only. A K-II reads mains-frequency magnetic fields, which the
  POOM can't sense without a plug-in magnetometer.
