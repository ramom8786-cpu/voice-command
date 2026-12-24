# Voice Bar

A floating voice assistant for your laptop, powered by Google Gemini.
Say "Hey Jarvis" (or your own wake name) and tell it what to do.

## Features
- Open and close apps and websites by voice
- Control the screen with AI
- Explain or read text on screen, including pages that are images
- Weather, news headlines, timers and routines
- Quiz mode and METAR decoding for student pilots
- English (India, UK, US), Hindi and Telugu
- Wake word or always-on listening

## Setup
1. Download the app from Releases.
2. Get your own free Gemini API key from https://aistudio.google.com
3. Open Settings in the bar, paste your key and turn it on.

**About API keys:** no key is included with this app. Every user needs
their own. Your key is saved only on your computer, in an unencrypted
file called .voicebar.json, and is sent to Google when the app uses
Gemini. Free usage has limits. Never share your key or upload it to GitHub.

## Privacy
While it is on, speech is sent to Google for recognition.
Screen tasks also send screenshots to Gemini.
Don't use it around passwords or banking pages.

## Status
Early personal project. The Mac version is untested, and voice
recognition and screen control can make mistakes.

Created by Om Prasad.
