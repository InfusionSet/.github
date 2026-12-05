<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.png">
    <img src="./banner-light.png" alt="InfusionSet" width="100%">
  </picture>
</p>

Open-source research into insulin pump interoperability, toward
community automated insulin delivery (AID) systems like AndroidAPS,
Loop, and Trio.

## Twiist

Repos related to the goal of Twiist pump interoperability.

This is all still a work in progress.

| Project | What it is |
| --- | --- |
| [TwiistOff](https://github.com/InfusionSet/TwiistOff) · [docs](https://infusionset.github.io/TwiistOff/) | Proof-of-concept Twiist driver and bench tool, plus docs for building open-source AID pump drivers |
| [TwiistKit](https://github.com/InfusionSet/TwiistKit) | LoopKit pump manager for Twiist (Loop and Trio) |
| [AndroidAPS `twiist` branch](https://github.com/InfusionSet/AndroidAPS/tree/twiist) | Twiist pump driver for AndroidAPS |
| [LoopWorkspace `twiist` branch](https://github.com/InfusionSet/LoopWorkspace/tree/twiist) | Loop built with TwiistKit. We have no Apple ID: only confirmed to compile, no testing has been done |
| [Trio `twiist` branch](https://github.com/InfusionSet/Trio/tree/twiist) | Trio built with TwiistKit. We have no Apple ID: only confirmed to compile, no testing has been done |


Useful tools that came out of the effort that are ready for use now

| Project | What it is |
| --- | --- |
| [CassetteSpoof](https://github.com/InfusionSet/CassetteSpoof) · [site](https://infusionset.github.io/CassetteSpoof/) | GS1 DataMatrix generator for Twiist cassette labels |

## Simulation

Tools useful in the development of drivers.

| Project | What it is |
| --- | --- |
| [Phantom](https://github.com/InfusionSet/Phantom) | Simulated type-1 diabetic patient in one Docker container, for bench-testing AndroidAPS, Loop and Trio through Nightscout. Early: the model is being written |
