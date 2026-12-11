# Changelog

## 0.3.0 (unreleased)

Fixes from the lessons-learned review. Each one has an issue, a pull request and a test; the before/after story is in [docs/LESSONS-LEARNED.md](docs/LESSONS-LEARNED.md).

- **Scope gate (F1, #2):** hardware NPI roles that work with ODM or contract-manufacturing partners are no longer thrown out. Removed "contract manufactur", "mass production", "production ramp", "bill of materials" and "bom" from the manufacturing out-phrases, and "manufactur" from its title exclusions. Fab-specific phrases still exclude PCB fabrication roles.
- **Security domain (F2, #4):** new `security` domain family worth 10 points (platform and product security, hardware security, secure boot, root of trust, FIPS 140, cryptography, trusted execution, attestation). IT-security roles are still penalised by `negative_families`.
- **AI / ML hardware titles (F3, #6):** the title filter drops "ML / AI platform, infrastructure, engineer or model" titles only when the title doesn't also name hardware, silicon, ASIC, chip or board. "TPM, ML Hardware" now passes; "ML Platform Engineer" is still excluded.
- **Status and limits (F4, #8, #10):** README CI badge and an accurate test count; LIMITS no longer says CI hasn't run. The first live Claude Code run (2026-12-11, Indeed only) is recorded in LIMITS. INSTRUCTIONS give the exact install commands, the version finding (failed to load on 2.1.76, worked on 2.1.341) and a tip to test from a clean folder.
- **Docs:** added [docs/LESSONS-LEARNED.md](docs/LESSONS-LEARNED.md) (#9), covering F1 to F12, with the planned fixes and why they come in that order.
- Tests: 52 to 55.

## 0.2.0 (unreleased)

First public version, generalised from a personal TPM job-search setup.

- One Python package and one command line (`python -m jobsearch`), standard library only: `check`, `queries`, `extract`, `score`, `adjust`, `liveness`, `seen`, `dashboard`, `tracker`, `ats`, `gaps`.
- One JSON config per candidate (`jobsearch.config.json`). Tiers drive both scoring and per-company LinkedIn queries.
- Seven skills: `setup-workspace`, `job-search`, `tailor-application` (merges apply-to-job and tailor-resume), `resume-review` (merges resume-audit and resume-update), `profile-audit`, `interview-prep`, `interview-thank-you`.
- Role-specific text isolated in config sections and `references/role-*.md` files; TPM is the worked example, with a data science engineer example for adapting.
- HTML dashboard on every run with an Applications tab (replaces the separate roster files); optional zero-dependency CSV (replaces XLSX).
- Tracker: one file, no mirror; status changes need `--confirmed`.
- Fictional sample workspace, a one-command demo, 52 tests.
- Privacy gate: `tools/privacy_scan.py` with a private denylist kept outside the repo.
- Role-specific values moved out of the code and into `jobsearch.config.json`: `ats_generic_terms` (ATS check), `tracker_generic_words` (tracker matching) and `scoring.points` (score adjustments). Defaults reproduce the previous behaviour; the shipped example still uses the TPM values.
- Job-description intake lists the accepted inputs explicitly (URL, pasted text, `.txt`/`.md` file, `.docx`/`.pdf` converted to text) and reads folder locations from `paths` instead of fixed folder names.
- Fixes found while porting: title exclusions now match whole words (a "software engineer" exclusion no longer drops "Software Engineering Program Manager"); Indeed posting ids survive link clean-up; rebuilding a day's dashboard keeps its run number.
