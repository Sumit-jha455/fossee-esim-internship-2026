# Day 65 – Subcircuit Upload Regression Tests

**Date:** 28 November 2026  
**Project:** eSim 2.6  
**Organization:** FOSSEE, IIT Bombay  
**Major Task:** Automation Circuit/Tasks Verification Strategy

## Objective

Add focused tests for the existing Subcircuit Upload workflow without changing production behavior.

## Work Completed

- Created `src/subcircuit/tests/test_upload_sub.py`.
- Covered valid `.sub` copying, invalid and uppercase extensions, empty or malformed content, chooser cancellation, duplicate destinations and directory creation.
- Covered copy and permission failures, paths containing spaces, and preservation of existing library files.
- Used `tmp_path`, monkeypatching, pytest-qt and mocked dialogs while exercising actual validation and file copying in success cases.
- Added no KiCad or Ngspice dependency.

## Test Results

| Test Suite | Result |
|---|---:|
| New Upload regression tests | 14 passed, 0 failed |

## Outcome

The Upload test module passed and protects the existing validation, destination and file-preservation behavior without altering application code.

**Date discrepancy to review:** The new test file’s current working-tree timestamp is 3 December 2026, later than the supplied Day 65 date. Please confirm the historical date mapping.

## Files Modified

- `src/subcircuit/tests/test_upload_sub.py` — new test module only.

## Next Steps

Run the complete Subcircuit test suite with the new Upload tests included.
