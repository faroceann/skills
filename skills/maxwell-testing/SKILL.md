---
name: maxwell-testing
description: >-
  Rules for writing, reviewing, and pruning tests in AI-assisted repositories.
  Use whenever adding tests, fixing bugs, designing test harnesses, or auditing
  a test suite for low-signal / flaky / redundant tests. Enforces the testing
  hourglass: lean pure-logic & protocol tests, zero mock-mirror slop,
  deterministic async, and real replayable end-to-end verification.
---

# Maxwell Testing Rules

When coding agents write both implementation and tests, traditional coverage targets produce "decorative" tests—mock-heavy suites that pass CI without catching real bugs. Follow the **testing hourglass**: a thin, fast bottom of pure-logic/protocol tests, a hollowed-out middle (no mock-mirror glue tests), and a strong top of real end-to-end / replayable verification.

## 1. What to Test vs. What NOT to Test

### Test Only What Can Realistically Break
- State machines, reducers, orchestration, and event-sourcing transitions
- External-format parsing, serialization, and protocol translation
- Auth, permission, and security boundary guards
- Database persistence, queries, and migrations
- Concurrency, ordering, and race-condition fixes
- Wire/budget limits and critical business invariants

### Never Write Tests For
- Invariants already guaranteed by the type system (e.g., TypeScript types, compiler checks)
- Trivial getters/setters, pass-through wrappers, or callback wiring
- Copy text, static labels, or static component markup snapshots
- **Mock-call mirrors** (tests that mock a dependency just to assert the mock was called with the same arguments the implementation passed)
- Purely visual styling/spacing/alignment tweaks (verify with before/after visual captures instead of brittle DOM assertions)

## 2. Bug-Fix Policy

- **Logic, state, data, or protocol bugs:** Write a failing regression test at the **lowest layer that reproduces the bug** first, confirm it fails, then implement the fix and confirm it passes.
- **Visual/layout bugs:** Do not add brittle UI tests; verify directly in a live browser/capture before and after.

## 3. Anti-Flake & Determinism Rules

Never mask flakiness. The following patterns are banned in tests:

- **No real-time sleeps or arbitrary delays** (`sleep`, `setTimeout`, `time.sleep`) to wait for async work
- **No polling loops** (`for`/`while` spinning on `yield`/sleep)
- **No wall-clock timing assertions** (`Date.now()` / `performance.now()` deltas)
- **No frame waits** (`requestAnimationFrame` loops) in browser tests
- **No arbitrary timeout bumps or unreasoned `.skip`** to make flaky tests pass

### Use Instead
- **Deterministic synchronization:** Await an explicit signal (`Deferred`, queue `.drain()`, event/stream completion, or structured `expect.poll` on real state).
- **Fake clocks:** Use test clocks (`vi.useFakeTimers`, Effect `TestClock`, etc.) for time-dependent logic.
- **Zero-token replay / VCR fixtures:** Record or simulate LLM streams, webhooks, and third-party SaaS APIs at the boundary so full flows run deterministically in milliseconds for $0.

## 4. Strengthening Verification (Anti-Reward-Hacking)

- **Prefer fast pure-logic tests + real integration/E2E** over heavily mocked unit tests.
- **Use property-based testing** (e.g., `fast-check`, `hypothesis`) for parsers, serializers, and state invariants (roundtrips, idempotence, bounds) instead of hand-picking biased example cases.
- **Keep acceptance criteria independent:** Never weaken or delete an existing assertion to make a change pass without explicit justification that the contract itself changed.
- **Verify real behavior:** Run the actual test suite, typechecker, and (for UI/CLI work) exercise the real running app before claiming done.

## 5. Test-GC (Audit & Purge Mode)

When asked to audit or clean up a repo's test suite:

1. **Flag low-signal tests:** Mock-call mirrors, type-system duplicates, static markup assertions, and redundant overlapping unit tests covering the same trivial path.
2. **Flag flake hazards:** `sleep()` calls, polling loops, wall-clock checks, inflated timeouts, and unreasoned `.skip` / `.todo`.
3. **Prune aggressively:** Delete decorative tests that add runtime/maintenance drag without protecting real behavior; consolidate overlapping cases into concise table-driven or property-based tests.
4. **Verify:** Run the full remaining test suite and report tests/lines removed and runtime saved.
