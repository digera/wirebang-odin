# Wirebang

A node graph for one-shot SFX, written in Odin. The graph is the editor. The Odin it emits is the sound.

Preview in the editor runs the graph through Wirebang's interpreter. Live export writes a `play_*` procedure that talks to [miniaudio](https://miniaud.io/) — the same vendor package an Odin game already has — or, with the export toggle, to SDL3 audio. The game does not import Wirebang. WAV is a fallback if you would rather ship a sample.

## License

The editor is [MIT](LICENSE).

**You own what you make.** Copied or downloaded Odin and WAV files are yours. You may copyright them, keep them closed-source, and ship them in a commercial game. There is no attribution requirement.

## Build

Requires [Odin](https://odin-lang.org/) with `vendor:miniaudio` and `vendor:raylib`. SDL3 exports also need `vendor:sdl3` in the game that uses them; the editor does not.

```bash
odin test wirebang
odin run cmd/sync_sounds
odin build cmd/play -out:bin/play.exe
odin build cmd/editor -out:bin/editor.exe
```

## Use the editor

```bash
bin/editor
```

The editor draws with raylib and plays through miniaudio. It does not call raylib's `InitAudioDevice`.

1. Add nodes from the left palette (oscillator, noise, filter, gain, shaper, panner).
2. Click an output jack, then an input jack, to cable them. Right-click a cable to cut it.
3. Select a node and drag its knobs (Shift = fine). Space plays the patch.
4. **Live** writes a `play_*` procedure to `export/`. The **For miniaudio** / **For SDL3** button next to it picks which audio API that procedure plays through. **Bake** writes a WAV if you would rather drop a sample on an existing loader.

The current graph is saved to `wirebang-patch.json` (editor only). Drop an exported `.odin` in `sounds/` and pick it from the library to reopen the graph from the code.

## Play from the command line

```bash
bin/play zap
bin/play thump
bin/play whoosh
bin/play click
bin/play hit
bin/play pickup
```

## Use in a game

Copy the exported file into your tree. It depends on `vendor:miniaudio` and the Odin core library — not Wirebang.

```odin
import ma "vendor:miniaudio"
import sfx "export" // or paste play_zap into your package

eng: ma.engine
ma.engine_init(nil, &eng)
defer ma.engine_uninit(&eng)

sfx.play_zap(&eng)
```

If you already have a `ma.engine`, pass that. Keep the engine alive until the one-shot finishes; `play_*` copies PCM into a miniaudio sound and returns.

### SDL3

Flip the editor to **For SDL3** before **Live**. The exported proc takes an SDL audio device instead of a miniaudio engine:

```odin
import sdl "vendor:sdl3"
import sfx "export"

if !sdl.Init({.AUDIO}) {
	return
}
dev := sdl.OpenAudioDevice(sdl.AUDIO_DEVICE_DEFAULT_PLAYBACK, nil)
defer sdl.CloseAudioDevice(dev)

sfx.play_zap(dev)
```

Pass a device ID from `OpenAudioDevice` (or `GetAudioStreamDevice` if you used `OpenAudioDeviceStream`), not `AUDIO_DEVICE_DEFAULT_PLAYBACK` itself. The proc renders at the device's sample rate and hands the PCM to one of eight SDL audio streams bound to that device, so overlapping one-shots mix. Keep the device open until the one-shot finishes.

The DSP still uses miniaudio's standalone oscillator, noise and filter types, so the file imports `vendor:miniaudio` too. It never opens a miniaudio device or engine; SDL does all the playback.

Handwritten files in the same dialect (`ma.waveform_config_init`, `ma.noise_config_init`, `biquad_sweep`, `gain_env`, …) reopen as graphs. Arbitrary Odin that wanders off-dialect will not.

`sounds/` is the example library (Zap, Thump, Whoosh, Click, Hit, Pickup). Treat those files the same way as anything you export: use them, change them, or ignore them.

WAV is optional. If you do not want to run the DSP, Bake and play the file with whatever you already use (`ma_decoder`, raylib `LoadSound`).

## Scope

In: short procedural SFX, live preview, miniaudio or SDL3 play-proc export, optional WAV bake.

Out: a DAW, sample playback engine, or a shipped mixer.
