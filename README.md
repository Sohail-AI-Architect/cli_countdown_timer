# Countdown timer

Run a short countdown directly in a terminal.

[![CI](https://github.com/Sohail-AI-Architect/cli_countdown_timer/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/cli_countdown_timer/actions/workflows/ci.yml) ![TypeScript](https://img.shields.io/badge/TypeScript-155e75?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-374151?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-166534)

[Check runs](https://github.com/Sohail-AI-Architect/cli_countdown_timer/actions) · [Report an issue](https://github.com/Sohail-AI-Architect/cli_countdown_timer/issues)

## How it works

The CLI takes a duration and updates the remaining time on each interval.

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Sohail-AI-Architect/cli_countdown_timer.git
cd cli_countdown_timer
npm ci --ignore-scripts
node index.js
~~~

Try a whole number between 1 and 60 seconds.

No environment keys are required for this example.

## Verify changes

~~~sh
npm ci --ignore-scripts
node --check index.js
~~~

## Attribution

The package credits Syeda Shanzay as the author.
