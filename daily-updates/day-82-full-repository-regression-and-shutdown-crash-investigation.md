# Day 82 – Full Repository Regression Testing and Shutdown Crash Investigation

**Date:** 18 December 2026  
**Project:** eSim 2.6  
**Organization:** FOSSEE, IIT Bombay  
**Major Task:** Automation Circuit/Tasks Verification Strategy

## Objective

Investigate the full-suite Python shutdown access violation and identify test-level Qt lifecycle interactions without making speculative changes.

## Work Completed

- Reproduced the full-run condition: pytest reported passing tests and skips, then Python exited with `0xC0000005`.
- Compared test groups and investigated QApplication lifecycle and shared application event filters.
- Located `test_install_app_motion_registers_single_filter` in `src/frontEnd/tests/test_app_motion_filter.py`.
- Reproduced an access violation when that test ran with the NgspiceSimulation suite.
- Identified the test's application-wide filter registration as a confirmed isolation contributor because the shared filter was not removed afterward.
- Distinguished this contributor from the complete full-suite failure; it did not yet establish that the full-suite crash would be resolved.

## Test Results

| Test Run | Result |
|---|---|
| Full-suite shutdown behavior | Pytest summary completed, then process exited with `0xC0000005` |
| Event-filter test with NgspiceSimulation, before cleanup | Tests passed, followed by the native shutdown access violation |

## Outcome

A shared QApplication event-filter leak was reproduced as a contributor to a mixed-suite shutdown crash. The root cause of the complete full-suite access violation remained unconfirmed; no complete fix is claimed for this date.

## Files Modified

- None during this investigation entry; the test cleanup is documented on Day 83.

## Next Steps

Add test-only removal of the event filter, verify the focused reproducer, then rerun the full suite and report its actual process exit code.
