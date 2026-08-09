# Error Log

Record:
- symptom
- evidence
- hypothesis
- root cause
- fix
- prevention
## 2026-08-09 — Pre-commit and repository setup recovery

**Observed:** The first quality-seed setup became tangled during pre-commit/Git setup.

**Repair:** Preserved the parent ~/code directory, rebuilt only quality-seed, verified pytest/Ruff/mypy independently before connecting pre-commit, repaired GitHub repository naming, replaced the unusable SSH key, and verified SSH before pushing.

**Rule learned:** Validate each layer independently before combining Python tooling, Git hooks, SSH, and remote repository operations.
