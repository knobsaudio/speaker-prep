# SpeakerPrep

Menu bar app for macOS that allows you to place one AU effect on a stereo pair of your choice. For example, let's say that you are used to using Goodhertz CanOpener Studio within your DAW on channels 3-4, and you'd like your system audio (Spotify/YouTube) on channels 1-2 to have the same effect.

![Screenshot](screenshot.png)


## Why

I was looking for something simple and cheap for the above use case and didn't find it. Using the [blackhole](https://github.com/existentialaudio/blackhole) loopback driver and Hosting AU got me close, but it proved unreliable.

This project uses the Core Audio tap feature of macOS rather than blackhole or other custom driver. If you're looking for more features, there are more advanced apps like [SoundSource](https://rogueamoeba.com/soundsource/) which implement a custom driver.


## Flow

```mermaid
graph TD
    A1["App on tapped channels (e.g. Spotify on 1-2)"] --> MIX["macOS stream mixer (tapped stream including ch 1-K)"]
    A2["App on other channels (e.g. Pro Tools on 3-4)"] --> MIX
    A4["App on another stream (same device)"] --> MIX3["macOS stream mixer (other stream)"]
    A3["App on another device (e.g. Bluetooth headphones)"] --> MIX2["macOS stream mixer (other device)"]

    MIX -- "direct output muted" --> X["Blocked"]
    MIX -- "entire stream" --> SP["SpeakerPrep (tap buffer)"]

    SP -- "tapped stereo pair" --> BYP{"Bypass?"}
    BYP -- "off" --> FX["Effect plugin (e.g. CanOpener)"]
    FX -- "processed stereo" --> DAC["Audio interface outputs"]
    BYP -- "on (15 ms crossfade)" --> DAC

    SP -- "all other channels (pass-through)" --> DAC
    MIX3 -- "untouched" --> DAC
    MIX2 --> OTHER["Other device outputs (untouched)"]

    classDef app fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef mixer fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef device fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef plain fill:none,stroke:#6b7280,color:#374151

    class A1,A2,A3,A4 app
    class MIX,MIX2,MIX3 mixer
    class DAC,OTHER device
    class X,SP,BYP,FX plain
```


## Build

With this simple method the user will have to explitly allow it because it won't be signed.

- Bump the build version (Targets/SpeakerPrep > General > Identity > Build).
- Product > Archive, then Distribute App, Custom, Copy App.
