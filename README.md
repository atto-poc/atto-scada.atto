# atto-scada.atto

Simulated industrial telemetry, alarms, supervisory control and PLC-style scan cycles.

## Proof of concept

Run a virtual equipment fault and trace its alarm, acknowledgment and recovery.

## Related proposals

This project covers the scope proposed under `atto-plc.atto`.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Observe a virtual industrial process and generate a simulated alarm.

### Architecture
- synthetic telemetry
- process state model
- alarm evaluator
- dashboard

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Simulation only; no live industrial connections; alarm transitions reproducible.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Simulated process model, telemetry points, supervisory state, alarm dashboard. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Use isolated synthetic plant only; generate measurements and alarms, validate display freshness and mock bounded setpoints; no real industrial connections or control instructions.

### Executable acceptance workload
Simulate changing tank level and sensor loss, verify alarm and stale indicator; reject invalid mock setpoint.

### Formal obligations
Data quality tagging, bounded simulated values and authorization of mock actions. Document bounds, assumptions and counterexamples.

### Benchmark
Display lag, alarm latency and sample throughput. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
