# 🤖 Warman Design & Build Competition 2025: Chassis & Drive System

**Subject:** 41059 Mechanical Design Fundamentals Studio 1 (UTS, 2025) · **Team:** 5 students
**My role:** Chassis, omni-wheel drive and wall system. I also worked on the design reviews and presentations.

![Robot](media/robot.jpg)
<!-- Suggested images: final robot (Fig. 1), CAD assembly of the chassis (Fig. 6), modular wall prototypes (Fig. 14) -->

## The challenge
The [Warman Design and Build Competition](https://warmandesignandbuild.org.au/), run with Engineers Australia, has university teams build an autonomous robot for a set task. In 2025 the robot had to **collect three balls of different sizes**, get past a **seesaw** (over it, or through the gaps around and under it), and **deposit the balls** on the far side within the time limit.

Our strategy was to keep it simple and predictable. The robot **never rotates, only strafes**, and it drives **under** the seesaw after a lifting arm raises it.

## What I designed

### Drive system
- **Four omni-wheels, each driven by its own stepper motor**, giving movement in every direction with no turning
- Picked using a **morphological chart and weighted scoring matrix** (turning ability, cost, weight, size, manufacturability, traction)
- **4 front IR sensors** for edge detection, so the robot could follow the track edge sideways

### Modular 3D-printed walls
- Switched from cardboard/plywood prototypes to **3D-printed modular walls**: lighter, which meant smaller, cheaper motors, plus precise cutouts that hold parts without screws
- Slimmed the walls from 40 mm to **30 mm** to make room for the external wheels and a 260 mm ball opening
- **Slide-in motor mounts with locking blocks** that hold each motor flush and stop balls knocking it loose
- **Chamfered front walls** to widen the ball intake in case the robot came in misaligned
- **Internal wire channels** to route cabling cleanly and keep it from snagging

### Floor and ball ramp
- A **laser-cut acrylic floor** sitting just 1 mm off the ground, with a ramp so balls roll out the back into the deposit zone
- **Wall-mounted limit switches** to detect when the robot is in position to deposit

### Engineering analysis
- Free-body diagram of the chassis: **4.2 kg robot → 41.2 N weight**, split into **18.4 N and 22.8 N** normal forces across the wheel axles
- Worked out the motor force needed across a range of friction coefficients to size the drive

## Outcome and lessons learnt
The robot completed the course in testing, but **failed just before the official demonstration**. Our best guess is a short circuit that damaged the motor drivers: the motors twitched, then locked up even after a full rewire. My planned improvements:
- **Insulate and separate wiring** in a larger electronics enclosure instead of packing it tightly
- Go back to a **soldered perfboard** for the motor drivers instead of a breadboard
- **Calibrate each motor's speed individually**, because one motor ran faster than the rest and caused drift that the IR sensors had to keep correcting

## Tools
`SolidWorks` · `3D printing` · `laser cutting` · `stepper motors` · `omni-wheels` · `IR sensors` · `limit switches`
