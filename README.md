# JavaScript Clock

An analogue clock drawn on a canvas in plain JavaScript.

- **See it:** [javasriptclock.netlify.app](https://javasriptclock.netlify.app/)
- **Built in:** 2021, as a first JavaScript project

<img src="project_screenshot_desktop.png" alt="The clock on a desktop">

## How it works

- The `Date` object gives the time on your device.
- Each hand's angle is turned into x and y positions with `Math.sin` and `Math.cos`.
- `requestAnimationFrame` redraws the clock for every frame.

## Run it

Download the project and open `index.html` in a browser. There is nothing to install.
