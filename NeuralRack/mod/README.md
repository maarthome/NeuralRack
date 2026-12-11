# MOD GUI for NeuralRack

Adds a MOD-style pedal interface so NeuralRack can be used on MOD devices,
the MOD Desktop App, and pi-Stomp (which runs MOD-UI). Upstream NeuralRack
ships only the native X11 UI, which MOD-UI cannot render.

## Building

```shell
make modapp   # MOD GUI *and* native X11 UI in one bundle
make mod      # MOD GUI only (strips the X11 UI from the ttl)
make lv2      # upstream behaviour: X11 UI only, no MOD GUI
```

`modapp` is usually what you want: the same bundle then works on a pi-Stomp
(MOD GUI) and over X11/VNC with jalv on a Zynthian or desktop.

## What is mapped

Knobs: input, input1, output, output1, IR output, IR output1.
Switches: Normalize A/B, Normalize Slot A/B, erase Slot A/B, erase Ir/Ir1, Buffer.
File selectors: the four `atom:Path` parameters - two neural models
(`Neural_Model`, `Neural_Model1`) and two impulse responses (`irfile`, `irfile1`).
The latency readout is driven by the `ms_latency` output.

Not currently on the pedal face: the six EQ bands (30Hz-16kHz) and `eqpos`.
They remain available in the native X11 UI.

## Credit

The interface is adapted from the MOD GUI in brummer10's own
[Ratatouille.lv2](https://github.com/brummer10/Ratatouille.lv2), which is
BSD-3-Clause under the same copyright. The knob and switch artwork is reused
from it unchanged; the pedal background is the Ratatouille panel with the
title replaced.
