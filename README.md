# ZenType — Coffee Shop Typing Test ☕

A calm, fast typing test with a Zen coffee-shop feel. Type in English or Bengali, and get your live speed and accuracy as you go.

**Live demo:** https://shantanudey1.github.io/ZenType/

![ZenType — typing test in English](zentype-main.png)

## Technologies

React 19 · TypeScript · Vite · lucide-react

## Features

- **Two languages** — English and Bengali word lists
- **Two test modes** — timed tests and word-count tests
- **Live stats** — WPM, raw WPM, accuracy, errors, and progress, updated as you type
- **Per-character feedback** — correct and wrong keystrokes are highlighted instantly, with a short flash on mistakes
- **Themes** — a coffee theme by default, with a theme switcher in the sidebar
- **Zen coffee-shop look** — soft colours and coffee illustrations, built to feel calm while you type fast

## What you can do

- Pick a language (English or Bengali) and a test mode, then just start typing — the timer starts on your first keystroke
- Watch your WPM and accuracy live, and see your final results when the test ends
- Restart instantly and try to beat your last score
- Switch themes from the sidebar whenever you like

## How I built it

- The app is a single-page React app built with Vite and TypeScript
- Words are picked at random from a built-in English list and a Bengali list (`constants.tsx`), 100 words per test
- Typing state lives in `App.tsx`: the input is compared character by character with the target text, and each keystroke is marked correct or wrong
- A timer loop drives the timed mode and counts up in word-count mode; WPM, raw WPM, accuracy, errors, and progress are calculated from the character results
- Themes are applied through a `data-theme` attribute on the page, switched from the `Sidebar` component

## What this project covers

Real-time typing state in React, per-character validation, WPM and accuracy maths, timers, and theming with CSS variables — plus a Bengali word list, which most typing apps don't have.

## How it could be improved

- Save best scores and show a history of past tests
- Add more themes and a sound toggle
- Add a results screen with per-word breakdowns

## How to run the project

**Prerequisites:** Node.js

1. Install dependencies:
   `npm install`
2. Run the app:
   `npm run dev`
3. Open the local address Vite prints in your terminal.

No API key is needed — the app runs fully on its own. (The old README's Gemini API key step was leftover template text.)
