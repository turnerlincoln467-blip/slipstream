# Slipstream

Say it, watch it happen. Slipstream is a voice assistant for Windows 11. You talk, and it operates your PC live while you watch. It is powered by Claude.

## Getting started

Double-click Slipstream.exe. Windows may say "Windows protected your PC" because the app isn't signed. Choose More info, then Run anyway.

The first time, click "Install Claude and sign in" and use your Claude account (Pro or Max). No API key is needed. It then downloads its speaking voice once (23 MB).

When it asks what it can do for you, just talk. You can talk over it at any time and it stops to listen.

## How it works

Your voice is turned into text on your own PC. The text goes to Claude, which works out what you want. To see the screen, Claude gets screenshots. It then moves the mouse, clicks and types, and checks a new screenshot to make sure it worked.

Simple commands are done instantly on the PC without asking Claude: open, close or switch apps, web and YouTube searches, volume, media controls, scrolling, tabs, copy, paste, undo, window controls, screenshots and the time.

## Things to say

Anything you want done, or any question. "Stop" (or the Esc key) stops it right away. Answer "yes" or "no" when it asks permission. "Go to sleep" turns the microphone off, and Ctrl+Space turns it back on. "New chat" starts fresh. You can also say "make yourself bigger", "smaller", "go back to the top", "reset everything" or "quit Slipstream".

Drag the pill anywhere on screen. Right-click it for size, colors, speed, voice, startup screen and sound.

## Privacy and limits

Voice recordings are not saved or sent. The text of what you say and screenshots of your main screen are sent to Claude. Claude Code keeps the conversation, screenshots included, in the .claude folder of your user profile, so close anything private first.

The microphone is on while it is awake and turns off after 10 minutes without talk. Videos and music can be heard as commands, so headphones work best.

It is told to ask before sending, buying, deleting or installing. That is an instruction, not a hard lock, so keep an eye on it.

English only. It can't control windows running as administrator or see any screen but the main one.

## Built with

sherpa-onnx (Apache 2.0) with espeak-ng (GPL 3), ONNX Runtime (MIT), SharpZipLib (MIT), Zipformer GigaSpeech speech model (Apache 2.0), Piper voice libritts_r (CC BY 4.0, openslr.org/141).


