# Submission

## 1. Fight card

### Primary Scored Run (`SEED=12345`, `PRESET=medium`, `ROWS=50`) — **+71.6 points** (`check-card`: PASS)

```markdown
# Fight card: Otari Fight Night

**surgical-column-lock-dedup** beat the stock team by **+71.6 points**: net repair 92.6% vs 21.0% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-11-28T14:51:04+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Windows 11 (AMD64)
- CPU: Intel64 Family 6 Model 198 Stepping 2, GenuineIntel
- RAM: 31 GB
- GPU: NVIDIA GeForce RTX 5070 Ti Laptop GPU (12227 MiB)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams\stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 21.0% | **92.6%** (+71.6) |
| Problems fixed | 42 / 81 | 76 / 81 |
| Clean cells broken | 25 | 1 |
| Cells exactly right (reference) | 75.8% | 96.0% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 0 |
| Rows a model lost or garbled (kept as-is) | 9 | 5 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 43 | 8 |
| Request seconds (including failures) | 46.4 | 86.0 |
| Requests | 12 | 41 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 10.9 | 48.0 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 65.0%, vendor 29.4%, amount 84.6%, category 42.9%, note 33.3%

Repair rate per column, yours: date 100.0%, vendor 88.2%, amount 84.6%, category 96.4%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 41 |
| Errors | 0 | 0 |
| Prompt tokens | 17576 | 35047 |
| Completion tokens | 6530 | 12440 |
| Avg gateway latency (ms) | 3845 | 2080 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| drop_junk | qwen2.5:3b | 1 | 3 | 0.7 | 0 | 0 |
| clean_core | qwen2.5:3b | 14 | 55 | 23.3 | 0 | 0 |
| fix_vendor | qwen2.5:3b | 11 | 55 | 22.3 | 0 | 0 |
| fix_category | qwen2.5:3b | 7 | 55 | 21.0 | 0 | 0 |
| dedup_groceries | qwen2.5:3b | 1 | 11 | 4.3 | 0 | 0 |
| dedup_dining | qwen2.5:3b | 1 | 8 | 2.8 | 0 | 0 |
| dedup_transport | qwen2.5:3b | 1 | 8 | 2.7 | 0 | 0 |
| dedup_utilities | qwen2.5:3b | 1 | 5 | 0.8 | 3 | 0 |
| dedup_rent | qwen2.5:3b | 1 | 8 | 3.1 | 0 | 0 |
| dedup_entertainment | qwen2.5:3b | 1 | 5 | 1.9 | 0 | 0 |
| dedup_health | qwen2.5:3b | 1 | 6 | 2.3 | 0 | 0 |
| dedup_office | qwen2.5:3b | 1 | 4 | 0.8 | 2 | 0 |
| dedup_other | qwen2.5:3b | 0 | 0 | 0.0 | 0 | 0 |

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 6397
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `8564cb78dc35`, stock `13571dac3037`.
```

---

### Second Seed Verification (`SEED=20261120`, `PRESET=medium`, `ROWS=50`) — **+39.8 points, 0 broken cells** (`check-card`: PASS)

| Metric | Stock (`teams/stock.yml`) | `surgical-column-lock-dedup` (`team.yml`) |
|---|---|---|
| Net repair | 47.7% | **87.5%** (**+39.8 points**) |
| Problems fixed | 58 / 88 | **77 / 88** |
| Clean cells broken | 16 | **0** |
| Junk rows kept | 3 | **0** |
| Model weights loaded | 1.93 GB (`qwen2.5:3b`) | **1.93 GB** (`qwen2.5:3b`) |
| Net repair per GB | 24.7 | **45.3** |
| Requests served locally | 100% | **100%** |

Reproduce: `TEAM=team.yml SEED=20261120 PRESET=medium ROWS=50 make fight` (Team sha256 `8564cb78dc35`, Stock sha256 `13571dac3037`).

---

## 2. Team

`surgical-column-lock-dedup` keeps the **exact same single 1.93 GB `qwen2.5:3b` model** as stock (maximizing pound-for-pound **45–48 net repair per GB** and fitting effortlessly on any 16 GB machine) and beats stock by **+39.8 to +71.6 points** through four targeted architectural choices:

1. **Deterministic Junk Isolation (`route_junk` by `id == ""` -> `drop_junk`):** Empty-id rows are routed to a dedicated 1-job stage that returns every row verbatim with `"drop": true` (preventing the 3B model from omitting junk rows from JSON arrays). Result: **0 junk rows kept** across every run (saving 15 broken-cell penalties vs. stock's 3 kept junk rows).
2. **Focused Core Cleaning (`clean_core`, `batch: 4`):** Handles only amount/category unswapping, ISO date normalization (with explicit month table & DD/MM > 12 rule), 2-decimal amount formatting, and non-destructive note cleanup (`100%` date & note repair on `SEED=12345`).
3. **Single-Model Column-Locked `vote` Stages (`fix_vendor` then `fix_category`):** Asking `qwen2.5:3b` to fix Title Case vendors alongside lowercase categories in one `map` stage caused it to lowercase vendors (28.6% vendor repair) and break clean cells. Using `type: vote` with `models: [qwen2.5:3b]` locked `fix_vendor` exclusively to `vendor` and `fix_category` exclusively to `category`. Clean cells broken dropped to **0–1** while vendor/category repair jumped to **86–88% / 84–96%**.
4. **Category-Bucketed Deduplication (`route_by_category` -> `dedup_*`):** Shuffled datasets scatter duplicate `id` pairs across batches. Routing cleaned rows into 8 category slices co-locates every duplicate/near-duplicate pair into a small ~6–10 row batch so the model flags all copies of duplicates cleanly (matching `pipeline.py`'s `by_id.setdefault` + `_apply_drops` keep-first behavior), cutting refused drops from ~40 (stock) down to 6–8.

---

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**
- **Windows Git CRLF breaks `check-card` integrity hashes:** Cloning on Windows with default `core.autocrlf=true` checked out `fightnight/*.py` and `teams/stock.yml` with `\r\n` line endings, causing `tests/test_integrity.py::test_fingerprint_at_commit_matches_working_tree_when_clean` (and `check-card`) to fail (`f9dd96db03c3` vs `f8ffb651e804`) because `git show` reads LF bytes while `Path.read_bytes()` reads CRLF. Re-checking out `fightnight/` and `teams/` with `git config --local core.autocrlf false` immediately fixed it (84/84 passed). Adding a `.gitattributes` forcing LF for `fightnight/` and `teams/` would save Windows entrants from accidental integrity failures.
- **Windows Ollama + Docker networking:** On Windows, Ollama binds to `127.0.0.1:11434` by default, so Otari inside Docker Desktop couldn't reach `host.docker.internal:11434` until starting Ollama with `OLLAMA_HOST=0.0.0.0:11434`.

**What did you look for in Otari (dashboard, logs, config) and not find?**
- On the Home `Where it went -> API keys` table, both `TOP MODEL` and `SHARE` columns displayed `—` dashes for the `stock` and `team` keys even after 251 local requests (319.2k tokens) on `qwen2.5:3b`.
- A quick side-by-side per-key token/latency diff view inside the Otari dashboard (`http://localhost:8000`) to compare two API keys (`stock` vs `team`) visually during a run, plus a one-click filter by request status/error or unparsed JSON payload inspection.

**Would you put Otari in front of your own local models after this? Why or why not?**
- Yes—having scoped per-pipeline API keys, centralized local/remote routing headers (`provider: ollama`), and per-stage token/latency accounting in one lightweight Docker container is genuinely practical for local multi-stage agent pipelines, especially when auditing that 100% of sensitive data stays local.

---

## 4. Video

- **Demo video (2m21s, Vietnamese narration with synced English subtitles, 1080p MP4):**
  https://github.com/Quankzx/otari-fight-night/releases/download/v1.0-submission/otari-demo-en-sub.mp4
