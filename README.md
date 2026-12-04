# Pi 5 Lab: Explore · Wire · Code

![Pi 5 Lab showing the 3D Raspberry Pi 5 board next to the Blink an LED lesson and its breadboard wiring diagram](screenshot.png)

New here? [Watch the short walkthrough](https://martinsolent.github.io/pi_5_lab_explore_wire_code/about.html) to see how it works.

Pi 5 Lab is a hands-on guide for people who have just picked up a Raspberry Pi 5 and want to start building things with it. You don't need any electronics or programming experience. It's one page, and you work through it from top to bottom.

## What you'll find

**An interactive board.** A 3D drawing of the Pi 5 sits at the top of the page. You can drag it to spin it, zoom in, and tap any part to see what it does: the processor, the GPIO pins, the USB and HDMI ports, the camera connectors, the power button and the rest. Labels can be switched on or off, and there's a flat top-down view if you prefer.

**Twelve short lessons.** They start with getting to know the board, then build up through simple projects:

- Meet the board
- Blink an LED
- Push a button
- Fade an LED
- Mix colours with an RGB LED
- Make a sound with a buzzer
- Traffic lights
- Detect motion
- Measure distance
- Sense light
- Move a servo
- Take a photo with the camera

**Four tabs for each lesson.** Overview explains the idea and what you'll need. Wiring shows a breadboard diagram, or a simple pin table if you'd rather read it that way. Specs gives the key facts about the parts and the code. Below the tabs is the Python for the project.

**A "try it yourself" panel.** Each lesson has its code, a Copy button, and a Run button that plays a small simulation of what the program does (an LED blinking, a servo turning, a distance reading). Once you've seen it work, copy the code into Thonny on your Pi and run it for real.

**Reference sections.** There's a full 40-pin GPIO pinout you can filter by pin type (power, ground, I²C, SPI and so on). There's also a parts list covering the board and the basic kit, and the breadboard diagram is interactive: tap a hole and it shows which other holes are connected to it.

## How to use it

1. Start on the Explore view and tap around the board until it feels familiar.
2. Open Lessons and begin with "Meet the board." Move on whenever you're ready.
3. For each lesson, read the overview, check the wiring, then try the code in the simulator.
4. Wire it up on your breadboard with the Pi switched off, copy the code into Thonny, and run it.
5. Tick "Mark as complete" at the end of each lesson. The progress bar at the top keeps count.

There's a light and dark theme, and it works on a phone or a laptop.

## What you'll need

For the first lessons, a Raspberry Pi 5 with its power supply and a microSD card running Raspberry Pi OS is enough. After that, each lesson lists the few cheap parts it uses, such as LEDs, resistors, a breadboard, jumper wires and a couple of sensors.

## Good to know

- The code uses the `gpiozero` and `picamera2` libraries, which come with Raspberry Pi OS. Older `RPi.GPIO` code doesn't work on the Pi 5, and the app says so where it matters.
- The board drawing is simplified for learning. It isn't a technical drawing.
- Lessons that need extra care, such as 5 V sensors and voltage dividers, have a "Careful" note.
