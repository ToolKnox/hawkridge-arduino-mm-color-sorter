# Arduino Candy Color Sorter with Six-Compartment Jar

![Photo of the candy color sorter: a printed sorting tower with a clear reservoir on top, standing on a glass jar with six compartments](images/cover.jpg)

A compact candy sorter that stands on top of a glass jar. Pour small round coated chocolate candies into the reservoir and the machine sorts them by colour, one at a time, into six compartments in the jar below. A stepper motor turns a printed rotator that picks a single candy, drops it into a dark sensing chamber and closes it. An RGB LED flashes red, green and blue while a photoresistor measures how much light comes back, and the Arduino Uno compares that with six reference colours it learned from the first six candies. The rotator then turns one way or the other to drop the candy onto one of two ramps, and a small servo turns the final divider to send it into the right compartment. It sorts about ten candies a minute and prints a colour count on the serial monitor when the reservoir is empty.

Remix of [Arduino M&M Color Sorter](https://www.instructables.com/Arduino-MM-Color-Sorter/) by Jackofalltrades_, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Everything the guide refers to is in this repository: the sketch `m_m_sorter_v4.ino`, the part drawings, the stack drawing and the coding notes in `source/upstream/files/`, the author's photos and wiring diagram in `source/upstream/images/`, and the 13 print files this build uses in `print-files/`.

This sorter stands on top of a glass jar and sorts small round coated chocolate candies by colour into six compartments.
A 28BYJ-48 stepper motor turns a printed rotator inside a dark sensing chamber. The hole in the upper disk picks one
candy from the reservoir and drops it into the chamber, and the next quarter turn closes the chamber. A white LED in the
back of the chamber checks that a candy is really there. Then an RGB LED lights the candy red, green and blue in turn,
and a photoresistor measures how much light comes back each time. The Arduino Uno compares the three readings with six
reference colours and picks the closest one. Depending on the colour, the rotator turns clockwise or counter-clockwise,
so the candy drops onto one of two ramps on the lower disk, and an SG90 servo turns the final divider to send it
straight down, 60 degrees left or 60 degrees right into the jar. The machine sorts about ten candies a minute.

The machine does not know colours by itself: it learns them from the first six candies you feed it, and it keeps
refining each reference as more candies of that colour pass through.

All file paths below are relative to this repository. The sketch is `source/upstream/files/m_m_sorter_v4.ino`; the
part drawings (`Part Drawings.pdf`) and the stack drawing (`FULL_ASSEMBLY_DRAWING.pdf`) are in the same folder.

### What you need

Everything you buy is in the Bill of Material. Besides that you need:

- A glass jar with an 82 mm twist-off (lug) neck. The printed lid was sized on a Bonne Maman 13 oz jam jar; check the
  neck of any other jar against the lid before you print the rest.
- A clear plastic drink bottle about 70 mm across (68.5 to 72.5 mm fits the groove in the top layer). The author used
  a 1 L smartwater bottle. Its bottom half becomes the candy reservoir.
- A computer with the Arduino IDE and a USB port, a sharp utility knife, a small screwdriver and side cutters.
- Optional: a sheet of matte black paper for the inside of the sensing chamber.

### Safety and food notes

- The motors run from a plug-in 5 V adapter. Nothing in this build is wired to mains.
- Never power the stepper or the servo from the Uno 5 V pin: they draw more current than the Uno can supply and cause
  resets and wrong readings.
- Ordinary PLA prints are not certified food-safe and the inside of the machine is hard to clean. Treat the sorted
  candies as a demo, or print the candy-contact parts in a food-contact filament and keep everything clean.

### 1. Install the software and upload the sketch first

1. Install the Arduino IDE (2.x). The sketch uses the `Stepper` and `Servo` libraries, which come with the IDE; nothing
   else is needed.
2. Download `m_m_sorter_v4.ino` from the repository and put it in a folder named `m_m_sorter_v4` (the IDE wants the
   folder name to match the sketch name).
3. Connect the Uno with its USB cable, choose **Tools > Board > Arduino Uno** and the matching port, and click
   **Upload**.
4. Open the Serial Monitor at **9600 baud**. The sketch prints nothing while sorting; it prints a colour count when
   it stops.

The sketch starts as soon as the Uno powers up: it turns the rotator until the limit switch closes, then waits for the
first six candies. Leave the motors unplugged until the machine is assembled.

### 2. Print the parts

The author printed everything in PLA at 0.28 mm layer height. Most parts are press fits, so print a test part first and
sand or drill a hole slightly if a part is too tight on your printer.

Print these in **black** to cut reflections in the sensing chamber:

- `central_compartment_v4.STL` - the sensing chamber (stationary)
- `sensor_housing_v2.STL` - holds the RGB LED and the photoresistor
- `upper_disk_v3.STL`, `center_pin_v2.STL`, `lower_disk_v2.STL` - the three-part rotator

The rest can be any colour (the author used white so the only colour on the machine is the candies):

- `top_layer_v5.STL` - holds the stepper, the limit switch and the reservoir
- `funnel_cap_v3.STL` - sits on the stepper and guides candies to the loading hole
- `limit_switch_holder_v1.STL` - clamps the limit switch
- `secondary_funnel_v3.STL` - two ramps and the servo pocket
- `final_divider_v1.STL` - turns on the servo and sends the candy left, straight or right
- `lid_v2.STL` - screws onto the jar and carries the whole machine
- `jar-divider_1.STL` and `jar-divider_2.STL` - hold the clear divider panels in the jar

There is no file for the layer spacers: the Bill of Material uses nylon round spacers instead.

### 3. Build the sensing chamber

1. Push the photoresistor and the RGB LED into the two 6.2 mm holes of the sensor housing, facing into the curved side,
   and fix them with a little hot glue. Bend the legs so they leave the housing cleanly.
2. Glue the white LED into the back of the chamber in the central compartment, opposite the sensor window. Keep it
   clear of the chamber floor so the rotator can pass.
3. Optional: line the inside of the chamber with matte black paper (or sand it matte) to reduce reflections.
4. Snap the sensor housing into the side of the central compartment.

### 4. Build the rotator

1. Push the hexagon end of the centre pin into the hexagon socket of the lower disk.
2. Put the pin through the central compartment from below, then press the upper disk onto the top of the pin so the
   compartment is sandwiched between the two disks.
3. Optional but recommended: drive one M2 x 12 screw through the 7 mm floor of the lower disk into the 2 mm hole in
   the end of the centre pin.
4. Turn the rotator by hand. It must spin freely; sand the disk faces if it rubs.

### 5. Mount the stepper and the limit switch

1. Snap the 28BYJ-48 stepper into the top layer with its shaft pointing down. When the stack is assembled the
   flatted shaft drops through the upper disk into the slot in the top of the centre pin. Its two mounting ears match
   the 35 mm hole pitch.
2. Press the funnel cap onto the top of the motor.
3. Lay the limit switch in the U-shaped holder, roller facing out. Put two M2 x 14 screws through the slots of the top
   layer, through the switch and into the 2 mm holes of the holder; they cut their own thread.
4. Before tightening, slide the switch in its slots until the roller is pressed by the cam on the edge of the upper
   disk once per turn and released for the rest of the turn.

### 6. Build the secondary mechanism and the jar

1. Press the SG90 servo into the rectangular pocket of the secondary funnel, shaft pointing down.
2. Take one of the servo horns that came with the servo, cut it down so it fits the groove inside the final divider,
   press it in and fix the divider to the servo shaft with the small servo screw. Fit it after the first power-up
   (step 9), when the sketch has moved the servo to its centre position, with the divider pointing straight down the
   middle.
3. Cut six panels from the 0.8 mm clear sheet. Score the sheet several times with a utility knife along a ruler and
   snap it. Size the panels to your jar: each one runs from the centre to the wall and from the floor up to just below
   the lid. Expect some trial and error.
4. Slide the panels into the 1.0 mm slots of the two divider holders (the larger one at the bottom of the jar, the
   smaller one at the top) to make six 60 degree compartments.
5. Screw the lid onto the jar, check that the middle compartment sits right under the final divider, then glue the
   divider assembly into the jar if you want it permanent.

### 7. Stack the machine

The four layers are held together by three M3 x 80 mm screws through the 4 mm holes in their ears. From the top down
the order is: top layer, central compartment (with the rotator), secondary funnel (with the servo), lid.

1. Push the three screws down through the top layer.
2. On each screw, slide on nylon spacers, the next layer, more spacers and so on. The spacers sit in the 9 mm pockets on
   the ears. `FULL_ASSEMBLY_DRAWING.pdf` shows the approximate gaps; you will need to fine-tune them so the rotator
   turns freely and a candy leaving a ramp of the lower disk lands on the matching ramp of the secondary funnel.
3. Finish each screw with an M3 nut under the lid. Do not over-tighten: the stack must stay square.
4. Cut the drink bottle in half and keep the bottom half. Cut a hole in its bottom so candies can fall through, and stand it in
   the groove on the top layer around the funnel cap. This is the reservoir.

Longer screws (or M3 threaded rod) let you raise the secondary mechanism higher above the jar, which the author
suggests if candies bounce out of the compartments.

### 8. Wire everything

Everything plugs into the solderless breadboard. Use two separate power rails:

- **Logic rail**: Uno 5V and GND. Feeds the LEDs, the photoresistor divider and the limit switch.
- **Motor rail**: the 5 V adapter through the barrel-jack screw terminal (+ to the red rail, - to the blue rail).
  Feeds the ULN2003 board and the servo. Never connect the motor rail + to the Uno 5V pin.
- Connect the two GND rails together, so the Uno and the motors share ground.

Pin map, taken from the sketch (`m_m_sorter_v4.ino` lines 2-7 and 21) and the author's wiring diagram:

| Part | Connects to | Note |
|---|---|---|
| RGB LED red leg | D9 through 220 Ohm | PWM pin |
| RGB LED green leg | D10 through 220 Ohm | PWM pin |
| RGB LED blue leg | D11 through 220 Ohm | PWM pin |
| RGB LED common (longest leg) | GND | Common cathode LED |
| White LED anode (long leg) | D13 through 220 Ohm | Cathode to GND |
| Photoresistor, leg 1 | 5V (logic rail) | |
| Photoresistor, leg 2 | A0, and 10 kOhm to GND | Voltage divider |
| Limit switch COM | GND | |
| Limit switch NO | D8 | Internal pull-up; reads LOW when pressed |
| ULN2003 IN1 / IN2 / IN3 / IN4 | D2 / D4 / D6 / D7 | Motor plugs into the white socket |
| ULN2003 + and - | Motor rail 5 V and GND | |
| Servo signal (orange) | D3 | |
| Servo red / brown | Motor rail 5 V / GND | |

The author's text says the limit switch goes to pin 13, but the sketch and his wiring diagram both use D8 (D13 drives
the white LED). Follow the table.

Power the Uno from the computer USB cable so you can read the Serial Monitor, and plug in the 5 V adapter for the
motors.

### 9. First run: teach it six colours

1. Power everything with the reservoir empty. The rotator turns until the limit switch closes, the servo moves to its
   centre position (the sketch writes 80 degrees at start). Now fit the final divider pointing straight down the
   middle (step 6).
2. Press the Uno reset button to start again. After homing, the machine waits for its first candy.
3. Feed six candies one at a time, one of each colour. The order sets which compartment each colour goes to, and the
   final printout labels the six references Red, Orange, Yellow, Green, Blue and Brown in that order, so feed them in
   that order if you want the labels to match.
4. Then pour the rest into the reservoir. About 150 candies fit in one run.
5. When the chamber has been empty ten times in a row, the sketch prints the total and the count per colour on the
   Serial Monitor and stops. Press reset to sort another batch; it learns the six references again each time.

### 10. Tuning

- **Limit switch first**: if the rotator stops in the wrong place, slide the switch in its slots before changing any
  numbers. The step counts in the sketch (1400 for the first six candies, 1050 while sorting; lines 75 and 103-135)
  were tuned to the author's switch position.
- **Servo angle**: the centre position is `m = 80` and the left/right offset `h = 43` (lines 100-101 and 120-121). Change
  them if the divider does not line up with the compartments.
- **Empty-chamber check**: the sketch treats the chamber as empty when A0 reads more than 15 with the white LED on
  (line 173). If it skips candies or keeps spinning with a candy inside, print the reading with
  `Serial.println(check);` after line 170 and adjust the threshold.
- **Colour readings**: uncomment lines 214-218 to print the red, green and blue readings for every candy.

### Troubleshooting

- **The stepper hums but does not turn**: the four IN wires are in the wrong order; check D2, D4, D6, D7 against IN1 to
  IN4. The sketch itself passes them as `Stepper(2048, 2, 6, 4, 7)` on purpose.
- **The rotator jams**: the sketch reverses briefly when the switch is not reached after 200 small steps (lines
  141-154). Check for a candy stuck between the disks and that the rotator spins freely by hand.
- **A candy lands in the wrong compartment**: the author found that the final divider is a bit shallow, so a candy can
  stay on it while it turns back. Raise the secondary mechanism with longer spacers, or slow the sorting down.
- **Colours get mixed up**: block outside light (the chamber must be dark), check that the RGB LED is a common-cathode
  type and that the three resistors are 220 Ohm, and feed the six reference candies carefully.
- **The Uno resets when the motors move**: the motors are powered from the Uno, or the grounds are not joined. Use the
  separate 5 V adapter and connect the two GND rails.
- **Upload fails**: close any other program that uses the serial port and check the board and port in the Tools menu.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-arduino-mm-color-sorter/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=arduino-mm-color-sorter)
- [Bill of Material (PDF)](docs/Arduino%20Candy%20Color%20Sorter%20with%20Six-Compartment%20Jar%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Arduino%20Candy%20Color%20Sorter%20with%20Six-Compartment%20Jar%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 13 print files (STL) this build uses: central compartment, center pin, upper and lower disk, sensor housing, top layer, funnel cap, limit switch holder, secondary funnel, final divider, jar lid and the two jar divider holders, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2021-06-13`): the 13 STL files, the sketch `m_m_sorter_v4.ino`, `Part Drawings.pdf`, `FULL_ASSEMBLY_DRAWING.pdf` and `Coding Breakdown.pdf` in `files/`, and the author's photos and wiring diagram in `images/`. Unchanged.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Jackofalltrades_, Arduino M&M Color Sorter - https://www.instructables.com/Arduino-MM-Color-Sorter/ (Instructable `Instructable, published 2021-06-13`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, sketch, drawings and photos were published by Jackofalltrades_ under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms. M&M's is a trademark of Mars, Incorporated; this is an independent hobby build and Mars is not involved with it.

Changes in this repository: a new build guide (upload first, printing, sensing chamber, rotator, stepper and limit switch, secondary mechanism and jar dividers, stacking, a wiring table checked against the sketch and the wiring diagram with the limit switch on D8, a plug-in 5 V adapter for the motors with a shared ground, first run with the six reference candies, tuning and troubleshooting) and a Bill of Material with current US-available parts and the screw, spacer and switch sizes read from the print files and drawings. Print files and sketch unchanged.
