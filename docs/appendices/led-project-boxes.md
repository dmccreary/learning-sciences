---
title: "LED Project Boxes - Twelve Base Units for Curious Builders"
description: "A design proposal for 12 hand-held project boxes built around the Raspberry Pi Pico, LEDs, buttons, knobs, sensors, motors, and small displays, inspired by Froebel's Gifts and Montessori's self-correcting materials."
---

# Appendix B: LED Project Boxes

What would [Froebel's Gifts](../stories/froebel/index.md) look like if they could light up?

This appendix proposes 12 small *project boxes*. Each one is a **base unit** — a finished object a young child can play with, which an older builder can then open, reprogram, and extend. This is a design proposal: none of these 12 boxes has been built or tested as described here.

!!! mascot-neutral "Bloom's Design Note"
    <img src="../../img/mascot/neutral.png" class="mascot-admonition-img" alt="Bloom the elephant">
    Let's build a mental model. As you read each box, ask what the child's hands do and what the box shows in return.

## Design Principles

Two of our graphic novels supply the ideas behind the collection. Froebel gave children a *sequence* of materials, where each one added something new. [Montessori](../stories/montessori/index.md) built materials that showed a child their own mistake, with no adult needed to point it out.

- **One new idea per box.** A child (or a parent) is never learning two new things at once.
- **Play first.** Every box does something the moment it's switched on, with no computer, app, or reading required.
- **Cause and effect you can see.** A hand moves, and a light, sound, picture, or motor answers right away.
- **Open when ready.** The same box that entertains a three-year-old becomes a programming project for an older child.
- **Grow by curiosity.** The base unit stays small, and expansions follow the questions a learner asks.

## What Every Box Shares

A shared design means a child learns the box once, and code moves between boxes.

| Feature | Design choice |
|---|---|
| Size | Small enough for a three-year-old to hold |
| Power | A power button on the front right |
| Brain | A Raspberry Pi Pico, with the same pin map for shared parts |
| Mode button | One button that steps through the programs; the first mode is the plainest cause and effect |
| Expansion | Two ports on the back: one for I2C sensors and displays, one for more NeoPixels |
| Battery | AA cells behind a screwed door |

*I2C* is a two-wire connection that lets one microcontroller talk to several sensors and displays. The *pin map* is the list of which part plugs into which pin on the Pico.

Each box also aims to offer three ways to play, borrowed from Froebel's forms:

- **Forms of life** — the box imitates something real, such as a nightlight or a traffic signal.
- **Forms of knowledge** — the box shows an idea, such as counting or measuring.
- **Forms of beauty** — the box makes patterns that are a pleasure to watch.

## The Twelve Boxes

The numbering suggests an order, from direct cause and effect toward behavior that the box decides for itself. A learner can start anywhere.

### Light

| # | Box | Parts | At age three | Where curiosity goes |
|---|---|---|---|---|
| 1 | **Color Mixer** | Three knobs with red, green, and blue caps; 12-pixel strip | Turn knobs to make purple | Numbers from 0 to 255, saving favorite colors |
| 2 | **Tilt-a-Rainbow** | 8×8 LED matrix, accelerometer, two buttons | Pour the lights like water | Rows and columns, gravity, mazes |
| 3 | **Counting Ring** | Rotary knob, 24-pixel ring, two buttons | One click adds one light | Counting, adding, clock positions |
| 4 | **Firefly** | Light sensor, knob, short LED strip | Cup your hands and it glows | Thresholds, nightlights, solar power |

A *rotary knob* (rotary encoder) clicks as it turns and reports each step. An ordinary knob (potentiometer) reports where it is pointing.

### Senses

| # | Box | Parts | At age three | Where curiosity goes |
|---|---|---|---|---|
| 5 | **Clap Flower** | Microphone, knob, LED petals | Clap and the flower blooms | Loudness, graphs, rhythm |
| 6 | **Music Steps** | Five large lit buttons, volume knob, speaker | Press and hear notes | Sequences, loops, composing |
| 7 | **Near and Far** | Distance sensor, LED strip, button | Move a hand to fill the lights | Measurement, theremin sounds, alarms |
| 8 | **Face Box** | OLED display, two knobs, two buttons | Make a happy, sleepy, or surprised face | Coordinates, animation, naming feelings |

### Screens and Motion

| # | Box | Parts | At age three | Where curiosity goes |
|---|---|---|---|---|
| 9 | **Day Wheel** | Round smartwatch display, rotary knob, clock chip | Spin from breakfast to bedtime | Telling time, designing watch faces |
| 10 | **Treasure Compass** | Round smartwatch display, compass sensor, button | Follow the arrow | Angles, directions, maps |
| 11 | **Whirligig** | Motor-driven disc under a clear dome, knob, button | Watch colors blur together | Speed control, optical illusions |
| 12 | **Roll-About** | Two motors, distance sensor, button | It rolls and turns away from obstacles | Robotics, line following, swarms |

Boxes 1 and 11 make a nice pair. One mixes colored light, and the other mixes color with motion, so a learner can compare the results and wonder why they differ.

## Starting Points in Existing Kits

Several boxes can grow from kits that already have guides. Each of these needs changes to fit the shared shell.

| Box | Existing kit to start from | Main change needed |
|---|---|---|
| 2. Tilt-a-Rainbow | [Tilt-a-Rainbow Kit](https://dmccreary.github.io/moving-rainbow/kits/16x16-matrix-accel/) | Shrink the matrix from 16×16 to 8×8 for small hands |
| 3. Counting Ring | [Ring 24 Kit](https://dmccreary.github.io/moving-rainbow/kits/ring-24/) | Add a rotary knob and an enclosure |
| 4. Firefly | [Analog Nightlight](https://dmccreary.github.io/moving-rainbow/kits/analog-nightlight/) | Fit the shared shell |
| 9. Day Wheel | [GC9A01 Round Display Kit](https://dmccreary.github.io/clocks-and-watches/kits/gc9a01/) | Add a rotary knob, clock chip, and battery |
| 10. Treasure Compass | [Smartwatch Compass](https://dmccreary.github.io/stem-robots/kits/smartwatch-compass-hmc5883l/) | Fit the shared shell and keep magnets away from the sensor |
| 12. Roll-About | [Base Robot Kit](https://dmccreary.github.io/stem-robots/kits/base-bot/) | Enclose the wheels, wiring, and board |

The [Rotary Spinner Box](https://dmccreary.github.io/moving-rainbow/kits/rotary-spinner-box/) is a useful enclosure model for the whole collection. More ideas live in the [Moving Rainbow](https://dmccreary.github.io/moving-rainbow/kits/), [Clocks and Watches](https://dmccreary.github.io/clocks-and-watches/kits/), and [STEM Robots](https://dmccreary.github.io/stem-robots/kits/) kit collections.

## Safety Before a Child Holds One

!!! mascot-warning "Little Hands, Real Hazards"
    <img src="../../img/mascot/warning.png" class="mascot-admonition-img" alt="Bloom giving a warning">
    A box that works on the workbench isn't ready for a three-year-old. Pause and check every item below first.

- **Small parts.** Knob caps and button tops that pull off are choking hazards. Use large, captive parts and screwed lids.
- **Wiring.** Breadboards suit older builders. A toddler's box needs soldered or locked-down connections.
- **Power.** Use a screwed AA compartment, with no coin cells or bare lithium packs. Some smartwatch boards expect a lithium battery, so check before choosing one.
- **Light.** Limit brightness in code, add a diffuser, and avoid fast flashing.
- **Sound.** Limit speaker volume in hardware or code.
- **Motion.** Fully enclose spinning discs, gears, and wheel hubs.

These are design precautions, not a safety certification. Any box sold or handed out for this age group needs a formal toy-safety review.

## Where to Begin

We suggest building boxes 1, 2, and 3 first. Together they test the shared shell with knobs, a sensor, and buttons, without motors or sound to complicate the work.

Some questions remain open:

- What outside dimensions and weight can a three-year-old comfortably hold?
- Which connectors should the two expansion ports use?
- Do boxes 6, 11, and 12 need a different board or a larger power supply?
- What does each box cost, one at a time and in classroom quantities?
- Who changes the code, and what does the three-year-old do while that happens?

## Test the Design

Pick one box and try to answer these without scrolling back up.

1. What is the single new idea the box introduces?
2. How would a child know something went wrong, with no adult explaining it?

Then look for a weak spot. A box that lights up when you clap is fun, but what would you need to observe to believe a child is *learning* something from it, and not only enjoying it?
