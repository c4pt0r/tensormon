# tensormon

An nvidia-smi-style CPU / GPU / memory monitor for Apple Silicon (M-series),
useful while running local large-model inference (MLX, llama.cpp, LM Studio, …).

## What it shows

- **CPU** — overall usage, user/sys split, load average, core/tier layout
- **MEM** — used/total, wired + compressed, swap
- **GPU** — Device / Tiler / Renderer utilization %, in-use & allocated memory, core count
- **BATT** — charge % and power source
- **Top processes** — current %CPU (not lifetime average), memory, state

Requires macOS (uses `top`, `ioreg`, `pmset`, `sysctl` — all unprivileged).
No sudo required.

## Usage

```bash
tensormon                  # live dashboard (q / Esc to quit)
tensormon --once           # single snapshot, print and exit
tensormon --json            # machine-readable snapshot
tensormon --interval 2     # refresh every 2 s
tensormon --top 20         # show more processes
```

## ANE power

Apple Neural Engine (ANE) power/duty-cycle is not exposed to unprivileged
processes. To see CPU/GPU/ANE power, run with sudo:

```bash
sudo powermetrics --samplers ane_power,gpu_power,cpu_power -n 1
```

For Metal inference (MLX etc.), the GPU section is the meaningful one.

## Install

The script is installed at `~/.local/bin/tensormon` (already on PATH).
