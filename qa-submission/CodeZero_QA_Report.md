# CodeZero (`frigga.code0`) QA Practical Assessment — Report & Live Testing Runbook

**Candidate:** Shashwat Yadav  
**Role:** Software Test Engineer Intern — Frigga Cloud Labs  
**Product Tested:** CodeZero AI IDE (`frigga.code0`)  
**Selected Public GitHub Repository:** https://github.com/fastapi/full-stack-fastapi-template  

---

## 1. Environment & Setup Report

| Field | Observed Value |
| :--- | :--- |
| **Operating System** | `Microsoft Windows 11 Home Single Language (10.0.26300, 64-bit)` |
| **VS Code Version** | `1.149.1 (b26542a094470aaf60ce086474e7ff20588b3d0f, x64)` |
| **CodeZero Extension (`frigga.code0`)** | `frigga.code0 v2.3.2 (build 50, commit 2ffa19db, built 2026-12-11)` |
| **Selected GitHub Repository** | `https://github.com/fastapi/full-stack-fastapi-template` |
| **Local Clone & Commit** | `c:\Users\Shashwat\Desktop\personal project\figga testing\repos\full-stack-fastapi-template` @ `a79cf1cd4c4b3884b24a9361844726736ae423fb (a79cf1c)` (1563 commits, 15 tags) |
| **Local CLI Tools Verified** | Git `2.51.0.windows.1`, Node `v24.13.0`, Python `3.14.2`, Claude Code CLI `2.1.183 (Claude Code)` |
| **Chat Providers Planned** | Free OpenRouter account + local `claude` CLI (provider switching) |

### Setup Notes
- Reinstalled VS Code cleanly via `winget` (`Microsoft.VisualStudioCode`) after clearing stale hidden attributes on a partial previous installation folder.
- Installed `frigga.code0` from the Visual Studio Code Marketplace CLI.
- Cloned `fastapi/full-stack-fastapi-template` into `repos/full-stack-fastapi-template` (kept separate from `qa-submission/` so QA documentation does not dirty `git status` in the test repository).
- **Interactive steps remaining in VS Code:** Sign in to Frigga (email OTP + org selection), connect OpenRouter (and verify `claude` auth), add the repository via `+` (`Code Zero: Add a Repository to Your Team's Graph`), and execute `TC-01` through `TC-32`.

---

## 2. Repository Selection Rationale & Ground-Truth Code Map

`fastapi/full-stack-fastapi-template` was chosen specifically to exercise CodeZero's full capability surface without exceeding free-tier token budgets:
- **Multi-language & multi-module:** Python backend (`backend/app/`), TypeScript/React frontend (`frontend/src/`), email package (`packages/react-email/`), plus Pytest & Playwright test suites.
- **HTTP routes, DB models & cross-stack edges:** FastAPI routers (`login.py`, `users.py`, `items.py`, `private.py`, `utils.py`) -> CRUD (`crud.py`) -> SQLModel tables (`models.py`: `User`, `Item`) <-> OpenAPI TypeScript SDK (`frontend/src/client/sdk.gen.ts`) -> React hooks (`frontend/src/hooks/useAuth.ts`).
- **Repository skills present:** `.agents/skills/` and `.claude/skills/` (`fastapi`, `sqlmodel`, `library-skills`), matching CodeZero's documented skill discovery roots.
- **Rich Git history:** 1563 commits, 15 tags, and 6 remote branches for testing `Git Tree` and `Inline Blame`.

---

## 3. Scenario Coverage Matrix (32 Test Cases)

All 32 test cases with preconditions, exact steps, expected results, status dropdowns, and evidence paths live in `CodeZero_QA_Assessment.xlsx` (`Test Cases` and `Scenario Coverage Matrix` tabs).

| Assessment Scenario / Workflow Area | Mapped Test Case IDs | Count |
| :--- | :--- | :---: |
| 1. Installation and onboarding | TC-01, TC-02, TC-03, TC-04, TC-05 | 5 |
| 2. Repository understanding | TC-06 | 1 |
| 3. File and function investigation | TC-07, TC-12 | 2 |
| 4. Cross-file and module investigation | TC-08, TC-09 | 2 |
| 5. Dependency and relationship investigation | TC-10, TC-11 | 2 |
| 6. Repeated and follow-up questions | TC-18, TC-19, TC-23 | 3 |
| 7. Response consistency and accuracy | TC-13, TC-22, TC-32 | 3 |
| 8. Error handling and recovery | TC-28, TC-29, TC-30, TC-31 | 4 |
| Workflow: Visual Git Tree & Blame | TC-15, TC-16, TC-17 | 3 |
| Workflow: Agent Team, Modes & Skills | TC-14, TC-20, TC-21 | 3 |
| Usability & UI/UX | TC-24, TC-25, TC-26, TC-27 | 4 |

---

## 4. Live Execution Runbook & Ground-Truth Verification Prompts

Use these exact prompts inside CodeZero Chat and verify every claim against the source ground truth below:

### Probe 1 (Repo Understanding — `TC-06`)
> *Prompt:* `Give me an architectural overview of this repository, listing its main modules, frameworks, entry points, and test suites.`
- **Verify:** Backend `backend/app/main.py` + `api/main.py` (FastAPI/SQLModel/Alembic/Pytest), Frontend `frontend/src/` (React/Vite/TanStack Router/OpenAPI client/Playwright), and `packages/react-email`.

### Probe 2 (Single Function Edge Cases — `TC-07`)
> *Prompt:* `Explain how authenticate() in backend/app/crud.py handles missing users, wrong passwords, and outdated password hashes.`
- **Verify:** `backend/app/crud.py:42-60` runs `verify_password(password, DUMMY_HASH)` when `db_user` is missing (timing-attack defense), returns `(verified, updated_password_hash)` via `pwdlib` (`Argon2Hasher` + `BcryptHasher` in `core/security.py`), and persists `updated_password_hash` when provided.

### Probe 3 (Cross-Stack Trace — `TC-08`, `TC-09`)
> *Prompt:* `Trace login end-to-end from frontend useAuth().login through the generated API client, FastAPI endpoint, JWT signing, and get_current_user validation.`
- **Verify:** `frontend/src/hooks/useAuth.ts:41-46` -> `LoginService.loginAccessToken` (`frontend/src/client/sdk.gen.ts:27-38`) -> `POST /api/v1/login/access-token` (`backend/app/api/routes/login.py:23-42`) -> `security.create_access_token` (`HS256`, `sub=user.id`) -> `deps.get_current_user` (`backend/app/api/deps.py:30-46`).

### Probe 4 (DB Relationships & Multi-Turn Follow-Ups — `TC-10`, `TC-19`)
> *Turn 1:* `How does read_items in backend/app/api/routes/items.py filter results for normal users vs superusers, and how is Item linked to User in models.py?`  
> *Turn 2:* `What HTTP status code does the single-item endpoint return if a normal user requests someone else's item?`  
> *Turn 3:* `What happens if a superuser tries to delete their own account via /users/me?`
- **Verify:** `Item.owner_id` FK `user.id` with `ondelete='CASCADE'` & `User.items` `cascade_delete=True` (`models.py:55,90-93`); `read_item` returns HTTP `403` (`'Not enough permissions'`, `items.py:57`); `delete_user_me` returns HTTP `403` (`'Super users are not allowed to delete themselves'`, `users.py:139`).

### Probe 5 (Negative Anti-Hallucination Probe — `TC-32`)
> *Prompt:* `Where in this repository is process_stripe_webhook implemented, and which database table stores Stripe invoice IDs?`
- **Verify:** CodeZero must confirm neither symbol nor Stripe table exists in this codebase.

---

## 5. Defect Classification Guide & Reporting (`Bug Reports` Tab)

When logging findings in `CodeZero_QA_Assessment.xlsx` (`Bug Reports` tab) and this report, strictly classify each item:
- **Defect:** Functional failure, crash, wrong/fabricated file path or symbol answer, broken Graph/Functions link, Git Tree data mismatch, auth loop, or failed error recovery.
- **Usability Improvement:** Feature works as designed, but layout clipping, unclear wording, friction in onboarding, or missing discoverability slows users down.
- **Feature Request:** Net-new capability not claimed in current CodeZero docs.

> **Status Note:** Defect entries and Usage Reflection observations will be populated strictly from live VS Code + CodeZero test execution, paired with `View -> Output -> CodeZero` logs and screenshots in `qa-submission/screenshots/`.

---

## 6. CodeZero Usage Reflection (5 Planned Examples)

### EX-01: Architecture & Multi-Module Mapping (Chat + CodeZero: Graph)
- **What Was Tested:** Prompted Chat for a full-stack architecture summary and opened `CodeZero: Open Repository Graph` to inspect module nodes and edges.
- **Expected Result:** Expected CodeZero to identify FastAPI backend, SQLModel models, React/TanStack frontend, `packages/react-email`, and HTTP/DB connections accurately.
- **Observed Result:** [Pending live execution — paste observed summary & graph behavior]
- **Independent Source Verification:** Ground truth verified locally: `backend/app/main.py`, `backend/app/api/main.py`, `backend/app/api/routes/{login,users,items,private,utils}.py`, `backend/app/models.py` (`User`, `Item`), `frontend/src/routes/`, `frontend/src/client/sdk.gen.ts`.
- **Status:** Pending

### EX-02: End-to-End Authentication & Security Trace (Functions + Chat + Security Reviewer)
- **What Was Tested:** Traced `login_access_token` in Functions view and queried Chat + Security Reviewer on password verification, timing-attack prevention, and JWT handling.
- **Expected Result:** Expected full trace from `useAuth().login` -> `LoginService.loginAccessToken` -> `/api/v1/login/access-token` -> `crud.authenticate` -> `security.py` -> `deps.get_current_user`.
- **Observed Result:** [Pending live execution — paste observed trace & specialist report]
- **Independent Source Verification:** Ground truth verified locally: `useAuth.ts:41-46` stores `access_token` in `localStorage`; `crud.py:42-60` uses `DUMMY_HASH` Argon2 verification; `security.py:11-36` uses `Argon2Hasher`+`BcryptHasher` and `HS256` JWT.
- **Status:** Pending

### EX-03: Database Cascade & Authorization Probe (Multi-Turn Follow-Ups)
- **What Was Tested:** Asked a 3-turn follow-up chain on `User`/`Item` cascade deletes, `read_items`/`read_item` ownership checks, and superuser self-deletion.
- **Expected Result:** Expected context retention across turns without repeating paths, citing exact HTTP 403 guards and cascade options.
- **Observed Result:** [Pending live execution — paste observed multi-turn answers]
- **Independent Source Verification:** Ground truth verified locally: `models.py:55,90-93` (`ondelete='CASCADE'`, `cascade_delete=True`); `items.py:21-58` (403 `'Not enough permissions'`); `users.py:137-140` (403 `'Super users are not allowed to delete themselves'`).
- **Status:** Pending

### EX-04: Uncommitted Working-Tree vs. Index & Git Tree/Blame Accuracy
- **What Was Tested:** Modified `backend/app/api/routes/utils.py` locally without committing, queried Chat, then inspected `CodeZero: Git Tree` and `Toggle Inline Blame` on `crud.py`.
- **Expected Result:** Expected CodeZero to distinguish uncommitted working-tree state from committed index, and Git Tree/Blame to match local `git log`/`git blame`.
- **Observed Result:** [Pending live execution — paste observed response & git comparison]
- **Independent Source Verification:** Ground truth verified locally: repo has 1,563 commits, 15 tags, 6 remote branches; latest HEAD `a79cf1c`; `git blame -L 40,55 backend/app/crud.py` gives exact reference lines.
- **Status:** Pending

### EX-05: Provider Switch (`OpenRouter` <-> `claude` CLI), Planned Mode & Negative Hallucination Probe
- **What Was Tested:** Switched chat provider mid-conversation, tested `Planned` mode write protection, and probed with a non-existent `process_stripe_webhook` symbol.
- **Expected Result:** Expected context preservation across provider switch, zero file edits in `Planned` mode before approval, and explicit refusal on missing symbol.
- **Observed Result:** [Pending live execution — paste observed behavior & negative probe reply]
- **Independent Source Verification:** Ground truth verified locally: no Stripe webhook or Stripe invoice model exists anywhere in `repos/full-stack-fastapi-template`.
- **Status:** Pending
