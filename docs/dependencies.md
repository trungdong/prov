# Dependency audit

Audit date: 2026-07-05, against `master` @ `185c062` (Phase 2 dependency audit, T14).

Why every runtime dependency, extra, and dev/docs-group entry exists, and why it's pinned
the way it is. Re-check pins against `pyproject.toml` before trusting the version numbers
below — they drift after the audit date above.

## Runtime dependencies (`[project.dependencies]`)

These install unconditionally with `pip install prov`.

- **`networkx>=2.0`** — backs `prov.graph` (`prov_to_graph()`/`graph_to_prov()`), the
  NetworkX `MultiDiGraph` interop. Floor is `2.0`, the first release with the API this
  module relies on; no upper bound because the module only uses stable, long-standing
  NetworkX APIs.
- **`pydot>=1.2.0`** — backs `prov.dot` (`prov_to_dot()`), rendering a document to a
  `pydot.Graph` for export via Graphviz (PDF/PNG/SVG). Requires a *local* `graphviz`
  binary install separately; `pydot` alone only builds the DOT representation. Floor
  `1.2.0` predates this project's use of it; no known upper-bound issue.
- **`python-dateutil>=2.2`** — `dateutil.parser.parse()` in `src/prov/model.py` parses
  ISO-8601-ish datetime strings from PROV-JSON/XML/RDF into `datetime` objects. There is a
  long-standing `# TODO: is this really needed?` next to this entry — the stdlib
  `datetime.fromisoformat()` couldn't handle the full range of formats PROV documents use
  when this was added, but nobody has re-verified that against the current stdlib.
  Left as-is; not in scope for this audit (would be a behaviour-risk change deferred to
  3.0 if pursued).

`pydot` and `networkx` are unconditional runtime deps today even though only `dot.py`/
`graph.py` use them; moving them behind optional extras (e.g. `prov[dot]`, `prov[graph]`)
is a tracked 3.0 idea (see the modernisation roadmap design doc), not done here since it
would be a public-API/behaviour change for 2.x users who `import prov.dot`/`prov.graph`
without an extra installed.

## Optional extras (`[project.optional-dependencies]`)

Install with `prov[extra]`; omitting them makes the corresponding serializer/module raise
`ModuleNotFoundError` when used, not at `import prov` time.

- **`rdf` → `rdflib>=6.0.0,<8`** — backs `prov.serializers.provrdf` (PROV-O/RDF
  serialization). Both bounds revised 2026-07-05 (T15). Floor: the historic `4.2.1` no
  longer builds on the Pythons this project supports and 5.x fails xsd:base64Binary
  literal round-trips, so `6.0.0` is the oldest version that passes the suite. Ceiling:
  rdflib 7's `Memory` store stopped retaining foreign context `Graph`s passed through
  `addN()` (rdflib 6 accidentally carried bundle prefix bindings into TriG output that
  way), which broke re-parsing of serialized bundles; fixed deserialize-side only
  (`decode_document` falls back to `compute_qname` for bundle IRIs), leaving rdflib-6
  serialization output unchanged. The `rdflib-compat` CI job proves both bounds (floor
  and newest 7.x); the main matrix uses the locked version. Under rdflib 7,
  bundle-local namespaces serialize as full IRIs instead of their original prefixes
  (round-trips stay equivalent — `QualifiedName` equality is by IRI) and
  `ConjunctiveGraph` deprecation warnings appear; the `Dataset` migration is deferred
  to 3.0 (its defaults, e.g. `default_union`, are not behaviour-neutral for 2.x).
- **`xml` → `lxml>=4.9.3`** — backs `prov.serializers.provxml` (PROV-XML). Floor: `4.9.3`
  is the oldest release whose wheels bundle libxml2 2.10.3, which fixes parser flaws that
  reading PROV-XML can reach (CVE-2022-23308, CVE-2022-40304). The suite passes with it on
  Python 3.10. An lxml built from source links the system libxml2, which no floor here can
  control. No known upper-bound issue.
- **`plot` → `matplotlib>=3.6`** — backs the interactive-display path of
  `ProvBundle.plot()`/`ProvDocument.plot()` in `src/prov/model.py` (lazily imported
  alongside `pydot` so the base install stays light). Floor `3.6` is a defensive modern
  baseline rather than a verified minimum; not exercised in CI (no display backend in the
  test environment), so this path is coverage-`defer`red (see
  `docs/test-gap-checklist.md`).

## Dev dependency group (`[dependency-groups] dev`)

Tools needed to develop/test/lint/typecheck the package locally and in CI; never installed
for end users.

- **`coverage>=7.6.10`** — measures branch coverage for the `fail_under` ratchet enforced
  in CI (see `[tool.coverage]` in `pyproject.toml`).
- **`lxml-stubs>=0.5.1`** — type stubs for `lxml`, needed for `mypy --strict` to type-check
  `provxml.py` without treating `lxml` as `Any`.
- **`mypy>=1.19.1`** — the strict type checker (`[tool.mypy] strict = true`); floor is
  whatever version this project first enforced strict mode + `py.typed` with.
- **`pre-commit>=4.0.1`** — runs ruff (lint + format) and hygiene checks
  (trailing-whitespace/EOF-newline/YAML-TOML validation) automatically at commit time; see
  `CONTRIBUTING.rst` step 4.
- **`pytest>=8.4.2`** — the test runner; collects the `unittest.TestCase`-style test suite
  under `src/prov/tests/` natively.
- **`pytest-cov>=7.1.0`** — pytest's coverage plugin, so `coverage` can attribute hits
  correctly when tests run under pytest instead of `unittest`.
- **`ruff>=0.15.20`** — combined linter (replacing the historic flake8) and formatter
  (replacing the historic black); see `[tool.ruff]` for the enabled rule families.
- **`types-networkx>=3.4.2.20250509`** — type stubs for `networkx`, needed for
  `mypy --strict` on `graph.py`. Pulls in `numpy` transitively (see the `numpy<2.5`
  constraint below).
- **`types-python-dateutil>=2.9.0.20260124`** — type stubs for `python-dateutil`, needed
  for `mypy --strict` on `model.py`'s datetime parsing.

Previously in this group and removed by this audit: `bumpversion` (a release-time-only
tool with no place in the routine dev loop — reintroduce as a dedicated group if release
automation is scripted later), `setuptools`/`wheel` (build-backend concerns declared under
`[build-system]`, not something a dev environment needs to import directly), `tox`
(replaced by direct `uv run --python 3.X pytest` invocations across the supported
interpreter matrix; CI already covers the matrix independently — see "Local multi-version
testing" in `CLAUDE.md`), and `sphinx`/`sphinx-rtd-theme` (moved to the new `docs` group
below, since building the documentation is a separate concern from running/lint/typecheck
tests; at that point the RTD build still installed `docs/requirements.txt` directly, not
the dev group — since T21/docs-tooling (2026-07-05) RTD installs the `docs` group directly
via `uv sync`, see below).

## Docs dependency group (`[dependency-groups] docs`)

The single source of truth for docs build dependencies — both local builds
(`uv sync --group docs --extra rdf --extra xml`) and ReadTheDocs (`.readthedocs.yml` runs
`uv sync --frozen --no-dev --group docs --extra rdf --extra xml` directly) install from
this group. `docs/requirements.txt` — a hand-maintained mirror of this list that RTD used
before it could run `uv` in its build image — was deleted 2026-07-05 (T21) once RTD's
`build.jobs.create_environment` could install `uv` itself via `asdf`; keeping two
manually-synced dependency lists was a standing liability.

- **`sphinx>=8.1.3,<9`** — the documentation generator. The `<9` ceiling fixes a
  ReadTheDocs build break (introduced 2026-07-04, see git history on this file):
  Sphinx 9's autodoc calls `repr()` on class bases while documenting
  `prov.serializers.provrdf`; rdflib's `DefinedNamespaceMeta.__repr__` raises
  `AttributeError` on its abstract base class, crashing the build. Verified: 8.1.3 and
  8.2.3 build fine; 9.0.4 and 9.1.0 crash. Re-verified 2026-07-05 (T21) with the furo
  theme swap — the same crash reproduces on 9.1.0, so the cap stays. Revisit once rdflib
  fixes `__repr__` on its namespace metaclass, or once this project drops the RDF
  serializer's exposure to autodoc.
- **`furo`** — the HTML theme for the published docs, replacing `sphinx_rtd_theme`
  2026-07-05 (T21): actively maintained, accessible defaults, and native light/dark mode
  without extra configuration. No known version constraints yet.
- **`myst-parser`** — lets `.md` sources (in addition to `.rst`) build as Sphinx pages,
  via `source_suffix` in `conf.py`. Added T21 so future docs content (Diátaxis
  restructure, tasks 3–6 of the modernisation roadmap) isn't forced into reStructuredText.
  Enables the `colon_fence`/`deflist` MyST extensions only; no other extensions are
  needed by the current page set.
- **`sphinx-copybutton`** — adds a "copy" button to code blocks in the rendered HTML;
  purely a UX nicety for the many shell/PROV-N/JSON snippets across the docs. Added T21.

Removed T21: `sphinx_rtd_theme` (superseded by `furo`, above).

## `[tool.uv] constraint-dependencies`

- **`numpy<2.5`** — numpy is never imported by `prov` itself; it arrives transitively via
  `types-networkx` and `matplotlib`. numpy 2.5 switched its inline stubs to unconditional
  PEP 695 `type` statements, which mypy refuses to parse once `[tool.mypy] python_version`
  is below 3.12 (this project's `python_version = "3.10"`), regardless of the interpreter
  actually running mypy. Capping numpy avoids that crash. If a Dependabot bump of
  `matplotlib`/`types-networkx` ever fails to resolve because of this constraint, lift it,
  run `uv run mypy src`, and keep the lift only if mypy stays green (e.g. once numpy gates
  the new stub syntax on `python_version`, or this project's mypy floor rises to 3.12).
