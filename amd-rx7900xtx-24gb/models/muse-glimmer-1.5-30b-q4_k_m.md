# Muse-Glimmer-1.5-30B Q4_K_M

ROCm `llama.cpp` on the RX 7900 XTX desktop, measured and served 2026-12-21. Replaces [Qwen3.8-Flash-Next UD-IQ2_XS](qwen3.8-flash-next-ud-iq2_xs.md) as the default `llama-server` on port 8080, with **512k context**, multimodal vision projector (`mmproj` kept in CPU/RAM), and **DFlash2** speculative decoding (Muse Glimmer 1.5 uses a companion DFlash2 drafter rather than an embedded MTP head).

- **Date:** 2026-12-21
- **Hardware:** [amd-rx7900xtx-24gb](../README.md)
- **Runtime:** llama.cpp
- **Backend:** ROCm/HIP

## Model

- **Name:** Muse-Glimmer-1.5-30B
- **Source:** [AtomicChat/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-GGUF) (main weights + `mmproj`) and [ggml-org/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/ggml-org/Muse-Glimmer-1.5-30B-GGUF) (DFlash2 drafter)
- **Quant:** Q4_K_M (main), BF16 (`mmproj`), Q4_0 (DFlash2 drafter)
- **Quant publisher:** AtomicChat (main + `mmproj`), `ggml-org` (DFlash2 drafter)
- **Files:** stored in `/home/alex/models/Muse-Glimmer-1.5-30B-GGUF/`

| File | Source | Disk Size | Placement |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-Q4_K_M.gguf` | `AtomicChat/Muse-Glimmer-1.5-30B-GGUF` | 16.94 GB (~15.78 GiB) | GPU (`-ngl 99`) |
| `mmproj-Muse-Glimmer-1.5-30B-BF16.gguf` | `AtomicChat/Muse-Glimmer-1.5-30B-GGUF` | 3.85 GB (~3.59 GiB) | CPU/RAM (`--no-mmproj-offload`) |
| `dflash-Muse-Glimmer-1.5-30B-Q4_0.gguf` | `ggml-org/Muse-Glimmer-1.5-30B-GGUF` | 1.57 GB (~1.46 GiB) | GPU (`-ngld 99`) |

- **Download:**

```bash
mkdir -p ~/models/Muse-Glimmer-1.5-30B-GGUF
cd ~/models/Muse-Glimmer-1.5-30B-GGUF
curl -L -C - -O https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-GGUF/resolve/main/Muse-Glimmer-1.5-30B-Q4_K_M.gguf
curl -L -C - -O https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-GGUF/resolve/main/mmproj-Muse-Glimmer-1.5-30B-BF16.gguf
curl -L -C - -O https://huggingface.co/ggml-org/Muse-Glimmer-1.5-30B-GGUF/resolve/main/dflash-Muse-Glimmer-1.5-30B-Q4_0.gguf
```

Model max context is 1M tokens. This host loads **524288 (512k)** with `q4_0` KV cache.

## Build

- **Commit / version:** `6a72ead81` (`1.2.0-dev`, build `13559`), rebuilt 2026-12-21 (upgraded from `aa75ff323`, `0.9.0-dev`, build `12282`)
- **GPU arch:** `gfx1100`
- **Toolkit:** ROCm (exact version not recorded)
- **OS / kernel / driver:** Fedora 44, kernel `7.3.3-200.fc44.x86_64`, GNU `16.2.1`
- **CMake cache flags preserved:**
  - `AMDGPU_TARGETS=gfx1100`
  - `CMAKE_BUILD_TYPE=Release`
  - `GGML_HIP=ON`
  - `GGML_HIP_GRAPHS=ON`
  - `GGML_HIP_MMQ_MFMA=ON`
  - `GGML_HIP_NO_VMM=ON`
  - `GGML_HIP_ROCWMMA_FATTN=ON`
- **Build and install to `/opt/llama.cpp/bin`:**

```bash
cd ~/llama.cpp
git pull
cmake --build build --config Release -j "$(nproc)"

sudo systemctl stop llama-server.service
sudo cp -a /opt/llama.cpp/bin /opt/llama.cpp/bin.qwenflash.bak
sudo rm -rf /opt/llama.cpp/bin/*
sudo cp -a ~/llama.cpp/build/bin/. /opt/llama.cpp/bin/
sudo chown -R root:root /opt/llama.cpp/bin
sudo restorecon -Rv /opt/llama.cpp/bin
sudo chmod +x /opt/llama.cpp/bin/llama-server
```

Copy the **entire** `build/bin/` directory (preserving symlinks with `cp -a`) so `libggml*.so`, `libllama*.so`, and `libmtmd*.so` match `llama-server`. On Fedora with SELinux enforcing, run `restorecon -Rv /opt/llama.cpp/bin` afterward or systemd will fail with `status=203/EXEC` (`Permission denied`).

## Server

- **Context loaded:** 524288 (512k)
- **Model max context:** 1048576 (1M)
- **KV cache:** `q4_0` / `q4_0` (`-ctk q4_0 -ctv q4_0`)
- **Offload:** main model and DFlash2 drafter fully on GPU (`-ngl 99 -ngld 99`); `mmproj` kept on CPU/RAM (`--no-mmproj-offload`)
- **Parallel slots:** 1 (`-c` is shared across slots; `--parallel 2` gives 256k per user)
- **Endpoint:** `http://0.0.0.0:8080/v1` (alias `muse-glimmer-1.5-30b`)
- **Sampling defaults:** `temp 1.0`, `top_p 0.95`, `top_k 64`, `min_p 0.0`

Launch command:

```bash
/opt/llama.cpp/bin/llama-server \
  -m /home/alex/models/Muse-Glimmer-1.5-30B-GGUF/Muse-Glimmer-1.5-30B-Q4_K_M.gguf \
  --alias muse-glimmer-1.5-30b \
  --mmproj /home/alex/models/Muse-Glimmer-1.5-30B-GGUF/mmproj-Muse-Glimmer-1.5-30B-BF16.gguf \
  --no-mmproj-offload \
  -md /home/alex/models/Muse-Glimmer-1.5-30B-GGUF/dflash-Muse-Glimmer-1.5-30B-Q4_0.gguf \
  --spec-type draft-dflash \
  --spec-draft-n-max 15 \
  -ngl 99 -ngld 99 \
  --host 0.0.0.0 --port 8080 \
  -c 524288 --parallel 1 -fa on \
  -ctk q4_0 -ctv q4_0 \
  --load-mode mmap \
  --jinja \
  --temp 1.0 --top-p 0.95 --top-k 64 --min-p 0.0 \
  --threads-http 8 \
  --no-reasoning-preserve
```

systemd unit: [`../llama-server.service`](../llama-server.service) (installed as `/etc/systemd/system/llama-server.service`).

## Benchmark

| Date | Method | Prompt tokens | Gen tokens | PP tok/s | TG tok/s | Memory | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-21 | `/v1/chat/completions` timings (`reasoning_effort: "low"`) | short prompt | 512 | 571.26 | 76.43 | 20.14 GiB / 23.98 GiB VRAM; 4.8 GiB RAM | DFlash2 Q4_0 accept `395 / 1673` (~23.6%) |

- **Fit:** main model + DFlash2 fully on GPU; `mmproj` in CPU/RAM (`--no-mmproj-offload`); ~3.84 GiB VRAM headroom at `-c 524288`
- **Memory tool:** `rocm-smi --showmeminfo vram` (`21630652416` / `25753026560` bytes)
- **Raw output:**

```text
Prompt tok/s : 571.26
Gen tok/s    : 76.43
Draft accept : 395 / 1673
Tokens gen   : 512
```

Compared to the previous [Qwen3.8-Flash-Next UD-IQ2_XS](qwen3.8-flash-next-ud-iq2_xs.md) service (~19.5–20 TG tok/s at 65K–128K), this is nearly **4× faster** token generation with 4× more context.

## Client

- **Client:** OpenAI-compatible `/v1` clients
- **Base URL:** `http://<host>:8080/v1`
- **Model id:** `muse-glimmer-1.5-30b`
- **Tool calling / chat template:** `--jinja` enabled; `--no-reasoning-preserve` set. Per-request `"reasoning_effort": "low" | "medium" | "high"` works directly in `/v1/chat/completions`.

Benchmark command:

```bash
curl -s http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "muse-glimmer-1.5-30b",
    "reasoning_effort": "low",
    "max_tokens": 512,
    "messages": [
      {"role": "user", "content": "Write a concise Python script that benchmarks sorting algorithms and explain the output."}
    ]
  }' | python3 -c "
import sys, json
d = json.load(sys.stdin)
t = d.get('timings', {})
print('Prompt tok/s :', round(t.get('prompt_per_second', 0), 2))
print('Gen tok/s    :', round(t.get('predicted_per_second', 0), 2))
print('Draft accept :', t.get('draft_n_accepted'), '/', t.get('draft_n'))
print('Tokens gen   :', t.get('predicted_n'))
"
```

## Notes

- **Why `--no-mmproj-offload`:** `mmproj-Muse-Glimmer-1.5-30B-BF16.gguf` is **3.59 GiB**. Keeping it on CPU/RAM saves 3.59 GiB of VRAM for DFlash2 and 512k context with zero impact on text generation speed (only screenshot encoding runs on CPU).
- **Troubleshooting — SELinux `status=203/EXEC`:** After `cp -a` from `~/llama.cpp/build/bin/` to `/opt/llama.cpp/bin/`, systemd failed with `Unable to locate executable '/opt/llama.cpp/bin/llama-server': Permission denied` (`status=203/EXEC`) because `cp -a` preserved `user_home_t` labels. Fixed with `sudo restorecon -Rv /opt/llama.cpp/bin`.
- **Troubleshooting — DFlash2 missing `tokenizer.ggml.model`:** Community drafter `Ninnix96/Muse-Glimmer-1.5-30B-DFlash2-GGUF` (`Muse-Glimmer-1.5-30B-DFlash2-Q2.gguf`, 0.79 GB) failed to load with:
  ```text
  E llama_model_load: error loading model: error loading model vocabulary: key not found in model: tokenizer.ggml.model
  ```
  Switching to the official `ggml-org/Muse-Glimmer-1.5-30B-GGUF` file (`dflash-Muse-Glimmer-1.5-30B-Q4_0.gguf`, 1.57 GB) fixed it immediately (`adding speculative implementation 'draft-dflash2'`, `n_max=15`, `block_size=16`, `n_extract=5`).
- **Normal warning during startup:** `dflash requires ctx_other to be set (this warning is normal during memory fitting)` is expected and harmless.
- **Backup of previous service:** `/home/alex/llama.cpp/llama-server-qwenflash.service.bak` (and `/opt/llama.cpp/bin.qwenflash.bak`).
- **Optional future tuning:**
  - `--image-max-tokens 4096` if dense screenshots need higher resolution (default is `1024`; uses RAM since `mmproj` is on CPU).
  - `dflash-Muse-Glimmer-1.5-30B-Q8_0.gguf` (2.96 GB, +~1.3 GiB VRAM) or lower `--spec-draft-n-max` (e.g., `8`–`10`).
  - `-ctk q8_0 -ctv q8_0` if higher KV cache precision is desired within the remaining ~3.84 GiB VRAM headroom.
