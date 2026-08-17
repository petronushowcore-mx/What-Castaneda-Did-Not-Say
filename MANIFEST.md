# MANIFEST — What Castaneda Did Not Say

Inventory of every source document and runnable harness module in this repository. No PDF, detached signature, OpenTimestamps receipt, cover, or deposit-side metadata is part of this GitHub repository.

## Documents

| File | Role |
|---|---|
| `WHAT-CASTANEDA-DID-NOT-SAY-EN.md` | canonical English manuscript — scope; identity-relative continuation geometry; holding; event and shift; two reading windows; closure; foundation; adjacent mappings; conclusion; references |
| `README.md` | orientation, status, citation, and run instructions |
| `LICENSE` | repository-wide CC BY-NC-ND 4.0 notice |
| `MANIFEST.md` | this inventory |
| `docs/architecture.svg` | non-normative visual aid for `README.md`; not part of the citable manuscript |

## Harness

Python 3 standard library only. Both modules exit non-zero on failure and produce the same verdict under normal and optimised interpreter modes.

| Module | Backs | Count |
|---|---|---|
| `verify_nonemptiness.py` | NC2.5 numerical parameter instance; safe fallback; gate precedence; runtime/gate-writer separation; finite Crown generator and histories; continuation non-degeneracy; realised successor; identity, Unit, and history preservation; non-empty incomparable fields; holding; product-event commutation; NC reduct preservation; reachability | 22 checks |
| `negative_tests.py` | isolated realistic mutations mapped to the first scientific check that must reject each change | 31/31 mutations |

## Running

From the repository root:

```bash
python -B harness/verify_nonemptiness.py
python -B harness/negative_tests.py
python -B -O harness/verify_nonemptiness.py
python -B -O harness/negative_tests.py
```

**Scope.** The executable imports the published NC2.5 source membership result, rechecks its stated numerical instance, and certifies one finite projection-preserving Crown-continuation expansion. It does not claim full A1–A61 conformance, independently reproduce source membership, validate the essay's citations, or establish physical or metaphysical claims.
