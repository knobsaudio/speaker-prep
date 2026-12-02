# SpeakerPrep

Menu bar app for macOS that allows you to place one AU effect on a stereo pair of your choice. For example, let's say that you are used to using Goodhertz CanOpener Studio within your DAW on channels 3-4, and you'd like your system audio (Spotify/YouTube) on channels 1-2 to have the same effect.

![Screenshot](screenshot.png)

This project uses the Core Audio tap feature of macOS rather than acting as a custom driver. It is intended to be very simple, only handling a few use cases. There are more advanced apps like [SoundSource](https://rogueamoeba.com/soundsource/) which implement a custom driver.

## Build

With this simple method the user will have to explitly allow it because it won't be signed.

- Bump the build version (Targets/SpeakerPrep > General > Identity > Build).
- Product > Archive, then Distribute App, Custom, Copy App.
