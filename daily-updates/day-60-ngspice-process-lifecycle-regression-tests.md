# Day 60 – Ngspice Process-Lifecycle Regression Tests

**Date:** 23 November 2026  
**Project:** eSim 2.6  
**Organization:** FOSSEE, IIT Bombay  
**Major Task:** Automation Circuit/Tasks Verification Strategy

## Objective

Add deterministic regression coverage for Ngspice QProcess lifecycle and output handling without requiring Ngspice.

## Work Completed

- Created `src/ngspiceSimulation/tests/test_ngspice_process_lifecycle.py`.
- Covered spaced executable/netlist paths and working-directory behavior using the current Python interpreter.
- Added cases for a missing executable, successful completion and console flush ordering, non-zero/crash completion, cancellation, widget destruction, registry cleanup, and stdout/stderr decoding/filtering.
- Used fake QProcess-like signals for deterministic ordering checks and real QProcess only for actual child-process behavior.
- The initial focused run exposed a stale registry entry when `FailedToStart` was emitted synchronously.

## Test Results

| Focused lifecycle test run | Result |
|---|---:|
| Initial regression run | 8 passed, 1 failed |
| Failure | `FailedToStart` process remained registered |

## Outcome

The test demonstrated that a synchronous error handler could unregister the process before `_start_process` registered it after `QProcess.start()`.

**Date discrepancy to review:** The new test file’s current working-tree timestamp is 3 December 2026, while the supplied Day 60 mapping is 23 November. Please confirm the historical date attribution.

## Files Modified

- `src/ngspiceSimulation/tests/test_ngspice_process_lifecycle.py` — new test module.

## Next Steps

Review the registration/error-handler execution order and apply only the approved minimal process-registration fix.
