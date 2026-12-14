# What's new in PolterPoom

## 1.0.3

The biggest update yet. PolterPoom reads more from the POOM's own sensors, tells real activity
from everyday noise better, shows every kind of detection with its own light pattern, and tells
you straight away when something stops working. Nothing new needs an add-on.

### More accurate hunts

- **Faster vibration readings.** The motion chip now keeps 208 readings a second (up from 104),
  with a sharper filter, so short knocks, bumps and footsteps are caught cleanly.
- **Footsteps.** PolterPoom now recognises footsteps through the floor by their rhythm: four
  evenly spaced thuds about a step apart. They're logged as `STEP FOOTSTEPS`, light up as pink
  steps, and count as a sign of a living person (HUMAN LIKELY), never as a presence.
- **Steady hums are ignored.** A fan, a fridge, a washing machine or a road makes a steady hum.
  PolterPoom now notices it, raises its line for movement and tremors above it, and notes
  `STEADY HUM`, so the hum can't set off the trap or the hunt.
- **36 questions instead of 8.** New ones include `DID YOU LIVE HERE?`, `ARE YOU ALONE?`,
  `DO YOU NEED HELP?` and `SHOULD WE LEAVE?`, and it never asks the same one twice in a row.
- **Questions are checked against silence.** Every question now has a matching quiet window,
  8 seconds at an unannounced time with no question asked. If the room "answers" the silence just
  as often, answers count for less. The report shows both, for example
  `Answers 2 of 9 questions, against 0 of 9 quiet windows`.
- **A stricter Wi-Fi field.** A change in the field only counts when two of its three readings
  (the signal's strength, shape and timing) agree, the change lasts 2 seconds, and it isn't
  straight after the last one (a 3-second cool-down), so one movement counts once.
- **Steady radios versus bursty radios.** Most gear sends on a steady beat. A steady device whose
  signal suddenly jumps means something passed between it and the POOM, and that counts fully. A
  device waking up from silence doesn't count. On Wi-Fi and Zigbee, a channel that keeps bursting
  (a smart plug checking in, a camera uploading) has its line raised, so only an unusual burst
  counts.
- **Honest cold and hot spots.** The POOM's thermometer is inside its motion chip, and the
  radios and the lights warm that chip. Temperature now isn't judged during a radio round, for
  30 seconds after the radios change over, or for 20 seconds after the lights run at full. So the
  POOM warming itself can't look like a hot or cold spot.

### Turns and tilts

- **PolterPoom now uses the POOM's gyroscope,** read 208 times a second. It learns the gyroscope's
  own offset while the POOM lies still, so a slow turn on a flat table is caught too.
- **MOTION TRAP** trips on a turn of 5 degrees as well as a shake, and logs `TRIPPED`, `TURNED`
  or `TILTED`.
- **In a hunt,** a turn counts as the POOM being moved.
- **EVIDENCE** has new turn entries, like `TURNED 12`, `SPUN 180`, `TILTED 7` and `PICKED UP`.
- **Knocks:** a tap that rocks the POOM itself is logged as `BUMPED`, not as a knock.

### A clearer results graph

- The graph on LAST RESULTS was redrawn so it's easier to read at a glance: presence is a bar
  chart along the top, each sense has its own row that fills in where it fired, and the time line
  along the bottom shows your marks.

### An optional phone hotspot

- **You never need one.** PolterPoom still uses whatever Wi-Fi is nearby, and with none it hunts
  with its other senses. If you're somewhere with no Wi-Fi and want the Wi-Fi field too, turn on
  your phone's hotspot and put the phone 2 to 4 m from the POOM. PolterPoom recognises it and
  picks it first. The screen and the hunt file say `FIELD: PHONE`.
- **No Wi-Fi? It keeps looking.** During a hunt with no Wi-Fi, it looks again every 3 minutes,
  so a hotspot turned on later is picked up by itself (`WI-FI FOUND`).
- The how-to cards and the `NO WI-FI HERE` screen say the other tools still work, and mention the
  hotspot as an option.

### New light patterns

Every kind of detection now has its own pattern, so you can tell what happened from across the
room:

- a knock: one violet pop in the middle, per knock
- an answer: three violet pulses
- footsteps: pink steps, left, right, left
- bumped or picked up: orange shaking side to side
- turned or tilted: a white dot sweeping end to end
- the Wi-Fi field moving or breathing: a pale wave rolling across
- a new radio signal: two cyan blips racing in from the ends
- a cold spot: blue creeping in from the ends
- a hot spot: red pushing out from the middle
- your MARK: a yellow ring from the middle

And new scenes: a cyan dot gliding while it looks for Wi-Fi (amber breath if there's none), a
white glow growing as a hunt learns the room, a violet bar shrinking while a question waits, and a
full orange flash when the MOTION TRAP trips.

### It tells you when something isn't working

- **Saving.** If the card fills up or comes out mid-hunt, the hunt screen says
  `NOT SAVING: SD FULL` or `SD OUT` straight away, and it's logged. Put the card back and it
  carries on by itself (`SAVING AGAIN`). The report says `PART SAVED`.
- **The motion chip.** If it doesn't answer, the screen says `NO MOTION CHIP` and the MOTION TRAP
  won't arm (it would be guarding with nothing). If it stops mid-hunt, that's logged as
  `MOTION GONE`, readings from it stop counting, and it's retried every 5 seconds until
  `MOTION BACK`.
- **Radios.** A radio that won't start during a hunt flashes on the screen (like
  `WI-FI FIELD FAILED`) and is logged, so a quiet result isn't mistaken for a quiet room.
- **No pause looking for Wi-Fi.** The hunt keeps watching with its other senses while it looks.
- **Moved while learning the field?** It learns the field again once the POOM is still
  (`FIELD RELEARN`), so your hand isn't part of "the empty room".
- **Something needs you:** the last light blinks amber twice every 5 seconds.

### Fixes

- Fixed a memory error where the menu's header text was read after it had been cleared (it was in
  1.0.2 too).
- Fixed the motion chip's memory filling right up and stopping new readings until PolterPoom was
  reopened.
- The hunt's own file now says which Wi-Fi field it watched.
- EVIDENCE notes use the whole line, so they're no longer cut off.
- The results summary is in plain words, so it reads without the guide: `PEAK 91% AT 11:07 PM`,
  `1 ALARM`, `SENSES 3 OF 5`, `ANSWERED 2 OF 9`, `LASTED 2:14:09`.
- No alarms while you're setting up. Outside a hunt, PolterPoom never goes off while the menu is
  showing or in the first 20 seconds after you open a tool. A hunt only counts what happens after
  its countdown and its 3 and a half minutes of learning the room.
- Stopping a hunt before it finished learning no longer leaves a half-learned room behind. In 1.0.2
  that could make things it simply hadn't heard yet look new, and set off PRESENCE DETECTED while
  you were looking through the menu.

### Tested

Every change was run through the app's real main loop on a simulated POOM, under memory checkers
that catch memory errors, with none found: hunts from 15 minutes to 4 hours, with and without
Wi-Fi, a phone hotspot, a full card, a pulled card, no card, the motion chip dropping out, and
every tool and button. It compiles for the POOM's chip with no warnings. PolterPoom's task uses
about 1.7 KB of its 6 KB stack. If anything looks odd on your POOM, please open an issue.

## Earlier versions

1.0.2 and before are on the [Releases page](https://github.com/jaychugstein/PolterPoom/releases).
