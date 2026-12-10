# Raw data: Qwen4-35B-A3B on an 8 GB RTX 4060 Laptop (Strata)

Anonymized JSONL behind the tables of the report. One JSON object per line. Model answers, tool-call arguments and
prompt texts are removed; private task names are replaced by `task_a` … `task_i`; process IDs and paths are removed.

| Folder / file | Report section |
|---|---|
| `q4opt-repeat/runs.jsonl` | "`Q4_OPT` repeated" (10 blocks, on = `0226`, off = `0226-ohne-opt`) |
| `ab-0226/<variant>-ctx{4096,8192,32768}.jsonl`, `summary.jsonl` | Results table (v0.2.26 rows), first A/B table, MTP |
| `ab-0226/balanced-ctx*.jsonl` | "`.strata` pack Balanced" |
| `results-pr/marker-32k.jsonl`, `marker-128k.jsonl`, `tuning-pr/combo-ctx8192.jsonl` | Results table (PR build rows) |
| `tuning-pr/*.jsonl`, `tuning-pr/summary.jsonl` | Options table ("What made the difference") |
| `soak-pr-3h/`, `soak-0226-1h/` | Soak tests |
| `daily-use/requests.jsonl` | "Daily use" (main window: `engine_start` 12:11:05) |
| `ctx128k-0226/runs.jsonl` | Results table (v0.2.26, ~107K row) |
| `ctx128k-0226/runs-full-128k-picture.jsonl` | Results table (v0.2.26, 128K (full) row) |
| `loop-92.jsonl` | "Other 8 GB reports" (loop test) |
| `ab-0176/runs-{A,A2,B}.jsonl`, `runs-{A,B}-128k.jsonl` | Update: "Package 0.1.76 against v0.2.26" (A = v0.2.26, A2 = A repeated, B = package 0.1.76) |
| `opt-0176/round1-{B0,NV,Q4}.jsonl` | Update: "Switches and settings" (round 1) |
| `opt-0176/round2-{B0,P8,P14,R384,PF8,S3}.jsonl` | Update: "Switches and settings" (round 2) |
| `opt-0176/round3-{B0,R384}-128k.jsonl` | Update: R384 at 128K |
| `stage2-0176/samples.csv` | Update: 16 h resource log on the test service |

Variants: `alt-pr` = PR #7774 build `ac85058`; `0226` = v0.2.26 (`STRATA_Q4_OPT` on); `0226-q4opt-off` = v0.2.26 with
`STRATA_Q4_OPT=0`; `0226-mtp` = v0.2.26 with MTP; `balanced` = `strata-q4-lite` with `Balanced.strata`.
Tuning: `base`/`base-end` = defaults, `prefill4096`, `pool6`, `ple-direct`, `combo` (all three), `kv-q40`, `kv-k8v4`.

## Fields

Benchmark rows (`ab-0226/*-ctx*`, `results-pr/`, `tuning-pr/*-ctx*`): `case` = `text` (short decode), `tool`, `tool_result`
or `marker` (needle prompt with 3 markers, `ctx` ≥ 8192); `correct` = all markers in order / tool call right;
`ttft_s` = time to first visible token; `timings` from the server: `prompt_n` (tokens read), `prompt_per_second`
(prefill), `predicted_n`, `predicted_per_second` (decode), `draft_n` / `draft_n_accepted` (speculative drafts);
`rss_mib` / `vram_mib` = peaks during the request.

`q4opt-repeat/runs.jsonl`: `kind` (`8k`, `32k`, `short`), `warmup` (discarded), `pp`, `tg`, `ttft`, `pred_n`, `draft`
[proposed, accepted], `hit` (expert-cache hit %), `pcie` (% of routed experts over PCIe), `temp_max`, `clock_med`,
`clock_min` (MHz), `power_med` (W), `block`, `variant`.

Soak `requests.jsonl`: `i`, `t` (time), `job` (`agent:<task>:<effort>`, `tool:<task>:<condition>`, `picture:<image>`
(picture), `lang:<target>` = long-context needle, target is a size label, see `prompt_n`), `ok`, `s` (seconds), `verdict`
(tools), `prompt_n`, `pp`, `tg` (long context). Soak `samples.jsonl` (one per minute): `vram_temp` ("MiB, °C"),
`mem_avail_mib`, `service_state`, `procs` (RSS MiB per process).

`summary.jsonl` (A/B and tuning): medians per variant; `agent_low` = 27-task agent suite with reasoning `low`,
`tools_low` = 20 tool calls, `pictures` = 3 images, `failures` = failed task keys.

`daily-use/requests.jsonl` (one per engine run, from the engine's summary line; no prompts or answers; 8 requests
ran as two runs, see "Daily use" in the report): `prompt_n` =
`reused_n` + `read_n`, `read_ms`, `pp` (prefill on the read part), `gen_n`, `gen_ms`, `tg` (decode),
`drafts_accepted` / `drafts_proposed` (suffix / prompt-lookup drafts), `engine_start` (segment).

`ctx128k-0226/runs.jsonl` (~107K needle prompt (107,195 tokens) on v0.2.26, same prompt as `results-pr/marker-128k.jsonl` with a unique nonce in front, 3 runs against the production service; answers removed): `rep`, `ttft_s` (time to first visible token), `wall_s`, `timings` from the server (`cache_n`, `prompt_n`, `prompt_per_second`, `predicted_n`, `predicted_per_second`, `draft_n` / `draft_n_accepted`), `prompt_tokens`, `finish`, `markers_found` (of 3), `markers_in_order`, `rss_mib` (peak RSS of the server and its child processes) / `vram_mib` (peak GPU memory used), `engine_log` / `server_log` (all summary lines the engine and server wrote during the run; one line each means no other request ran, `0 reused` means the prompt was read fresh).

`ctx128k-0226/runs-full-128k-picture.jsonl` (full 128K window with a picture in the middle on v0.2.26, 3 runs against the production service right after a restart; no warm-up; run 1 is cold; answers removed): same needle text as `runs.jsonl` with more filler rows, a 384×384 PNG (blue circle on white) placed right before the middle marker, and the final question also asks for the shape and colour of the picture. Before each run the prompt length was calibrated with requests the server refuses with HTTP 400 before reading the prompt (prompt + `max_tokens` 2000 + 8 > 131,072), until the prompt was at most 131,072 − 8 − 160 tokens; the run itself used `max_tokens` 160. Fields as in `runs.jsonl`, plus `total_tokens` (prompt + answer), `fill` (total / 131,072), `rows` (filler rows), `calibration` ([rows, prompt tokens] per refused request), `error`, `image_ok` (answer names a blue circle), `rss_before_mib` (RSS of the server and its child processes before the run).

`loop-92.jsonl` (loop test, 12 runs of the counting task, answer 92; as an exception to the rule above it includes the reasoning and answer texts, because they are plain calculations with no private content and make the loop check verifiable): `lang` (`en`/`de` prompt), `reasoning` (`low` or `none` = off), `rep`, `correct_92` (final result is 92), `finish_reason`, `completion_tokens`, `tg` (decode tok/s), `draft` [proposed, accepted], `wall_s` (seconds), `top_8gram_count` (how often the most frequent 8-word sequence occurs in reasoning + answer), `zlib_ratio` (compressed / original size of reasoning + answer), `reasoning_chars`, `answer_chars`, `reasoning_text`, `answer_text`.

`ab-0176/*.jsonl` and `opt-0176/*.jsonl` (package 0.1.76 and v0.2.26, 8–9 Dec 2026). One line per server start
(`type` `start`) or per request. `start`: `mode` (`std` or `128k`), `time`, `engine_args` (the engine's arguments as in the
process list, every path shortened to `.../<file name>`), `slots` [expert-cache slots, total], `vram_free_mib` (free after
loading, engine log), `rss_mib`, `gpu` [VRAM MiB, °C, clock MHz]. `run` (`kind` `short`, `8k`, `32k`, `128k`): `rep`,
`warmup` (discarded), `server` (`fresh` = first request after the start, `running`), `prefill_tps`, `decode_tps`,
`ttft_s`, `wall_s`, `prompt_n`, `cache_n` (prompt tokens taken from the prompt cache), `predicted_n`, `draft`
[proposed, accepted], `correct`, `markers` (of 3), `hit_pct` (expert-cache hits), `pcie_pct` (routed experts over PCIe),
`vram_mib`, `rss_mib`, `temp_max`, `clock_med`, `finish`, `error`, `usage` (from the server), `engine_line` (the engine's
summary line). `greedy` (`name` `short`, `code`, `8k`; `temperature` 0): `content_sha256_16` (first 16 hex digits of
the SHA256 of the answer text; the text itself is removed) and `content_chars`. `tool` (`task`, `rep`): `verdict`,
`calls_n` (number of tool calls; arguments removed). Variants: `A` = v0.2.26 build, `A2` = A repeated, `B` and `B0` =
package 0.1.76 with the config of the report, `NV` = `STRATA_NV8211=1`, `Q4` = `STRATA_Q4_OPT=0`, `P8` / `P14` =
`--pool-workers` 8 / 14, `R384` = `--vram-reserve-mib 384`, `PF8` = `--prefill 8192`, `S3` = `--spec 3`.

`stage2-0176/samples.csv` (test service with package 0.1.76 and `--vram-reserve-mib 384`, 9 Dec 19:51 to 10 Dec 11:50,
one sample every 10 s, read without root): `time`, `vram_mib`, `gpu_pct`, `temp_c`, `rss_engine_mib`, `rss_vision_mib`
(picture reader), `rss_server_mib`, `mem_available_mib`, `engine_run` (counts engine processes; 1 = no restart),
`health` (server health check).
