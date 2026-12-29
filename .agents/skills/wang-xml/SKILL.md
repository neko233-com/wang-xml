---
name: wang-xml
description: "Parse and serialize a small XML DOM with entity handling."
---

<!-- wang-library-agent-skill:v1 -->
# wang-xml

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-xml`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `3651423f17e0012f19525134bd20fa82d8fe17f2` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `xml = { git = "https://github.com/neko233-com/wang-xml", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import xml;`. Do not silently update an existing lock.

## Choose the API

`Parse`, `Attr`, `FindChild`, `Serialize`

- Check parse result and explicit element/attribute paths, preserve text and escaping in roundtrip fixtures.

## Boundaries

- Small XML subset, not schema validation or arbitrary external entity resolution. Never fetch external entities.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Xml.test.wang`.
- Example from repo root: `wang test tests/Xml.test.wang --strict -j 1` and `wang test tests/Xml.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
