# NVIDIA Jetson AGX Orin 64GB

NVIDIA Jetson AGX Orin 64GB module, used as a dedicated model host. Memory is 64GB unified LPDDR5, shared by the CPU and the GPU. The GPU is Ampere, CUDA compute capability 8.7 (`sm_87`). The board is running L4T R36.4.7. The JetPack meta-package version was not recorded.

The model running on this board is [Qwen4-35B-A3B UD-Q4_K_XL](models/qwen4-35b-a3b-ud-q4_k_xl.md). It is the only llama-server service. Inference is about 40 t/s (measured by Alex, 10 Dec 2026). The build tag, server flags, MTP on/off, and context for that figure were not recorded. The earlier [Ornith-1.5-35B-A3B Q4_K_M](models/ornith-1.5-35b-a3b-q4_k_m.md) entry stays. Its `llama-server` unit can be kept disabled for rollback. `llama-bench` for Ornith on 2026-10-26, without MTP: at KV depth 0 / 32K / 128K, prompt processing was 631 / 528 / 327 t/s and generation was 38.3 / 33.4 / 24.1 t/s. 256K depth was not measured.

## Hardware

| | |
| --- | --- |
| Device | NVIDIA Jetson AGX Orin 64GB |
| Memory | 64GB unified LPDDR5 |
| GPU architecture | Ampere, CUDA `sm_87` |
| OS | L4T R36.4.7 (JetPack package version not recorded) |
| Backend | CUDA |
| Role | Dedicated model host |

## Suggested layout

```text
nvidia-agx-orin-64gb/
  README.md                              # this file
  models/<model>-<quant>.md              # one copy of TEMPLATE.md per model and quant
  configs/llama-server-qwen4.service     # the llama-server service in use
  configs/llama-server.service           # Ornith unit, kept disabled for rollback
  qwen4-mtp-kpool-fallback.patch         # optional; only if MTP hits GGML_ASSERT(buffer)
  llama.cpp.md                           # optional: extra build notes
  benchmarks/<run>.md                    # optional pasted llama-bench output
```

## Models and quants

Unified memory is the fit limit: there is no separate VRAM pool. Record how much of the 64GB the model, KV cache, and the rest of the system were using.

| Model | Quant | Context | Backend | PP tok/s | TG tok/s | Memory | Date | Entry |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen4-35B-A3B | UD-Q4_K_XL | 262144 loaded by the unit | CUDA | not measured | about 40 | not measured | 2026-12-10 | [entry](models/qwen4-35b-a3b-ud-q4_k_xl.md) |
| Ornith-1.5-35B-A3B | Q4_K_M | 262144 | CUDA | 631 / 528 / 327 | 38.3 / 33.4 / 24.1 | ~37 GB of 61 GB (`free -g`) | 2026-10-26 | [entry](models/ornith-1.5-35b-a3b-q4_k_m.md) |

Qwen4's TG cell is about 40 t/s (measured by Alex, 10 Dec 2026). The build tag, server flags, MTP on/off, and context for that figure were not recorded. The context cell is the 262144 the recipe's unit loads. Prompt processing and memory for Qwen4 were not measured.

Ornith PP and TG are `pp512` and `tg128` at KV depth 0 / 32K / 128K (`llama-bench -d 0,32768,131072`, server stopped, `nvpmodel -m 0` and `jetson_clocks`). That bench does not include `--spec-type draft-mtp`. 256K depth was not measured. The Ornith memory column is `free -g` while that server was up.

## llama.cpp build

Qwen4 recipe, in its own tree so the Ornith checkout stays for rollback. The CUDA toolkit version was not recorded. `b12973` is the tag the recipe checks out. It is not recorded as the binary behind the 10 Dec t/s figure. `b13005` or a later tag is an optional substitute; details are in the [model entry](models/qwen4-35b-a3b-ud-q4_k_xl.md).

- **Commit:** [`59b716523f1ba73be12a9f0f51eb4c072b7fa523`](https://github.com/ggml-org/llama.cpp/commit/59b716523f1ba73be12a9f0f51eb4c072b7fa523) (2026-12-03), tag [`b12973`](https://github.com/ggml-org/llama.cpp/commit/59b716523f1ba73be12a9f0f51eb4c072b7fa523)
- **Binary:** `/home/nvidia/src/llama.cpp-qwen4/build/bin/llama-server`
- **GPU arch:** `sm_87` (`CMAKE_CUDA_ARCHITECTURES=87`)
- **OS:** L4T R36.4.7
- **Power mode while serving:** `nvpmodel -m 0`, then `jetson_clocks`

```
cmake -S . -B build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87 -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j8 --target llama-server llama-cli llama-bench
```

Use `-j6` when the Ornith server is still up during the build.

The Ornith server was an earlier checkout. CMake flags and the CUDA toolkit version were not captured for it.

- **Commit:** [`704485942ab54bbbbf1f241b3550ffba35f5f37e`](https://github.com/ggml-org/llama.cpp/commit/704485942ab54bbbbf1f241b3550ffba35f5f37e) (2026-08-11 11:47:57 +0200)
- **Binary:** `/home/nvidia/src/llama.cpp/build/bin/llama-server`
- **GPU arch:** `sm_87`
- **OS:** L4T R36.4.7 (`/etc/nv_tegra_release`: R36 revision 4.7, GCID 42132812, 2025-09-18, `KERNEL_VARIANT: oot`)

## Server config

Qwen4-35B-A3B is the only llama-server service. [`configs/llama-server-qwen4.service`](configs/llama-server-qwen4.service) is that unit, installed at `/etc/systemd/system/llama-server-qwen4.service`. It serves UD-Q4_K_XL on `0.0.0.0:8080` with context 262144, flash attention, mmap, the per-layer token-embedding table on CPU, `--cache-ram 4096`, and MTP (`--spec-type draft-mtp --spec-draft-n-max 2`). Drop the MTP flags if the on/off comparison is under about 10%, or if MTP aborts. The 10 Dec t/s figure is separate from those flags: its build tag, MTP on/off, and context were not recorded. `Conflicts=llama-server.service` keeps the Ornith unit from running at the same time.

[`configs/llama-server.service`](configs/llama-server.service) is the Ornith unit. Leave it disabled for rollback: disable `llama-server-qwen4` and enable `llama-server` again. Flags, the memory reading, and the 29 GB comment mismatch are in the [Ornith entry](models/ornith-1.5-35b-a3b-q4_k_m.md). The Qwen4 command, the two-shard download, and the MTP fallback patch are in the [Qwen4 entry](models/qwen4-35b-a3b-ud-q4_k_xl.md).

## Benchmarks

Qwen4, 10 Dec 2026: about 40 t/s (measured by Alex, 10 Dec 2026). The build tag, server flags, MTP on/off, and context for that figure were not recorded. Prompt processing and memory were not measured. The recipe's `llama-bench` command (no MTP, depth 0 and 16K) has no recorded result. Details are in the [Qwen4 entry](models/qwen4-35b-a3b-ud-q4_k_xl.md).

Ornith, 2026-10-26, server stopped, after `nvpmodel -m 0` and `jetson_clocks`. Depth 0 / 32K / 128K: prompt processing 631 / 528 / 327 t/s, generation 38.3 / 33.4 / 24.1 t/s (`pp512` and `tg128`). `llama-bench` excludes MTP speculative decoding. 256K depth was not measured. The command and the raw table are in the [Ornith entry](models/ornith-1.5-35b-a3b-q4_k_m.md). While that server was up, `free -g` reported about 37 GB used of 61 GB total, with swap unused.

## Notes and gotchas

- The download is two shards. Point `-m` at `Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf` and keep both files in the same folder.
- [`qwen4-mtp-kpool-fallback.patch`](qwen4-mtp-kpool-fallback.patch) is optional. Apply it only if MTP aborts with `GGML_ASSERT(buffer)` ([llama.cpp#30860](https://github.com/ggml-org/llama.cpp/issues/30860)).
- [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) is an open CUDA illegal-memory-access crash with `draft-mtp` at depth 2 or more. If it happens, use `--spec-draft-n-max 1`.
- The Qwen4 unit sets `--cache-ram 4096`. If generation slows over time, [#33970](https://github.com/ggml-org/llama.cpp/issues/33970) is the report that the default `--cache-ram` evicts mmap'd experts on a RAM-tight machine. Try `--cache-ram 0`.
- `b13005` or a later tag is an optional build. [#33778](https://github.com/ggml-org/llama.cpp/pull/33778) improves MTP draft acceptance, and [#33702](https://github.com/ggml-org/llama.cpp/pull/33702) reduces MTP's prefill slowdown. The recipe's checkout is `b12973`.
- `jetson_clocks` does not persist across reboot. The unit re-applies `nvpmodel -m 0` and `jetson_clocks` as root before each start.
- The Ornith unit comment says "29 GB model". The Q4_K_M file in that entry is 21.86 GB. The comment likely dates from an earlier Q6 model. See the [Ornith entry](models/ornith-1.5-35b-a3b-q4_k_m.md). The Ornith unit's first-start budget is `TimeoutStartSec=900`. The Qwen4 unit uses 600.

## Other runtimes

No vLLM or other runtime has been recorded on this board yet. Use the same sections (build, server command, benchmark table) when one is added.
