# Hemoflow — Local LLM Inference Predictor

A native terminal instrument (written in [Blood](https://github.com/anomalyco/blood))
that inspects local GGUF models and host hardware, then estimates whether a
model + context length fits in memory — before you ever launch an inference
engine. Think `btop`'s density with `lazygit`'s keyboard flow, aimed at one
question: *"will this model, at this context, fit — and how fast?¹"*

¹ Speed prediction is not in yet (see roadmap). v0.1 is honest about that:
every number in the UI is tagged `MEASURED`, `ESTIMATE`, or
`UNCALIBRATED`, and uncalibrated values render as `— UNCALIBRATED`, never as
invented tok/s.

## Status: v0.1 — TUI foundation with live probes

Implemented and working:

- Full-screen interactive TUI (`pkg/tui`): crimson-on-terminal theme,
  tab bar, bordered panels, progress bar, context slider, help modal,
  persistent key-hint footer, resize-aware, terminal restored on exit.
- **Live GGUF header probe** (`pkg/gguf`): reads only as much of the file
  front as the header needs (64 KiB doubling to a 32 MiB cap) — weights are
  never loaded. Extracts arch, name, version, tensor count, file type, and
  arch-scoped KV metadata (`block_count`, `embedding_length`,
  `attention.head_count`, `attention.head_count_kv`, `context_length`),
  widening u8/u16/u32/i64… tags as needed.
- **Live hardware probe** (Linux `/proc`): CPU model, logical threads,
  physical cores, total/available RAM.
- **Memory estimate**: weights (file size, measured) + KV cache
  `2 · layers · kv_heads · head_dim · ctx · 2B` (f16; GQA handled via
  `kv_heads`) + a declared 512 MiB overhead assumption. Compared against
  *available* RAM with a fits/exceeds/unknown verdict.
- Interactive context ladder (512 → 32K) updating the estimate immediately.

Not yet: model explorer screen (v0.2), bandwidth benchmarks + profile
persistence (v0.4), calibrated tok/s prediction (v0.5), `llama-bench`
integration (v0.6). Tabs 02–05 are explicit stubs saying so — no dead buttons.

## Build & run

Requires Blood 0.0.23+ (the version this repo is developed against) and
Clang 16+. If `blood` isn't on your `PATH`, it usually lives in
`~/.blood/bin/blood`.

```sh
blood check          # typecheck + ownership
blood test           # 16 tests (state, keys, KV math, live-fixture probe)
blood lint           # style/dead-code lints
blood build hemoflow.main -o ./hemoflow
./hemoflow [--models=DIR] [DIR]
```

With no directory given, Hemoflow scans `./models`, then
`$HOME/Projects/OpenEye_00/models`, then `.`, and probes the first `.gguf`
file found (sorted). Pass `--models=DIR` to be explicit. No GGUF found is a
first-class state: the MODEL panel says so and the rest of the UI still works.

## Keys

| Key | Action |
|---|---|
| `1`–`5` | Switch view (only Overview is functional in v0.1) |
| `←` `→`, `[` `]`, `-` `+` | Context length 512…32K (estimate updates live) |
| `Tab` / `Enter` | Drive the `[-]` / `[+]` buttons |
| `?` / `Esc` | Toggle / close help |
| `q` / `Q` / `Ctrl-C` | Quit (terminal restored) |

## How the estimate works (v0.1)

```
weights   = GGUF file size                                   (measured)
KV cache  = 2 · layers · kv_heads · head_dim · ctx · 2 B     (f16, estimated)
overhead  = 512 MiB assumed (arenas, compute/score buffers)  (assumption)
total     = weights + KV + overhead, fits iff total ≤ MemAvailable
```

`head_dim = embedding_length / head_count` when it divides evenly.
The KV figure is `.None` → displayed `UNKNOWN` when any input is missing —
including hybrid architectures like LFM2 whose `head_count_kv` is a per-layer
array; the UI names that case instead of guessing a scalar.

## Layout

- `main.blood` — entry point, app state, drawing, key handling, tests
- `engine.blood` — TUI-free engine: GGUF/hardware probes, pure memory math,
  context ladder, formatting
- `engine_tests.blood` — engine unit tests (incl. a live-header test against
  a real GGUF fixture when present on disk)
- `package.blood` — deps: `tui` (caps `[.Env]`, `allow_ffi`) + grant for
  transitive `terminal`, and `gguf`

## Limitations & roadmap

- Linux only (probes read `/proc`); platform code is isolated in
  `engine.probe_hardware` for later ports.
- File size stands in for weight memory (GGUF stores weights quantized in
  place, so this is close, but page-cache/mmap effects are ignored).
- Overhead is a flat assumption, not yet calibrated per backend.
- Roadmap: v0.2 model explorer → v0.3 estimator hardening → v0.4 hardware
  profiling benchmarks → v0.5 analytical tok/s prediction
  (`bandwidth / bytes-per-token`, calibrated against measurements) →
  v0.6 `llama-bench` validation → v1.0 polish.
