# Autoresearch Accelerator Loop — Design

Date: 2026-04-22
Status: Approved (design phase)

## Goal

Combine the Gemmini accelerator (GEMM) and FSA accelerator (attention/softmax) on a single Chipyard SoC, and run inference of a custom "AdderGPT" transformer end-to-end in simulation on macOS (Apple Silicon). An autonomous Claude Code loop drives the integration until correctness is achieved, then continues looping to optimize cycle count.

## Non-Goals

- FPGA or silicon deployment.
- Training a capable language model. AdderGPT solves exactly one task: `a + b = cd`, where `a, b ∈ [0, 9]`.
- Using the Anthropic API. The loop must use the local `claude` CLI (subscription billing) via `claude -p`.
- Multi-platform support. macOS M-series + Docker only.

## System Components

### AdderGPT (written upfront, not loop-generated)

- Tiny transformer, PyTorch.
- Vocab: `0 1 2 3 4 5 6 7 8 9 + = <pad>` (13 tokens).
- Input format: `a + b =` (4 tokens).
- Output format: two digits representing the 2-digit sum (with leading zero when needed).
- Architecture target: 2 layers, 1 attention head, `d_model = 32`, `d_ff = 64`. Parameter count goal: < 20k.
- Training: CPU, seconds, deterministic seed. All 100 input pairs enumerated (no held-out split; task is closed-form and training-to-100%-accuracy is the success criterion).
- Export: weights flattened to a C header (`adder_weights.h`) with `int8` or `fp16` quantized tensors sized to match the Gemmini/FSA datapath.

### Inference runtime

- Baremetal C targeting RISC-V (RV64GC).
- Uses Gemmini RoCC instructions for all matrix multiplies: Q/K/V projections, output projection, FFN up/down.
- Uses FSA for the attention block: softmax(QKᵀ/√d) · V.
- Tokenizer + greedy decode + digit lookup implemented in plain C.
- Exit protocol: print `PASS N/10` or `FAIL`, write cycle count to a mmio-readable location, then `tohost` exit 0.

### SoC integration

- Chipyard config combining Rocket core + Gemmini (Chisel) + FSA (SystemVerilog).
- FSA attached as an additional RoCC coprocessor (or memory-mapped block — loop decides based on FSA repo conventions).
- Memory map and opcode IDs committed to a single header shared by hardware and software.
- Gemmini and FSA are included as git submodules pinned to specific commit SHAs (the loop never implicitly pulls upstream changes; version bumps are an explicit, separate task).

### Simulator

- Verilator build inside Docker.
- Primary: `linux/arm64` image, native ARM Verilator.
- Fallback: `linux/amd64` via Rosetta if any RISC-V toolchain component lacks ARM support.
- Verilator binary lives inside the container; build artifacts cached in a named volume.

### Loop driver

- Bash script (`loop/run.sh`). No Python dependency on the host.
- Invokes `claude -p --dangerously-skip-permissions --append-system-prompt "$(cat CLAUDE.md)"` per iteration.
- Each iteration receives: current phase prompt, last build log tail, last sim output, last verify diagnostic.
- Transcripts saved as JSONL to `loop/state/iter-NNN/transcript.jsonl`.
- `git commit` on every passing iteration; `git stash` + rollback on broken builds that fail to converge within M sub-iterations.

## Loop Phases

### Phase 1 — Correctness

- Exit criterion: `verify.sh` reports `PASS 10/10` across 10 random `(a, b)` pairs with fixed seed.
- Max iterations: 30.
- Wallclock budget: 8 hours.
- Per-iteration checks, in order:
  1. `make -C hardware verilator` exits 0.
  2. `make -C software` exits 0.
  3. `sim/run.sh` exits 0 and stdout contains `PASS 10/10`.
- Any gate failure feeds the full failing log back into the next iteration prompt.

### Phase 2 — Performance

- Baseline: cycle count from the first Phase-1-passing iteration.
- Exit criteria (any):
  - Cycles ≤ 50% of baseline.
  - No improvement across 5 consecutive iterations (plateau).
  - Iteration cap: 30.
  - Wallclock budget: 8 hours.
- Regression guard: every Phase-2 iteration must still satisfy Phase 1 gates. A run that passes Phase 1 but regresses cycles is discarded; a run that fails Phase 1 is discarded.
- Best-so-far cycle count committed as a git tag `best-cycles-NNN`.

## Verification

- `sim/verify.sh` owns all correctness + perf parsing. It is the single source of truth for success.
- Correctness: greps `PASS 10/10` from stdout of the sim.
- Cycles: reads a scalar from a known mmio address via the sim's log-on-exit, or parses a final `CYCLES=<n>` print.
- Exit codes: `0` pass, `1` build fail, `2` sim crash, `3` wrong answer, `4` perf regression.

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
    gemmini_helpers.h
    fsa_helpers.h
    Makefile
  hardware/
    chipyard-config.scala
    fsa/                       # git submodule of FSA repo
    gemmini/                   # git submodule of Gemmini repo
  sim/
    build.sh
    run.sh
    verify.sh
  loop/
    run.sh                     # autoresearch driver
    prompts/
      phase1_correctness.md
      phase2_performance.md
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

- `--dangerously-skip-permissions`: required for non-interactive autonomy. Acceptable because the loop runs inside the Docker container; no host FS write outside the mounted repo.
- No `--resume`. Each iter starts fresh; context is the injected system prompt + phase prompt + last-iteration summary. This keeps context windows small and iterations independent.

## Risks and Mitigations

- **Docker + ARM Chipyard.** Some RISC-V toolchain pieces (notably `riscv-tools`) may not build cleanly on ARM. Mitigation: start with the official Chipyard `linux/amd64` image under Rosetta; only attempt native ARM rebuild if Rosetta sim is too slow.
- **FSA wiring.** FSA's RoCC/bus interface may not match Gemmini's expectations. Mitigation: Phase-1 iteration 1 is dedicated to this wiring; the loop should produce a minimal "FSA responds to a noop" test before touching the full inference path.
- **Sim wallclock.** Full inference in Verilator may take several minutes per run. Mitigation: `verify.sh` always runs the full 10-case battery; no shortcut path. Iteration budget and wallclock budget are tuned around this cost.
- **Loop divergence.** Claude may edit files in ways that brick the workspace. Mitigation: every iter runs on a clean branch from last-known-good; unsuccessful attempts are `git reset --hard`'d.
- **Subscription rate limits.** Non-interactive `claude -p` still counts against subscription quotas. Mitigation: configurable inter-iteration sleep; surface rate-limit errors in transcript and back off.

## Out of Scope for This Spec

- Migrating to Firesim / real FPGA.
- Quantization search beyond whatever the Gemmini datapath forces (likely int8).
- Multi-head attention > 1 head. The model is deliberately minimal.
- Any language feature beyond single-digit addition.
