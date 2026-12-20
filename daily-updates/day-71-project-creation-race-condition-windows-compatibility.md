# Day 71 – Project Creation Race Condition – Windows Compatibility

**Date:** 5 December 2026  
**Project:** eSim 2.6  
**Organization:** FOSSEE, IIT Bombay  
**Major Task:** Automation Circuit/Tasks Verification Strategy

## Objective

Investigate a project-creation data-safety issue involving destination-directory creation and rollback.

## Work Completed

- Examined project destination validation, directory creation, and exception handling.
- Identified the risk that a failure from directory creation could lead rollback code to remove a directory created concurrently by another process.
- Considered Windows filesystem behavior and the importance of tracking which process actually created a directory before cleaning it up.
- Documented a safe-handling direction without claiming that the implementation had already been changed.

## Test Results

| Validation | Result |
|---|---|
| Project-creation race-condition investigation | Unsafe rollback risk identified; no test result claimed |

## Outcome

Rollback must not assume ownership of a destination merely because the project-creation operation failed. A focused regression test was needed to protect concurrently created directories and their contents.

## Files Modified

- None. This update records investigation work only.

## Next Steps

Add regression coverage for directory-creation races and failure handling before implementing a production fix.
