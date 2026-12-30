---
name: wang-xml
description: "Parse and serialize a small XML DOM with entity handling."
---

<!-- wang-library-agent-skill:v1 -->
# wang-xml

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-xml`, manifest version `0.2.0`, entry `src/Xml.wang`.
- Source revision: `3651423f17e0012f19525134bd20fa82d8fe17f2` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Xml.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `XmlCodec = { git = "https://github.com/neko233-com/wang-xml", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import XmlCodec;`. Do not silently update an existing lock.

## Choose the API

Bounded XML 1.0 **subset**, no network, filesystem or entity expansion. Parse returns Doc.Ok/Root/Error; on failure Root is empty. UTF-8 text with XML line ending normalization; optional initial BOM and exact declarations version="1.0" (single/double quoted) or version="1.0" encoding="UTF-8" (double quoted). ASCII names [A-Za-z_][A-Za-z0-9_.-]* (≤256), attributes quoted, five predefined and numeric valid XML scalar entities (reference ≤16 characters), comments, element-only or text-only DOM. Reject DTD/external entities, arbitrary PI, CDATA, namespace syntax, unknown entities, duplicate attributes, invalid names/controls, mixed non-whitespace text + children, trailing content, malformed comments/quotes; raw attr tabs/newlines reject, numeric references retain values. Leaf text preserved exactly after line normalization; formatting whitespace around children discarded. Input/output 1MiB UTF-8, depth32, 4096 nodes, 64 attrs/node. Attr reads exact values; FindChildIndex avoids copying, FindChild returns independently owned matching subtree (max1MiB copied text/name/attrs, same depth/node limits) or empty. SerializeChecked(n,maxBytes) typed Ok/Text/Error validates structure/escaping/bounds, Serialize convenience returns empty on failure. No full XML, XSD, namespaces, XPath or mixed-content claim.

## Boundaries

- Check Ok/Error and never consume a refused result.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/Xml.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Xml.test.wang --strict -j 1` and `CWANG=0 wang test tests/Xml.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Actual version0.2 source SHA256 8cfa46013fc9c5d12b93f5367438d0e0384a3f43aa548c93bd61ed12e5327e8e, strict19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 CWANG=0 root/test and 4/4 VM, earlier source revision historical.
