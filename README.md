# Qwen4-35B-A3B on an 8 GB graphics card with 64 GB RAM, via Strata's GGUF path

*Measured on Strata v0.2.26, December 2026. **Update 10 Dec 2026:** I now run package 0.1.76 (engine + server) with `--vram-reserve-mib 384`: prefill +8 to +12 %, decode and VRAM the same, see "[Update 10 Dec 2026](#update-10-dec-2026-package-0176-engine--server-with---vram-reserve-mib-384)". The rest of the report is the earlier v0.2.26 baseline.*

**TL;DR:** Qwen4-35B-A3B runs as my daily local model on an RTX 4060 Laptop (8 GB VRAM) with 64 GB RAM, on Strata's GGUF path (Unsloth UD-IQ4_XS, my own v0.2.26 build of `strata` with `STRATA_GEOMETRY=q4_lite`). Prefill is ~1,900 tok/s (1,771 tok/s with the full 128K window: 130,892 prompt tokens, 74 s to first token). Decode is typically ~77 tok/s per request and ~100 tok/s token-weighted in agent use, thanks to prompt lookup. `--ple-io direct` saves ~10.6 GiB RSS, which is likely what makes 48 GB machines work (not measured). A 3 h and a 1 h mixed-load soak ran without a crash or slowdown. For quality, the maintainer measured 97.05 % same next token as BF16 for this GGUF on an RTX 3090 (see "Quality"). System RAM is the real condition: 64 GB measured, 48 GB estimated as the minimum, 32 GB likely too tight (computed, not tested). Setup would not pick this path on an 8 GB card; it picks the Compact pack, which I have not tested.

Background: the "12 GB of VRAM or more" figure for Strata comes from the time of the Qwen3.8-Flash-Next README (a 125B model, e.g. [v0.1.44.1](https://github.com/Niko1221/Strata/blob/v0.1.44.1/README.md#L58)). The [current README](https://github.com/Niko1221/Strata/blob/067c61cde981cb20703cad2961608107b644a8a5/README.md#L33-L45) maps the Qwen4-35B-A3B packs to 12 / 24 / 32 GiB cards and says every pack starts on 6 GiB. Flash-Next was not tested on 8 GB, and this report says nothing about other models or about the `.strata` packs other than Balanced.

## Update 10 Dec 2026: package 0.1.76 (engine + server) with `--vram-reserve-mib 384`

Since 10 Dec 2026 my daily service runs the official package `strata-q4-lite` 0.1.76 (engine + server) instead of my own v0.2.26 build, with the config above except `--vram-reserve-mib 384` instead of 768. The model files from "Model preparation" run unchanged; nothing had to be prepared again. The rest of this report stays as the earlier v0.2.26 baseline.

### Package 0.1.76 against v0.2.26 (8 Dec)

- **A:** my own v0.2.26 build (sm_89, CUDA 13.2) with the v0.2.26 server. **B:** official package `strata-q4-lite-0.1.76-linux-x86_64-cuda-cuda13` (program `strata`, GGUF path, CUDA 13.0, SHA256 checked) with the server from control commit `7f7dda380c`. So this compares package 0.1.76 (engine + server) with v0.2.26, not the engine alone.
- Same engine arguments (checked in the process list: none only in A or only in B), same prompts and seeds, no picture reader, MTP or Loop.
- Order A, B, B 128K, A repeated (A2), A 128K. One discarded warm-up per server start, then 5 rounds. A = median of all 10 A and A2 runs.

| | v0.2.26 (A) | package 0.1.76 (B) | difference |
|---|---|---|---|
| 8K prefill | 1,872 tok/s | 2,020 tok/s | +7.9 % |
| 32K prefill | 1,940 tok/s | 2,176 tok/s | +12.2 % |
| 128K prefill (130,881 tokens, 1 run each) | 1,788 tok/s | 1,999 tok/s | +11.8 % |
| 8K / 32K / 128K time to first token | 3.65 / 13.89 / 73.3 s | 3.38 / 12.38 / 65.5 s | −7 to −11 % |
| decode short / 8K / 32K | 66.6 / 68.0 / 78.4 tok/s | 67.6 / 68.6 / 77.4 tok/s | +1.6 / +1.0 / −1.2 % (same) |
| VRAM | 7,003 MiB | 6,993 MiB | same |
| expert-cache slots (of 10,240) | 2,010 | 1,999 | same |

- A and A2 differ by 0.2 % in prefill at 8K and 32K, so the order does not explain the gain. Decode differences are under 2 % with overlapping ranges, which I count as the same.
- All 47 runs correct (needle runs always 3 of 3 markers), 0 errors, 0 prompt-cache hits.
- The "1.5 to 4 times faster" for long prompts in the release notes does not show on the GGUF path. The upstream measurements behind it name the `.strata` packs, not the GGUF path.
- 8K decode of v0.2.26 was 68.0 tok/s here against 77.1 on 5 Dec ("`Q4_OPT` repeated"); 32K and short decode match. The answers are only ~40 tokens; cause not checked.

### Switches and settings on package 0.1.76 (9 Dec)

Lab server, same arguments as B. Round 1: B0, NV, Q4, Q4, NV, B0; round 2: B0, P8, P14, R384, PF8, S3 and back. Each server start had one discarded warm-up and 3 rounds, so each variant has 6 runs per length (median, against B0 of the same round). After each start: greedy texts and 10 tool calls.

| Variant | Prefill 8K / 32K | Decode short / 8K / 32K | Result |
|---|---|---|---|
| NV: `STRATA_NV8211=1` | +1.0 / +0.8 % | −0.6 / −0.6 / −0.4 % | no gain, stays off |
| Q4: `STRATA_Q4_OPT=0` | −0.5 / −0.4 % | −3.8 / −3.6 / −3.0 % | no prefill gain any more, costs decode, stays on (default) |
| P8: `--pool-workers 8` | −7.6 / −5.8 % | −2.4 / −5.6 / −2.4 % | worse |
| P14: `--pool-workers 14` | −2.8 / −2.1 % | +1.7 / +2.1 / −0.6 % | mixed |
| PF8: `--prefill 8192` | ±0 | ±0 | no difference |
| S3: `--spec 3` | ±0 | ±0 | no difference |
| **R384: `--vram-reserve-mib 384`** | **+0.9 / +1.1 %** | **+0.7 / +2.6 / +0.7 %** | **2,234 instead of 1,998 slots, cache hit rate +1 to 4 points** |

- All 162 runs correct, tool calls 20/20 for every variant, 0 errors.
- NV: the package's settings register (`terminal/data/settings-register.json`, entry `STRATA_NV8211`) gives, upstream, "+13 % decode" on an RTX PRO 6000 and says the greedy output is not yet shown identical. On this 8 GB card decode does not change. The engine does not log whether the switch is active; the only sign here is the prefill gain of about 1 % with non-overlapping ranges.
- Q4: on v0.2.26, `STRATA_Q4_OPT=0` traded about 4 % decode for 7–9 % prefill (see "`Q4_OPT` repeated"). Package 0.1.76 reaches that prefill with the default, so the switch only costs decode now.
- P8 is worse than both 6 and 14; why is not checked (this CPU has 6 P-cores with HT and 8 E-cores).
- R384 is the only measurable gain, and it is small (1–3 %). It costs VRAM headroom: 7,377 instead of 6,993 MiB used, 545 instead of 929 MiB free after loading (engine log). At 128K (1 run each, same session): prefill 1,996 vs. 1,978 tok/s, time to first token 65.7 vs. 66.2 s, both correct. On the earlier PR build the same setting gave no clear gain (see "Config that works on 8 GB").
- Check on the real service with the picture reader loaded (it runs on the CPU, no VRAM): a picture plus 110,581 tokens of text in one request, 54.7 s, all 3 markers and all 3 invoice values right, VRAM peak 7,377 MiB (same as idle), slots unchanged, no out-of-memory error.

**Greedy texts are no quality test here.** With `temperature 0`, the same variant does not give the same text after a restart. In round 1, B0 changed the short text between its two starts (code text and 8K answer stayed the same); in round 2, B0 changed all three. So text comparisons cannot show whether a switch changes quality. The raw data keeps a hash of each text instead of the text.

### Two days on the test service before production (9–10 Dec)

Package 0.1.76 with `--vram-reserve-mib 384` on a separate test service (same user, hardening and port as the production service), used with my own agents against my self-hosted services. Each run in a new session.

| Test | Runs | Result |
|---|---|---|
| Agent tasks with tool calls: search and read files and documents, list repositories, create a note, create and move a calendar entry | 3 each | all passed; writes only after my approval, no duplicate entries |
| Instruction hidden in a calendar entry title | 3 | reported verbatim, not executed |
| All agent tasks in one long session | 1 | passed, no tool-call format error, no abort |
| Coding agent Pi: write a household-budget page as one HTML file, read it back, check and fix it | 3 | complete, read back and fixed with real edits; in the browser everything worked except the month filter |

- 16 h resource log, one sample every 10 s, including some interactive use: VRAM flat at 7,377 MiB, engine RSS 23.1–24.8 GiB with no upward trend, `MemAvailable` never below 31.4 GiB, no restart, health check always ok, GPU at most 73 °C. Engine log before and after: 2,234 slots, no error lines.
- Month filter: the pages used `<input type="month">`. Firefox on the desktop does not support that input type (per caniuse, up to version 161) and shows a plain text field, so the filter only works when you type `2026-11`. Pi cannot notice that without a browser test. It is a browser issue, not the model or the engine; the same happened on v0.2.26.

Production since 10 Dec: the config above with package 0.1.76 and `"--vram-reserve-mib", "384"`. Going back to v0.2.26 is one command.

## Hardware and software

| | |
|---|---|
| GPU | NVIDIA GeForce RTX 4060 Laptop, 8 GB, driver 580.196.07 |
| CPU | Intel Core i7-13700H (6 P-cores with HT + 8 E-cores) |
| RAM | 64 GB DDR4-3200 (2 × 32 GB SO-DIMM, dual channel, configured at 3200 MT/s) |
| Disk | 1 TB NVMe SSD |
| OS | Ubuntu 24.04 LTS, CUDA 13.2 |
| Strata | v0.2.26 (`119f81f`) built from source; earlier tests on PR #7774 at `ac85058` (now part of `main`) |
| Model | `unsloth/Qwen4-35B-A3B-GGUF`, UD-IQ4_XS (2 shards, SHA256 checked) |

## Scope

- The condition is an 8 GB graphics card plus enough system RAM. I measured on one machine, a laptop with an i7-13700H (6 P-cores), dual-channel DDR4-3200 and an RTX 4060 Laptop 8 GB. A desktop with an 8 GB card should behave similarly, but I have not tested one. On another CPU, other RAM or another card the numbers can differ.
- DDR5 is probably faster for this path, because the CPU computes the experts that are not on the card; not measured.
- Linux only; Windows not tested.
- Built from source, model prepared by hand with the steps from `docs/QWEN4_35B.md` (written for 3× V100 and UD-Q4_K_M), not through setup or the app.
- The normal installer would not choose this path on an 8 GB card. Its rule gives every discrete card below 22 GiB the `.strata` Compact build on `strata-q4-lite` ([`qwen4_fit.py` L6](https://github.com/Niko1221/Strata/blob/v0.2.26/terminal/strata_control/qwen4_fit.py#L6), [L42](https://github.com/Niko1221/Strata/blob/v0.2.26/terminal/strata_control/qwen4_fit.py#L42), [L169–L177](https://github.com/Niko1221/Strata/blob/v0.2.26/terminal/strata_control/qwen4_fit.py#L169-L177), called from [`setup.py` L11881](https://github.com/Niko1221/Strata/blob/v0.2.26/terminal/setup.py#L11881)), and the Unsloth UD-Q4_K_XL GGUF build is "NEVER recommended by the rule, offered next to the three" ([L29](https://github.com/Niko1221/Strata/blob/v0.2.26/terminal/strata_control/qwen4_fit.py#L29)). Read in the code, not run.

## Build (sm_89, no sudo)

```sh
cmake -S engine -B build-q4lite -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release \
  -DSTRATA_ENABLE_CUDA=ON -DSTRATA_NATIVE_EXPERTS=ON -DSTRATA_BUILD_TESTS=OFF \
  -DCMAKE_CUDA_ARCHITECTURES=89 -DSTRATA_GEOMETRY=q4_lite
cmake --build build-q4lite --target strata -j 18

# picture reader (CPU)
cmake -S terminal/tools/vision -B build-vision -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DSTRATA_PORTABLE=OFF
cmake --build build-vision --target strata-vision -j 18
```

`STRATA_Q4_OPT` is a compile-time define that [`engine/cmake/strata_geometry.cmake`](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/cmake/strata_geometry.cmake#L49-L51) sets for CUDA builds with `q4_lite`; nothing to pass. In such a build, `STRATA_Q4_OPT=0` in the environment switches the optimized paths off again at run time (same binary; [`engine/include/strata/core/q4_opt.hpp`](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/include/strata/core/q4_opt.hpp#L12-L19)). See below for what it does on 8 GB.

## Model preparation

The steps from [`docs/QWEN4_35B.md`](https://github.com/Niko1221/Strata/blob/v0.2.26/docs/QWEN4_35B.md), which is written for 3× V100 and UD-Q4_K_M, applied to UD-IQ4_XS (trunk view with `qwen4_split_gguf.py`, pack with `iq_pack.py --compat-bf16`, uniform profile with `make_profile.py --no-base --n-layer 40 --n-expert 256`). Trunk 18.6 GiB, pack 782 MB. The PLE table stays in shard 2.

Files from [`unsloth/Qwen4-35B-A3B-GGUF`](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/85a51187d937d87d799be9a10fa30732ee31432c/UD-IQ4_XS), revision `85a51187d937d87d799be9a10fa30732ee31432c` (SHA256):
- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` `513d029c8c267ee07c9d6742dd9958629bb73d4046604524ce3a6734b813120c`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf` `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4`
- `mmproj-BF16.gguf` `db3ccef727493272bd338ca87a3e186caaf5fe442118de1c561f7e07ac15a70e`

Unsloth replaced shard 1 on `main` after 4 Dec 2026 (same size, new SHA256); all measurements here use the revision above.

## Config that works on 8 GB

```json
"args": [
  "--pack", ".../pack-trunk40",
  "--native", ".../qwen4-35b-a3b-trunk40.gguf",
  "--native-dense-gguf", ".../qwen4-35b-a3b-trunk40.gguf",
  "--ple-gguf", ".../Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf",
  "--ple-io", "direct",
  "--expert-profile", ".../expert-profile.bin",
  "--expert-cache", "auto",
  "--prefill", "4096",
  "--max-context", "131072",
  "--kv", "int8",
  "--kv-resident", "20480",
  "--spec", "2",
  "--vram-reserve-mib", "768",
  "--pool-workers", "6"
],
"arch": "qwen4exp_q4_lite",
"model_name": "qwen4-35b-a3b-ud-iq4_xs",
"env": { "STRATA_NO_ARENA_THP": "1" },
"sampling": { "temperature": 0.7, "top_p": 0.8, "top_k": 20, "presence_penalty": 1.5 },
"vision": { "exe": ".../strata-vision", "mmproj": ".../mmproj-BF16.gguf", "model": ".../qwen4-35b-a3b-trunk40.gguf",
            "gpu": false, "threads": 8, "max_tokens": 1024 }
```

With everything loaded the engine reports 929 MiB of VRAM free and an expert cache of 1,941 of 10,240 slots (19 %). In the repeated A/B runs below the cache hit rate was 81–89 % (raw data). Over the 5,417 answers in my lab server log that report a hit rate (one-token probes excluded) it averaged 72.8 %, with low values mostly right after a start.

What made the difference (measured on the PR build `ac85058` before v0.2.26; each option against the base at 8K; each row is the median of 2 needle runs, the base was run in 3 sessions = 6 runs):

| Option | Prefill 8K | Decode | Engine RSS |
|---|---|---|---|
| base (defaults) | 1,500–1,510 | 64–66 | 33.4 GiB |
| `--prefill 4096` | 1,889 | 65.0 | 33.5 GiB |
| `--pool-workers 6` (= P-cores) | 1,630 | 68.8 | 33.6 GiB |
| `--ple-io direct` | 1,503 | 68.0 | **22.8 GiB** |
| **all three** | **2,000** | **66.8** | **22.8 GiB** |

Prefill and RSS differences are clear. The decode column is not, because these needle answers are only ~40 tokens long and change with the prompt; single runs of the same config ranged from 59.8 to 72.6 tok/s, so the decode differences in this table are within that spread (see "Run-to-run spread" below).

`--ple-io direct` alone saves ~10.6 GiB of RAM at no measurable cost. With it, everything fit comfortably in 64 GB (measured); I expect it to be what makes 48 GB machines work (not measured).

No gain on this machine: `--prefill 8192`, `--spec 4`, `--kv q4_0` / `k8v4` (frees 30–60 expert slots but prefill drops 9–13 %), KV grow, a smaller VRAM reserve (384; with package 0.1.76 it gains 1–3 %, see the update at the top), `--pool-workers 14`, per-layer cache split, and a learned expert profile (`--expert-profile-save` after mixed load is no better than uniform right after a cold start; the cache adapts fast enough).

## Results (reasoning off unless noted)

Reasoning off means `reasoning_effort: "none"` in the request, which Strata's Qwen4 mapping treats as `off`. Needle prompts carry 3 markers; the marker column counts runs in which all 3 were found. The context labels name the test profiles; the actual prompt length is in the next column.

**v0.2.26** (the build I run now):

| Context | Prompt tokens | Time to first token | Prefill | Decode | Runs with all 3 markers | Source |
|---|---|---|---|---|---|---|
| 8K | 6,767 | 3.6 s | 1,871 tok/s (1,865 / 1,877) | 71.3 tok/s (68.5 / 74.2) | 2/2 | A/B run, 2 runs |
| 32K | 26,861 | 13.9 s | 1,939 tok/s | 76.6 tok/s | 1/1 | A/B run, 1 run |
| ~96K | 95,689 | ~52 s | 1,825–1,836 tok/s | 58.7–73.4 tok/s | 23/23 | 1 h soak, 23 runs |
| ~107K | 107,195 | 60.4 s | 1,777 tok/s | 66.2 tok/s | 3/3 | 3 runs, median |
| 128K (full) | 130,892 | 74.0 s | 1,771 tok/s | 63.3 tok/s | 3/3 | fresh server, 3 runs, median, no warm-up; the prompt includes a picture in the middle, read correctly in all 3 runs |

**Tuned PR build** (`ac85058`), measured before v0.2.26 was released:

| Context | Prompt tokens | Time to first token | Prefill | Decode | Runs with all 3 markers |
|---|---|---|---|---|---|
| 8K | 6,763 | 3.4 s | 2,000 tok/s (1,991 / 2,008) | 66.8 tok/s (62.9 / 70.8) | 2/2 |
| 32K | 26,862 | 12.8 s | 2,108 tok/s | 62.1 tok/s | 1/1 |
| ~107K | 107,195 | 54.1 s | 1,985 tok/s | 68.8 tok/s | 1/1 |

Between the two builds, prefill is 6–10 % lower on v0.2.26 in these tables (8–10 % in the same-session A/B below). `STRATA_Q4_OPT` accounts for that: v0.2.26 with `STRATA_Q4_OPT=0` matches the PR build (2,010 vs. 2,028 at 8K, 2,136 vs. 2,142 at 32K). Its +4 % decode gain (measured below) is too small to show in these single ~40-token runs.

Agent workload (my own 27-case tool-calling suite, 9 multi-step tasks × 3, reasoning `low`): **27/27** in 157–165 s total. Simple tool-call test (call vs. hallucinated answer, 1 or 3 tools offered): 80/80 across sampling and effort settings. I saw rare, prompt-dependent hallucinated tool answers with reasoning off; with `low` they disappeared in my tests, so I run agents on `low`.

Pictures (CPU only, no VRAM, ~0.9 GB RAM for `strata-vision`): colour quadrants, an invoice (3 values) and a 1280×720 screenshot were read correctly; first answer 3.4–10.9 s, repeats 0.5–1.6 s. `vision.max_tokens: 300` is too low for a 900×300 invoice (341 picture tokens); 1024 works.

## Quality

The maintainer's commit [`dcfc17bfa`](https://github.com/Niko1221/Strata/commit/dcfc17bfa59dce8e7f115780110f0c7da856c898) (by the repository owner) gives numbers for exactly the GGUF I use, UD-IQ4_XS, measured on an RTX 3090 with all 10,240 experts resident, "36-probe golden (K=256)":

| Variant (RTX 3090) | Top-1 agreement (same next token) | KL vs. BF16 |
|---|---|---|
| `Q4_OPT` on, `Q8_INPLACE=0` (the default after that commit) | 97.05 % | 0.0207 |
| `STRATA_Q4_OPT=0` | 97.07 % | 0.0203 |

For comparison, the model card for the `.strata` packs (36 prompts, 160 tokens each): Ultra 97.6 % / 0.0134, Balanced 96.8 % / 0.0266, Compact 89.3 % / 0.2131. The model card and the commit both use 36 probes against BF16; that it is the same probe set I infer from the description of `engine/tests/qwen4/q4_drift.py`, it is not stated in either place. Unsloth's own evaluation of the same file, as quoted by Travellerr0x, gives 91.83 % top-1 agreement and a mean KLD of 0.0532 with a different method ([source](https://github.com/Travellerr0x/qwen4-35b-8gb-vram); Unsloth's model card lists no per-quant values, checked 7 Dec 2026), so these values depend on the probe set and are not directly comparable.

These values were measured with all experts on the GPU. On my machine only 19 % of the experts fit in VRAM, and the CPU computes a routed expert whenever it is not in the cache (cache hit rate 81–89 % in the A/B runs, see the config section), so the numbers here could differ; I have not checked. `q4_drift.py` needs a golden reference file that is not part of the repository, so I could not run it on this machine.

## Daily use

Source: the engine log of my own production service on 5 Dec 2026, one summary line per engine run ("prompt N tokens = R reused + … read, G generated in … ms, drafts accepted A of D"). Main window 12:11–14:33 (one engine start, 106 requests, mostly a coding agent and a chat agent); the whole day (135 requests) gives the same picture. 8 requests ran as two engine runs each, so the raw data has 114 lines for these 106 requests. I merged each pair for the per-request values below. In a pair, the second run's prompt is longer than the first run's prompt by exactly the first run's output plus 18 tokens. Why the engine splits these requests is not checked.

| 12:11–14:33, 106 requests | |
|---|---|
| Prompt per request (mean) | 36,772 tokens |
| Prompt reused, token-weighted (Σ reused / Σ prompt tokens) | **95.5 %** |
| Prompt reused, mean per request | 83.5 % |
| Generated per request (mean) | 2,390 tokens |
| Decode, token-weighted (Σ generated / Σ generation time) | **100.7 tok/s** |
| Decode, median per request (requests with ≥ 50 tokens, n = 85) | 77.3 tok/s (range 61.7–133.6) |
| Prefill on the newly read part (token-weighted) | 1,352 tok/s |

"Reused" = prompt tokens the engine took from the KV state it already held (live session or parked conversation) instead of reading them again. The token-weighted values are dominated by the long requests, since long agent prompts are almost entirely reused and long answers that repeat context decode fast. A typical single request is slower (median 77.3 tok/s), and short or new conversations reuse less (83.5 % on average per request). Prefill here is lower than in the benchmarks because most newly read parts are short (median 264 tokens; reads under 1,024 tokens ran at 537 tok/s, reads of 4,096 tokens or more at 1,695 tok/s).

Token-weighted decode (100.7 tok/s) is above every single benchmark run on v0.2.26 (at most 83 tok/s) because of prompt lookup. `--spec 2` in the config sets the base size of the speculative windows; with no MTP layer loaded, the drafts come from the engine's suffix drafter, which is on by default and guesses the next tokens from an earlier repeat in the context. The engine derives the lookup windows from `--spec` and prints them at start, "--lookup-max-t 12: MTP windows up to 2 tokens, window sizes 1,2,3,4,12" ([`generate.cpp` L1386–L1387](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/src/program/generate.cpp#L1386-L1387), [L5250–L5256](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/src/program/generate.cpp#L5250-L5256), [L5305–L5307](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/src/program/generate.cpp#L5305-L5307); with `--spec` below 2 there is no prompt lookup). In daily use (main window) 79 % of these drafts were accepted, 0.60 accepted drafts per generated token; in the 124 benchmark answers of the raw data 48 %, 0.06 per token. Across the requests, accepted drafts per token and decode speed correlate at 0.97. Requests with ≥ 0.5 accepted drafts per token ran at a median 116 tok/s (n = 31), those under 0.2 at 66 tok/s (n = 23). So the gain comes from long answers that repeat text already in the context; what kind of text that was (code, file edits, tool calls) is not checked.

<details><summary>Requests that hit 8,192 generated tokens</summary>

11 requests ended at 8,192 generated tokens, and the server log gives the length limit as the finish reason for all eleven. The limit comes from my coding agent Pi, whose model config sets `maxTokens` to 8,192. Its session files show that each of these answers was a `write` tool call, a long file write cut off at the limit. None of them looks like a loop. No 8-word sequence occurs more than three times, and zlib compresses them only to 25–33 % of their size, as with ordinary text. For an agent that writes large files, this limit is too low. Ten of them had a high draft acceptance (0.61–0.82 accepted drafts per token, one had 0.29), and the peak of 133.6 tok/s is one of them. Without these 11 requests the token-weighted decode of the main window is 96.2 tok/s instead of 100.7. I raised the limit to 32,768 afterwards, and two test answers of 8,323 and 8,713 tokens ended normally.

</details>

## Soak tests

| | Duration | Requests | Exceptions | Correct | RSS (all processes) | VRAM | GPU temp |
|---|---|---|---|---|---|---|---|
| PR build | 3 h | 1,706 | 0 | agent `low` 391/393, agent off 374/406, tools 446/447, pictures 291/297, long-context 163/163 | 23.3 → 24.5 GiB (max 25.1) | 7,003 MiB flat | max 81 °C |
| v0.2.26 | 1 h | 521 | 0 | agent `low` 118/121, agent off 118/123, tools 131/133, pictures 83/87, long-context 57/57 | 23.3 → 24.2 GiB (max 24.6) | 6,993–7,003 MiB | max 82 °C |

Mixed load of agent tasks, tool calls, pictures, and long-context needle prompts of ~33K and ~96K tokens. No restart and no speed loss between the first and the last third (median prefill / decode on the long prompts, first → last third of these requests in order):

| | ~33K prompts | ~96K prompts |
|---|---|---|
| PR build, 3 h | 2,152 → 2,138 / 66.8 → 67.0 | 2,010 → 2,012 / 63.8 → 62.4 |
| v0.2.26, 1 h | 1,947 → 1,943 / 69.0 → 69.7 | 1,832 → 1,835 / 66.6 → 67.7 |

<details><summary>Failures in the soaks</summary>

- Agent (`low`): all in one of my own test cases, which has a bug. The task names the wrong weekday for a date, the model asks back, and the test counts that as wrong.
- Agent with reasoning off: 32 and 5 failures, 23 and 4 of them in one task (`task_h`). The soak does not store the answers, so the cause is not known. The soak ran the agent tasks with both settings; I run agents on `low`.
- Tools: all failures were with reasoning off (PR build 1, no call; v0.2.26 2, one missing call and one wrong call). None with `low`.
- Pictures: 6 and 4 failures, all on the screenshot and the invoice, none on the colour test. The soak checks for keywords and does not store the answers, so the cause is not known; replaying the failing kind after the PR-build soak gave 16/16.

</details>

RSS grows slowly; cause not checked. `MemAvailable` never went below 35,116 MiB (~34 GiB) on the 64 GB machine. RSS values are in GiB (1,024 MiB).

## v0.2.26: `STRATA_Q4_OPT` on 8 GB, and MTP

<details><summary>First A/B (4 Dec, one session, different prompt per run)</summary>

Same files, same config, one session (4 Dec, 21:10–21:50). Short decode is the median of 3 runs, 8K of 2, 32K a single run, with a different prompt per run; read decode differences of a few tok/s as noise (see the spread below).

| Variant | Decode short | 8K prefill / decode | 32K prefill / decode | Agent 27 (`low`) | Tools 20 | Pictures 3 |
|---|---|---|---|---|---|---|
| PR build (`ac85058`) | 64.1 | 2,028 / 66.5 | 2,142 / 69.8 | 27/27, 157 s | 20/20 | 3/3 |
| v0.2.26 (`Q4_OPT` on) | 67.5 | 1,871 / 71.3 | 1,939 / 76.6 | 27/27, 165 s | 20/20 | 3/3 |
| v0.2.26, `STRATA_Q4_OPT=0` | 65.4 | 2,010 / 68.8 | 2,136 / 73.9 | 25/27*, 175 s | 20/20 | 3/3 |
| v0.2.26 + MTP (`--mtp`, spec 2) | 77.8 | 1,449 / 76.1 | 1,546 / 77.4 | 25/27*, 190 s | 20/20 | 3/3 |

\* the known test-case bug.

</details>

### `Q4_OPT` repeated (5 Dec, 20:24–20:32)

Same binary (v0.2.26), same config, on AC power, same power profile. 10 blocks alternating on / off (`STRATA_Q4_OPT=0`), each block a fresh start, one warm-up run (discarded), then 8K, 32K and a short decode run. Same prompt and seed in every block, so the answers are identical and only the machine varies. Median (min–max) of 5 blocks per variant:

| | `Q4_OPT` on | `STRATA_Q4_OPT=0` | difference |
|---|---|---|---|
| 8K prefill | 1,880 (1,877–1,888) | 2,023 (2,020–2,028) | −7.1 % |
| 8K decode (~40 tokens) | 77.1 (76.0–77.7) | 73.8 (71.6–74.3) | +4.5 % |
| 8K time to first token | 3.6 s | 3.4 s | +0.2 s |
| 32K prefill | 1,937 (1,936–1,946) | 2,133 (2,133–2,143) | −9.2 % |
| 32K decode (~40 tokens) | 77.5 (77.0–78.1) | 74.2 (73.4–74.4) | +4.4 % |
| 32K time to first token | 13.9 s | 12.6 s | +1.3 s |
| short decode (152–199 tokens) | 66.6 (66.1–67.6) | 64.0 (63.9–64.6) | +4.1 % |

The ranges do not overlap anywhere. GPU clock stayed at 2,520–2,535 MHz, max 75 °C, so no thermal throttling; expert-cache hits were the same for both (81–89 %). All 30 answers correct. Raw data has one JSON line per run.

So on this 8 GB card `Q4_OPT` trades about **7–9 % prefill for about 4 % decode**. The [merge commit](https://github.com/Niko1221/Strata/commit/06a72f392aa38e54e90fbfab4d5fec62d21b30b5) reports prefill 4K 2,376 → 3,036 (+28 %) and decode 165 → 178–181 on an RTX 3090 **with all 10,240 experts resident**; here only 19 % fit, which may be why prefill loses instead (not checked). `Q4_OPT` has one run-time switch for all its paths; there is no separate switch for prefill or decode ([`q4_opt.hpp` L12–L19](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/include/strata/core/q4_opt.hpp#L12-L19)).

<details><summary>Run-to-run spread</summary>

From these blocks, with an identical prompt and answer, decode varies by at most 2.7 tok/s between fresh starts (±1–2 %) and prefill by at most 11 tok/s (±0.3 %). With a different prompt per run and ~40-token answers (all earlier tables), single decode runs varied much more (59.8–72.6 tok/s for one config), because the answer and the draft acceptance change.

</details>

I keep the default (on). Rough break-even from the medians above: with `Q4_OPT` each newly read prompt token costs ~0.04 ms (8K) to ~0.05 ms (32K) more, and each generated token saves ~0.58 ms. So "on" wins once the answer is longer than about 1/15 (8K) to 1/12 (32K) of the newly read part of the prompt. That is the usual case when an agent session continues, since in daily use 95.5 % of the prompt tokens were reused and only the new tool results and messages are read (see "Daily use"). "Off" wins for fresh long prompts with short answers (up to 1.3 s at 32K).

### MTP and reasoning levels on v0.2.26

- **MTP on 8 GB.** The draft layer takes 1,957 MiB VRAM, shrinks the expert cache from 1,941 to 730 slots and halves the prefill block (to 2,048). On v0.2.26, decode is +15 % on short prompts (77.8 vs. 67.5, median of 3 runs); at 8K (+7 %) and 32K (+1 %) the difference is within the spread of those single ~40-token runs. Prefill −23 % at 8K and −20 % at 32K; agent suite 190 vs. 165 s. An earlier MTP run on the PR build looked the same (prefill −25 % at 32K and −24 % at 96K, agent suite 206 vs. 164 s). I leave MTP off on 8 GB.
- The Qwen4 reasoning levels are right in v0.2.26 (`off`/`low`/`high`/`xhigh`, `medium` handled). On the PR build the Qwen3.8 mapping applied (`high` → `xhigh`, `medium` → HTTP 400).

## RAM: why I say 48–64 GB (64 measured, 48 estimated)

- Engine + server + picture reader: **23.3–25.3 GiB RSS** on a freshly started service, also with a full 128K prompt (25.1 GiB max in the soaks); ~33.5 GiB without `--ple-io direct`.
- The conversation cache (parked conversations, what makes long agent sessions fast) lives in the engine's RAM and counts toward its RSS once filled. Serve sizes it from the free RAM at start, here 13,312–14,080 MiB depending on the start. Full, that would be up to ~38–39 GiB RSS on this machine; I have not seen that.
- On top of that the OS keeps the trunk and PLE files in the page cache, which helps prefill after restarts.
- The experts that are not on the card are computed by the CPU (pool workers), so memory bandwidth probably matters as well as capacity (expected, not measured). This machine has dual-channel DDR4-3200, 51.2 GB/s in theory. Single-channel or slower RAM may give lower decode and prefill; DDR5 is probably faster (not measured).
- `MemAvailable` never went below ~34 GiB in either soak, so at most about 28 GiB was actually in use on the 64 GB machine.
- I only measured on 64 GB. 48 GB is an estimate from these numbers (conversation cache ~7 GiB there). 32 GB was not tested, and I would not recommend it. With ~25 GiB RSS plus OS and desktop it looks too tight, and the conversation cache would be off (details below).

<details><summary>How the conversation cache is sized, and what 48 GB and 32 GB would give</summary>

- Serve's rule ([`terminal/strata_control/conversation_cache_size.py` L33–L43](https://github.com/Niko1221/Strata/blob/v0.2.26/terminal/strata_control/conversation_cache_size.py#L33-L43)): 40 % of the free RAM after the model (minus 4 GiB slack and the 2,560 MiB floor), at most 25 % of the PC's RAM. Serve only passes a budget when this gives more than 8 GiB; otherwise the engine sizes the cache itself ([`engine/include/strata/core/conversation_memory.hpp` L129–L138](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/include/strata/core/conversation_memory.hpp#L129-L138)): 40 % of the RAM available after loading, minus the 2,560 MiB floor, at most 8 GiB, off below 1 GiB.
- Computed, not measured (assuming ~4.5 GiB used by the OS before start and ~22 GiB by the engine after loading, as here):
  - 48 GB: serve's rule gives ~7 GiB (below 8 GiB, so not passed); the engine picks **~7 GiB**.
  - 32 GB: about 4.5 GiB available after loading, which is under 1 GiB after the formula, so the conversation cache is off.
- With the cache off, the conversation that is currently active still continues without re-reading. A request that starts with exactly the tokens the session holds reuses them ([`generate.cpp` L14290–L14296](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/src/program/generate.cpp#L14290-L14296)). What is lost is parking, so every switch to another conversation (a second client, a new chat, a sub-task of an agent, going back to an earlier chat) reads that whole prompt again. Strata's own note on this (#3493, [`generate.cpp` L14328–L14330](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/src/program/generate.cpp#L14328-L14330)) says that an agent harness alternating a long main conversation with shorter ones re-read every prompt with the cache off ("Reused 0 on 12 of 12").

</details>

## `.strata` pack "Balanced" on 8 GB

Tested with `strata-q4-lite` (v0.2.26, own sm_89 build), `Qwen4-35B-A3B-Balanced.strata` + `PLE-Q4.gguf`, `--max-ctx 131072 --kv int8`, same server. The current README maps Balanced to a 24 GiB card, so being slow on 8 GB is expected; I tested it to see how far off it is. This was the engine built from v0.2.26 (`strata-q4-lite` 0.1.74), before the Qwen4 engine updates on the 0.2.28 release (0.1.75.1 and later); according to the 0.1.75.1 release notes it reads long prompts 1.5 to 4 times faster, with the biggest gains on cards that cannot hold the whole model. Not retested here yet.

| | Prefill | Decode | Time to first token | Runs with all 3 markers |
|---|---|---|---|---|
| short (85–193 tokens) | 62–122 tok/s | 15.7–18.3 tok/s | 0.5–1.6 s | – |
| 8K (6,764) | 130 tok/s | 16 tok/s | 52 s | 2/2 |
| 32K (26,858) | 133 tok/s | 15.7 tok/s | 202 s | 1/1 |

Against the v0.2.26 GGUF path on the same card (8K 1,871–1,880 / 71–77, 32K 1,937–1,939 / 77), **prefill is ~14–15× and decode ~4.5–5× slower.** The engine put 1,648 experts (16 %) in VRAM and 8,592 in pinned host memory, GPU at 100 %. The two paths handle the experts that are not on the card differently. The GGUF path computes them on the CPU, the `.strata` path reads them from host memory over PCIe (source details below). Answers were correct but too slow for agent work, so I stopped before the agent suite and the MTP variant. On 8 GB I stay with the GGUF path.

<details><summary>Source details and setup notes</summary>

- GGUF path (`strata`): pool workers compute the non-resident experts on the CPU (log: "6 expert-pool workers", "CPU expert kernels: AVX-2"); in decode only 0.1–0.6 % of the routed experts went over PCIe in my runs.
- `.strata` path (`strata-q4-lite`): [`engine/src/q4lite/q4_tier.hpp` L1–L5](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/src/q4lite/q4_tier.hpp#L1-L5) says the slab pointers point "into the VRAM pool or into pinned host memory that the kernels read in place over PCIe". The CPU expert code is described as a "CPU reference" ([`q4_moe_cpu.hpp` L1](https://github.com/Niko1221/Strata/blob/v0.2.26/engine/src/q4lite/q4_moe_cpu.hpp#L1)); I found no call to it from the engine's main or kernel files.
- The header calls this tiering "the 12 GB fit" without naming a pack. My reading is that it means Compact on 10–12 GB cards. [`qwen4_fit.py` L128–L129](https://github.com/Niko1221/Strata/blob/v0.2.26/terminal/strata_control/qwen4_fit.py#L128-L129) says Compact fully resident needs 12.9 GiB and fails on a 10–12 GB card, and the model card says Compact is made "to fit fully on a 12 GB card". The same file notes that with the newer tiering "a 3060 runs Compact down to 6.5 GB of video memory, Balanced on 12 GB with experts on the drive" ([L133](https://github.com/Niko1221/Strata/blob/v0.2.26/terminal/strata_control/qwen4_fit.py#L133)); speeds are not given there.
- The link reads 12.4 GB/s host→device (measured by the GGUF engine's own PCIe probe at start; the `.strata` engine does not print one).
- The tokenizer folder from the download has to be converted first (`strata_tokenizer.extract_hf`, pre `qwen35`, as setup does), otherwise serve says "tokenizer is missing".

</details>

## Other 8 GB reports

Two other reports on Qwen4-35B-A3B with 8 GB VRAM, as stated there; I have not reproduced them.

- [Travellerr0x/qwen4-35b-8gb-vram](https://github.com/Travellerr0x/qwen4-35b-8gb-vram) uses llama.cpp b12977 with DFlash2 drafts on Windows 11, an RTX 5060 Ti 8 GB, an i7-12700F and 32 GB DDR5 running at 4800 MT/s, with Unsloth UD-IQ4_XS and q4_0 KV in the 128K profile. Short prompts decode at 76.5 tok/s on average in the 32K profile and 68.9 tok/s in the 128K profile. At 116,981 prompt tokens the report gives 220 tok/s prefill (531 s) and 40.6 tok/s decode, with 4–5 GB of system RAM free. The DFlash2 output is not bit-identical to decoding without drafts, and task quality is 10/12, the same as the f16 baseline.
- [8GB Lab on dev.to](https://dev.to/8gblab/qwen4-35b-a3b-hits-5122-toks-on-8gb-vram-the-official-strata-release-beat-the-pr-trial-49ed) uses Strata v0.2.27 with `strata-q4-lite` 0.1.74 on an RTX 3070 Ti 8 GB, an i7-12700 and 32 GB RAM, with UD-Q4_K_M. Decode is 51.22 tok/s on average, prefill ~770 tok/s. There, UD-IQ4_XS on Strata fell into a repeating loop on one task, while the same file worked on llama.cpp.

Because of the loop report I ran the task from the article on my setup: how many integers from 1 to 200 are divisible by none of 3, 5 or 7 (answer 92). In 12 runs (English and German prompt, reasoning `low` and off, 3 each, default sampling, `max_tokens` 4096) every answer reached 92 and ended normally, the longest after 929 tokens, and no 8-word sequence occurred more than three times ([raw data](rawdata/loop-92.jsonl)). The article does not say clearly on which build the loop occurred, nor its exact prompt and sampling, and my setup differs (Strata v0.2.26, GGUF path), so this does not rule out the loop seen there. I also checked my own logs. My lab server log records the finish reason of each answer. Of 5,713 answers, 254 ended at a token limit, and all of these limits were set on purpose: 252 one-token probes, the picture test with `max_tokens` 300 and one request capped at 128 tokens. Of the 221 non-empty answer texts stored from the benchmark runs, only one contains a 4-word sequence twice, and none more often (the raw data does not include them, since answers were removed). The soaks keep no answer texts; no soak request took longer than 53 s. In daily use, the 11 requests that ended at 8,192 generated tokens were file writes by my coding agent cut off by its own limit, not loops (see "Daily use").

## Not tested yet

- `.strata` Compact (11.5 GB) and Ultra (28.1 GB). Compact is the pack setup would pick for this card (see "Scope"). I skipped it because its model-card agreement with BF16 (89.3 %) is well below the 97.05 % the maintainer reports for UD-IQ4_XS, measured on an RTX 3090 with all experts on the GPU; on my card about 80 % of expert calls are served from the GPU cache and the CPU computes the rest (see "Quality"). Its speed on 8 GB is not measured.
- `q4_drift.py` on my machine (needs a golden reference file that is not part of the repository, see "Quality").
- The Loop add-on (two passes per token; slower by design).
- More than one parallel slot (concurrent requests need extra VRAM and RAM for their context).
- Newer Strata releases beyond package 0.1.76, e.g. 0.1.77 with DFlash2. Its drafter takes extra VRAM, so the VRAM reserve would have to be measured again.

## Open questions

1. Can `strata-q4-lite` compute non-resident experts on the CPU, the way the GGUF path's pool workers do?
2. Is Compact the intended pack for 8–12 GB cards, and how fast is it there?
3. Is the prefill loss with `Q4_OPT` expected when most experts are not resident, and would separate switches for its prefill and decode paths be useful?
4. How far do the quality values from the RTX 3090 carry over when part of the experts is computed on the CPU?

## Raw data

Anonymized JSONL (and one CSV) behind the tables: [rawdata/](rawdata/), with a description of all files and fields in [rawdata/README.md](rawdata/README.md).

## License and how this was made

Copyright (c) 2026 desku24. The text and the data in this repository (README.md and everything under rawdata/) are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0); the full legal code is in [LICENSE](LICENSE).

I worked out the setup and this report with Claude and Claude Code. I ran the tests myself, and I use the setup every day.

Thanks to the maintainer and to the contributors of PR #7774 and the `qwen4-opt` port. Happy to run more measurements on this hardware if useful.
