# Codex Project Portable Backup Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build, encrypt, publish, and document a conflict-safe migration package containing exactly 21 top-level `htmldataconclusion` Codex conversations plus one explicitly approved indexed subagent conversation and the approved portable Codex customization subset.

**Architecture:** A dedicated local migration repository contains Python 3.11+ selection, manifest, TOML, archive, and restore modules with PowerShell entry points. The real payload is staged outside Git, encrypted with `age` v1.3.1, locally decrypted and hash-verified, then uploaded only as a GitHub Release asset to a newly created private repository.

**Tech Stack:** Python 3.11+ standard library, `tomlkit==0.15.1`, Windows PowerShell 5.1 wrappers, `age` v1.3.1, GitHub CLI, GitHub Releases, `unittest`.

---

## File Map

Implementation repository: `C:\Users\admin\Documents\codex-htmldataconclusion-migration`

- `README.md`: repository purpose, privacy boundary, release download summary.
- `HANDOFF-NEW-PC.md`: complete new-computer restore and acceptance instructions.
- `.gitignore`: excludes keys, plaintext staging, archives, virtual environments, and runtime reports.
- `requirements.txt`: pins `tomlkit==0.15.1`.
- `src/codex_migration/__init__.py`: package marker.
- `src/codex_migration/models.py`: immutable manifest/session/asset records.
- `src/codex_migration/selection.py`: selects the exact 22-ID allowlist, records source kind, excludes unapproved subagents, and resolves referenced assets.
- `src/codex_migration/portable.py`: copies approved customization directories and blocks sensitive files/content.
- `src/codex_migration/config_portable.py`: TOML allowlist extraction and conflict-safe merge.
- `src/codex_migration/archive.py`: hashing, manifest, deterministic tar creation, `age` encryption and verification.
- `src/codex_migration/restore.py`: preflight, conflict detection, transactional restore and rollback.
- `scripts/build_backup.py`: old-computer CLI entry point.
- `scripts/restore_backup.py`: new-computer CLI entry point.
- `scripts/build-backup.ps1`: PowerShell wrapper that locates Python and pinned `age`.
- `scripts/restore.ps1`: PowerShell restore wrapper.
- `tests/test_selection.py`: session and asset selection tests.
- `tests/test_portable.py`: portable-directory and sensitive-scan tests.
- `tests/test_config_portable.py`: TOML allowlist and merge tests.
- `tests/test_archive.py`: deterministic manifest/archive/encryption tests.
- `tests/test_restore.py`: no-overwrite, merge, rollback and path-change tests.
- `tests/run-tests.ps1`: stable test launcher that adds `src` to `PYTHONPATH`.
- `vendor/tomlkit-0.15.1-py3-none-any.whl`: pinned offline TOML dependency.

Runtime-only files outside Git:

- Private key: `C:\Users\admin\Documents\Codex-Migration-Key\codex-htmldataconclusion-age-key.txt`
- Recipient: `C:\Users\admin\Documents\Codex-Migration-Key\codex-htmldataconclusion-age-recipient.txt`
- Output: `C:\Users\admin\Documents\Codex-Migration-Output\codex-htmldataconclusion-portable-YYYYMMDD-HHMMSSZ.tar.age`

### Task 1: Initialize the Local Migration Repository

**Files:**
- Create: all directories from the file map
- Create: `.gitignore`
- Create: `requirements.txt`
- Create: `src/codex_migration/__init__.py`
- Create: `tests/run-tests.ps1`

- [ ] **Step 1: Create a local-only repository**

Run:

```powershell
$repo = 'C:\Users\admin\Documents\codex-htmldataconclusion-migration'
New-Item -ItemType Directory -Path $repo
git -C $repo init -b main
New-Item -ItemType Directory -Path "$repo\src\codex_migration","$repo\scripts","$repo\tests","$repo\vendor"
```

Expected: a Git repository with no remote; do not create the GitHub repository yet.

- [ ] **Step 2: Add hard exclusions**

Create `.gitignore` with:

```gitignore
.venv/
__pycache__/
*.pyc
*.age
*.tar
*.zip
*.jsonl
*.key
*age-key*.txt
staging/
output/
reports/private/
```

Create `requirements.txt` with:

```text
tomlkit==0.15.1
```

Create an empty `src/codex_migration/__init__.py` and `tests/run-tests.ps1` with:

```powershell
param([string]$Pattern = 'test*.py')
$repo = Split-Path -Parent $PSScriptRoot
$env:PYTHONPATH = Join-Path $repo 'src'
& "$repo\.venv\Scripts\python.exe" -m unittest discover -s "$repo\tests" -p $Pattern -v
exit $LASTEXITCODE
```

- [ ] **Step 3: Vendor the pinned TOML wheel and verify installation**

Run:

```powershell
py -3 -m pip download --only-binary=:all: --no-deps tomlkit==0.15.1 -d "$repo\vendor"
py -3 -m venv "$repo\.venv"
& "$repo\.venv\Scripts\python.exe" -m pip install --no-index --find-links "$repo\vendor" tomlkit==0.15.1
& "$repo\.venv\Scripts\python.exe" -c "import tomlkit; print(tomlkit.__version__)"
```

Expected: output `0.15.1`.

- [ ] **Step 4: Commit repository skeleton**

```powershell
git -C $repo add .gitignore requirements.txt vendor src/codex_migration/__init__.py tests/run-tests.ps1
git -C $repo commit -m "chore: initialize migration repository"
```

### Task 2: Select Exactly 22 Approved Sessions

**Files:**
- Create: `src/codex_migration/models.py`
- Create: `src/codex_migration/selection.py`
- Create: `tests/test_selection.py`

- [ ] **Step 1: Write failing selection tests**

Tests must create temporary `sessions`, `archived_sessions`, and `session_index.jsonl` fixtures and assert:

```python
selected = select_sessions(codex_root, project_root, expected_count=2)
self.assertEqual([item.thread_id for item in selected], ["root-active", "root-archived"])
self.assertNotIn("subagent", {item.thread_id for item in selected})
self.assertEqual(len(build_filtered_index(codex_root, selected)), 2)
```

Also assert that a count mismatch raises `SelectionError` before any copy occurs.

- [ ] **Step 2: Run the focused tests and confirm failure**

Run:

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_selection.py'
```

Expected: import or missing-function failures.

- [ ] **Step 3: Implement structured JSONL selection**

Implement `select_sessions()` to:

1. Parse every index line with `json.loads` and build an ID-to-line map.
2. Read only the first JSON object from each session file for `session_meta`.
3. Require exact normalized `cwd` equality with `C:\Users\admin\Documents\htmldataconclusion`.
4. Require the thread ID to exist in `session_index.jsonl`.
5. Preserve active/archived bucket and relative path.
6. Exclude all subagents during automatic discovery.
7. When `required_thread_ids` is supplied, treat it as the exact approved allowlist and permit a subagent only when its exact ID is present.
8. Record `source_kind` as `top_level` or `approved_subagent`, sort by index order, and require `expected_count == 22` for the real run.

Use immutable records:

```python
@dataclass(frozen=True)
class SessionRecord:
    thread_id: str
    source_kind: str
    bucket: str
    source_path: Path
    relative_path: Path
    index_line: str
    size: int
    sha256: str
```

- [ ] **Step 4: Run tests and commit**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_selection.py'
git -C $repo add src/codex_migration/models.py src/codex_migration/selection.py tests/test_selection.py
git -C $repo commit -m "feat: select indexed project sessions"
```

Expected: all selection tests pass.

### Task 3: Resolve Referenced Assets Only

**Files:**
- Modify: `src/codex_migration/selection.py`
- Modify: `tests/test_selection.py`

- [ ] **Step 1: Add failing asset-closure tests**

Create JSONL events containing nested lists and objects with strings referencing files under `attachments`, `generated_images`, and `visualizations`. Assert that `select_assets()`:

```python
assets = select_assets(codex_root, selected_sessions)
self.assertEqual({a.relative_path.as_posix() for a in assets}, {
    "attachments/input.pdf",
    "generated_images/result.png",
})
```

Also assert rejection of `..` traversal, paths outside `.codex`, missing local files, and unreferenced files.

- [ ] **Step 2: Run tests and confirm failure**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_selection.py'
```

- [ ] **Step 3: Implement recursive structured extraction**

Parse each JSONL line with `json.loads`, recursively visit string leaves, normalize Windows and forward-slash paths, and accept only resolved files contained by these roots:

```python
ALLOWED_ASSET_DIRS = ("attachments", "generated_images", "visualizations")
```

Deduplicate by resolved source path and record source thread IDs without downloading external URLs.

- [ ] **Step 4: Run tests and commit**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_selection.py'
git -C $repo add src/codex_migration/selection.py tests/test_selection.py
git -C $repo commit -m "feat: collect referenced conversation assets"
```

### Task 4: Copy Portable Customizations and Block Secrets

**Files:**
- Create: `src/codex_migration/portable.py`
- Create: `tests/test_portable.py`

- [ ] **Step 1: Write failing portable-content tests**

Tests must verify inclusion of regular files below `skills`, `rules`, and `pets`; zero automations for an empty directory; and rejection of symlinks, reparse points, `.env`, `.pem`, `.key`, `.pfx`, `.p12`, and text containing credential patterns.

The scanner must return only file path, rule ID, and line number, never the matched secret value.

- [ ] **Step 2: Run tests and confirm failure**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_portable.py'
```

- [ ] **Step 3: Implement portable-directory selection**

Use:

```python
PORTABLE_DIRS = ("skills", "rules", "pets")
BLOCKED_SUFFIXES = (".env", ".pem", ".key", ".pfx", ".p12")
TEXT_SUFFIXES = (".md", ".txt", ".toml", ".json", ".yaml", ".yml", ".py", ".ps1", ".js", ".ts")
```

Sensitive rules must cover PEM private-key headers, GitHub tokens, OpenAI-style keys, and assignments whose key contains `password`, `secret`, `token`, or `api_key`. Stop the build on any unresolved hit.

For `automations`, include only structured files whose target path exactly matches the project root. The real preflight expects zero current automation files and stops if that fact changes without a project match.

- [ ] **Step 4: Run tests and commit**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_portable.py'
git -C $repo add src/codex_migration/portable.py tests/test_portable.py
git -C $repo commit -m "feat: select portable Codex customizations"
```

### Task 5: Generate and Merge the Sanitized TOML Configuration

**Files:**
- Create: `src/codex_migration/config_portable.py`
- Create: `tests/test_config_portable.py`

- [ ] **Step 1: Write failing allowlist tests**

Build a fixture containing safe desktop/plugin settings plus forbidden provider URLs, project paths, notify commands, environment values, and memory settings. Assert:

```python
portable = extract_portable_config(source_toml)
self.assertEqual(portable["personality"], "pragmatic")
self.assertTrue(portable["plugins"]["github@openai-curated"]["enabled"])
self.assertNotIn("model_provider", portable)
self.assertNotIn("projects", portable)
self.assertNotIn("shell_environment_policy", portable)
```

Add merge tests proving existing target values win, absent safe values are added, and forbidden sections never appear.

- [ ] **Step 2: Run tests and confirm failure**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_config_portable.py'
```

- [ ] **Step 3: Implement TOML operations with `tomlkit`**

Lock the allowlist to the approved design:

```python
ROOT_KEYS = {"model_reasoning_effort", "disable_response_storage", "personality", "service_tier"}
DESKTOP_BLOCKED = {"defaultTerminalLocation"}
ALLOW_WINDOWS = {"sandbox"}
```

Copy desktop scalar keys except blocked keys, `desktop.open-in-target-preferences.global`, the three appearance sections, `windows.sandbox`, and `plugins.*.enabled`. Reject resulting strings containing absolute user paths, URL schemes, token-like values, or forbidden key names.

- [ ] **Step 4: Run tests and commit**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_config_portable.py'
git -C $repo add src/codex_migration/config_portable.py tests/test_config_portable.py
git -C $repo commit -m "feat: sanitize portable Codex config"
```

### Task 6: Build a Deterministic Manifest and Encrypted Archive

**Files:**
- Create: `src/codex_migration/archive.py`
- Create: `scripts/build_backup.py`
- Create: `scripts/build-backup.ps1`
- Create: `tests/test_archive.py`

- [ ] **Step 1: Write failing archive tests**

Tests must verify stable sorted manifest entries, SHA-256 for every staged file, no absolute source path outside the internal manifest metadata, deterministic tar member order, and subprocess failure propagation from a fake `age` executable.

- [ ] **Step 2: Run tests and confirm failure**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_archive.py'
```

- [ ] **Step 3: Implement staging, manifest and encryption**

The build command must require:

```text
--codex-root C:\Users\admin\.codex
--project-root C:\Users\admin\Documents\htmldataconclusion
--expected-thread-count 22
--recipient-file C:\Users\admin\Documents\Codex-Migration-Key\codex-htmldataconclusion-age-recipient.txt
--output-dir C:\Users\admin\Documents\Codex-Migration-Output
```

Create a fresh timestamped staging directory, copy only preflight-approved files, write `manifest.json`, `session_index.jsonl`, `portable-config.toml`, and internal `SHA256SUMS.txt`, then create a PAX tar with sorted names and normalized metadata. Run `age.exe -R recipient.txt -o output.tar.age input.tar` without placing secret material in arguments.

- [ ] **Step 4: Run tests and commit**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_archive.py'
git -C $repo add src/codex_migration/archive.py scripts/build_backup.py scripts/build-backup.ps1 tests/test_archive.py
git -C $repo commit -m "feat: build encrypted migration archive"
```

### Task 7: Implement Conflict-Safe Restore and Rollback

**Files:**
- Create: `src/codex_migration/restore.py`
- Create: `scripts/restore_backup.py`
- Create: `scripts/restore.ps1`
- Create: `tests/test_restore.py`

- [ ] **Step 1: Write failing restore tests**

Tests must cover:

- successful merge into an initialized target `.codex`;
- same path/same hash skip;
- same path/different hash abort before writes;
- duplicate thread ID/different index line abort;
- existing config value wins;
- rollback restores index/config and removes only files created by this run;
- different Windows username does not rewrite JSONL session history.

- [ ] **Step 2: Run tests and confirm failure**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_restore.py'
```

- [ ] **Step 3: Implement two-phase restore**

Phase 1 performs complete validation and conflict discovery without writes. Phase 2 creates `restore-backup-YYYYMMDD-HHMMSSZ`, records every target mutation, copies only absent files, atomically replaces merged index/config via sibling temporary files, and rolls back recorded mutations on any exception.

The restore CLI must require Codex to be closed and must never touch `auth*.json`, global-state JSON, SQLite state, memory databases, logs, caches, or unrelated sessions.

- [ ] **Step 4: Run tests and commit**

```powershell
& "$repo\tests\run-tests.ps1" -Pattern 'test_restore.py'
git -C $repo add src/codex_migration/restore.py scripts/restore_backup.py scripts/restore.ps1 tests/test_restore.py
git -C $repo commit -m "feat: restore migration package safely"
```

### Task 8: Write Repository and New-Computer Handoff Documentation

**Files:**
- Create: `README.md`
- Create: `HANDOFF-NEW-PC.md`

- [ ] **Step 1: Write `README.md`**

Document the private-repository purpose, exact 22-thread scope, excluded sensitive/global data, release asset naming, SHA verification, and the rule that the private key is never stored in GitHub.

- [ ] **Step 2: Write `HANDOFF-NEW-PC.md`**

Include exact steps to install Codex and Python 3.11+, log in, clone the private repo, download the Release asset, transfer the private key separately, close Codex, run `scripts\restore.ps1`, inspect the conflict report, relaunch Codex, and verify three active plus three archived conversations.

Include the `codex resume` picker as the fallback when the desktop sidebar does not rebuild project associations, while stating that raw conversation recovery and UI association are separate acceptance results.

- [ ] **Step 3: Run documentation and secret scans**

```powershell
git -C $repo grep -n -I -E 'BEGIN .*PRIVATE KEY|gh[opusr]_[A-Za-z0-9_]{20,}|sk-[A-Za-z0-9_-]{20,}|password\s*[:=]'
git -C $repo diff --check
```

Expected: no credential matches and no whitespace errors.

- [ ] **Step 4: Commit documentation**

```powershell
git -C $repo add README.md HANDOFF-NEW-PC.md
git -C $repo commit -m "docs: add new computer migration handoff"
```

### Task 8A: Apply the Approved 21+1 Scope Amendment

**Files:**
- Modify: `src/codex_migration/models.py`
- Modify: `src/codex_migration/selection.py`
- Modify: `src/codex_migration/archive.py`
- Modify: `scripts/build_backup.py`
- Modify: `scripts/build-backup.ps1`
- Modify: `tests/test_selection.py`
- Modify: `tests/test_archive.py`
- Modify: `README.md`

- [ ] **Step 1: Write failing tests for the explicit subagent allowlist and source counts**

Add tests proving that default discovery still excludes an indexed subagent, while an exact required-ID set can include it and records `source_kind == "approved_subagent"`. Add a validation test requiring exactly 21 `top_level` records and one `approved_subagent` record for the real build.

- [ ] **Step 2: Run the focused tests and confirm failure**

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "$repo\tests\run-tests.ps1" -Pattern test_selection.py
```

Expected: the new explicit-allowlist test fails because the current selector filters every subagent.

- [ ] **Step 3: Implement the minimal allowlist and manifest change**

Add `source_kind: str` to `SessionRecord`. In `select_sessions()`, keep the existing subagent filter when `required_thread_ids is None`; when an exact required set is present, allow only IDs in that set and record their source kind. Add `validate_source_counts()` and call it from `build_backup.py` with required CLI values `--expected-top-level-count 21` and `--expected-subagent-count 1`. Include `source_kind` in each session manifest entry.

- [ ] **Step 4: Update the PowerShell wrapper and repository documentation**

Add `ExpectedTopLevelCount = 21` and `ExpectedSubagentCount = 1` parameters to `scripts/build-backup.ps1`. Update `README.md` to describe 22 approved conversations as 21 top-level plus one explicitly approved indexed subagent, while keeping the ID and title out of Git.

- [ ] **Step 5: Run focused and full tests, scan, and commit**

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "$repo\tests\run-tests.ps1" -Pattern test_selection.py
powershell -NoProfile -ExecutionPolicy Bypass -File "$repo\tests\run-tests.ps1"
git -C $repo diff --check
git -C $repo add src/codex_migration/models.py src/codex_migration/selection.py src/codex_migration/archive.py scripts/build_backup.py scripts/build-backup.ps1 tests/test_selection.py tests/test_archive.py README.md
git -C $repo commit -m "feat: allow explicitly approved indexed subagent"
```

Expected: 21 top-level plus one approved subagent is representable only through the exact runtime allowlist; automatic discovery and every other subagent remain excluded.

### Task 9: Build and Verify the Real Backup Locally

**Files:**
- Create outside Git: key, recipient, encrypted archive, verification reports

- [ ] **Step 1: Download pinned `age` v1.3.1 to a temp tool directory**

Download only `age-v1.3.1-windows-amd64.zip` from `FiloSottile/age` GitHub Release `v1.3.1`, extract it outside both repositories, and record the downloaded ZIP SHA-256 in the private local verification report.

- [ ] **Step 2: Generate the migration identity and recipient**

Run `age-keygen.exe -o` with the fixed private-key path, then run `age-keygen.exe -y` to write the recipient file. Do not print or commit the private key. Verify `.gitignore` and `git status` show neither key.

- [ ] **Step 3: Run all tests**

```powershell
& "$repo\tests\run-tests.ps1"
```

Expected: all tests pass with zero failures and errors.

- [ ] **Step 4: Build the real archive**

Run `scripts\build-backup.ps1` with the exact paths from Task 6. Expected preflight facts: 22 selected sessions consisting of exactly 21 top-level sessions and one explicitly approved indexed subagent, 0 other subagents, no unresolved sensitive-scan hits, no other-project session files, and an encrypted output below GitHub Release limits.

- [ ] **Step 5: Perform a local decrypt-and-verify round trip**

Decrypt into a new explicit verification directory using `age.exe -d -i C:\Users\admin\Documents\Codex-Migration-Key\codex-htmldataconclusion-age-key.txt`. Run the archive verifier and assert all internal SHA-256 values, the 22-thread manifest count, and portable-config forbidden-key scan pass. Keep the plaintext verification directory outside Git and do not upload it.

### Task 10: Create the Private GitHub Repository and Publish

**Files:**
- Modify: `SHA256SUMS.txt`
- External: GitHub repository and Release

- [ ] **Step 1: Rebind the remote identity before mutation**

Run:

```powershell
gh auth status
gh repo view xllearn/codex-htmldataconclusion-migration --json nameWithOwner,visibility,isPrivate 2>$null
```

Expected: authenticated account `xllearn`; the target repository is absent or already private and empty. Stop if it exists with unexpected content or visibility.

- [ ] **Step 2: Create the private repository and push scripts/docs**

```powershell
gh repo create xllearn/codex-htmldataconclusion-migration --private --source $repo --remote origin --push
gh repo view xllearn/codex-htmldataconclusion-migration --json nameWithOwner,visibility,isPrivate,defaultBranchRef
```

Expected: `isPrivate: true`, default branch `main`.

- [ ] **Step 3: Commit only the ciphertext checksum**

Write one line to `SHA256SUMS.txt` containing the encrypted archive SHA-256 and filename. Confirm `git status` contains no archive, key, JSONL, manifest, or plaintext staging files, then commit and push.

- [ ] **Step 4: Create and upload the Release once**

Use a UTC tag `migration-YYYYMMDD-HHMMSSZ`, create a non-draft Release, and upload only the `.tar.age` file. Before any retry, query the Release assets to avoid duplicate uploads.

- [ ] **Step 5: Verify remote publication**

Query GitHub for repository privacy, pushed commit SHA, Release tag, asset name, asset byte size, and download URL. Download the asset once to a fresh local path, compare SHA-256 with `SHA256SUMS.txt`, and report publication separately from new-computer acceptance.

### Task 11: Preserve the Existing Project Repository for the New Computer

**Files:**
- Existing repository: `C:\Users\admin\Documents\htmldataconclusion`
- Modify: migration repository `HANDOFF-NEW-PC.md`

- [ ] **Step 1: Verify the exact committed project state**

Run:

```powershell
git -C 'C:\Users\admin\Documents\htmldataconclusion' status -sb
git -C 'C:\Users\admin\Documents\htmldataconclusion' remote -v
git -C 'C:\Users\admin\Documents\htmldataconclusion' log -1 --format='%H %s'
```

Confirm there are no tracked modifications. Do not stage `.codex`, `Q*.tmp`, `__BACKUP__`, `__LOG__`, `__ROOT__`, or any other existing untracked path.

- [ ] **Step 2: Push only the existing committed branch**

Push `codex/p0-complete-20260707` to its existing `origin` tracking branch without adding files. Record the resulting remote commit SHA. Stop if the remote identity is not `xllearn/MedNoticeAI` or if push would require force.

- [ ] **Step 3: Add source checkout instructions to the handoff**

Document:

```powershell
$projectPath = Join-Path $env:USERPROFILE 'Documents\htmldataconclusion'
git clone https://github.com/xllearn/MedNoticeAI.git $projectPath
git -C $projectPath switch codex/p0-complete-20260707
git -C $projectPath rev-parse HEAD
```

Replace the handoff's expected SHA with the verified remote SHA. Keep source checkout verification separate from Codex conversation restoration.

- [ ] **Step 4: Commit and push the final handoff update**

Commit only `HANDOFF-NEW-PC.md` in the private migration repository, push `main`, and verify the remote file references the exact public project branch and commit.

### Task 12: Final Scope and Security Audit

**Files:**
- Read-only audit of local and remote artifacts

- [ ] **Step 1: Verify repository contents**

Assert tracked files contain only scripts, tests, docs, the vendored public wheel, and ciphertext checksum. Assert Git history contains no `.jsonl`, private key, plaintext tar, original config, auth file, or other project data.

- [ ] **Step 2: Verify local recovery materials**

Confirm the private key exists only at the documented offline-transfer path, the encrypted archive decrypts, and the old `.codex` data remains unchanged.

- [ ] **Step 3: Produce the completion report**

Report independently: local implementation/tests, local archive verification, public project branch push, private-repository identity, Release asset verification, private-key handoff still required, and new-computer restore/business acceptance still pending.
