# Cube Coach

A colorful Rubik's Cube timer that shows which step of your solve takes the longest.

I built it as a personal project, with help from Claude.

## What it does

- Gives you a random 20-move scramble, with each move written in plain English
- Times your solve: hold and release to start
- Splits the solve into five layer-by-layer steps: white cross, white corners, second layer, yellow edges, yellow corners
- Shows your best time, your average of 5 and 12, and a chart of your last 30 solves
- Suggests what to practice, based on your slowest step

## Design choices

- **Only the timer shows while you solve**, so nothing else competes for attention.
- **One tip at a time**, so there is a clear next thing to practice.
- **Plain-English scramble labels**, because letter notation is hard to read if you haven't learned it.
- **Step timing is optional**, for when you only want a total time.

## How the coach works

It uses simple rules, not AI: it averages each step over your last 12 step-timed solves and picks the longest one. Some steps naturally take longer than others, so watch how each one changes over time.

## Running it

Open `index.html` in a browser. There are no accounts or servers, and your times are saved only in that browser.
