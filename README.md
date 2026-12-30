# 🚀 FOSSEE Internship 2026 — My Open Source Journey

<p align="center">
  <img src="https://img.shields.io/badge/Internship-FOSSEE%202026-blue?style=for-the-badge" alt="FOSSEE Internship 2026" />
  <img src="https://img.shields.io/badge/Organization-IIT%20Bombay-orange?style=for-the-badge" alt="IIT Bombay" />
  <img src="https://img.shields.io/badge/Project-eSim-success?style=for-the-badge" alt="eSim Project" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Completed Internship" />
</p>

<p align="center">
  <b>Learning by Building. Growing by Contributing. Improving Through Open Source.</b>
</p>

---

## 👨‍💻 About This Journey

Welcome to my **FOSSEE Semester Long Internship – Autumn 2026** repository!

I'm **Sumit Kumar Jha**, a Computer Science and Engineering student. This repository documents my technical journey, research, experiments, implementation work, testing activities, challenges, and progress throughout the internship.

This is more than a collection of daily updates. It is a record of how I approach real-world software engineering problems, investigate existing systems, understand unfamiliar codebases, test solutions, and continuously improve my development skills.

My internship work revolves around **eSim**, an open-source Electronic Design Automation (EDA) tool developed under the FOSSEE project at IIT Bombay.

---

## 🎯 Internship Focus

### Major Task: Automation Circuit/Tasks Verification Strategy

My major task focuses on exploring and improving the verification strategy for automation-related circuits and tasks in eSim.

Key areas of exploration include:

- Understanding eSim's existing architecture and workflow.
- Investigating automated verification processes.
- Exploring circuit and simulation validation.
- Testing software modules and identifying compatibility issues.
- Improving test reliability across operating systems.
- Documenting technical findings and proposed improvements.

### Current Technical Focus

**Windows Compatibility and Test Reliability**

An important part of my ongoing work involves investigating Windows-specific compatibility issues in eSim's testing infrastructure.

Areas explored include:

- Toolchain detection and validation.
- Windows executable resolution.
- MSYS2 and MinGW integration.
- GHDL backend validation.
- Icarus Verilog and VVP validation.
- Co-simulation dependency checks.
- HDL parsing and port extraction.
- Process lifecycle management.
- Frontend theme-transition test isolation.
- Ngspice QProcess lifecycle and cleanup.
- Subcircuit Upload regression coverage.
- Project creation and multi-anchor project resolution.
- Cross-platform automated testing.

---

## 🛠️ Technology & Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Testing | Pytest |
| Version Control | Git & GitHub |
| Development Environment | Visual Studio Code |
| Operating System | Windows 11 |
| Simulation Tools | Ngspice, GHDL, Icarus Verilog |
| Build Tools | MinGW, GCC, Verilator, Make |
| Environment | Python Virtual Environment |

---

## 📂 Repository Structure

```text
fossee-esim-internship-2026/
│
├── daily-updates/
│   ├── day-01-...
│   ├── day-02-...
│   ├── ...
│   ├── day-36-windows-compatibility-toolchain-investigation.md
│   ├── day-37-actual-windows-toolchain-diagnostic.md
│   ├── day-38-windows-toolchain-test-investigation.md
│   ├── day-39-ghdl-backend-test-fixes.md
│   ├── day-40-icarus-libvvp-test-fixes.md
│   ├── day-41-toolchain-test-suite-validation.md
│   ├── day-42-windows-maker-suite-investigation.md
│   ├── day-43-hdlparse-python313-compatibility.md
│   ├── day-44-hdl-structure-and-port-parsing.md
│   ├── day-45-toolchaincheck-windows-test-fixtures.md
│   ├── day-46-maker-suite-and-process-lifecycle-validation.md
│   ├── day-47-final-review-and-documentation-plan.md
│   ├── day-48-converter-module-exploration.md
│   ├── day-49-converter-integrity-testing.md
│   ├── day-50-ltspice-parser-investigation.md
│   ├── day-51-ltspice-parser-fix-and-regression-testing.md
│   ├── day-52-frontend-theme-transition-investigation.md
│   ├── day-53-frontend-full-suite-diagnostic-logging.md
│   ├── day-54-frontend-results-reconciliation-and-isolation.md
│   ├── day-55-frontend-titlebar-test-isolation-fix.md
│   ├── day-56-frontend-regression-verification.md
│   ├── day-57-ngspice-simulation-module-integrity-audit.md
│   ├── day-58-ngspice-windows-compatibility-testing.md
│   ├── day-59-ngspice-cosimulation-integration-verification.md
│   ├── day-60-ngspice-process-lifecycle-regression-tests.md
│   ├── day-61-ngspice-process-registration-order-fix.md
│   ├── day-62-ngspice-lifecycle-regression-verification.md
│   ├── day-63-ngspice-complete-regression-suite.md
│   ├── day-64-subcircuit-module-regression-testing.md
│   ├── day-65-subcircuit-upload-regression-tests.md
│   ├── day-66-subcircuit-complete-regression-suite.md
│   ├── day-67-project-management-module-integrity-testing.md
│   ├── day-68-project-management-regression-test-implementation.md
│   ├── day-69-project-management-defect-investigation-and-findings.md
│   ├── day-70-project-anchor-schematic-resolution-investigation.md
│   ├── day-71-project-creation-race-condition-windows-compatibility.md
│   ├── day-72-project-creation-race-condition-regression-testing.md
│   ├── day-73-project-management-project-creation-race-condition.md
│   ├── day-74-project-management-multiple-anchor-schematic-resolution.md
│   ├── day-75-kicad-to-ngspice-integrity-testing.md
│   ├── day-76-converter-module-integrity-testing.md
│   ├── day-77-configuration-module-integrity-testing.md
│   ├── day-78-windows-packaging-compatibility-integrity-testing.md
│   ├── day-79-ngspice-to-modelica-integrity-testing.md
│   ├── day-80-cross-module-integration-and-final-regression-testing.md
│   ├── day-81-cross-module-regression-stabilization-qt-and-ngspice.md
│   ├── day-82-full-repository-regression-and-shutdown-crash-investigation.md
│   └── day-83-final-regression-debugging-test-isolation-and-technical-closure.md
│
├── eSim/
│   └── eSim source code and development workspace
│
├── Meeting_notes/
│   └── Internship meeting notes and discussions
│
├── research/
│   └── README.md
│
└── README.md
```

*The `daily-updates/` folder contains individual internship progress reports. The `eSim/` folder contains the working source-code checkout.*

---

## 📈 Technical Progress & Milestones

### Milestone 1 — Understanding the eSim Codebase

- Explored the project structure and important modules.
- Studied the existing testing infrastructure.
- Identified relevant components for the major task.
- Studied the eSim circuit simulation workflow.

### Milestone 2 — Testing and Environment Investigation

- Set up the local Python development environment.
- Installed and configured testing dependencies.
- Executed existing project validation tests.
- Investigated simulation utilities and data extraction tests.
- Examined frontend and backend testing infrastructure.

### Milestone 3 — Existing Module Validation

- Executed project path regression tests.
- Executed model cache regression tests.
- Investigated process lifecycle functionality.
- Executed simulation utility and mathematical utility tests.
- Documented test results and identified compatibility issues.

### Milestone 4 — Windows Toolchain Investigation

- Investigated `ToolchainCheck.py` and `CosimConfig.py`.
- Examined Windows executable resolution.
- Verified the actual Windows simulation toolchain.
- Investigated MSYS2 and MinGW tool detection.
- Examined GHDL backend requirements.
- Investigated Icarus Verilog, VVP and libvvp validation.
- Compared actual toolchain behaviour with automated test fixtures.

### Milestone 5 — Improving Test Reliability

- Updated GHDL backend tests using mocks.
- Improved Icarus Verilog and libvvp validation tests.
- Updated toolchain test fixtures for Windows compatibility.
- Improved HDL port extraction fallback handling.
- Investigated legacy HDL parser compatibility with Python 3.13.
- Improved process lifecycle tests using cross-platform Python subprocesses.
- Added cleanup safeguards for process-based tests.

### Milestone 6 — Earlier Maker Test-Suite Validation

**Verified result at that stage:**

```text
Test Suite: src/maker/tests/

Total Passed: 570
Skipped:       10
Failed:         0

Status: SUCCESS
```

Command used:

```powershell
python -m pytest src/maker/tests/ -v --tb=short
```

The Maker test suite completed successfully in the Windows environment at that stage. Later Maker regression results are recorded below.

**Important:** This result applies specifically to `src/maker/tests/`, not the complete eSim repository.

---

## 🪟 Windows Compatibility Investigation — Progress Through Day 46

**Period:** 26 October – 6 November 2026

Continued investigating Windows compatibility issues in the eSim test suite, focusing on Maker modules, HDL parsing, simulation toolchain validation, and process lifecycle management.

### 1. Maker Test-Suite Investigation

- Investigated Windows-specific test failures and dependency-related collection issues.
- Examined platform-specific assumptions in test fixtures.
- Identified problems involving external-tool execution on Windows.

### 2. HDL Parser Dependency Compatibility

- Investigated the legacy `hdlparse` package compatibility issue with Python 3.13.
- Applied a temporary compatibility workaround inside the local Python virtual environment.
- Verified successful imports of Verilog and VHDL parser modules.

### 3. HDL Structure and Port Parsing

- Improved port extraction fallback handling.
- Used regex-derived information to recover missing port widths.
- Validated parameter-dependent port widths and testbench generation.

### 4. ToolchainCheck Windows Compatibility

- Updated platform-specific fake toolchain fixtures.
- Added Windows executable naming and MSYS2/MinGW directory layouts.
- Improved unit-test coverage for GHDL backend detection and libvvp validation.

### 5. Process Lifecycle Testing

- Replaced Unix-specific process commands with Python interpreter subprocesses.
- Added cleanup safeguards to prevent child processes from remaining active after test failures.
- Validated `subprocess.Popen` and `QProcess` lifecycle behaviour.

### Verified Test Results

| Validation | Result |
|---|---:|
| Complete Maker test suite | 570 passed, 10 skipped |
| HDL structure tests | 39 passed |
| Port parsing tests | 5 passed |
| ToolchainCheck tests | 15 passed |
| Process lifecycle tests | 8 passed |

*These are results from separate test executions. They should not be added together to calculate a total test count.*

### Implementation Note

The `hdlparse` compatibility workaround was applied only to the local virtual environment. It was not committed as an eSim source-code or dependency-file change.

---

## 🧪 Converter Module Integrity — Days 48–51

- **Day 48:** Explored the converter module, parser entry points, subprocess handling, and workspace dependencies. See the [Day 48 update](./daily-updates/day-48-converter-module-exploration.md).
- **Day 49:** Added converter integrity tests for valid, invalid, path-handling, and subprocess scenarios. **7 tests passed.** See the [Day 49 update](./daily-updates/day-49-converter-integrity-testing.md).
- **Day 50:** Reproduced and investigated the LTspice parser failure caused by empty wire-coordinate collections during page-bounds calculation. See the [Day 50 update](./daily-updates/day-50-ltspice-parser-investigation.md).
- **Day 51:** Fixed the Windows and Ubuntu LTspice parsers and added regression coverage for empty, wire-only, symbol-only, text-only, rectangle-only, and normal schematics. See the [Day 51 update](./daily-updates/day-51-ltspice-parser-fix-and-regression-testing.md).

### Verified Results

| Test Area | Result |
|---|---:|
| Converter tests | 19 passed |
| KiCad-to-Ngspice tests | 109 passed |
| Project Management tests | 35 passed |
| **Total** | **163 passed** |

---

## Module Integrity and Regression Testing — Days 52–69

After the converter work, testing continued across the frontend, Ngspice Simulation, Subcircuit, and Project Management modules.

### Frontend Theme-Transition Tests — Days 52–56

- Investigated order-dependent theme-transition failures and reconciled the full-suite report against the captured terminal log.
- Applied a test-only isolation correction in `src/frontEnd/tests/test_theme_transition.py`, limiting the fade-start assertion to the fixture window. No frontend production code was changed.
- Verified the focused theme-transition tests and complete frontend suite.

| Test Suite | Result |
|---|---:|
| Theme-transition tests | 17 passed |
| Complete frontend suite | 294 collected; 272 passed, 22 skipped, 0 failed |

The focused selection is part of the complete-suite result and is not added to it.

### Ngspice Simulation — Days 57–63

- Audited Windows executable and path handling, QProcess startup and termination, simulation completion, console output, and process cleanup.
- Added `src/ngspiceSimulation/tests/test_ngspice_process_lifecycle.py`.
- Fixed a process-registration ordering defect in `src/ngspiceSimulation/NgspiceWidget.py`: registration now occurs immediately before `QProcess.start()`, preserving PID capture and membership checks.
- Verified the focused lifecycle tests and related regression selections.

| Test Suite | Result |
|---|---:|
| Complete Ngspice Simulation module | 98 passed |
| Configuration and process lifecycle | 18 passed |
| Co-simulation integration | 9 passed |
| Focused process-lifecycle regression tests | 9 passed |

These related selections may overlap; their results are not added into a separate total.

### Subcircuit Module — Days 64–66

- Audited module paths, schematic and netlist workflows, and Windows compatibility.
- Added `src/subcircuit/tests/test_upload_sub.py` to cover validation, cancellation, duplicate destinations, copy/permission errors, spaced paths, and preservation of existing library files.
- No Subcircuit production code or existing test files were changed.

| Test Suite | Result |
|---|---:|
| Existing Subcircuit tests | 79 passed |
| New Upload regression tests | 14 passed |
| Complete Subcircuit suite | 93 passed, 0 failed |

The complete-suite result includes the Upload tests.

### Project Management — Days 67–69

- Audited project creation/opening, path and anchor resolution, validation, caches, registry persistence, and process handling.
- The existing baseline passed: 35 tests; the 12-test process-lifecycle/termination selection is included in that baseline.
- Added `src/projManagement/tests/test_project_management_regressions.py`. Its three tests produced 1 pass and 2 failures that reproduce defects; no production fix has been applied.

**Confirmed defects awaiting approval:**

1. If another process creates a project destination after validation but before `os.mkdir()`, the exception handler can remove that other process’s directory and contents.
2. When multiple `.proj` anchors exist and the second is selected, `main_schematic()` can resolve the first anchor’s schematic instead.

The isolated corrupt-model-cache regression passed. The existing corrupt-cache test’s Windows home isolation was found to target a different path under the repository-wide fixture; the new test verifies the exact isolated cache path.

### Date Note

The entries use the supplied Day 52–69 date mapping. However, the available frontend diagnostic log and current working-tree timestamps for several related artifacts are dated 3 December 2026. The affected daily entries flag this for historical date confirmation.

---

## Cross-Module Integrity and Windows Compatibility — Days 70–83

**Period:** 4–19 December 2026

Following the initial Project Management defect investigation, work continued across conversion, configuration, packaging, simulation, and GUI modules. The focus was on confirmed defects, regression coverage, Windows compatibility, and reporting test limitations without presenting mocked or incomplete checks as external-tool integration.

### Project Management — Days 70–74

- [Day 70](./daily-updates/day-70-project-anchor-schematic-resolution-investigation.md) investigated the mismatch between the selected project and the `.proj` anchor used to resolve its schematic; no fix was claimed that day.
- [Day 71](./daily-updates/day-71-project-creation-race-condition-windows-compatibility.md) documented the risk of deleting a directory created concurrently during project creation.
- [Day 72](./daily-updates/day-72-project-creation-race-condition-regression-testing.md) refined race-condition regression scenarios and recorded the previously observed failures.
- [Day 73](./daily-updates/day-73-project-management-project-creation-race-condition.md) documented ownership-aware rollback, exclusive `.proj` creation, registry restoration, and preservation of concurrent files.
- [Day 74](./daily-updates/day-74-project-management-multiple-anchor-schematic-resolution.md) recorded selected-project anchor resolution and the combined Project Management regression result.

### Conversion, Configuration, Packaging, and Modelica — Days 75–79

- [Day 75](./daily-updates/day-75-kicad-to-ngspice-integrity-testing.md) recorded KiCad-to-Ngspice coverage for XML-to-SPICE conversion, ground mapping, and pin connectivity. The focused suite reported **109 passed**; real `kicad-cli` export was unavailable and remains unverified.
- [Day 76](./daily-updates/day-76-converter-module-integrity-testing.md) covered LTspice and PSpice parser workflows, malformed `.sch` project pointers, and upload validation for paths with spaces and actual file extensions. The recorded Converter baseline was **19 passed**. Partial-output cleanup and destination-overwrite behavior were not claimed as fixed.
- [Day 77](./daily-updates/day-77-configuration-module-integrity-testing.md) documented workspace-probe preservation, atomic project-state writes, and malformed-INI/Unicode handling. No aggregate test count is claimed where the verified results did not provide one.
- [Day 78](./daily-updates/day-78-windows-packaging-compatibility-integrity-testing.md) documented UTF-8 atomic bootstrap configuration writing and legacy-encoding fallback. **Windows tests: 63 passed.** The installer was not built or launched because packaging utilities were unavailable.
- [Day 79](./daily-updates/day-79-ngspice-to-modelica-integrity-testing.md) covered project-relative `.lib` and `.sub` resolution, UTF-8 handling, dotted project names, and orphan continuation-line diagnostics. The module reported **7 passed**; actual Modelica compilation and OMEdit validation were not performed.

### Cross-Module Testing and Stabilization — Days 80–83

- [Day 80](./daily-updates/day-80-cross-module-integration-and-final-regression-testing.md) recorded a focused cross-module selection of **554 passed** and an initial full run of **1,290 passed, 11 failed, 32 skipped**.
- [Day 81](./daily-updates/day-81-cross-module-regression-stabilization-qt-and-ngspice.md) documented QApplication state restoration, bounded theme-transition waits, and Ngspice subprocess diagnostics and environment isolation.
- [Day 82](./daily-updates/day-82-full-repository-regression-and-shutdown-crash-investigation.md) identified a shared QApplication event-filter leak as a reproducible contributor to a mixed-suite shutdown crash, but not as the complete cause of the full-suite failure.
- [Day 83](./daily-updates/day-83-final-regression-debugging-test-isolation-and-technical-closure.md) recorded test-only event-filter cleanup and the remaining full-suite shutdown limitation.

# FOSSEE eSim Daily Updates – Day 84 to Day 93

### Day 84 – Final Regression Results Review

**Date:** 21 December 2026

- Reviewed and consolidated focused module-wise regression test results.
- Organised verification evidence for Frontend, Ngspice, Maker/HDL, Windows compatibility, configuration and cache modules.
- Reviewed the remaining full-suite execution limitation.

### Day 85 – Full-Suite Failure Analysis

**Date:** 22 December 2026

- Reviewed the full-suite test execution results.
- Investigated the native shutdown access violation observed after the pytest summary.
- Documented the unresolved issue without introducing speculative fixes.

### Day 86 – Repository Change Review

**Date:** 23 December 2026

- Reviewed modified and newly added repository files.
- Assessed implementation changes and associated regression tests.
- Reviewed Windows compatibility, configuration, converter, Frontend and Project Management changes.
- Prepared the repository change overview for final audit.

### Day 87 – Pull Request Preparation

**Date:** 24 December 2026

- Reviewed the repository contribution guidelines.
- Examined the current branch and worktree status.
- Reviewed existing upstream changes to identify possible overlap.
- Prepared the changes for pull-request review and coordination.

### Day 88 – Internship Report Preparation

**Date:** 25 December 2026

- Started organising the internship work into a formal technical report.
- Prepared the organisation and project overview.
- Documented the problem statement, verification challenges and proposed approach.

### Day 89 – Architecture and Testing Methodology Documentation

**Date:** 26 December 2026

- Documented the eSim software architecture and major components.
- Prepared descriptions of the development and testing tools.
- Documented the module-wise testing and verification methodology.

### Day 90 – Implementation and Verification Documentation

**Date:** 28 December 2026

- Documented implementation activities and module-wise verification results.
- Organised test execution screenshots and supporting evidence.
- Prepared the full-suite limitations and technical findings for the report.

### Day 91 – Conclusion and References

**Date:** 29 December 2026

- Prepared the conclusion and future scope sections.
- Documented major technical contributions and learning outcomes.
- Completed the references and bibliography.
- Reviewed the overall report structure.

### Day 92 – LaTeX Conversion and Mentor Review

**Date:** 30 December 2026

- Converted the internship report into LaTeX using Overleaf.
- Added IIT Bombay and FOSSEE logos to the title page.
- Adjusted the title-page layout, formatting and spacing.
- Compiled and reviewed the generated PDF.
- Submitted the LaTeX report to the mentor for review.

### Day 93 – Final Documentation and Internship Closure

**Date:** 31 December 2026

- Final documentation review and internship work closure.
- Review mentor feedback and incorporate requested report corrections, if received.
- Follow up on the pending pull-request clarification.
- Update the repository contribution status according to the actual progress.


### Verified Regression Results

| Test Suite or Validation | Result |
|---|---:|
| Project Management regression tests | 41 passed |
| Subcircuit suite | 93 passed |
| Ngspice Simulation suite | 98 passed |
| Frontend suite | 272 passed, 22 skipped |
| Maker suite | 571 passed, 10 skipped |
| Windows tests | 63 passed |
| Final full repository pytest summary | 1,302 passed, 32 skipped |

These are separate suite results and are not additive. **The final full repository run is not a successful process exit:** after pytest printed its summary, Python exited with the Windows access-violation code `0xC0000005` (`-1073741819`). The shutdown crash remains unresolved; the passing pytest summary must not be interpreted as complete full-suite success.

---

## 📅 Daily Development Log

Every working day is documented separately to maintain a transparent record of progress.

Each daily update may include:

- Tasks and objectives.
- Technical investigation.
- Implementation and testing.
- Errors encountered and debugging.
- Test results and observations.
- Next steps.

📁 Explore the [`daily-updates`](./daily-updates) folder for the complete development history.

---

## 🔬 Research & Documentation

The `research/` directory contains supporting research material, technical observations, and investigation notes related to the internship.

The `Meeting_notes/` directory maintains important discussions, guidance, decisions, and follow-up tasks from internship meetings.

These records help connect technical implementation with the overall project objectives.

---

## 🧠 What I'm Learning

This internship is helping me develop practical experience in:

- Working with an existing open-source codebase.
- Understanding software architecture and module dependencies.
- Writing and debugging Python code.
- Designing and executing automated tests.
- Investigating operating-system-specific issues.
- Working with simulation and development tools.
- Using Git branches and maintaining development history.
- Documenting technical work professionally.
- Understanding collaborative software development practices.

---

## 🔄 Development Workflow

My general workflow throughout this internship:

```text
Understand the Requirement
          ↓
Explore the Existing Codebase
          ↓
Identify the Problem
          ↓
Investigate Possible Causes
          ↓
Implement or Improve the Solution
          ↓
Run Automated Tests
          ↓
Analyse Test Results
          ↓
Document Daily Progress
          ↓
Plan the Next Milestone
```

---

## 🌱 Beyond the Code

I believe meaningful open-source contributions are not only about writing code.

They also involve:

- Asking the right technical questions.
- Understanding why something fails.
- Reading and analysing existing implementations.
- Testing assumptions instead of making guesses.
- Learning from feedback.
- Making improvements that are reliable and maintainable.

This repository represents that learning process.

---

## 🙏 Acknowledgement

I'm grateful to **FOSSEE, IIT Bombay**, for this opportunity to learn, explore, and contribute to an open-source engineering project.

Special thanks to my internship mentor and the FOSSEE team for their guidance, feedback, and support throughout this journey.

---

## 📌 Current Status

| Detail | Information |
|---|---|
| Internship | FOSSEE Semester Long Internship – Autumn 2026 |
| Organization | FOSSEE, IIT Bombay |
| Project | eSim |
| Major Task | Automation Circuit/Tasks Verification Strategy |
| Current Focus | Cross-Module Integrity, Windows Compatibility & Automated Test Reliability |
| Latest Verified Milestone | Project Management: 41 passed; full-suite shutdown access violation remains unresolved |
| Development Status | Completed |

**Next Focus:** Continue investigating the unresolved full-suite Python shutdown access violation while preserving the verified module results and documenting external-tool limitations.

---

<p align="center">
  <b>One Commit at a Time. One Problem at a Time. One Step Closer to Better Engineering.</b>
  <br/>
  <i>Documenting the journey, not just the destination.</i>
</p>