# 2つのサイコロ (Two Dice Roller)

A lightweight browser-based two-dice rolling web app built with HTML, CSS, and vanilla JavaScript. Clicking the button rolls two independent six-sided dice (`1` to `6`) and updates their corresponding dice images (`dice1.png`–`dice6.png`).

## Features

- Rolls two independent six-sided dice (`n` and `m`) on button click
- Dynamically updates dice images (`dice1.png` through `dice6.png`) via `setAttribute('src', ...)`
- Clean, responsive card layout with smooth CSS transitions and roll animation
- Zero external dependencies or build steps required

## Project Structure

```text
two-dice-roller/
├── 25-シャリアト.html   # Main HTML, CSS, and JavaScript implementation
├── dice1.png          # Dice face 1
├── dice2.png          # Dice face 2
├── dice3.png          # Dice face 3
├── dice4.png          # Dice face 4
├── dice5.png          # Dice face 5
├── dice6.png          # Dice face 6
└── README.md          # Project documentation
