# Frigga Cloud — CodeZero (`frigga.code0`) QA Practical Assessment

**Candidate:** Shashwat Yadav  
**Role:** Software Test Engineer Intern — Frigga Cloud Labs  
**Product Under Test:** [CodeZero AI IDE (`frigga.code0`)](https://marketplace.visualstudio.com/items?itemName=frigga.code0) `v2.3.2`  
**Selected Testing Environment (Public GitHub Repo):** https://github.com/fastapi/full-stack-fastapi-template (`a79cf1c`)

> **Current Status:** Environment setup, repository cloning, 32 structured test cases, scenario coverage matrix, and report templates are ready (`Pending` live execution in VS Code). Final submission requires executing `TC-01`–`TC-32` inside VS Code after Frigga + OpenRouter/`claude` onboarding, adding screenshots under `qa-submission/screenshots/`, and recording observed defects/usage reflections.

---

## Repository Contents

- [`qa-submission/CodeZero_QA_Assessment.xlsx`](qa-submission/CodeZero_QA_Assessment.xlsx) — Workbook with 6 tabs:
  - `Overview & Environment` (verified OS, VS Code `1.149.1`, `frigga.code0 v2.3.2`, CLI tools, auto-calculated KPI dashboard)
  - `Scenario Coverage Matrix` (maps all 8 required assessment scenarios + Git Tree, Agent Workflows, and Usability)
  - `Test Cases` (`TC-01` through `TC-32`, with status dropdowns and evidence references)
  - `Bug Reports` (classification into `Defect`, `Usability Improvement`, and `Feature Request`)
  - `Usage Reflection (Examples)` (`EX-01` through `EX-05` with source ground-truth references)
  - `Retesting & Regression`
- [`qa-submission/CodeZero_QA_Report.md`](qa-submission/CodeZero_QA_Report.md) — Environment & setup report, test repo rationale, scenario matrix, and copy-paste verification runbook.
- [`qa-submission/CodeZero_QA_Report.pdf`](qa-submission/CodeZero_QA_Report.pdf) — PDF summary report.
- [`qa-submission/screenshots/`](qa-submission/screenshots/README.txt) — Evidence folder for captured screenshots and screen recordings.

---

## Verified Environment Details

| Component | Details |
| :--- | :--- |
| **OS** | Microsoft Windows 11 Home Single Language (`10.0.26300`, 64-bit) |
| **VS Code** | `1.149.1` (`b26542a094470aaf60ce086474e7ff20588b3d0f`, `x64`) |
| **CodeZero Extension** | `frigga.code0` `v2.3.2` (build `50`, commit `2ffa19db90b44d05009f595b8915ee62106ded08`) |
| **Test Repo Clone** | `https://github.com/fastapi/full-stack-fastapi-template` @ `a79cf1c` (`1,563` commits, `15` tags, `6` remote branches) |
| **Local Tools** | Git `2.51.0.windows.1`, Node `v24.13.0`, Python `3.14.2`, Claude Code CLI `2.1.183` |
