# AGENTS.md -- R&D AI Workflow Governance

- **Version:** `1.0.0`
- **Last Updated:** `2026-12-27`
- **Repository:** `gemini-rd-workflow` (`C:\Users\Owner\Documents\GitHub\gemini-rd-workflow`)
- **Profile:** Option B -- Full Governance & Lineage Pipeline

---

## 1. Mission & Workspace Isolation

This repository hosts deterministic governance templates, local hooks, lineage configs, and CI pipelines for hardware-adjacent R&D workflows (STM32 firmware, calibration logs, datasets, and HIL verification).

- **Cloud-Sync Isolation:** All local repos, STM32CubeIDE/CLion workspaces, and build outputs MUST remain strictly outside Google Drive and OneDrive synced paths.
- **Repo Separation:** `C:\Users\Owner\Documents\GitHub\Simulator` is isolated and read-only from this workspace unless explicitly scoped in a separate approved brief.
- **Coursework Isolation:** Never scan, read, or modify isolated coursework folders (`*ELM 4020*`, `*ELM 4310*`, `*Python*`).

---

## 2. Deny-First Tool Permissions

Default agent posture is **READ-ONLY**. Any file write, deletion, shell state change, or network call is **DENIED** unless explicitly authorized in the active task brief (`ALLOWED_WRITE_PATHS`).

| Action Category | Default | Policy / Enforcement |
|---|---|---|
| Read files in-repo | **ALLOW** | Strictly inside repo root; never print secrets or tokens |
| Write docs / templates / configs | **DENY** | Allowed only when path is listed in `ALLOWED_WRITE_PATHS` |
| Edit protected build / firmware files | **DENY** | Hard-blocked (`.c`, `.h`, `.cpp`, `.hpp`, `.ioc`, `.ld`, `.s`, `.S`, `Makefile`, `CMakeLists.txt`, `*.cmake`, `CMakePresets.json`, `dvc.lock`); output manual `EDIT` proposals only |
| Mutate immutable ADRs (`docs/adr/`) | **DENY** | Supersede-only; never edit accepted ADRs in place |
| Run unapproved shell / git pushes | **DENY** | No `git push`, branch protection edits, or credential commands |

### Human-Owned Actions (Never Automate)

- Publishing remotes and configuring GitHub UI branch protection
- Provisioning DVC remote credentials
- Running security configuration audits
- Executing physical HIL bench verification

### Runtime Guardrails

- `MAX_WORKERS: 1` (hard cap `2`; never spawn an internal `@verifier`).
- **Two-Strike Rule:** Stop and report `STATUS: NEEDS_INPUT` after two failed attempts on the same blocker.

---

## 3. Progressive Disclosure Index (Load Only When Needed)

Do not preload deep specifications into context. Read only the reference matching the active task:

| Path | Scope & Purpose | Rollout Stage |
|---|---|---|
| `docs/sdd/` | Spec-Driven Development templates (6 required fields, 3-tier decision rights) | Phase 1.3 |
| `.githooks/` | Local `prepare-commit-msg` & protected-file guardrails | Phase 1.4 |
| `docs/adr/` | Immutable, supersede-only Architecture Decision Records | Phase 2.1 |
| `dvc.yaml` / `dvc.lock` | Hash-locked provenance for datasets, calibration logs, & weights | Phase 2.4 |
| `.github/workflows/` | Fail-fast CI pipeline (Stages 1-4, Stage 7) | Phase 3 |
| `test/` | Headless host unit tests (Unity + CMock) | Phase 3 (Stage 3) |
| `docs/hil/` | Manual HIL bench verification checklist & artifact capture template | Phase 3 (Stage 6) |

---

## 4. Commit Hygiene & Fail-Fast CI Contract

- **Commit Trailers (Required):** Every commit must include `Assisted-by:` (or `Co-authored-by:`) and `Signed-off-by:` trailers (audited in CI).
- **Active CI Order:**
  1. **Stage 1 -- Lint (`<30s`):** `vale`, `markdownlint-cli2`, `lychee`. Manual override `[skip-lint-override]` requires justification, reviewer sign-off, and remediation tracking; ADR immutability and commit trailer audits still run.
  2. **Stage 2 -- Static Analysis:** `cppcheck` only (+ MISRA C addon).
  3. **Stage 3 -- Host Unit Tests:** Unity + CMock.
  4. **Stage 4 -- Cross-Compile:** CMake/Ninja + `arm-none-eabi-gcc` (`-Wall -Wextra -Werror` + map/Flash/RAM gates).
  5. **Stage 6 -- HIL Verification:** Manual human-owned gate.
  6. **Stage 7 -- Release:** Tagged, checksum-verified release with incremental SLSA L2-3 provenance.
- **Explicit Back Burner (Do Not Implement):** Clang-Tidy, GoogleTest, Stage 5 Automated CI Flash, Stage 6 Automated HIL Runner, Full OIDC / SLSA Level 4.

---

## 5. Maintenance Rule

Keep root `AGENTS.md` strictly under **200 lines**. Move detailed procedures into `docs/` and link them in Section 3. Bump the semantic `Version` header on every policy change.
