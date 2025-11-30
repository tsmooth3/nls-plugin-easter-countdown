# Easter Board

An **Easter Countdown Board** for the [NHL LED Scoreboard](https://github.com/falkyre/nhl-led-scoreboard) that displays a countdown to Easter.

This board shows:
- Days remaining until Easter
- Lent image display during countdown
- Special "Christ is Risen! Alleluia! Happy Easter!" scrolling display on Easter Sunday

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Display Modes](#display-modes)
- [How It Works](#how-it-works)

---

## Features

- Real-time countdown to Easter (calculated using the computus algorithm)
- Displays days remaining until Easter
- Lent image display during countdown period
- Special Easter Day celebration mode with scrolling "Christ is Risen! Alleluia! Happy Easter!" message and Easter image
- Automatically handles year rollover (counts down to next Easter if current date is after Easter)
- Only displays when 50 days or fewer until Easter

---

## Installation

1. Use the NHL Led Scoreboard's plugin manager python script to install:

   ```bash
   python plugins.py add https://github.com/tsmooth3/nls-plugin-easter-board.git
   ```

2. Add `easter_board` to your NHL-LED-Scoreboard's main configuration:

   ```bash
   nano config/config.json
   ```

   For example, to add it to the off day rotation:

   ```json
   "states": {
       "off_day": [
           "season_countdown",
           "easter_board",
           "team_summary",
           "scoreticker",
           "clock"
       ]
   }
   ```

   **Note:** You must restart the scoreboard for changes to take effect.

---

## Configuration

The Easter board requires no additional configuration. It uses the standard scoreboard fonts and layout settings from your main configuration.

---

## Display Modes

The board has two main display modes:

### Countdown Mode (Days 50 to 1)

When there are 1-50 days until Easter, the board displays:
- Days remaining until Easter (large number)
- "DAYS TO EASTER" text at the bottom
- Lent image (128x64 pixels) on the left side

The board displays for 15 seconds before moving to the next board in rotation.

### Easter Day Mode

On Easter Sunday, the board displays:
- Scrolling "Christ is Risen! Alleluia! Happy Easter!" text in light gray/white color
- Easter image (64x64 pixels) following the scrolling text
- Continuous scrolling animation for 7 seconds
- Special celebration display

---

## How It Works

1. The board calculates the date of Easter for the current year using the computus algorithm (a mathematical formula to determine the date of Easter)
2. It handles year rollover automatically - if the current date is after Easter, it counts down to next year's Easter
3. The countdown shows the total days remaining until Easter
4. When there are 50 days or fewer until Easter, the countdown display is shown
5. On Easter Sunday itself (when days remaining equals 0), the board switches to celebration mode with scrolling "Christ is Risen! Alleluia! Happy Easter!" text and Easter image for 7 seconds
6. The board uses the following fonts from your scoreboard configuration:
   - `font_large_2` for the days countdown number
   - `font_medium` for the "DAYS TO EASTER" text
   - `font_xmas` for scrolling Easter text

The board requires image assets:
- `assets/images/lent.jpg` - displayed during countdown mode (resized to 128x64)
- `assets/images/easter.jpg` - displayed on Easter Day (resized to 64x64)
