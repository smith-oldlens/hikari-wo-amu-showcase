# Hikari wo Amu (working title: "Weaving Light")

Pick a few short clips and put them in order. The app turns them into a soft, film-like piece that feels like still photographs quietly coming to life.

"It's not what you shot it with. It's what you shot."
"From everyday moments to finished pieces, all in one app."

> This repository is a showcase. It contains no source code.

[日本語](README.ja.md)

## The problem

- You want to turn short everyday phone clips into one piece with music and a color of your own, but matching colors and refining transitions takes effort.
- Clips shot at different times and places look inconsistent in brightness and color when placed side by side.
- Hikari wo Amu asks you only to choose the clips, their order and their length. It evens out the differences between clips so the whole piece settles into one tone.

Who it's for: people who record their days on a phone, and photographers who want to make pieces with video too.

## What it does

- Three steps to a finished piece: choose videos, confirm, and tap "Start weaving" (1 to 5 seconds per clip, up to 30 seconds per piece).
- Default look "Hakumei" (twilight): applies the color and texture of a quiet photograph or a faint memory automatically.
- "Another take": try a different variation instantly, and undo it.
- Develop (optional): white balance and tint, highlight and shadow color wheels, per-color adjustments (HSL), tone curve, grain, softness, halation, vignette and fade, and LUTs (including external .cube files).
- Text, music, transitions between clips, and an ending.
- Autosave, undo and redo, and 1080p MP4 export.
- Works offline, in the browser on phones, tablets and computers.

## How it works

- Built entirely with web technology (WebCodecs and WebGL2).
- Preview and export use the same shaders, so the colors you see on screen and the colors in the exported video match by design.
- Offline support through a Service Worker.
- 18 rendering regression tests (image hash comparison) confirm that the look has not changed after each update.
- The product app and an experimental app for film-texture research are kept separate.

## Design decisions

- People decide the clips, the order and the length. The app plans the transitions and the feel of time automatically, by looking at the footage.
- No camera feature. Shoot with the camera you already use.
- Show the finished video first and large, and keep its position and size as steady as possible. Controls stay within the screen.
- The preview screen is the center of the app; detailed developing is an optional screen.
- Strong effects such as vignetting are kept out of the base look and treated as separate effects.

## Status (December 2026)

- The web version works and has been tested on a real Android phone in the browser.
- Remaining: the native Android shell (WebView) is not built yet, some tablet testing is still open, and pieces are limited to 30 seconds.

## Demo

The home screen, with a recent piece

![Home](images/05-home.png)

Confirming the chosen clips

![Choosing clips](images/01-choose-clips.png)

The preview screen

![Preview](images/02-preview.png)

After tapping "Another take"

![Another take](images/03-another-take.png)

The develop screen (highlight color wheel)

![Develop](images/04-develop-color-wheels.png)

## Plans with Grok (planned, not built yet)

1. The app already has a hook for an AI model to pick "the best frame" from each clip (today it uses a fixed procedure). Connect Grok's image understanding there to choose cover frames and transition points. Since this sends footage off the device, it would run only when the user opts in.
2. Suggest a title, on-screen text and a music mood based on the feel of the arranged clips.
