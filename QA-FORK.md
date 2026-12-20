# PPSSPP build host

Publishes Windows builds of `PPSSPPHeadless` (upstream ships none) for scripted test runs driven over the WebSocket
debugger, by a harness such as the translate-retro-game skill's `psp.py`.

## Changes from upstream (qa-4)

Only debugger latency; emulation and rendering are untouched (shots, states and RAM match qa-3 for the same input).
A scripted client stops the CPU hundreds of times a run, and each stop or shot used to idle on a poll:

- `Core/Debugger/WebSocket.cpp`: while the CPU runs, the connection polls every 1 ms instead of 1/60 s. The stop it
  heads for (`cpu.runUntilTime`, a step, a breakpoint) lands in the event sink with nothing on the socket to wake
  `select()`, so every `cpu.stepping` waited out the 16.7 ms poll.
- `Core/Core.cpp`: `Core_RunOnCPUThread` wakes a stepping CPU thread in headless too, instead of letting the request
  wait for its idle-wait timeout.
- `GPU/Debugger/Stepping.cpp`: buffer requests (`gpu.buffer.screenshot`) wake it the same way.
- `Core/Debugger/WebSocket/GPUBufferSubscriber.cpp`: the screenshot PNG is deflated in one call (same level 1, Z_RLE,
  no filter) instead of through libpng a row at a time, which spent ~30 ms of each shot in zlib's `fill_window`.

Measured through the skill's `emu.py` (5700-frame route, a shot a second, Ryzen 7 5800H): one run 17.0 s -> 9.8 s
wall; eight in parallel 35 s -> 33 s (they are CPU-bound on the software renderer, which a shot needs). A one-frame
`run_to` went from 19 ms to 1.7 ms, a screenshot from 40 ms to 5 ms.

The `--ppge` flag of qa-1 is gone: since upstream b719c7e ("PPGe: Load the atlas in headless too") headless draws the
PSP system dialogs (save/load prompts, messages) by itself. Their text needs `assets/` (with `ppge_atlas.zim`,
`ppge_atlas.meta`, `flash0/`) beside the exe or up to 5 folders above it.

Upstream already gives a scripted run what it needs: `PPSSPPHeadless --debugger=PORT --memstick=DIR GAME.iso` opens
no window, stops at the entry point, and the client drives it with `cpu.runUntilTime` (run to an emulated time and
stop), `input.buttons.send`, `gpu.buffer.screenshot`, `game.state.load/save {path, wait: true}`.

## Build (Windows, Visual Studio 2022 or later)

```
git submodule update --init --recursive
msbuild Windows/PPSSPP.sln /t:PPSSPPHeadless /p:Configuration=Release /p:Platform=x64
```

Ship `Windows/x64/Release/PPSSPPHeadless.exe` with `assets/flash0`, `assets/ppge_atlas.zim` and
`assets/ppge_atlas.meta` in an `assets/` folder beside it.

License: GPL-2.0-or-later, as upstream.
