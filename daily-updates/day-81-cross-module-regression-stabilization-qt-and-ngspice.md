# Day 81 – Cross-Module Regression Stabilization – Qt Test Isolation and Ngspice Environment

**Date:** 17 December 2026  
**Project:** eSim 2.6  
**Organization:** FOSSEE, IIT Bombay  
**Major Task:** Automation Circuit/Tasks Verification Strategy

## Objective

Address confirmed Qt test-state leakage and improve Ngspice subprocess diagnostics and environment isolation.

## Work Completed

- Improved QApplication appearance and theme-state restoration in Frontend tests.
- Replaced the fixed theme-transition timing assumption with a bounded event-based wait.
- Added Ngspice subprocess failure diagnostics, including command and process output when expected output is absent or execution fails.
- Isolated relevant child-process environment variables and simulator executable paths.
- Fixed test environment leakage involving `SPICE_LIB_DIR` and scoped HOME changes in affected tests.
- Ran focused and combined regression suites to evaluate the stabilization changes.

## Test Results

| Test Suite | Result |
|---|---:|
| Standalone d_cosim suite | 10 passed |
| Frontend suite | 272 passed, 22 skipped |
| Maker suite | 571 passed, 10 skipped |
| Frontend + Maker | 843 passed, 32 skipped |
| Full repository run | 1,302 passed, 32 skipped; Python exited with access violation `0xC0000005` after the pytest summary |

## Findings and Limitations

The test summaries showed no pytest failures in the full run, but the Python process did not exit successfully. The native shutdown access violation remained unresolved.

## Outcome

The test-level isolation and diagnostics improvements addressed reproducible test issues, but the full process-shutdown failure required separate investigation.

## Files Modified

- `src/frontEnd/tests/conftest.py`
- `src/frontEnd/tests/test_text_fits_its_control.py`
- `src/frontEnd/tests/test_theme_transition.py`
- `src/frontEnd/tests/test_theme_qss_cache.py`
- `src/frontEnd/tests/test_widget_event_loops.py`
- `src/maker/tests/test_dcosim_simulation.py`
- Related tests that scope HOME or `SPICE_LIB_DIR`

## Next Steps

Investigate the native shutdown crash without treating a passing pytest summary as a successful process exit.
