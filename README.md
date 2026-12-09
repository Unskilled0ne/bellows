> **Moved.** This guard is now `bellows` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# bellows

**XML internal-entity expansion forbidden (defusedxml) — the "billion laughs" DoS proven blocked both ways in CI.**

An XML document can define entities in terms of other entities. Nest ten levels
and a few hundred bytes of markup expand to **gigabytes** in the parser's memory —
a denial of service with no external fetch and no huge upload (distinct from XXE,
which reads files / SSRFs). Python's expat-based parsers expand internal entities
by default. `bellows` shows a tiny document amplifying 10,000× against the real
parser, then shows `defusedxml` refusing entity definitions outright — on every
push.

```
# 4 levels of ×10 nesting, a few hundred bytes of source
parse_unsafe(bomb) → resolved text is 10,000 characters   (ratio > 30×)   → DoS (the risk)
parse_safe(  bomb) → EntitiesForbidden                                      → BLOCKED
parse_safe(  "<note><to>alice</to>…")  → parses normally                    → OK
```

(The payload is deliberately bounded to 10⁴ so CI demonstrates the amplification
without exhausting memory; a real attack uses ~10⁹.)

## How it works

[`bellows.py`](bellows.py):

- **`parse_safe(xml_text)`** — `defusedxml.minidom.parseString`, which raises
  `EntitiesForbidden` the moment the document defines any entity, so expansion
  can never begin.
- **`parse_unsafe`** — stdlib `xml.dom.minidom` (expat), which expands internal
  entities, included only to demonstrate the amplification (`expansion_ratio`
  reports expanded ÷ source size).

## Run it

Requires Docker. The suite installs the pinned `defusedxml` and runs against the
real expat parser; no host ports are published.

```bash
bash tests/run_bomb.sh
```

Expected tail:

```
 bellows entity expansion: 5 passed, 0 failed
```

## Layout

```
bellows.py            parse_safe (defusedxml) + parse_unsafe + expansion_ratio (the demo)
requirements.txt      defusedxml pinned
tests/test_bellows.py the two-way proof (tiny doc amplifies 10,000x, then defusedxml forbids; normal doc parses)
tests/run_bomb.sh     runs it in a pinned Python image against real expat + defusedxml
.github/workflows/    CI: the entity-expansion proof + shellcheck
```

## Limits (what this does and does not prove)

- **Use a hardened parser; don't hand-roll limits.** `defusedxml` forbids entity
  definitions (and external entities/DTDs) across etree, minidom and sax — prefer
  it over trying to cap expansion yourself.
- **This is distinct from XXE.** Billion laughs is an in-memory amplification DoS;
  XXE reads local files or makes requests via *external* entities. `defusedxml`
  addresses both, but they're different bugs (see the companion `cartouche` XXE
  repo).
- **Cap size and depth at the edge too.** Combine with a request-body limit
  (companion `brim` repo) and parser timeouts; defense in depth matters because
  not every XML surface goes through your hardened parser.
- **`parse_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
