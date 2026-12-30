# NC2.5 — What Castaneda Did Not Say

**The Assemblage Point as an Identity-Relative Geometry of Admissible Continuation**

[![DOI](https://img.shields.io/badge/DOI-10.17605%2FOSF.IO%2F7EUWK-1f6feb)](https://doi.org/10.17605/OSF.IO/7EUWK)
[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/license-CC%20BY--NC--ND%204.0-6e7781)](https://creativecommons.org/licenses/by-nc-nd/4.0/)
[![Python 3, stdlib only](https://img.shields.io/badge/Python%203-stdlib--only-3776AB?logo=python&logoColor=white)](#verification-harness)
[![Checks](https://img.shields.io/badge/checks-22%2F22-2da44e)](#verification-harness)
[![Mutation battery](https://img.shields.io/badge/mutations-31%2F31-e36209)](#verification-harness)
[![NC2.5 anchor](https://img.shields.io/badge/NC2.5%20v2.1-10.17605%2FOSF.IO%2FNHTC5-0969da)](https://doi.org/10.17605/OSF.IO/NHTC5)

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/petronushowcore-mx/What-Castaneda-Did-Not-Say@main/docs/architecture.svg" alt="Diagram: identity and the continuation field join into the assemblage position, which is not a point but their joint reading; a shift resolves into metamorphosis, a new identity, branching, or closure; closed addresses stay in a registry that never reuses them, resting on an admissibility foundation that is prior to the position it judges." width="720">
</p>

*The diagram cycles through the position's two inputs, the position itself, the four ways a shift can resolve, and the registry and foundation that closure rests on (§1, §3, §5, §6).*

> GitHub does not set all formulas of this essay. The article [What Castaneda Did Not Say](https://petronus.eu/blog/what-castaneda-did-not-say/) on petronus.eu shows all of them.

This repository contains the canonical English manuscript of *What Castaneda Did Not Say* together with its executable finite non-emptiness witness and isolated mutation battery, as one citable work in the NC2.5 (Navigational Cybernetics 2.5) corpus.

> **Status (read first).** The essay gives a class-relative continuation-theoretic reading of the assemblage point's accessibility aspect. The executable companion imports the published NC2.5 source membership result, rechecks its declared numerical instance, and constructs one projection-preserving Crown-continuation expansion. It does not recompute full A1–A61 conformance, validate the manuscript's citations, prove Castaneda's ontology, supply a physical mechanism, or act as a proof-assistant formalisation.

**Author:** Maksim Barziankou (MxBv) — [LinkedIn](https://www.linkedin.com/in/maxbarzenkov)  
**Affiliation:** The Urgrund Laboratheory  
**Website:** https://petronus.eu  
**License:** CC BY-NC-ND 4.0  
**Work DOI:** 10.17605/OSF.IO/7EUWK  
**Axiomatic core anchor:** NC2.5 v2.1, DOI 10.17605/OSF.IO/NHTC5  
**Source work:** *Architectural Evolution with Navigational Cybernetics. Part One — The Crown*, DOI 10.17605/OSF.IO/ZYBT7  
**Corpus:** one work in the Navigational Cybernetics 2.5 corpus  

## Contents

| # | File | Role |
|---|---|---|
| 1 | `WHAT-CASTANEDA-DID-NOT-SAY-EN.md` | canonical English manuscript: scope, typed assemblage position, holding, event and shift, two reading windows, closure, foundation, adjacent mappings, conclusion, and references |
| — | `harness/verify_nonemptiness.py` | finite projection-preserving NC2.5/Crown continuation expansion; 22 named checks; JSON certificate output |
| — | `harness/negative_tests.py` | isolated first-red mutation battery covering the 22 scientific checks; 31/31 registered mutations |
| — | `MANIFEST.md` | repository inventory, declared checks, scope, and run commands |

## Verify in one minute

```bash
git clone https://github.com/petronushowcore-mx/What-Castaneda-Did-Not-Say.git
cd What-Castaneda-Did-Not-Say
python -B harness/verify_nonemptiness.py
python -B harness/negative_tests.py
```

Green means that the witness emits `"status": "PASS"`, all 22 named checks pass, no failed marker is present, and all 31 isolated mutations turn their intended discriminator red. No dependencies and no build step are required — Python 3 standard library only.

## Recommended reading order

1. **Essay** — read the declared class and one-way bridge from the Crown and NC2.5 before treating the assemblage-point comparison as a formal claim.
2. **Finite witness** — inspect the imported NC2.5 parameter instance and the projection-preserving continuation expansion.
3. **Mutation battery** — run the isolated changes that demonstrate the witness checks are discriminating rather than decorative.

## Verification harness

From the repository root:

```bash
python -B harness/verify_nonemptiness.py
python -B harness/negative_tests.py
python -B -O harness/verify_nonemptiness.py
python -B -O harness/negative_tests.py
```

Every command exits non-zero on failure. `verify_nonemptiness.py` prints a JSON certificate containing the NC2.5 parameter instance, the Crown factor, the product event, the primitive inventory, the scope declarations, and the 22 named check verdicts. `negative_tests.py` requires all 31 registered mutations to produce their expected first-red marker.

**What the harness covers.** The finite instance, safe fallback, gate precedence, runtime/gate-writer separation, finite candidate generator, history declarations, non-degenerate continuation relation, unique admissible realised successor, identity and Unit preservation, exact history extension, non-empty inclusion-incomparable continuation fields, product-event commutation, NC reduct preservation, focal reachability, and nondecreasing holding records.

**What the harness does not cover.** Independent reconstruction of the source work's NC2.5 membership proof; full A1–A61 conformance; empirical or human-model claims; semantic validation of the essay; physical measurement; metaphysical truth.

## How to cite

> Barziankou, M. (2026). *What Castaneda Did Not Say: The Assemblage Point as an Identity-Relative Geometry of Admissible Continuation*. Navigational Cybernetics 2.5 corpus, The Urgrund Laboratheory. DOI: [10.17605/OSF.IO/7EUWK](https://doi.org/10.17605/OSF.IO/7EUWK)

```bibtex
@misc{barziankou2026castaneda,
  author = {Barziankou, Maksim},
  title  = {What Castaneda Did Not Say: The Assemblage Point as an Identity-Relative Geometry of Admissible Continuation},
  year   = {2026},
  doi    = {10.17605/OSF.IO/7EUWK},
  note   = {Navigational Cybernetics 2.5 corpus. The Urgrund Laboratheory. License CC BY-NC-ND 4.0.}
}
```

## License

Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0).

Contact: research@petronus.eu
