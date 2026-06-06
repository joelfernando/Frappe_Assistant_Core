# FACPOC dependency-metadata patch

This fork applies a minimal **metadata-only** patch to upstream
[Frappe Assistant Core (FAC)](https://github.com/buildswithpaul/Frappe_Assistant_Core)
v2.4.3 (commit `c39a75c800e688ce7cdde00de0dadbb74122ff59`).

## Purpose

Resolve a cross-app dependency pin conflict observed during a containerised build
that includes both FAC and frappe v16.19.0:

- frappe v16.19.0 declares `beautifulsoup4~=4.13.5` (and `pypdf==6.10.2`)
- upstream FAC v2.4.3 declares `beautifulsoup4~=4.12.2` and `pypdf>=3.0.0` (unbounded)

The `beautifulsoup4` ranges have zero overlap. `pip check` cannot be satisfied
while both apps are installed.

## Changes

The patch modifies **only** `pyproject.toml` (2 lines) and adds this file.
**No FAC runtime code is changed**. `frappe_assistant_core/` is byte-identical
to upstream v2.4.3.

```diff
- "pypdf>=3.0.0",
+ "pypdf>=3.0.0,<=6.10.2",  # Upper-bounded to match frappe v16.19.0 pin

- "beautifulsoup4~=4.12.2",  # Compatible with frappe ~=4.12.2 requirement
+ "beautifulsoup4~=4.13.5",  # Matches frappe v16.19.0; FAC has no bs4 runtime usage
```

## Justification

A static analysis of `frappe_assistant_core/` for any `bs4` / `BeautifulSoup`
imports returned **zero matches** — FAC does not use beautifulsoup4 at runtime.
The upstream pin is stale metadata from when the corresponding frappe constraint
was narrower.

FAC pypdf usage is limited to `PdfReader`, `.pages`, and `.extract_text()`
in `plugins/data_science/tools/extract_file_content.py`. These APIs are stable
across pypdf 3.x through 6.x. pypdf 6.10.2 (frappe exact pin) is fully
compatible with this usage.

## What this patch does NOT change

- **No runtime code**: `frappe_assistant_core/` directory is byte-identical to upstream
- **LICENSE**: AGPL-3.0 preserved unchanged
- **Behaviour**: no functional or security-relevant change

## AGPL compliance (ss13)

This fork is **public**: <https://github.com/joelfernando/Frappe_Assistant_Core>.
Source remains accessible to any user receiving a copy. The LICENSE file is
unmodified. Modifications are documented in this file and reflected in the
commit history.

## Upstream coordination

Issue filed against upstream: <https://github.com/buildswithpaul/Frappe_Assistant_Core/issues/198>.
This fork SHOULD become obsolete once upstream releases a fix that accepts the
newer beautifulsoup4 range.

## Versioning

- Fork base: upstream v2.4.3 (commit `c39a75c800e688ce7cdde00de0dadbb74122ff59`)
- Fork branch: `facpoc-2026-06-06-deps-relax`
- Fork tag: `facpoc-2026-06-06` (annotated)
- Date: 2026-06-07
