# Microduck HD-1910: build guide in pictures

Step-by-step assembly of the Microduck robot duck with 15 Feetech HD-1910 servos: legs, torso, neck and head. Every servo is numbered, every cable and screw is shown.

Language: **English** · [Deutsch](README.de.md) · [Español](README.es.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [简体中文](README.zh.md)

[Rotatable 3D version](https://makebriker.github.io/microduck-assembly-guide/#en) · [Printable PDF](pdf/microduck-hd1910-en.pdf)

> **Not yet built on real hardware by us: UNVERIFIED.** Positions come from the 3D files. The order follows kissqy's photos of a real HD-1910 duck and kryakva's guide. Cable paths, boards and the battery are drawn approximately.

![Microduck HD-1910](img/cover.webp)

**Yellow number** = servo you are handling now. **White number** = servo already fitted. **Dashed number** = servo hidden behind other parts. **Red** = screws. **Magenta** = cables. **◎** = bearing. **⎯** = servo cable. **✓** = how it looks when done. Left and right are the duck's own.

## Contents

- <a href="#S">**Servo setup**</a>: <a href="#S1">S1</a> <a href="#S2">S2</a> <a href="#S3">S3</a> <a href="#S4">S4</a> <a href="#S5">S5</a> <a href="#S6">S6</a> <a href="#S7">S7</a> <a href="#S8">S8</a>
- <a href="#R">**Right leg**</a>: <a href="#R1">R1</a> <a href="#R2">R2</a> <a href="#R3">R3</a> <a href="#R4">R4</a> <a href="#R5">R5</a> <a href="#R6">R6</a> <a href="#R7">R7</a>
- <a href="#L">**Left leg**</a>: <a href="#L1">L1</a> <a href="#L2">L2</a> <a href="#L3">L3</a> <a href="#L4">L4</a> <a href="#L5">L5</a> <a href="#L6">L6</a> <a href="#L7">L7</a>
- <a href="#T">**Torso and hips**</a>: <a href="#T1">T1</a> <a href="#T2">T2</a> <a href="#T3">T3</a> <a href="#T4">T4</a> <a href="#T5">T5</a> <a href="#T6">T6</a> <a href="#T7">T7</a> <a href="#T8">T8</a> <a href="#T9">T9</a> <a href="#T10">T10</a> <a href="#T11">T11</a>
- <a href="#H">**Neck and head**</a>: <a href="#H1">H1</a> <a href="#H2">H2</a> <a href="#H3">H3</a> <a href="#H4">H4</a> <a href="#H5">H5</a> <a href="#H6">H6</a> <a href="#H7">H7</a> <a href="#H8">H8</a> <a href="#H9">H9</a> <a href="#H10">H10</a> <a href="#H11">H11</a> <a href="#H12">H12</a> <a href="#H13">H13</a>

## Servo numbers

![10–14, 20–24, 30–34](img/servo-map.webp)

Give each servo its number **one at a time**, stick a label on it, and centre it at **2048** before you build. Never write a number while two servos with the same number share the cable. Steps S1–S8 show how.

| Servo | Joint | Horn points |
|---|---|---|
| **10** | right hip, turn | down |
| **11** | right hip, sideways | front |
| **12** | right hip, forward/back | towards the middle of the duck |
| **13** | right knee | towards the middle of the duck |
| **14** | right ankle | away from the middle |
| **20** | left hip, turn | down |
| **21** | left hip, sideways | front |
| **22** | left hip, forward/back | towards the middle of the duck |
| **23** | left knee | towards the middle of the duck |
| **24** | left ankle | away from the middle |
| **30** | neck, forward/back | left |
| **31** | head, nod | left |
| **32** | head, turn | down |
| **33** | head, tilt sideways | front |
| **34** | beak | left |


## Wiring

![HUB → 10–14, 20–24, 30–34 → HAT](img/wiring.webp)

- Four branches leave the HUB: **10 → 11 → 12 → 13 → 14**, **20 → 21 → 22 → 23 → 24**, **30 → 31 → 32 → 33 → 34 → HAT**, and the balance sensor **IMU (number 200)**. Which branch takes which HUB socket does not matter.
- The two sockets on a servo are the same: either can be “in”.
- HD-1910 pins: **1 signal, 2 V, 3 ground**. The XL330 order is reversed, so never use an XL330 lead or adapter without metering it.
- **Servo 34 → HAT needs a crossover cable** (2.0 mm plug to 2.5 mm plug, pins 1 and 3 swapped). Meter it before first power.
- Leg current runs from the HUB straight to the legs, never through the HAT (3 A at most).
- Fit a 5 A fuse and a switch between battery and HUB.
- Plug and unplug only with the power **off**. An HD-1910 must never see more than **8.4 V**; a full battery is exactly at that limit. On the bench use 7.4 V with a current limit.

## Before you start

- All 15 servos have their numbers, are labelled and stand at 2048. The horns have not moved since.
- Power is off and the battery is out until the last step.
- Rear discs: servos **30 and 31 need the passive disc on the back**, because screws go into it. kryakva removes it from the other servos. **UNVERIFIED** on our parts.
- Meter every servo cable: 1–1, 2–2, 3–3 connected and no other pair. All wires are black, and some cables are sold as “reverse”.

**Counted from the steps.** Screws: 11 × M2.5×6, 6 × M2×4, 102 × M2×5, 9 × M2×6, 4 × ⌀2.3–2.5 ?. Bearings: 3 × 10×15×3, 11 × 16×22×4. M2×4 is not in the BOM: buy it separately.

## Screw length matters

The horn is only **2.5 mm** thick and the servo case starts 0.5 mm behind it. A screw that is too long presses on the case and **jams or damages the servo**. These sizes are calculated from Feetech's 3D model and our printed parts; none has been tried on real parts (**UNVERIFIED**).

| Where | Steps | Plastic under the head | Goes in / room | Use |
|---|---|---|---|---|
| Into a horn | R2, R3, R6, T8, T10, H2, H5 | 2.6–3.0 mm | 2.0–2.4 / 2.5 mm | **M2×5** |
| Into a horn or rear disc through thicker plastic | H3, H11 | 3.3–3.4 mm | 1.6–1.7 / 2.5 mm | **M2×5** |
| Beak on its horn | H8 | 3.7–4.2 mm | 1.8–2.3 / 2.5 mm | **M2×6** |
| Into a servo case | R1, R4, T3, T7, H1, H4 | 1.8–2.0 mm | 3.0–3.2 / 3.5 mm | **M2×5** |
| Front plate | T9 | 1.5 mm | 3.5 / 3.5 mm | **M2×5** |
| Trunk plate and back of the hip bracket | T1, T9 | 0.8–1.0 mm | 3.0–3.2 / 3.5 mm | **M2×4** |
| Trunk plate + battery holder tab | T3 | 3.4 mm | 2.6 / 3.5 mm | **M2×6** |
| Ankle into foot | R5 | 1.5 mm | 4.5 / 12 mm | **M2×6** |
| Plastic into plastic | T6 | – | – | **M2×5** |
| Plastic into plastic | T7 | – | – | **M2×6** |
| Plastic into plastic | H7, H9, H12 | 1.6–2.4 mm | – | **M2.5×6** |
| Thigh cover, rear centre of the servo | T11 | 1.5 mm | – / 4.1 mm | **⌀2.3–2.5 ?** |


- **Try one screw first**, by hand. If it goes tight before the head sits down, take it out and use a shorter one. After every horn joint, turn the joint by hand: it must feel the same as before.
- Where the thicker plastic leaves M2×5 only 1.6 mm of grip, M2×6 would go in 2.6–2.7 mm. That is past the horn but just short of the case. Use it only if M2×5 does not hold, and only after trying it by hand.
- The BOM lists only self-tapping screws. The horn holes measure 1.6 mm, the usual size for an M2 **machine** thread. Look into a horn hole first: if you see a thread, use machine screws there.

<a id="S"></a>

# Servo setup

Do this once for each of the 15 servos, before you build anything. You need the FE-URT-2 board, a Windows computer and Feetech's program [FD](https://www.feetechrc.com/software.html) (we used 1.9.8.3). The blue numbers in the pictures match the numbered lines. We did these steps with our own servos.

<a id="S1"></a>

## S1. Connect one servo

![S1](img/S1.webp)

1. Plug **one** servo into a white 3-pin `TTL-Bus` socket of the URT-2. The plugs differ (2.0 mm and 2.5 mm), so you need an adapter cable. On the servo, the socket is in the notch on the label side.
2. Meter the cable first: servo pin 1 to `S`, pin 2 to `V1`, pin 3 to `G`. On our cable, white is `S`, red is `V1` and black is `G`. Colours can differ, so trust the meter.
3. Connect the URT-2 to the computer with a USB **data** cable. USB powers the servo.

✓ **Check:** In the Windows Device Manager, a line with **CH343** appears under **Ports (COM & LPT)**. Remember its COM number.

⚠ **Note:** The switch `3V3` / `5V` sets only the signal level; ours works at `3V3`.

<a id="S2"></a>

## S2. Power it with the battery

![S2](img/S2.webp)

1. For every movement under load, add a battery or a power supply, and **leave USB connected**. Connect **+** to `V1` and **−** to `G`, the pair on the `TTL-Bus` side. The pair `V2` / `G` stays empty.
2. Use 7.4 V and never more than **8.4 V**. The board takes up to 12 V, but the servo does not. Measure the battery first, and put a 2 A fuse in the **+** wire.
3. Switching on: USB first, then the battery. Switching off: the battery first, then USB.
4. USB alone is enough to find a servo and give it a number: the board passes about 5 V on to it. Our servos also moved to the middle this way, with nothing fixed to them. Then the blue screw terminals stay empty.

✓ **Check:** Between `V1` and `G`, a meter shows about 5 V with USB alone, or the battery voltage with the battery connected.

⚠ **Note:** Is it safe to connect both? Yes, this is the maker's own wiring: [Feetech's sheet](https://akizukidenshi.com/goodsaffix/URT-2.pdf) shows USB and the external supply connected together, and [ArmDojo's guide](https://armdojo.com/blogs/guides/feetech-servo-setup-guide-fe-urt-2-wiring-voltage-ids) says the same for the HD-1910. Some build guides warn that current could flow back into the computer; we saw no sign of that on our board. Go by the letters on the board: one picture in Feetech's sheet has + and − swapped.

<a id="S3"></a>

## S3. Connect FD to the board

![S3](img/S3.webp)

1. Start FD. At **Com**, choose your COM number.
2. Set **BaudR** to **1000000**. FD starts with 115200, and a new servo does not answer at that speed.
3. Click **Open**.

✓ **Check:** The button now says **Close**.

⚠ **Note:** No COM number in the list? Try another USB cable first: some only charge. Then try the `CH341SER` driver from WCH.

<a id="S4"></a>

## S4. Find the servo

![S4](img/S4.webp)

1. Click **Search**.
2. A new servo appears with ID **1** and the name HDS1910.
3. Click its line to select it.

✓ **Check:** **Select ID:1** appears above the list. On the right, **Voltage** shows about 4.5 V on USB, or the battery voltage, and **State** shows **Normal**.

⚠ **Note:** Nothing found? Check **BaudR** and the cable. Connect only one servo: new servos all have number 1 and disturb each other.

<a id="S5"></a>

## S5. Give it its number

![S5](img/S5.webp)

1. Open the **Programming** tab.
2. Click the line **Main ID**.
3. Type the new number at the bottom right, for example **10**. The table of servo numbers above shows which one you need.
4. Click the **Save** button next to it, **not** the one at the top.

⚠ **Note:** Change nothing else in this table.

<a id="S6"></a>

## S6. “Parameter save failed” is normal here

![S6](img/S6.webp)

1. FD may now say **Parameter save failed**. Click **OK**. Do not save again.
2. Click **Search**.
3. The servo appears with its new number.

✓ **Check:** Only the new number is in the list.

⚠ **Note:** The servo answers under its new number at once. FD is probably still waiting for the old one. If the old number is still in the list, repeat step S5.

<a id="S7"></a>

## S7. Move it to 2048

![S7](img/S7.webp)

1. Nothing may be fixed to the servo, and its shaft must turn freely. Open the **Debug** tab and click the servo's line.
2. Enter **Acc 10**, **Speed 200** and **Goal 2048**.
3. Click **Set**. If the servo does not move, tick **Torque Enable** and click **Set** again.
4. Wait until it stands still, then read **Position**.

✓ **Check:** **Position** shows 2048, or one step more or less.

⚠ **Note:** Never leave **Acc** at 0: that means full acceleration, and the servo jumps. You do not need the **Offset** button.

<a id="S8"></a>

## S8. Label it, then take the next one

![S8](img/S8.webp)

1. Disconnect the battery first if you use one, then the USB cable, then the servo.
2. Write its number in the white **ID** field on the servo, or stick a label on it.
3. Do not turn its shaft any more. If it moved, repeat step S7.
4. Do steps S1 to S7 with the next servo. Tick off each one in the picture.

✓ **Check:** 15 servos with 15 different numbers, all at 2048.

⚠ **Note:** Horn not fitted yet? Fit it now, with the servo at 2048 and unplugged. Choose the position where the holes line up best with the edges of the case. **UNVERIFIED** on our parts.

<a id="R"></a>

# Right leg

On the bench, without the torso.

<a id="R1"></a>

## R1. Servos 12 and 13 on the thigh plate

![R1](img/R1.webp)

1. Lay servo **12** and servo **13** side by side, horns the same way. 12 lies flat, 13 stands with its tail up.
2. Put `upper_leg_rigidity_plate` over both horns. Each horn sits in the middle of its ring.
3. Two screws into each servo.

✓ **Check:** Both horns turn without touching the plate.

Real photos (kissqy): [leg-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-01-studio.webp)

<a id="R2"></a>

## R2. Hip bracket on servo 12

![R2](img/R2.webp)

1. Push a 16×22×4 bearing onto the round shoulder of `hip_l`.
2. Servo 12 at 2048: set `hip_l` on its horn as drawn. The second round face points to the front of the duck.
3. Four screws, in a cross pattern. The bearing ends up inside the ring of the plate.

✓ **Check:** The bracket sits flat on the horn and swings freely.

⚠ **Note:** The file is called `hip_l` for both legs: it is the same part, not a left one.

Real photos (kissqy): [leg-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-02-studio.webp) · [leg-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-03-studio.webp)

<a id="R3"></a>

## R3. Shin on servo 13

![R3](img/R3.webp)

1. Push a 16×22×4 bearing onto the round shoulder of `leg`.
2. Servo 13 at 2048: hold the shin **straight down**.
3. The four holes form an X, not a +. The horn has 8 holes, so they meet **without moving the horn**. Four screws.

✓ **Check:** The knee is straight at 2048.

⚠ **Note:** If the holes do not meet, stop. Do not turn the horn or the servo to force a fit.

Real photos (kissqy): [leg-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-04-studio.webp) · [leg-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-05-studio.webp)

<a id="R4"></a>

## R4. Servo 14 on the shin

![R4](img/R4.webp)

1. Servo **14** goes on the **inner** side of the shin, horn pointing **outward**, away from the shin.
2. Its rear centre lines up with the round pivot at the bottom of the shin.
3. Two screws through the shin into the servo.

✓ **Check:** You can still reach both sockets of servo 14.

Real photos (kissqy): [leg-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-06-studio.webp)

<a id="R5"></a>

## R5. The foot

![R5](img/R5.webp)

1. Press the small 10×15×3 bearing into the **inner** wall of `ankle_right`, from inside.
2. Drop `ankle_right` into `foot_right`. One M2×6 screw from above.
3. Stretch the soft `sole_right` over the bottom.

⚠ **Note:** Our `ankle_right` is one U-shaped piece. kissqy's version is two pieces, so the photos look different.

Real photos (kissqy): [leg-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-07-studio.webp) · [leg-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-08-studio.webp) · [leg-09](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-09-studio.webp)

<a id="R6"></a>

## R6. Foot on servo 14

![R6](img/R6.webp)

1. Bring the foot up from below. The pivot of the shin goes into the small bearing; the horn goes behind the wall with four holes.
2. Servo 14 at 2048: hold the sole level.
3. Four screws from the outside.

✓ **Check:** The foot tips forward and back freely, and the sole is level at 2048.

Real photos (kissqy): [leg-10](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-10-studio.webp) · [leg-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-11-studio.webp) · [leg-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-12-studio.webp)

<a id="R7"></a>

## R7. Cables 12 → 13 → 14

![R7](img/R7.webp)

1. One cable from the **lower** socket of 12 to the **front** socket of 13.
2. One cable from the **rear** socket of 13 to the **rear** socket of 14.
3. Leave the **upper** socket of 12 empty for step T10. The other socket of 14 stays empty: it is the end of the chain.

✓ **Check:** Bend knee and ankle all the way both ways. No cable goes tight or gets pinched.

Real photos (kissqy): [leg-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-13-studio.webp)

<a id="L"></a>

# Left leg

The mirror image of the right leg: servos 20–24 in place of 10–14.

<a id="L1"></a>

## L1. Servos 22 and 23 on the thigh plate

![L1](img/L1.webp)

1. Lay servo **22** and servo **23** side by side, horns the same way. 22 lies flat, 23 stands with its tail up.
2. Put `upper_leg_rigidity_plate` over both horns. Each horn sits in the middle of its ring.
3. Two screws into each servo.

✓ **Check:** Both horns turn without touching the plate.

Real photos (kissqy): [leg-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-01-studio.webp)

<a id="L2"></a>

## L2. Hip bracket on servo 22

![L2](img/L2.webp)

1. Push a 16×22×4 bearing onto the round shoulder of `hip_l`.
2. Servo 22 at 2048: set `hip_l` on its horn as drawn. The second round face points to the front of the duck.
3. Four screws, in a cross pattern. The bearing ends up inside the ring of the plate.

✓ **Check:** The bracket sits flat on the horn and swings freely.

⚠ **Note:** The file is called `hip_l` for both legs: it is the same part, not a left one.

Real photos (kissqy): [leg-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-02-studio.webp) · [leg-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-03-studio.webp)

<a id="L3"></a>

## L3. Shin on servo 23

![L3](img/L3.webp)

1. Push a 16×22×4 bearing onto the round shoulder of `leg`.
2. Servo 23 at 2048: hold the shin **straight down**.
3. The four holes form an X, not a +. The horn has 8 holes, so they meet **without moving the horn**. Four screws.

✓ **Check:** The knee is straight at 2048.

⚠ **Note:** If the holes do not meet, stop. Do not turn the horn or the servo to force a fit.

Real photos (kissqy): [leg-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-04-studio.webp) · [leg-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-05-studio.webp)

<a id="L4"></a>

## L4. Servo 24 on the shin

![L4](img/L4.webp)

1. Servo **24** goes on the **inner** side of the shin, horn pointing **outward**, away from the shin.
2. Its rear centre lines up with the round pivot at the bottom of the shin.
3. Two screws through the shin into the servo.

✓ **Check:** You can still reach both sockets of servo 24.

Real photos (kissqy): [leg-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-06-studio.webp)

<a id="L5"></a>

## L5. The foot

![L5](img/L5.webp)

1. Press the small 10×15×3 bearing into the **inner** wall of `ankle_left`, from inside.
2. Drop `ankle_left` into `foot_left`. One M2×6 screw from above.
3. Stretch the soft `sole_left` over the bottom.

⚠ **Note:** Our `ankle_left` is one U-shaped piece. kissqy's version is two pieces, so the photos look different.

Real photos (kissqy): [leg-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-07-studio.webp) · [leg-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-08-studio.webp) · [leg-09](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-09-studio.webp)

<a id="L6"></a>

## L6. Foot on servo 24

![L6](img/L6.webp)

1. Bring the foot up from below. The pivot of the shin goes into the small bearing; the horn goes behind the wall with four holes.
2. Servo 24 at 2048: hold the sole level.
3. Four screws from the outside.

✓ **Check:** The foot tips forward and back freely, and the sole is level at 2048.

Real photos (kissqy): [leg-10](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-10-studio.webp) · [leg-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-11-studio.webp) · [leg-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-12-studio.webp)

<a id="L7"></a>

## L7. Cables 22 → 23 → 24

![L7](img/L7.webp)

1. One cable from the **lower** socket of 22 to the **front** socket of 23.
2. One cable from the **rear** socket of 23 to the **rear** socket of 24.
3. Leave the **upper** socket of 22 empty for step T10. The other socket of 24 stays empty: it is the end of the chain.

✓ **Check:** Bend knee and ankle all the way both ways. No cable goes tight or gets pinched.

Real photos (kissqy): [leg-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-13-studio.webp)

<a id="T"></a>

# Torso and hips

Set servo cables before parts cover them. The legs go on at the end of this chapter.

<a id="T1"></a>

## T1. Servos 10 and 20 on the trunk plate

![T1](img/T1.webp)

1. Set servo **10** in the right opening of `trunk_base` and servo **20** in the left one, **horns DOWN** through the holes. Small pins locate the front edges.
2. One M2×4 screw from below into the **outer** rear hole of each servo.
3. Leave the two **inner** rear holes empty: step T3 uses them.

✓ **Check:** Right means the duck's right. The servos stand above the plate, the horns are below it.

Real photos (kissqy): [torso-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-01-studio.webp)

<a id="T2"></a>

## T2. Leg cables through the slot

![T2](img/T2.webp)

1. Plug one cable into the **inner** socket of servo 10 and one into the inner socket of servo 20.
2. Pass both down through the slot in the plate. Label them **11** and **21**.

✓ **Check:** Both cables hang below the plate, clear of the horns.

Real photos (kissqy): [torso-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-02-studio.webp) · [torso-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-03-studio.webp)

<a id="T3"></a>

## T3. Battery holder

![T3](img/T3.webp)

1. Bring `power_support` up from the back. Its lower tabs go under the plate, its upper tabs over the servos.
2. Two M2×6 screws from below through plate and tab.
3. Two M2×5 screws from above into the servos.

✓ **Check:** The holder stands straight, and the leg cables are not pinched under the tabs.

Real photos (kissqy): [torso-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-07-studio.webp)

<a id="T4"></a>

## T4. HUB and its cables

![T4](img/T4.webp)

1. Our HUB kit has only three sockets fitted. First solder a fourth 3-pin socket, the same type as the others, into the empty `CN7` footprint.
2. Lay the HUB across servos 10 and 20.
3. One cable each from the HUB to the **outer** sockets of 10 and 20.
4. A third cable goes up for the neck. Label it **30**.
5. A fourth cable hangs down in front of the holder, for the IMU. Label it **200**.

✓ **Check:** Meter the HUB before you close anything: no short between V and G, and all four sockets with the same pin order as the servos.

⚠ **Note:** The HUB is a placeholder in the picture. kissqy fixes theirs with screws into their own holder; how our HUB kit fastens here is **UNVERIFIED**. Its solder side must not touch metal. Whether `CN7` is wired to the bus is **UNVERIFIED** too: meter it like the other sockets. Without soldering, the IMU can go on the HAT's second bus socket instead, with a long crossover cable up the neck.

Real photos (kissqy): [torso-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-04-studio.webp) · [torso-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-05-studio.webp)

<a id="T5"></a>

## T5. Balance sensor (IMU)

![T5](img/T5.webp)

1. Plug the cable labelled **200** into the socket of the IMU2DXL board.
2. Fix the board flat on the front of the battery holder, just below the trunk plate, socket pointing **up**. It must not move at all.
3. Tuck the spare cable along the side of the holder, clear of the battery path.

✓ **Check:** The board is tight and square. Write down which way its arrows point: the software needs it.

⚠ **Note:** The board answers on the servo bus as number **200** (bench check, 2026-12-29). It is not a servo: never give it a servo number. The holder has four small holes 21.2 × 25.7 mm apart, made for kissqy's board; whether the IMU2DXL fits them is **UNVERIFIED**. If not, use thin double-sided foam tape. Mounted any other way than kissqy's, it needs a new calibration.

Real photos (kissqy): [torso-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-06-studio.webp) · [torso-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-08-studio.webp)

<a id="T6"></a>

## T6. Battery contact board

![T6](img/T6.webp)

1. Put the banana board into the slot at the top of the holder, the two gold pins pointing into the battery bay.
2. Lock it with `banana_pcb_locker` and two M2×5 screws.
3. Lead the red and black wires to the HUB: + to V, − to G. Put the fuse and the switch in this pair.

✓ **Check:** Meter it: + reaches V, − reaches G, and there is no contact between the two.

⚠ **Note:** Follow the printed marks and the meter, not the wire colours. The battery stays out.

Real photos (kissqy): [torso-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-07-studio.webp) · [torso-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-11-studio.webp) · [banana-battery-rear-white](https://kissqy.github.io/Microduck-kissqy/assets/boards/banana-battery-rear-white.jpg)

<a id="T7"></a>

## T7. Body shells

![T7](img/T7.webp)

1. Close `left_shell` first, then `right_shell`. The neck cable comes out of the top.
2. One M2×5 from above through each shell into the rear of servos 10 and 20.
3. One M2×6 at the back joins the two shells.

✓ **Check:** Both gold pins stick into the bay without touching a shell. No cable is pinched. The battery path is clear.

Real photos (kissqy): [torso-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-12-studio.webp) · [torso-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-13-studio.webp)

<a id="T8"></a>

## T8. Hip brackets

![T8](img/T8.webp)

1. Push a 16×22×4 bearing onto the round shoulder of each `yaw2roll`.
2. Servos 10 and 20 at 2048: set the brackets on the horns, open side to the **front**. Lead the cables 11 and 21 past the brackets.
3. Four screws each, from below.

✓ **Check:** Both brackets turn freely.

⚠ **Note:** Do this before servos 11 and 21: they cover these screws.

Real photos (kissqy): [torso-14](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-14-studio.webp) · [torso-15](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-15-studio.webp)

<a id="T9"></a>

## T9. Servos 11 and 21

![T9](img/T9.webp)

1. Slide servo **11** into the right bracket and **21** into the left one, **horns to the front**, tails down.
2. Two M2×4 screws each from the **back**.
3. Front plate `bearing_roll`: two M2×5 at the top into the bracket, two at the bottom into the servo. Then push the 16×22×4 bearing onto its ring.
4. Plug the waiting cables into the **outer** sockets of 11 and 21.

✓ **Check:** Both hips swing sideways without pulling on the cable.

Real photos (kissqy): [torso-16](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-16-studio.webp) · [torso-17](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-17-studio.webp) · [torso-18](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-18-studio.webp) · [torso-19](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-19-studio.webp)

<a id="T10"></a>

## T10. Hang the legs

![T10](img/T10.webp)

1. Servos 11, 12, 21 and 22 at 2048: hold each leg straight down.
2. Put `hip_l` on the horn of 11 (right leg) or 21 (left leg). Four screws each from the **front**.
3. One cable from the **inner** socket of 11 over the top of the leg to the **upper** socket of 12. The same from 21 to 22.

✓ **Check:** Swing each leg out, in, forward and back. The cable never goes tight.

Real photos (kissqy): [leg-14](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-14-studio.webp) · [leg-15](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-15-studio.webp)

<a id="T11"></a>

## T11. Thigh covers

![T11](img/T11.webp)

1. Check all leg cables first: the covers close over the sockets of 12 and 22.
2. Fit `right_upper_leg` and `left_upper_leg` from the outside.
3. One screw into the rear centre of each servo 12, 13, 22 and 23.

✓ **Check:** Bend hips and knees all the way once more.

⚠ **Note:** This screw size is **UNVERIFIED**. The hole is only about 4.1 mm deep and M2.5×6 looks 0.4 mm too long. kryakva uses M2.3×4 on their own cover. Do not force it.

Real photos (kissqy): [leg-16](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-16-studio.webp)

<a id="H"></a>

# Neck and head

The neck and head are built on the bench and go on the torso as one piece.

<a id="H1"></a>

## H1. Neck: servos 30 and 31

![H1](img/H1.webp)

1. Servo **30** below with its tail up, servo **31** above with its tail down, both horns to the **left**.
2. One `neck` plate on each side, four M2×5 screws each.
3. One short cable between 30 and 31.

✓ **Check:** Both servos keep their rear disc. Both horns and both discs turn freely.

<a id="H2"></a>

## H2. Neck fork on servo 32

![H2](img/H2.webp)

1. Servo **32**: horn **down**, tail to the duck's right.
2. Put the 16×22×4 bearing and `neck_pitch` on from below. Servo 32 at 2048: the fork opens downward, one arm left and one arm right.
3. Four screws from below, between the arms.

✓ **Check:** The fork turns freely.

⚠ **Note:** The original robot holds this bearing in an extra plate on servo 32 (`yaw_bearing_surface`). Our printed set has no such plate, so what holds the bearing is **UNVERIFIED**. Do this step before the neck goes in: it covers the screws.

<a id="H3"></a>

## H3. Head bracket on servo 33

![H3](img/H3.webp)

1. Servo **33**: horn to the **front**, tail to the duck's right.
2. Put the first 16×22×4 bearing over the horn side, then `yaw_roll_motion` on the horn. Servo 33 at 2048: the bracket is level.
3. Four screws from the front. Then push the second bearing onto the front shaft.

✓ **Check:** The bracket turns freely in both bearings.

⚠ **Note:** Do this before servo 32 goes in: it covers these screws.

<a id="H4"></a>

## H4. Servo 32 into the head bracket

![H4](img/H4.webp)

1. Push servo **32** with its fork up into `yaw_roll_motion`.
2. Four screws from above.
3. One cable between 32 and 33.

✓ **Check:** Turn 32 and 33 by hand. The cable leaves enough slack for both.

<a id="H5"></a>

## H5. Neck into the fork

![H5](img/H5.webp)

1. Push the top of the neck up between the arms of `neck_pitch`. Servo 31 at 2048: the neck is in line with the fork.
2. Four screws from the left into the horn of 31, four from the right into its rear disc.
3. One cable between 31 and 32.

✓ **Check:** Nod and turn the head bracket. The cable must not catch in the fork.

<a id="H6"></a>

## H6. Into the lower head shell

![H6](img/H6.webp)

1. Press the 10×15×3 bearing into the duck's **right** side wall of `bottom_head_shell`.
2. Lower the neck through the opening. The front and rear roll bearings drop into their half-round seats.
3. Set servo **34** into its cradle on the left, horn to the **left**.
4. One cable between 33 and 34.

✓ **Check:** Both roll bearings sit fully down. The head tilts sideways freely.

Real photos (kissqy): [head-lower-shell](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/head-lower-shell-studio.webp) · [beak-bearing](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/beak-bearing-studio.webp)

<a id="H7"></a>

## H7. Motor support

![H7](img/H7.webp)

1. Lay `motor_support` over servos 33 and 34 and the bearings.
2. Four M2.5×6 screws from above.

✓ **Check:** Servo 34 cannot move, and the head still tilts freely. If it binds, loosen the screws and seat the bearings again.

<a id="H8"></a>

## H8. Beak

![H8](img/H8.webp)

1. Stick the soft `jaw_soft` onto `jaw` with double-sided tape.
2. Bring the beak up from below. Its pin goes into the small bearing on the right, its four holes onto the horn of 34 on the left.
3. Servo 34 at 2048: the beak is closed. Four M2×6 screws from the left.

✓ **Check:** The beak opens and closes without rubbing.

Real photos (kissqy): [beak-installed](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/beak-installed-studio.webp)

<a id="H9"></a>

## H9. Face: eye, sensors, computer

![H9](img/H9.webp)

1. Glue or tape the eye part `noenoeil` into `face_part`.
2. ToF distance sensor first, then the camera.
3. Plug the camera ribbon into the ZERO 3W. Then screw the ZERO on with four M2.5×6.
4. Push the HAT onto the pins of the ZERO. Plug the four ToF wires into the HAT.

✓ **Check:** The ribbon is straight and locked, and nothing metal touches the back of the ZERO.

⚠ **Note:** Check the plug order against the marks on your HAT and sensor. Generic four-wire cables have no fixed colours.

Real photos (kissqy): [01-tof-mount](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/01-tof-mount.jpg) · [02-camera-ribbon](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/02-camera-ribbon.jpg) · [03-zero-clearance](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/03-zero-clearance.jpg)

<a id="H10"></a>

## H10. Face and speaker into the head

![H10](img/H10.webp)

1. Set the finished face into the front of the lower shell. Do not screw it: the two head shells clamp it.
2. Fix the speaker flat behind the motor support, above servo 33, and plug it into the HAT.
3. **Crossover cable** from the free socket of 34 to the HAT.

✓ **Check:** Meter the crossover cable once more: battery voltage may appear only on the middle pin.

⚠ **Note:** The black speaker wire is **not** ground. Never join it to G.

Real photos (kissqy): [04-hat-wiring](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/04-hat-wiring.jpg) · [05-head-overview](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/05-head-overview.jpg)

<a id="H11"></a>

## H11. Head onto the torso

![H11](img/H11.webp)

1. Lower the neck between the two ears of the body shells. Servo 30 at 2048: the neck stands as drawn.
2. Four screws from the left into the horn of 30, four from the right into its rear disc.
3. Plug the waiting HUB cable into the free socket of 30.

✓ **Check:** Move neck and head through the full range. The cable does not go tight. Leave a loose loop at every joint.

Real photos (kissqy): [05-head-neck](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/05-head-neck.jpg)

<a id="H12"></a>

## H12. Close the head

![H12](img/H12.webp)

1. Stick `soft_mouth_top` under the front edge with double-sided tape.
2. Put `top_head_shell` on. It clamps the face.
3. Three M2.5×6 screws from below.

✓ **Check:** No cable is pinched. Beak, nod, turn and tilt still move freely.

<a id="H13"></a>

## H13. Battery and first power

![H13](img/H13.webp)

1. Put the duck on a **stand**, feet in the air. Switch off.
2. Meter the battery: never above **8.4 V**.
3. Slide the NP-F550 up from below until both gold pins sit in its contacts.
4. Switch on and **test the e-stop first**. Only then calibrate and move.

✓ **Check:** Nothing gets warm, and Studio lists all 15 servos.

⚠ **Note:** Smell, heat or a stuck servo: switch off at once and take the battery out.

Real photos (kissqy): [banana-battery-front-white](https://kissqy.github.io/Microduck-kissqy/assets/boards/banana-battery-front-white.jpg)

# Other ready-made guides

| Guide | What it is | Mind the difference |
|---|---|---|
| [kissqy/Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy) | Best photos of a real HD-1910 build | Their own printed parts, some differ from ours |
| [axsystemshq/kryakva](https://github.com/axsystemshq/kryakva) | Interactive 3D guide for HD-1910, English and Russian | Redesigned parts: their screw lengths are not ours |
| [lsk0522/microduck](https://github.com/lsk0522/microduck) | 35-page PDF in Korean with a screw table | For the original XL330 parts |
| [fanhao375/microduck-replica-cad](https://github.com/fanhao375/microduck-replica-cad) | Source of our printed parts, with a 21-page manual | Shows part views, not steps |


# Credits and licence

**CC BY-NC-SA 4.0**: share and adapt with credit and under the same licence, **no commercial use**. The full list of sources is in [LICENSE.md](LICENSE.md). Unofficial: not affiliated with Pollen Robotics or Feetech.
