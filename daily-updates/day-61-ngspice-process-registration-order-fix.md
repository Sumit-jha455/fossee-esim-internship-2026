# Day 61 – Ngspice Process Registration-Order Fix

**Date:** 24 November 2026  
**Project:** eSim 2.6  
**Organization:** FOSSEE, IIT Bombay  
**Major Task:** Automation Circuit/Tasks Verification Strategy

## Objective

Fix the stale process-registry entry reproduced by the synchronous `FailedToStart` regression test.

## Work Completed

- Moved `_register_process()` to immediately before `QProcess.start()` in `_start_process`.
- Removed the registration call that previously followed `start()`.
- Preserved PID capture and the existing registry membership checks.
- Left process error handlers, completion handlers and cancellation logic unchanged.

## Test Results

| Post-fix validation | Result |
|---|---|
| Test execution immediately after the source change | Deferred for later verification |

## Outcome

Registering before process startup lets a synchronous failure handler unregister the already-registered process without leaving a stale entry afterward.

**Date discrepancy to review:** The production file’s current working-tree modification timestamp is 3 December 2026, later than the supplied Day 61 date. Confirm the historical date mapping; the timestamp alone does not establish the original work date.

## Files Modified

- `src/ngspiceSimulation/NgspiceWidget.py` — `_start_process` registration order only.

## Next Steps

Run the focused lifecycle regression tests and verify registry cleanup on both successful and failed starts.
