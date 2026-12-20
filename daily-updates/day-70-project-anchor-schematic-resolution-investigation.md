# Day 70 – Project-Anchor Schematic Resolution Investigation

**Date:** 4 December 2026  
**Project:** eSim 2.6  
**Organization:** FOSSEE, IIT Bombay  
**Major Task:** Automation Circuit/Tasks Verification Strategy

## Objective

Investigate why opening a selected project in a directory containing multiple `.proj` anchors could resolve the schematic from a different project.

## Work Completed

- Traced how Project Management discovers `.proj` anchors and resolves the selected project.
- Reviewed `src/projManagement/projectPaths.py`, `OpenProjectInfo.body` in the project-opening workflow, and `Kicad.openSchematic`.
- Compared the selected project identity with the anchor used to determine the schematic path.
- Documented the mismatch as an investigation finding; no final fix was completed or claimed on this date.

## Test Results

| Validation | Result |
|---|---|
| Project-anchor and schematic-resolution investigation | Mismatch identified; no test result claimed |

## Outcome

The investigation isolated the multiple-anchor selection path for further regression testing. The selected project and the `.proj` anchor used for schematic resolution needed to remain aligned.

## Files Modified

- None. This update records investigation work only.

## Next Steps

Add a regression test that selects the second project among multiple anchors and verifies that its schematic is resolved.
