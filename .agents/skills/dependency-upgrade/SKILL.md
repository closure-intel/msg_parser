---
name: dependency-upgrade
description: Plan, validate or review dependency, toolchain and CI upgrades for Outlook MSG parser. Use during weekly sweeps and dependency PR reviews.
---

# Outlook MSG parser upgrades

Compare the resolved change with the merge base. Link the upstream release or advisory, trace affected callers and check unexpected transitive, source, integrity or install-script changes before installation.

Check `requirements.txt` and `requirements_dev.txt` separately. Trace both through `setup.py`. Inspect repeated constraints before resolving the development set. Compare baseline and candidate in separate clean environments to identify pre-existing conflicts.

Reproduce `.github/workflows/pythonpackage.yml` with the workflow Python, `python -m pip install -r requirements.txt pytest`, `python -m pip check` and `python -m pytest`. Verify the built distribution in a clean environment when package metadata changes.

For OLE, compressed RTF or text decoding changes, use the existing MSG fixtures and compare decoded body text, Unicode headers and attachment bytes. Exercise malformed RTF separately from plain-text messages. Check the generated email with `tests/test_email_builder.py`. Report comparisons without including message contents.

Report the old and new versions, affected behavior, checks and observed results. Identify the smallest missing check and its risk. During read-only review, verify evidence for the reviewed revision without executing PR code.
