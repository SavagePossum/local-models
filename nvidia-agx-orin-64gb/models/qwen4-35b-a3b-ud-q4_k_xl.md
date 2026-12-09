# Qwen4-35B-A3B UD-Q4_K_XL

Recipe for the AGX Orin, pinned to llama.cpp `b12973`. On 10 Dec 2026 this is the model running on the board, and the only llama-server service. The earlier [Ornith-1.5-35B-A3B Q4_K_M](ornith-1.5-35b-a3b-q4_k_m.md) entry stays. Its `llama-server` unit can be kept disabled and re-enabled for rollback.

Inference on the board is about 40 t/s (measured by Alex, 10 Dec 2026). The build tag, server flags, MTP on/off, and context for that figure were not recorded. The commands below are the recipe. The speed is a separate figure.

- **Date:** 2026-12-10
- **Hardware:** [nvidia-agx-orin-64gb](../README.md)
- **Runtime:** llama.cpp
- **Backend:** CUDA

## Model

- **Name:** Qwen4-35B-A3B
- **Source:** [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF), folder [`UD-Q4_K_XL`](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main/UD-Q4_K_XL). Base weights: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B).
- **Quant:** UD-Q4_K_XL (Unsloth Dynamic)
- **Quant publisher:** Unsloth
- **File:** two shards. Keep both in the same folder. `--model` / `-m` points at the first shard:

  - `Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf` — 24,719,106,144 bytes
  - `Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf` — 11,520,258,240 bytes

  On the machine: `/mnt/data/models/Qwen4-35B-A3B-GGUF/UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf`

- **Disk size:** 36,239,364,384 bytes together (36.24 GB). Those are the Hugging Face LFS sizes, and they match the byte counts in the recipe. The files were not re-hashed on the Orin.
- **Published SHA-256 (Hugging Face LFS):**

  - shard 1: `df7f699db92f4950ec820c89925eb40d912ea6a4c3f0388610b37ffe8a9421e6`
  - shard 2: `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4`

  Repo revision when those objects were checked: `3260a77d6f04ad2a5b227b1915b6a1d148140fad`.

`/mnt/data` needs that much free space, on the NVMe. The recipe's preflight figure was ~36 GB; the shards sum to 36.24 GB.

```
free -h; df -h /mnt/data; lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,ROTA
systemctl cat llama-server > ~/llama-server.service.ornith.bak
```

```
hf download unsloth/Qwen4-35B-A3B-GGUF --include "UD-Q4_K_XL/*" \
  --local-dir /mnt/data/models/Qwen4-35B-A3B-GGUF
ls -l /mnt/data/models/Qwen4-35B-A3B-GGUF/UD-Q4_K_XL/
```

The Unsloth card lists a native context of 1,048,576. This recipe loads 262144. GGUF metadata was not dumped on the Orin. The server log for a good load shows `qwen4exp`, lazy read on the per-layer token-embedding table, and the KV buffer sizes.

## Build

- **Commit / version:** tag [`b12973`](https://github.com/ggml-org/llama.cpp/commit/59b716523f1ba73be12a9f0f51eb4c072b7fa523), commit [`59b716523f1ba73be12a9f0f51eb4c072b7fa523`](https://github.com/ggml-org/llama.cpp/commit/59b716523f1ba73be12a9f0f51eb4c072b7fa523) (2026-12-03). Official tree `https://github.com/ggml-org/llama.cpp.git`. This is the tag the recipe checks out. It is not recorded as the binary behind the 10 Dec measurement.
- **GPU arch:** `sm_87` (`CMAKE_CUDA_ARCHITECTURES=87`)
- **Toolkit:** CUDA, on `PATH` as `/usr/local/cuda/bin`. The toolkit version was not recorded. The unit sets `LD_LIBRARY_PATH=/usr/local/cuda/lib64`, carried from the Ornith unit.
- **OS / kernel / driver:** L4T R36.4.7, the same board as the [hardware page](../README.md). The JetPack meta-package version was not recorded.
- **Binary:** `/home/nvidia/src/llama.cpp-qwen4/build/bin/llama-server`. The checkout is a separate directory so `/home/nvidia/src/llama.cpp` (the Ornith build) stays in place for rollback.
- **Configure command:**

```
export PATH=/usr/local/cuda/bin:$PATH
cd /home/nvidia/src
git clone https://github.com/ggml-org/llama.cpp.git llama.cpp-qwen4
cd llama.cpp-qwen4 && git checkout b12973
cmake -S . -B build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87 -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j8 --target llama-server llama-cli llama-bench
ls build/bin/llama-server build/bin/llama-bench
```

Use `-j6` instead of `-j8` when the Ornith server is still up during the build.

Optional later tag: `b13005` or newer, checked out in place of `b12973` with the same CMake line. [`b13005`](https://github.com/ggml-org/llama.cpp/commit/0a069810e605f3d5486bfea489164dba46647614) is [`0a069810e605f3d5486bfea489164dba46647614`](https://github.com/ggml-org/llama.cpp/commit/0a069810e605f3d5486bfea489164dba46647614) (2026-12-05), which is [#33778](https://github.com/ggml-org/llama.cpp/pull/33778) (MTP hidden-state norm over the full `hc*n_embd` width; the PR reports higher draft acceptance). That tag also contains [#33702](https://github.com/ggml-org/llama.cpp/pull/33702) (`b13004`), which cuts the MTP prefill cost of `eh_proj`. This is a build option for the recipe. It is not a claim about which binary produced the 10 Dec t/s figure.

## Server

- **Context loaded:** 262144 (`--ctx-size 262144`) in the unit. The first manual test below uses 32768.
- **Model max context:** 1,048,576 on the Unsloth card. Not confirmed from this file's GGUF metadata.
- **KV cache:** not set. The unit does not pass `--cache-type-k` / `--cache-type-v`.
- **Offload:** `--n-gpu-layers 99`, `--fit off`, `--load-mode mmap`, `--lazy-mode on`, `-ot per_layer_token_embd=CPU`. On this board the 64GB is unified. The override pins the per-layer token-embedding table to the CPU side of that memory and leaves it mmap'd.
- **Parallel slots:** 1
- **Batch:** 2048 / micro-batch 512 in the unit. The 32K manual test does not set them.
- **Cache RAM:** `--cache-ram 4096` in the unit (see [Notes](#cache-ram))
- **Sampling in the unit:** temp 1.0, top-p 0.95, top-k 20, min-p 0.0 (thinking defaults). `presence_penalty` is not in the unit. The recipe's two sets are under [Sampling](#sampling).
- **MTP in the unit:** `--spec-type draft-mtp --spec-draft-n-max 2`. Remove both flags if the [comparison](#mtp) is under about 10%, if startup aborts with `GGML_ASSERT(buffer)`, or if depth 2 or more hits the CUDA crash in [#33673](https://github.com/ggml-org/llama.cpp/issues/33673).
- **Endpoint:** OpenAI-compatible API on port 8080, bound to `0.0.0.0`. Base URL `http://<orin-host>:8080/v1`. Alias `qwen4-35b-a3b`.

Power mode, same as the Ornith unit: `nvpmodel -m 0`, then `jetson_clocks`. `jetson_clocks` does not persist across reboot, so the unit runs both as root before `llama-server`.

### Manual test at 32K

Stop the running server first. This command is the recipe's first load, at context 32768, before the 256K unit.

```
sudo systemctl stop llama-server
M=/mnt/data/models/Qwen4-35B-A3B-GGUF/UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf
B=/home/nvidia/src/llama.cpp-qwen4/build/bin
$B/llama-server -m $M --alias qwen4-35b-a3b --host 0.0.0.0 --port 8080 \
  -ngl 99 --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU --fit off \
  -c 32768 -fa on --parallel 1 --jinja \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0
```

Second terminal:

```
until curl -sf localhost:8080/health; do sleep 5; done; echo
curl -s localhost:8080/v1/chat/completions -H 'Content-Type: application/json' -d '{
 "model":"qwen4-35b-a3b","messages":[{"role":"user","content":"Say hi in 5 words."}],
 "max_tokens":512,"chat_template_kwargs":{"reasoning_effort":"low"}}' \
 | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['choices'][0]['message']); print(d['timings'])"
```

No output from this test was recorded. After it looks right, the recipe restarts the same server with `-c 262144` and checks `llama_kv_cache` plus `free -h`. The idle check is that available memory stays above about 8 GB. That reading was not recorded.

### Installed unit

Qwen4 is the only llama-server service. The recipe installs a new unit, `llama-server-qwen4`, and disables `llama-server`. `Conflicts=llama-server.service` keeps the Ornith unit from running at the same time. Leave `llama-server` disabled for rollback.

Installed as `/etc/systemd/system/llama-server-qwen4.service`. The same unit is [`../configs/llama-server-qwen4.service`](../configs/llama-server-qwen4.service). `User`, `Group`, `Environment`, and the `ExecStartPre` lines are the ones from [`../configs/llama-server.service`](../configs/llama-server.service). The recipe's sketch used `ExecStartPre=-+` (ignore failure); this copy matches the Ornith unit, which does not ignore failure.

```ini
[Unit]
Description=llama.cpp Qwen4-35B-A3B (Orin)
After=network-online.target
Wants=network-online.target
Conflicts=llama-server.service

[Service]
User=nvidia
Group=nvidia
Environment=LD_LIBRARY_PATH=/usr/local/cuda/lib64
WorkingDirectory=/home/nvidia/src/llama.cpp-qwen4
ExecStartPre=+/usr/sbin/nvpmodel -m 0
ExecStartPre=+/usr/bin/jetson_clocks

ExecStart=/home/nvidia/src/llama.cpp-qwen4/build/bin/llama-server \
  --model /mnt/data/models/Qwen4-35B-A3B-GGUF/UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
  --alias qwen4-35b-a3b \
  --host 0.0.0.0 \
  --port 8080 \
  --n-gpu-layers 99 \
  --load-mode mmap \
  --lazy-mode on \
  -ot per_layer_token_embd=CPU \
  --fit off \
  --ctx-size 262144 \
  --flash-attn on \
  --parallel 1 \
  --batch-size 2048 \
  --ubatch-size 512 \
  --spec-type draft-mtp \
  --spec-draft-n-max 2 \
  --cache-ram 4096 \
  --jinja \
  --temp 1.0 \
  --top-p 0.95 \
  --top-k 20 \
  --min-p 0.0

Restart=on-failure
RestartSec=10s
TimeoutStartSec=600

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl daemon-reload
sudo systemctl disable --now llama-server
sudo systemctl enable --now llama-server-qwen4
journalctl -u llama-server-qwen4 -f
```

`TimeoutStartSec=600` is the recipe's start budget. The Ornith unit uses 900 because a 262144 context can trip a shorter timeout on first start. A cold-start time for this unit was not recorded.

## Benchmark

One measured result. Prompt processing, generation length, memory, build tag, server flags, MTP on/off, and context were not recorded with it.

| Date | Method | Prompt tokens | Gen tokens | PP tok/s | TG tok/s | Memory | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-10 | inference on the Orin | not measured | not measured | not measured | about 40 | not measured | about 40 t/s (measured by Alex, 10 Dec 2026). Build tag, server flags, MTP on/off, and context were not recorded. |

- **Fit:** the recipe loads with `--n-gpu-layers 99` on the Orin's unified 64GB, mmap, lazy mode, `--fit off`, and the per-layer token-embedding table overridden to CPU. Resident memory was not measured. The recipe's idle check at context 262144 is that `free -h` available stays above about 8 GB. That reading was not recorded.
- **Memory tool:** not recorded for the 10 Dec figure.
- **Raw output:** not recorded. There is no pasted `llama-bench` table or server timing for the 10 Dec figure.

`llama-bench` command from the recipe, no MTP flags. Depths are 0 and 16384, `pp512` and `tg128`, two repetitions. Results were not recorded. Stop the server first if it has the model loaded.

```
B=/home/nvidia/src/llama.cpp-qwen4/build/bin
M=/mnt/data/models/Qwen4-35B-A3B-GGUF/UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf
$B/llama-bench -m $M -ngl 99 -fa 1 -lm mmap -lzm on -ot per_layer_token_embd=CPU \
  -p 512 -n 128 -d 0,16384 -r 2
```

Optional needle check at about 100K tokens. Prefill takes minutes. No result was recorded. The expected number is `4242*7919%10007`.

```
python3 - <<'EOF'
import json,urllib.request
doc="\n".join(f"Record {i}: the code is {i*7919%10007}." for i in range(8000))
q=doc+"\n\nWhat is the code in Record 4242? Answer with the number only."
b={"model":"x","messages":[{"role":"user","content":q}],"max_tokens":300,"temperature":0,
   "chat_template_kwargs":{"reasoning_effort":"low"}}
r=urllib.request.urlopen(urllib.request.Request("http://localhost:8080/v1/chat/completions",json.dumps(b).encode(),{"Content-Type":"application/json"}),timeout=3600)
d=json.load(r); print(d["choices"][0]["message"]["content"], "expected", 4242*7919%10007); print(d["timings"])
EOF
```

## Client

- **Client:** [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- **Base URL:** `http://<orin-host>:8080/v1` (same host and port as the previous server)
- **Model id:** `qwen4-35b-a3b` (matches `--alias`) in `~/.hermes/profiles/<name>/config.yaml`
- **Context window:** 262144
- **Tool calling / chat template:** `--jinja` is on. Reasoning is high by default. Send `reasoning_effort: "low"` when a turn overthinks. Run one real tool-calling task before relying on it. A recorded Hermes session was not saved.

Tool-call check from the recipe. The expected result is a `get_weather` call with city Melbourne. The response was not recorded.

```
curl -s localhost:8080/v1/chat/completions -H 'Content-Type: application/json' -d '{
 "model":"qwen4-35b-a3b","max_tokens":1024,"chat_template_kwargs":{"reasoning_effort":"low"},
 "messages":[{"role":"user","content":"What is the weather in Melbourne? Use the tool."}],
 "tools":[{"type":"function","function":{"name":"get_weather","description":"Get weather","parameters":{"type":"object","properties":{"city":{"type":"string"}},"required":["city"]}}}]}' \
 | python3 -c "import sys,json; print(json.load(sys.stdin)['choices'][0]['message'].get('tool_calls'))"
```

## Notes

### Sampling

The unit starts with the thinking defaults (temp 1.0, top-p 0.95, top-k 20, min-p 0). The recipe's two sets, including `presence_penalty`, which the unit does not pass:

- Thinking (default): temp 1.0, top_p 0.95, top_k 20, min_p 0, presence_penalty 0
- Non-thinking: temp 0.7, top_p 0.8, top_k 20, min_p 0, presence_penalty 1.5

### MTP

Keep `--spec-type draft-mtp --spec-draft-n-max 2` only if a same-prompt comparison is at least about 10% faster than the server without those flags. The recipe also says to try `--spec-draft-n-max 3` once. No acceptance rate or t/s from that comparison was recorded, and the 10 Dec figure is not labeled MTP on or off.

```
cat > ~/bench_qwen4.py <<'EOF'
import json,urllib.request
P={"code":"Write a Python function that parses an ISO-8601 duration into seconds, with unit tests.",
   "prose":"Explain in about 400 words how a heat pump works."}
for k,p in P.items():
    b={"model":"x","messages":[{"role":"user","content":p}],"temperature":0,"max_tokens":512,
       "chat_template_kwargs":{"enable_thinking":False}}
    d=json.load(urllib.request.urlopen(urllib.request.Request("http://localhost:8080/v1/chat/completions",json.dumps(b).encode(),{"Content-Type":"application/json"})))
    t=d["timings"]; print(k, round(t["predicted_per_second"],1),"t/s", "draft",t.get("draft_n"),"acc",t.get("draft_n_accepted"))
EOF
python3 ~/bench_qwen4.py
```

Run that once without the MTP flags, restart the server with `--spec-type draft-mtp --spec-draft-n-max 2`, and run it again.

[#33673](https://github.com/ggml-org/llama.cpp/issues/33673) is an open CUDA illegal-memory-access crash with `draft-mtp` at depth 2 or more on this model (`qwen4exp`). If it happens, use `--spec-draft-n-max 1`. The unit's `--parallel 1` is the recipe's slot count; reports on that issue include single-slot runs, so slot count is not the workaround.

[#33778](https://github.com/ggml-org/llama.cpp/pull/33778) and [#33702](https://github.com/ggml-org/llama.cpp/pull/33702) are the MTP changes in the optional `b13005` build above. They are not a fix for #33673.

### Fallback patch

Apply [`../qwen4-mtp-kpool-fallback.patch`](../qwen4-mtp-kpool-fallback.patch) only if MTP aborts with `GGML_ASSERT(buffer)`. That is [llama.cpp#30860](https://github.com/ggml-org/llama.cpp/issues/30860). The patch keeps `k_idxs`, `new_pool_idxs`, `new_pool_rep`, and `new_pool_pos` allocated when the graph does not re-pool (the MTP draft probe). It was cut against `src/models/qwen4exp.cpp` at `b12973` (blob `e88a12ee9`). `git apply --check` succeeds on `b12973` and on `b13005`. Later tags were not checked.

```
cp nvidia-agx-orin-64gb/qwen4-mtp-kpool-fallback.patch /home/nvidia/src/llama.cpp-qwen4/
cd /home/nvidia/src/llama.cpp-qwen4
git apply --check qwen4-mtp-kpool-fallback.patch && git apply qwen4-mtp-kpool-fallback.patch
cmake --build build -j8 --target llama-server
```

The `cp` is from a checkout of this repo.

Use `-j6` when another server is still up. The patch is not part of the stock `b12973` or `b13005` trees. Skip it when MTP starts cleanly.

### Cache RAM

The unit sets `--cache-ram 4096`. [#33970](https://github.com/ggml-org/llama.cpp/issues/33970) reports that the default `--cache-ram` (8192 MiB) evicts mmap'd experts on a RAM-tight machine and generation slows as those pages are read back. The issue was closed on 2026-12-08. The reporter's retest on 2026-12-09 still saw the slowdown at the default, and a smaller budget (`--cache-ram 4096` on that machine) finished the run. If generation on this board slows over time, try `--cache-ram 0`.

### Rollback

The Ornith unit stays the rollback path. Disable the Qwen4 unit and enable `llama-server` again. The preflight backup is `~/llama-server.service.ornith.bak`. The Ornith binary is still `/home/nvidia/src/llama.cpp/build/bin/llama-server` when the Qwen4 tree was built beside it.

```
sudo systemctl disable --now llama-server-qwen4
sudo systemctl enable --now llama-server
# if the old unit is gone:
# sudo cp ~/llama-server.service.ornith.bak /etc/systemd/system/llama-server.service && sudo systemctl daemon-reload
```

The committed Ornith unit is [`../configs/llama-server.service`](../configs/llama-server.service). The write-up of that setup is the [Ornith entry](ornith-1.5-35b-a3b-q4_k_m.md).
