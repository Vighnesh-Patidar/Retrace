# Retrace
## Unified Dynamic Analysis Toolkit for C/C++
## Architecture & Design Document v0.1

> **Repo:** `retrace`
> **Language:** C++17 (core engine, parsers, and the CLI itself), shell scripts for orchestration (invoking ltrace/perf/Valgrind as subprocesses), a thin optional Python+HTML web frontend for the deep-dive viewer only
> **Target:** Linux x86/aarch64, native C/C++ binaries
> **Status:** Pre-implementation design document

---

## 0. Name & Scope

**Retrace** — the name does real work here, worth stating explicitly: the project's entire value proposition is *re-tracing* a single execution through three different lenses after the fact, reconstructing one coherent picture of what a program actually did from three independent partial records. It also reads cleanly on its own as "re-trace" (run again, but with full instrumentation) without colliding with any existing tool — checked against the Kathara naming lesson from the network harness project: nothing in the ltrace/perf/Valgrind ecosystem or the broader dynamic-analysis tooling space uses this name.

**This is a dynamic analysis toolkit, not a reverse-engineering platform.** Everything here requires the target program to actually run. Static analysis (disassembly, decompilation of a binary without executing it — the Binary Ninja class of tool) is explicitly out of scope. That's a different discipline with a different audience and is left as a possible, separate future project — see §13.

### 0.2 This is not GDB

A common, reasonable question: isn't this just what a debugger already does? No — the shapes of the two tools are fundamentally different.

GDB is an **interactive, human-steered** tool. You run a program under it, choose where to pause (breakpoints), and inspect state *at that one paused moment*. The value is in the human deciding where to look, in real time.

This toolkit is the opposite shape: the program runs to completion, unattended, under three specialised tools that each produce a **complete record of one dimension of the entire run** — ltrace's full call log, perf's full sampling profile, Valgrind's full memory-access audit — and the value is in automatically correlating those three complete records *after the fact*, with no human steering during the run itself.

Concretely: GDB does not, by design, tell you where CPU time went across a whole run (that's sampling-based profiling's job) or exhaustively check every memory access for correctness (that's Valgrind's job, and far slower and more thorough than anything GDB does). Could you approximate ltrace's call log with enough GDB breakpoints and scripting? In principle, clumsily, and far slower than ltrace's purpose-built interception. GDB and this toolkit solve different problems and are typically used at different stages — GDB when you already know roughly where to look, this toolkit when you don't yet and need the full-run picture first.

---

## 1. Problem Statement

There is no single, off-the-shelf developer tool that answers "what exactly in my code is causing this memory leak, this crash, or this slow loop" in one pass. Today, a developer chasing any of these has to reach for separate tools — `ltrace` for execution flow, `perf`/flame graphs for hotspots, Valgrind for memory correctness — each with its own invocation, its own output format, and no shared notion of "this is the same place in my code." The developer is left manually cross-referencing three logs in their head to answer one question.

**Retrace's actual product is a single CLI command that answers that one question directly**, pointing at the specific function and line responsible for a leak, a runtime error, or a hot loop, the way a compiler error message points at a specific line, rather than requiring the developer to be independently fluent in three different tools' output formats. This is the deliverable the rest of this document is in service of — the multi-tool correlation engineering (§1.1, §3) is the implementation, not the pitch.

`ltrace`, flame-graph profiling (`perf`, or Valgrind's `callgrind`), and Valgrind's `memcheck` each answer a different question about the same running program:

- **ltrace** — what functions/library calls happened, in what order, with what arguments and return values (execution flow).
- **Flame graphs** — where the program actually spent its time (computation hotspots).
- **Valgrind/memcheck** — where memory is accessed incorrectly or leaked (correctness).

Today, using all three on the same bug means three separate tool invocations, three separate output formats, and the engineer manually holding the correlation in their head — "the leak Valgrind reported happened inside the function that the flame graph shows as a hotspot, which ltrace shows was called from here." That manual correlation is the actual bottleneck, not any individual tool's output.

**This project's job is to make that correlation automatic, and to surface it as a direct answer at the command line**, not to replace any of the three underlying tools, and not to add an AI explanation layer on top (that approach was tried and abandoned — see §0.1).

### 0.1 Why the AI-analysis approach was dropped

An earlier iteration of this idea tried to wrap Valgrind output in an AI layer that would explain bugs in plain language. That was abandoned because the actual hard problem isn't *explaining* a memory error in English, it's *correlating* the memory error against execution flow and runtime hotspots so the engineer can see the full picture in one place. An AI explanation of a Valgrind error in isolation, without that correlation, isn't meaningfully more useful than Valgrind's own output. The correlation problem is the real one, and it's a data-engineering/visualisation problem, not a language-model problem.

---

## 1.1 Design Approach — the four decisions that shape everything else

Before the component-level detail, it's worth stating the four core decisions explicitly, since everything else in this document follows from them.

**Decision 1 — Correlate, don't replace.** Retrace does not reimplement ltrace, perf, or Valgrind's memcheck. Each is a mature, purpose-built tool that already does its one job well. Retrace's entire contribution is the layer *between* their outputs — parsing, aligning, and presenting them as one picture. This keeps the project's scope honest and achievable: the hard part is correlation engineering, not reinventing instrumentation that already exists and works.

**Decision 2 — Symbolic correlation, not temporal correlation.** As established in §3.2, the three tools run in different time domains (wall clock for ltrace, sampling intervals for perf, an internal instruction-count clock for Valgrind, slowed 20-50x). Aligning them by timestamp is mathematically unsound. Aligning them by **resolved call stack** — "this ltrace call, this perf sample, and this Valgrind error all occurred with the same function call chain leading to them" — is the only correlation key that survives the fact that the three runs don't share a clock. This is the single most important engineering decision in the whole project, and it's why §3.2's `CallStackKey` is the load-bearing data structure everything else builds on.

**Decision 3 — Three sequential runs, not one combined run, and say so loudly.** §3.4 already covers the *why* (ptrace contention between ltrace and Valgrind). The *approach* decision worth stating here is: rather than trying to engineer around this constraint with some clever simultaneous-instrumentation hack, the design accepts it and is explicit about the resulting limitation (determinism-dependent correlation across runs) in the documentation, the CLI output, and any report the tool generates. A tool that's honest about its own approximation is more trustworthy and more useful than one that hides a shaky assumption.

**Decision 4 — Visualisation is additive to existing standards, not a reinvention.** Flame graphs are a solved, well-understood visual format (Brendan Gregg's toolchain). Retrace does not invent a new visual language for "where did time go" — it generates a standard flame graph and *annotates* it with the cross-tool correlation data. This means anyone who already knows how to read a flame graph can use Retrace's output immediately, with the annotation layer as the new information, not a new format to learn from scratch.

---

## 1.2 The Emulation-Based Approach (v2 direction) — superseding the three-tool correlation model

Everything in §1.1 and the sections that follow it describes the **correlation-of-existing-tools** approach: run ltrace, perf, and Valgrind separately, align their output by call-stack identity, accept the determinism caveat. That remains the pragmatic, shippable v0.1 design.

This section records a second, more fundamental approach arrived at through design discussion, worth treating as the actual v2 direction rather than a stretch goal bolted onto the side.

### 1.2.1 The core idea

Instead of running three separate tools against three separate (or forked, or replayed) executions of the target and correlating their output after the fact, run the target **once**, under a single, total-visibility observer, and **synthesize** everything ltrace, perf, and Valgrind would have separately reported, directly from that one observation point.

The mechanism for total visibility is **QEMU's TCG (Tiny Code Generator) plugin interface**, not full-system emulation. This distinction matters and is worth stating precisely, since it changes the engineering cost by an order of magnitude:

- **Not in scope:** booting a full guest OS/kernel inside QEMU. No virtual disk, no virtual network stack, no init system.
- **In scope:** QEMU's `linux-user` mode (or an equivalently minimal user-mode emulation target), which runs a single Linux binary directly under QEMU's instruction-level emulation, translating only that one process's instructions, without a guest kernel underneath it. This is the same execution mode QEMU already supports for cross-architecture binary execution (e.g. running an ARM binary on an x86 host) — the project repurposes that existing, mature QEMU capability as an instrumentation substrate rather than for cross-architecture execution.

Because the target process's every instruction and memory access already passes through QEMU's own software CPU in this mode, the TCG plugin API (`qemu-plugin.h`) exposes that visibility directly — instruction execution callbacks, memory access callbacks (read/write, address, size), and syscall entry/exit — to a plugin you write, with no ptrace involved anywhere, and therefore no tracer-slot contention, because there is exactly one observer: your plugin, inline in the same emulation loop that's already running the target.

### 1.2.2 Why this avoids the §3.4 problem entirely, rather than working around it

The three-tool correlation model's entire complexity (§3.2's symbolic correlation key, §3.4's sequential-run constraint, the fork/replay discussion) exists because ltrace and Valgrind each independently demand exclusive control of the target process. The emulation-based approach doesn't route around that constraint with a clever trick — it removes the actor that causes it. There is no second or third tracer trying to attach to anything. One QEMU instance, one plugin, one pass, one process, complete visibility into everything that pass needs to report.

This means there is no correlation problem to solve in the original sense — there's nothing to align, because every signal (call entry/exit, instruction-level hot path, memory access validity) is generated from the same single timeline, in the same emulation pass, naturally sharing one clock.

### 1.2.3 What the plugin actually needs to reconstruct, per original tool

| Original tool | What it reported | How the plugin reconstructs it |
|---|---|---|
| `ltrace` | function call/return events, with symbol names and arguments | Hook `CALL`/`RET`-class instructions (or, more robustly, hook entry to known PLT/symbol addresses resolved from the binary's symbol table) via the instruction-execution callback; resolve the target address to a symbol name using the same ELF symbol information ltrace itself reads |
| `perf` / flame graph | where time was spent, as a sampled call-stack profile | Periodically sample the current call stack (maintained internally by tracking call/return events as above) at a fixed instruction-count interval, standing in for perf's fixed-time sampling interval — instruction count is the available, low-overhead notion of "progress" inside an emulator, and is in fact a *more* reproducible sampling axis than wall-clock time would be |
| Valgrind `memcheck` | invalid memory access, use-after-free, leaks | Maintain shadow memory state (allocated/freed/initialised-byte tracking) updated via the memory-access callback on every load/store the plugin observes — this is, explicitly, a reimplementation of memcheck's core technique (§1.2.4 addresses the scope of this honestly) |

### 1.2.4 Honest scope acknowledgment — this is a different project shape, not a bigger version of the same one

Building the shadow-memory tracking needed to reproduce memcheck's actual value (specifically: catching reads of *uninitialised* memory, not just invalid addresses, which requires propagating per-byte "defined/undefined" state through arithmetic and copies) is a substantial, standalone piece of engineering. Valgrind's own memcheck is mature, multi-year work for exactly this reason. This is recorded here explicitly so the roadmap (§1.2.6) scopes it as its own milestone with its own validation suite, rather than treating it as a minor detail under a bigger heading.

The call-tracing and sampling-profiler reconstructions (rows 1 and 2 of the table above) are comparatively tractable — they're well-understood techniques and don't carry the same depth of subtlety as accurate definedness tracking.

### 1.2.5 Output includes the underlying metrics, not just a verdict

Whatever the plugin reconstructs, the report format includes the actual measured metrics behind each finding, not just a pass/fail or a flagged line — concretely:

```cpp
namespace retrace {

struct EmulatedRunMetrics {
    // Per call-stack node, same CallStackKey as §3.2, now populated
    // from a single observation pass instead of three correlated ones.
    struct NodeMetrics {
        CallStackKey key;
        uint64_t      call_count;
        uint64_t      instruction_count_inclusive;  // this node + callees
        uint64_t      instruction_count_exclusive;   // this node alone
        uint64_t      memory_bytes_read;
        uint64_t      memory_bytes_written;
        std::vector<MemoryError> memory_errors;       // address, size, kind,
                                                       // and the exact
                                                       // instruction pointer
                                                       // that triggered it
    };

    std::vector<NodeMetrics> nodes;
    uint64_t total_instructions_emulated;
    double   wall_time_emulation_s;     // cost of the analysis run itself,
                                         // reported for transparency, not
                                         // mistaken for the target's native
                                         // runtime
    double   estimated_native_slowdown_factor;  // measured once against a
                                                  // native run of the same
                                                  // fixture, for context
};

} // namespace retrace
```

Reporting `instruction_count` rather than (or alongside) wall-clock time is deliberate: instruction count is exact and perfectly reproducible across repeated emulated runs of the same deterministic input, whereas wall-clock time inside an emulator is dominated by host-machine noise and isn't a meaningful performance signal for the *target* program. This also directly answers the determinism question that motivated this whole line of exploration — two emulated runs of the same deterministic binary with the same input produce identical instruction counts and identical call sequences, by construction, because the emulator's execution of a deterministic program is itself deterministic.

### 1.2.6 Roadmap impact

This is recorded as the project's actual **v2.0** direction, after the v1.0 three-tool correlation model (§2 onward) ships and is validated. Scoped as its own milestone sequence:

- **v2.0a** — QEMU `linux-user` plugin scaffold; call-tracing reconstruction only (table row 1); validated against the same fixture binaries used for v1.0's ltrace correlation, comparing plugin-derived call logs against real ltrace output on the same fixtures as a correctness check.
- **v2.0b** — Sampling-based hot-path reconstruction (table row 2), validated against real `perf`-generated flame graphs on the same fixtures.
- **v2.0c** — Shadow-memory / definedness tracking (table row 3) — the substantial milestone, scoped and time-boxed separately given §1.2.4, validated against Valgrind's own memcheck output on a deliberately-curated set of fixtures with known, injected memory bugs.
- **v2.0** — all three reconstructed signals unified from a single emulation pass, superseding the v1.0 correlation model for any target that can run under QEMU `linux-user` mode (a real constraint — not every program will).

---

## 2. System Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                           retrace                                │
│                                                                  │
│  Target binary, run once under instrumentation                  │
│                                                                  │
│  ┌────────────┐   ┌─────────────┐   ┌──────────────────────┐    │
│  │   ltrace   │   │  perf/      │   │     valgrind         │    │
│  │  (exec     │   │  callgrind  │   │     memcheck         │    │
│  │   flow)    │   │  (hotspots) │   │  (memory correctness)│    │
│  └─────┬──────┘   └──────┬──────┘   └──────────┬───────────┘    │
│        │                 │                     │                │
│        └─────────────────┴─────────────────────┘                │
│                          │                                       │
│                ┌─────────▼──────────┐                            │
│                │  Timeline Aligner  │                            │
│                │  (common clock,    │                            │
│                │   call-stack keys) │                            │
│                └─────────┬──────────┘                            │
│                          │                                       │
│                ┌─────────▼──────────┐                            │
│                │  Correlation Store │                            │
│                │  (unified event    │                            │
│                │   graph)           │                            │
│                └─────────┬──────────┘                            │
│                          │                                       │
│                ┌─────────▼──────────┐                            │
│                │   Web Visualiser   │                            │
│                │  (flame graph +    │                            │
│                │   call trace +     │                            │
│                │   leak overlay)    │                            │
│                └────────────────────┘                            │
└──────────────────────────────────────────────────────────────────┘
```

A single run of the target binary is instrumented by all three tools simultaneously (where feasible — see §3.4 for the real constraint here), producing three independent output streams. The Timeline Aligner brings them onto a common reference so a single function call's entry in the ltrace log, its slice in the flame graph, and any Valgrind error attributed to it are all the same node in one graph, not three disconnected log lines.

---

## 3. Component Architecture

### 3.1 Instrumentation Layer — running the three tools

```
ltrace -f -T -o ltrace.log <binary> <args>
perf record -g -o perf.data -- <binary> <args>
valgrind --tool=memcheck --xml=yes --xml-file=memcheck.xml <binary> <args>
```

Each tool is invoked as a subprocess via Python's `subprocess` module, capturing structured output where the tool supports it (Valgrind's `--xml=yes` is essential here — see the parsing note in §3.4 of the earlier Valgrind-only design, which still applies).

### 3.2 Timeline Aligner

The hardest correctness problem in this whole system. Each tool has a different idea of "time" and a different way of identifying "where in the program" an event occurred:

- **ltrace** timestamps each call/return with wall-clock time (`-T` flag) and gives you the call stack depth via indentation, but not a clean symbolic call stack.
- **perf**, via `perf script`, gives you full call stacks (with `-g`) sampled at a fixed interval, with its own timestamp domain.
- **Valgrind's memcheck** reports errors with a full stack trace (function + file + line) but has no continuous timeline at all — it reports discrete events as they happen, anchored to Valgrind's own internal instruction-count clock, not wall time.

```cpp
namespace retrace {

struct TimelineEvent {
    enum class Source { LTRACE, PERF_SAMPLE, VALGRIND_ERROR };
    Source       source;
    double       timestamp_s;      // normalised to a common origin (process start)
    CallStackKey stack_key;        // see below — the actual correlation key
    // source-specific payload (function name + args, or sample weight,
    // or Valgrind error detail) carried in a variant
};

// The correlation key is the call stack itself, not the timestamp.
// Two events from different tools are "the same place in the program"
// if their resolved call stacks match on the function-name sequence,
// not because their timestamps happen to be close.
struct CallStackKey {
    std::vector<std::string> resolved_frames;  // symbolised, innermost-first
};

} // namespace retrace
```

**Why call-stack matching, not timestamp matching, is the actual correlation key:** ltrace and perf run with real, but different and imprecise, clock domains, and Valgrind's memcheck slows execution down by 20-50x relative to native speed, which means a naive "these two events happened at the same wall-clock millisecond" approach is wrong by construction — Valgrind's timeline is stretched relative to the others. The correlation that actually means something is "this Valgrind error's stack trace and this flame graph hotspot's stack trace point at the same function call site," which is a symbolic match, not a timing coincidence.

### 3.3 Correlation Store

A directed graph where nodes are unique call-stack-keyed call sites, and each node accumulates: ltrace call count and arguments, perf sample weight (proxy for time spent), and any Valgrind errors attributed to that site. This is the actual "unified view" — one node per real place in the code, annotated with everything every tool said about it.

```cpp
namespace retrace {

struct CorrelatedNode {
    CallStackKey         key;
    uint64_t              ltrace_call_count = 0;
    std::vector<LtraceCallRecord> sample_calls;     // a few representative calls
    uint64_t              perf_sample_weight = 0;   // relative hotness
    std::vector<ValgrindError>    memory_errors;    // empty if clean
};

class CorrelationStore {
public:
    void ingest_ltrace(const std::vector<LtraceCallRecord>& records);
    void ingest_perf(const std::vector<PerfSample>& samples);
    void ingest_valgrind(const std::vector<ValgrindError>& errors);

    const CorrelatedNode* find(const CallStackKey& key) const;
    std::vector<const CorrelatedNode*> all_nodes_sorted_by_weight() const;
};

} // namespace retrace
```

### 3.4 The real constraint: you cannot cleanly run all three simultaneously on one process invocation

This needs to be stated plainly because it shapes the whole design. `ltrace` and Valgrind both work by intercepting/instrumenting the target process; running them simultaneously on the same process invocation is unreliable and often unsupported, since both want to control the same `ptrace`-level interception point. `perf`, being sampling-based at the kernel level, can coexist with either, but ltrace-plus-Valgrind-together is not a realistic single run.

**Resolution: three separate, sequential runs of the same binary with the same inputs**, one per tool, relying on the program's behaviour being deterministic enough across runs (same input, same code path) that the call-stack correlation key still lines up. This is a real limitation worth being upfront about — for genuinely non-deterministic programs (heavy concurrency, randomised algorithms, network-dependent behaviour), the correlation will be approximate, not exact, across runs. This is documented as a known constraint, not hidden.

---

## 4. Output — CLI First, Web Visualisation Second

This ordering is deliberate and reflects §1's reframing: the CLI output is the primary product. The web visualiser (§4.2) is a secondary, optional deep-dive view for when the terminal summary isn't enough, not the main experience.

### 4.0 CLI Output — the actual deliverable

The default invocation runs all three passes and prints a single, categorised, developer-facing report directly to the terminal, organised around the three questions a developer actually has, not around which underlying tool produced which finding:

```
$ retrace ./my_program --args

Analysing... (3 passes: call trace, hotspot profile, memory check)

MEMORY ISSUES (2 found)
  ✗ Leak — 4096 bytes allocated, never freed
      at parser.cpp:142 in parse_buffer()
      allocation call stack: main → load_config → parse_buffer

  ✗ Invalid read — 4 bytes past allocated bound
      at buffer.cpp:88 in Buffer::read()
      allocated at buffer.cpp:40 (64 bytes), accessed at offset 68

PERFORMANCE HOTSPOTS (top 3 by time)
  1. compute_hash()      34% of runtime   1.2M calls   loop.cpp:55
  2. parse_buffer()      18% of runtime   4.0K calls   parser.cpp:120
  3. Buffer::read()       9% of runtime   1.2M calls   buffer.cpp:80

EXECUTION FLOW SUMMARY
  142 unique call paths traced · 3 recursive cycles detected
  Deepest call chain: 11 frames (main → ... → Buffer::read)

Full correlated detail: retrace.report.html (open in browser)
```

Every finding is anchored to a **file:line and function name**, resolved from the same `CallStackKey` symbol resolution used internally for correlation (§3.2) — the CLI output and the correlation engine are not separate code paths producing potentially-divergent answers, the CLI is a direct, formatted view over the same `CorrelationStore` (§3.3) the rest of the system builds.

Exit code reflects findings, in the spirit of a linter or compiler: `0` if clean, non-zero if memory issues were found, with a `--strict` flag to also fail on performance regressions against a stored baseline (a v0.2+ feature, not v0.1).

### 4.1 Flame graph, annotated (HTML deep-dive)

The base view is a standard flame graph (function call stack on the y-axis, time/sample-weight on the x-axis), generated from the perf data via the standard `stackcollapse-perf.pl` / `flamegraph.pl` toolchain (Brendan Gregg's tools — no need to reinvent this part, it's solved and well-understood).

The annotation layer, which is the actual contribution here, overlays:

- **Red highlighting** on any flame graph frame whose call-stack key has associated Valgrind errors, with a hover/click showing the actual error detail.
- **Call count badges** from ltrace on frames corresponding to traced library calls.

### 4.2 Web frontend (optional deep-dive, written to `retrace.report.html`)

Generated alongside the CLI output, not instead of it. A single-page view, server-rendered data from the Correlation Store, frontend rendering the annotated flame graph (D3.js or a flame-graph-specific library) plus a detail panel that shows, for the currently selected frame: ltrace call samples with arguments, the perf-measured time proportion, and any Valgrind errors attributed to that exact call site. This is for the case where a developer wants to visually explore the full call-stack-keyed correlation graph beyond what fits in a terminal summary — it is not required to use the tool.

---

## 5. Repository Structure

Standard C++ project layout — `src`, `include`, `build`, `test`. The component names from §3/§4 above map onto ordinary files inside these directories; no invented top-level directory names.

```
retrace/
├── CMakeLists.txt
├── ARCHITECTURE.md
├── README.md
├── build/                       ← out-of-source build output, gitignored
│
├── include/
│   └── retrace/
│       ├── timeline_aligner.h
│       ├── correlation_store.h
│       ├── call_stack_key.h
│       ├── cli_report.h
│       └── parsers/
│           ├── ltrace_parser.h
│           ├── perf_script_parser.h
│           └── valgrind_xml_parser.h
│
├── src/
│   ├── main.cpp                 ← CLI entry point
│   ├── timeline_aligner.cpp
│   ├── correlation_store.cpp
│   ├── cli_report.cpp
│   └── parsers/
│       ├── ltrace_parser.cpp
│       ├── perf_script_parser.cpp
│       └── valgrind_xml_parser.cpp
│
├── scripts/                     ← orchestration: runs the three tools,
│   ├── run_analysis.sh             invokes src/main.cpp afterward
│   ├── run_ltrace.sh
│   ├── run_perf.sh
│   └── run_valgrind.sh
│
├── web/                         ← optional §4.2 deep-dive viewer only
│   ├── server.py
│   └── viewer.html
│
└── test/
    ├── unit/
    └── fixtures/                ← sample ltrace/perf/valgrind output,
                                     plus small known-bug C/C++ binaries
```

A few deliberate choices worth noting:

- **`scripts/`, not `orchestration/`.** The job of these files (invoking the three underlying tools as subprocesses before handing off to the C++ binary) doesn't need a more elaborate name than what it is.
- **`test/`, not `tests/` pluralised, and not a fancier name.** Matches the most common convention; no strong reason to deviate.
- **No `core/` directory.** Everything that's "the core engine" simply lives directly under `src/` and `include/retrace/` — there's only one engine in this project, so a directory whose only job is to say "this is the important part" adds a level of nesting without adding information.
- **The QEMU plugin work (§1.2), when it starts, gets its own top-level directory, `qemu_plugin/`, with the same internal `src`/`include` shape** — not nested inside the existing `src/`, since it's a structurally different build target (a QEMU TCG plugin shared object, not the CLI binary), and not given an inventive name either.

---

## 6. Roadmap

### v0.1 — Single-tool parsers, no correlation yet
- [ ] `valgrind_xml_parser` (re-using the parsing design from the earlier Valgrind-only iteration)
- [ ] `perf_script_parser`
- [ ] `ltrace_parser`
- [ ] CLI that runs all three sequentially against a target binary (§3.4)

### v0.2 — Correlation
- [ ] `CallStackKey` symbol resolution and matching
- [ ] `CorrelationStore` ingestion from all three parsers
- [ ] Unit tests against known, fixed test binaries with deliberately injected leaks/hotspots

### v0.3 — Output
- [ ] CLI report formatter (§4.0) — the primary deliverable
- [ ] Flame graph generation (Brendan Gregg toolchain integration)
- [ ] Annotation overlay (Valgrind errors, ltrace call counts)
- [ ] Web viewer (optional deep-dive, §4.2)

### v1.0 — Stable
- [ ] Documented determinism constraint and guidance for non-deterministic targets
- [ ] A small library of example analyses (real open-source C/C++ projects with known historical bugs, re-analysed)

---

## 7. Design Constraints & Non-Goals

**Constraints:**
- No modification to ltrace, perf, or Valgrind themselves — this is purely a post-processing and correlation layer over their existing output formats.
- Three sequential runs per analysis, not one combined run (§3.4) — stated explicitly, not hidden as a limitation.
- Correlation key is symbolic (call stack), never purely timestamp-based.

**Non-goals:**
- No static analysis, no disassembly, no decompilation — that's a different discipline (§13).
- No AI-generated explanations of errors (§0.1) — the value is correlation and visualisation, not natural-language interpretation.
- No support for non-deterministic target programs beyond best-effort, documented approximation.

---

## 13. Note on a possible future, separate project

Binary Ninja (or similar static analysis/disassembly tooling) was considered for inclusion in this project and deliberately excluded. Static analysis (examining a binary without running it) and dynamic analysis (this project) are different disciplines, with different audiences (reverse engineers / security researchers vs. developers debugging their own code) and different tooling ecosystems. If a static-analysis reverse-engineering toolkit is built later, it should be its own project with its own architecture document, not a bolted-on feature here — folding both into one project would dilute the identity and scope of each.

---

*Document version: 0.5.0 — repository structure changed to standard C++ layout (src/include/build/test, no invented directory names); orchestration moved from Python scripts to shell scripts invoked by the C++ CLI, consistent with the CLI being the primary deliverable (§4.0)*
*Document version: 0.4.0 — reframed as a CLI-first developer tool (§1 problem statement rewritten around "no single tool answers this today"; §4.0 CLI report added as the primary deliverable; web visualiser repositioned as secondary/optional, §4.2)*
*Document version: 0.3.0 — added §1.2, the QEMU TCG-plugin-based unified emulation approach (linux-user mode, not full-system), recorded as the v2.0 direction superseding the three-tool correlation model; includes the metrics/report schema (§1.2.5) and a scoped, honest acknowledgment of the memcheck-reconstruction milestone's real size (§1.2.4)*
*Document version: 0.2.0 — named the project Retrace; added §1.1 Design Approach making the four core decisions explicit (correlate-don't-replace, symbolic over temporal correlation, sequential runs with stated limitation, additive visualisation)*
*Document version: 0.1.0 — initial architecture, scoped explicitly as dynamic-only after dropping an earlier AI-explanation-layer approach*
*Authors: Vighnesh Patidar*
