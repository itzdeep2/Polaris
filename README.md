<p align="center">
  <a href="https://hackclub.com/">
    <img src="https://assets.hackclub.com/flag-standalone.svg" height="65" alt="Hack Club">
  </a>
  <a href="https://advent.hackclub.com/">
    <img src="https://raw.githubusercontent.com/hackclub/Advent/main/public/assets/advent.svg" height="65" alt="Advent">
  </a>
</p>

# Polaris ⭐

A little star-shaped LED chaser PCB made for Day 6 of Hack Club Advent.

I wanted to make something that could light up a Christmas tree without using a microcontroller, so I went with a 555 timer and a 4017 decade counter to control 10 LEDs. The speed of the lights can also be adjusted using a potentiometer.

<p align="center">
  <img src="screenshot/front.png" width="48%" alt="Front view">
  <img src="screenshot/back.png" width="48%" alt="Back view">
</p>

## About the board

- Custom five-pointed star shape
- 10 LEDs with a chasing sequence
- Adjustable blinking speed
- 5V power supply
- Two-layer PCB
- No microcontroller or programming required

## PCB layout

![PCB routing](screenshot/pcb.png)

## Schematic

![Circuit schematic](screenshot/sch.png)

## Project files

The repository contains the KiCad schematic, PCB design, project settings and Gerber files.

The design has been checked in KiCad, but I haven't manufactured or physically tested the board yet.

## Credits

Made for [Hack Club Advent](https://advent.hackclub.com/), with inspiration from Taran's LED chaser guide.

Made by **Dhritideep Pathak**.

Merry Christmas! 🎄
