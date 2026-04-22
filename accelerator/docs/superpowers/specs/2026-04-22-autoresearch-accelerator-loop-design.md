# Autoresearch Accelerator Loop — Design

Date: 2026-04-22
Status: Approved (design phase, revised)

## Goal

Run inference of a custom "AdderGPT" transformer end-to-end on a Chipyard SoC that starts with a stock Gemmini accelerator and is incrementally specialized — via an autonomous Claude Code loop — into a transformer-specialized inference accelerator. The loop drives correctness first, then cycle-count minimization by moving hot software ops into Gemmini's Chisel datapath.

## Non-Goals

- FSA. Dropped from scope; prior risk unjustified given Gemmini's existing transformer support.
- FPGA or silicon deployment.
- Training a capable language model. AdderGPT does exactly `a + b = cd`, `a, b ∈ [0, 9]`.
- Using the Anthropic API. Loop runs the local `claude` CLI (subscription billing) via `claude -p`.
- Multi-platform support. macOS M-series + Docker only.

## System Components

### AdderGPT (written upfront, not loop-generated)

- Tiny int8-friendly transformer, PyTorch.
- Vocab: `0 1 2 3 4 5 6 7 8 9 + = <pad>` (13 tokens).
- Input: `a + b =` (4 tokens). Output: two digits.
- Architecture: 2 layers, 1 attention head, `d_model = 32`, `d_ff = 64`. Parameter count < 20k.
- Quantization-aware or post-training int8 quant, so the Gemmini datapath (typically int8 in/int32 acc) is the natural fit.
- Training: CPU, seconds, deterministic seed. All 100 `(a, b)` pairs enumerated; success = 100% accuracy on the full set before export.
- Export: weights to a C header (`adder_weights.h`) as int8 tensors plus per-tensor scales.

### Inference runtime

- Baremetal C targeting RISC-V (RV64GC).
- Every matmul issued through Gemmini RoCC (mvin / matmul / mvout, with accumulate).
- All non-GEMM ops (embedding lookup, residual add, layernorm, softmax, GELU, sampling) start in plain C. The loop migrates them to Gemmini hardware in Phase 2.
- Exit protocol: print `PASS N/10` or `FAIL`, print `CYCLES=<n>`, exit via `tohost`.

### SoC integration

- Chipyard config: Rocket core + Gemmini. No FSA.
- Gemmini included as a git submodule pinned to a specific commit SHA.
- Any Chisel or ISA extensions the loop adds live under `hardware/gemmini-ext/` as local overlay files, not edits inside the submodule — so Gemmini upstream stays clean.
- Extensions register new RoCC opcodes in a single shared header used by both hardware and software.

### Simulator

- Verilator build inside Docker.
- Primary image: `linux/amd64` under Rosetta on Apple Silicon. Chipyard's Verilator flow is well-tested on amd64.
- Fallback: native `linux/arm64` image if Rosetta perf is unacceptable; cost is rebuilding the RISC-V toolchain for ARM.
- Build artifacts cached in a named Docker volume.

### Loop driver

- Bash (`loop/run.sh`). No host Python dependency.
- Each iteration calls `claude -p --dangerously-skip-permissions --append-system-prompt "$(cat CLAUDE.md)"`.
- Iteration input: current phase prompt, last build log tail, last sim output, last verify diagnostic.
- Transcripts: `loop/state/iter-NNN/transcript.jsonl`.
- `git commit` on every passing iteration. Broken or regressing iters are `git reset --hard`'d back to the last-known-good commit before the next iter starts.

## Loop Phases

### Phase 1 — Correctness (bring-up)

- Goal: AdderGPT inference runs on Rocket + stock Gemmini; GEMMs on-accel, everything else in C.
- Exit criterion: `verify.sh` reports `PASS 10/10` on 10 random `(a, b)` pairs with a fixed seed.
- Max iterations: 20.
- Wallclock budget: 6 hours.
- Per-iteration gates (in order, any failure recycles the log into the next iter):
  1. `make -C hardware verilator` exits 0.
  2. `make -C software` exits 0.
  3. `sim/run.sh` exits 0 and stdout contains `PASS 10/10`.

### Phase 2 — Specialization

- Goal: incrementally move hot CPU-side ops into Gemmini Chisel, each move producing a cycle-count win with no correctness regression.
- Each iteration is expected to: profile the current run, pick a hot op (layernorm, softmax, GELU, residual add, embedding gather, sampling), extend Gemmini (Chisel + RoCC opcode + C helper), and re-run.
- Exit criteria (any):
  - Cycles ≤ 25% of Phase-1 baseline.
  - No improvement across 5 consecutive iterations (plateau).
  - Iteration cap: 40.
  - Wallclock budget: 12 hours.
- Regression guard: every Phase-2 iter must still satisfy Phase-1 gates. Fails Phase 1 → discard. Passes Phase 1 but cycle count did not drop → discard.
- Best-so-far cycle count tagged as `best-cycles-NNN` in git.

### Phase 3 — Tuning (optional, same loop, different prompt)

- Goal: squeeze additional cycles without adding new ops. Fused ops, scratchpad/mesh sizing, dataflow mode (OS vs WS), DMA prefetch tuning.
- Exit criteria: same shape as Phase 2 (ratio target, plateau, caps).
- Enabled only if Phase 2 ends early with budget left.

## Verification

- `sim/verify.sh` is the single source of truth for pass/fail.
- Correctness: greps `PASS 10/10` from sim stdout.
- Cycles: parses a trailing `CYCLES=<n>` line printed by the inference binary (read from the Rocket mcycle CSR around the inference region).
- Exit codes: `0` pass, `1` build fail, `2` sim crash, `3` wrong answer, `4` perf regression (Phase 2/3 only).

## File Layout

```
accelerator/
  CLAUDE.md                    # injected as system prompt each iter
  README.md
  docker/
    Dockerfile
    entrypoint.sh
  model/
    train.py
    export_weights.py
    adder_weights.h            # generated
  software/
    main.c
    gemmini_helpers.h          # seeded; loop extends as new ops appear
    Makefile
  hardware/
    chipyard-config.scala      # Rocket + Gemmini config entry point
    gemmini/                   # git submodule, pinned SHA, untouched
    gemmini-ext/               # loop-authored Chisel overlays + opcode headers
  sim/
    build.sh
    run.sh
    verify.sh
  loop/
    run.sh                     # autoresearch driver
    prompts/
      phase1_correctness.md
      phase2_specialize.md
      phase3_tune.md
    state/
      iter-NNN/
        transcript.jsonl
        build.log
        sim.log
        verify.log
        cycles.txt
  docs/
    superpowers/specs/2026-04-22-autoresearch-accelerator-loop-design.md
```

## Claude CLI Invocation

Per iteration:

```bash
claude -p \
  --dangerously-skip-permissions \
  --append-system-prompt "$(cat CLAUDE.md)" \
  --output-format stream-json \
  --verbose \
  "$(cat loop/prompts/${PHASE}.md)

Last iteration:
$(tail -n 200 loop/state/iter-$((N-1))/verify.log)

Current state:
$(git log -1 --oneline)" \
  > loop/state/iter-${N}/transcript.jsonl
```

- `--dangerously-skip-permissions`: required for non-interactive autonomy. Acceptable because the loop runs inside Docker; the only mounted writable path is the repo worktree.
- No `--resume`. Each iter starts fresh. Context = injected system prompt + phase prompt + last-iteration summary. Keeps context windows small and iterations independent.

## Risks and Mitigations

- **Chipyard on macOS.** Native is fragile. Mitigation: Docker `linux/amd64` under Rosetta, which is Chipyard's well-supported path. Native ARM only if Rosetta is too slow.
- **Sim wallclock.** Full inference in Verilator may take minutes. Mitigation: `verify.sh` always runs the full 10-case battery; iteration and wallclock budgets are tuned around this cost.
- **Loop divergence.** Claude may edit files in ways that brick the workspace. Mitigation: each iter runs on a clean branch from last-known-good; failed attempts `git reset --hard`'d before the next iter.
- **Phase-2 regressions masked by flaky sim.** Mitigation: cycle counts are compared only when Phase-1 PASS is clean; `verify.sh` exit code 3 (wrong answer) always outranks exit code 4 (perf regression).
- **Subscription rate limits.** `claude -p` still counts against subscription quotas. Mitigation: configurable inter-iter sleep; surface rate-limit errors in transcript and back off.

## Out of Scope for This Spec

- FSA integration.
- Multi-head attention beyond 1 head.
- KV-cache hardware.
- Any language feature beyond single-digit addition.
- Firesim / FPGA / silicon targets.
