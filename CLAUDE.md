# CLAUDE.md — ninjs (News in JSON)

IPTC's JSON standard for news content. This repo (`iptc/newsinjson`) is the
source of truth for every ninjs release: JSON Schemas, the User Guide,
examples, the test suite, and the online generator. Changes are approved by
the **IPTC Standards Committee** (Spring and Autumn meetings); the repo
records what they ratify.

## Three parallel branches (not git branches — version lines)

| Line | Latest | Schema dialect | Property case | Notes |
|------|--------|----------------|---------------|-------|
| 1.x  | 1.8    | draft-07 (`definitions`) | lowercase (`contentcreated`) | Uses `patternProperties` (`description_*`, `renditions` as object map) |
| 2.x  | 2.4    | draft 2020-12 | lowercase | No patternProperties; renditions/associations are arrays |
| 3.x  | 3.3    | draft 2020-12 (`$defs`) | camelCase (`contentCreated`) | Adds events and planning document types |

A feature approved for "all versions" goes into all three lines, using each
line's naming convention and structure (see decision 0003 for an example of
how one feature lands differently in each).

Release history: 1.7/2.3/3.2 (Oct 2025, rendition `resources`); 1.8/2.4/3.3
(approved 2026-10-26, merged in #258: `contentDigitised` and rendition
`extensions`).

## Layout

- `specification/` — `ninjs-schema_<X.Y>.json` = approved releases. **Never edit
  a numbered file** once released. Errata go through the committee. The one
  exception is a cosmetic correction to a `description` value that keeps
  the meaning, such as a typo or the copyright year. It needs working
  group approval (decision 0006). `ninjs-schema_v1-rc.json`,
  `_v2-rc.json`, `_v3-rc.json` = **working drafts**, one per major line.
- `validation/test_suite/<X.Y>/should_pass|should_fail/` — tests for each
  release. `validation/test_suite/1`, `/2`, `/3` — tests for candidate changes
  against the working drafts (currently empty: `.gitkeep` only).
- `validation/python/runtests.py` — canonical test runner (CI runs this).
- `validation/javascript.sh` — a subset of the tests via `ajv`; run from
  `validation/`. It tests the numbered schemas only: no working drafts and
  no User Guide examples.
- `documentation/IPTC-NinJS-Guidelines.adoc` — User Guide source;
  `documentation/index.html` is the **generated, committed** output.
  `documentation/includes/examples/<X.Y>/` are included into the guide and
  also validated by the tests.
- `documentation/decisions/` — schema decision records (ADRs). Read
  `decisions/README.md` for the rules and template.
- `examples/<X.Y>/` — provider sample documents (AP, dpa, TT, NTB, SIPA,
  Business Wire…); validated by tests. `examples/NewsML/` are source XML.
- `generator/` — static React-in-browser tool hosted at
  iptc.org/std/ninjs/generator/. Version numbers are hard-coded in
  `ninjs_generator.js` and `index.html`.
- `protobufs/` (2.0 demo only, not updated for 3.x), `graphql/` (demo
  server), `tools/xslt/` (NewsML/NITF → ninjs XSLTs) — legacy demos, rarely
  touched.

## Development process (decision 0001 + 0005)

1. A candidate change is its own PR against the **working draft(s)** of each
   affected line (`ninjs-schema_vN-rc.json`). Candidate PRs are siblings,
   not a stack, so the committee can accept any subset.
2. Add tests to `validation/test_suite/<N>/should_pass` and `should_fail`.
   `runtests.py` already picks them up — no code change needed.
3. Every working draft must still accept all approved `should_pass` files
   of its line (backwards compatibility check, done by `runtests.py`).
4. Write a decision record in `documentation/decisions/NNNN-title.md` in the
   same PR if the change adds/removes/renames a property, changes a
   type/cardinality/constraint, diverges from NewsML-G2, or changes process.
   Check open PRs before picking a number. Do not use 0004: closed PR #251
   (`aiInfo`) used it.
5. There are **no dev schemas any more** (removed by 0005). Don't recreate
   `ninjs-schema-dev_*` files or `*_dev` test folders.

### Negative-test gotcha
Python `jsonschema.validate` is called **without a format checker**, so a
malformed `date-time` string passes. Make `should_fail` tests use a wrong
*type* (e.g. an object) rather than a bad format.

## Release checklist (at ratification) — modelled on #258

1. Copy each working draft to the new numbered file. Change **only** `$id`
   and `title` (the draft differs from its release only in those two lines —
   verify with `diff`). Set the copyright year in `description` to the
   release year, in both the new file and the working draft.
2. Move tests from `test_suite/<N>/` into `test_suite/<X.Y>/`, leaving the
   major-line folders empty (keep `.gitkeep`).
3. `runtests.py`: add the new schema filename + load, add
   `test_all_passing…`/`test_failing…` for the new version, add it to
   `test_simplest_instance`, and bump `EXAMPLE_FILES_FOLDER_*` and
   `DOCUMENTATION_EXAMPLES_FOLDER_*`. `latest_N_x_schema` stays pointed at
   the working drafts. Also add the new X.Y to the version tuple in each
   working-draft test: `test_all_passing…_against_N_schema` (append it
   before `'N'`) and `test_failing…_against_N_schema` (replace the old
   latest release). A folder that is not in a tuple is skipped with no
   error.
4. `javascript.sh`: add a section for each new version (it tests numbered
   schemas, not the drafts).
5. `git mv` `examples/<old>` → `examples/<new>` and
   `documentation/includes/examples/<old>` → `<new>`; update any `version` /
   `$schema` values inside examples if they name the version.
6. User Guide: update `:revnumber:`, intro/version sections, include paths,
   property tables ("Added in ninjs …"), then regenerate `index.html`.
7. Update `README.md`, `examples/README.md`, `validation/README.md`, generator
   (`ninjs_generator.js` version/schema URLs, `index.html` headings).
8. Set decision records to Accepted and fill in "Committee outcome".
9. After merge, IPTC publishes the schemas at
   `https://www.iptc.org/std/ninjs/` (done outside this repo).

## Commands

```bash
pip install -r validation/python/requirements.txt   # pins jsonschema 4.17.3
validation/python/runtests.py                        # ~60 tests, ~35s; must be green
```

```bash
cd validation && npm install && npm test             # ajv run of javascript.sh
```

```bash
cd documentation && ./asciidoctor-to-html.sh         # needs: gem install --prerelease asciidoctor-tabs
```

CI: CircleCI (`.circleci/config.yml`) runs only the Python tests.

## Known loose ends / stale bits

- READMEs name the current versions (root, `examples/`, `validation/`) —
  bump them at each release. The JS tests run from `validation/`; there is
  no root `package.json`.
- Example tests only cover files directly in `examples/<X.Y>/`, not
  subfolders (`schema-extension/`, `collection/`).
- Decision 0003 mentions `examples/2.3/schema-extension/`; it's now under
  `2.4`. Records are historical — leave them as written.
- PR #251 (`aiInfo`, decision 0004) is closed. It predates 0005 and edits
  dev schemas. A new `aiInfo` PR must use the working-draft-only layout.
- Dependabot PRs against `validation/` npm deps are open periodically.
- `javascript.sh` always exits 0, also when a test fails. Read its output;
  do not use its exit status as a gate.

## Conventions

- Commit/PR titles use conventional-commit style (`feat(...)`, `fix(...)`).
- Decision records and guide text use plain, short sentences (simplified
  technical English); match that style.
- JSON: 2-space indent; keep `additionalProperties: false` on objects.
- Default branch `main`; never commit straight to it — branch and PR.
