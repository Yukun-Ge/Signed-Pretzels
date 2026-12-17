# Sliceness and signed crossings in paired odd pretzel knots

Computational supplement, version 1 · 17 December 2026

The archive contains Python source, numerical tables, reference outputs and a
partial Lean formalization. The manuscript is distributed separately. The
archive and its landing page are identified in Appendix A.

## Reproduce the main calculations

From the extracted archive root, run these commands. Both checks use only
the Python 3.10+ standard library. The comparison commands use GNU coreutils
and diff or their equivalents.

~~~sh
sha256sum -c SHA256SUMS
(cd anc && python3 -B verify.py) > replay.txt
diff -u anc/results.txt replay.txt
(cd anc && python3 -B hkl_check.py) > control.txt
diff -u anc/hkl.txt control.txt
~~~

The first program runs the seven calculation scripts detailed in anc/README.md.
The second reconstructs the two degree-three cover determinants for b = 7
from the crossing words. Neither program reads its reference output. A
successful diff prints nothing. Keep Python assertions enabled throughout.

## Cross-check the numerical tables

The optional script below uses SymPy, tested with version 1.14.0. It reads
the nine coefficient rows of Section 6 and the seventeen root rows of Section 7
from tables.txt. To compare with the actual manuscript, supply the path to the
corresponding main.tex as the first argument instead.

~~~sh
python3 -B independent.py > comparison.txt
diff -u crosscheck.txt comparison.txt
~~~

The script recomputes the resultant and checks congruences, coefficient signs,
the bound on the negative ray and all 8,634 integers in the final search.
It compares the root table with the output of curves.py in anc/results.txt.
That comparison checks transcription. The script does not independently
derive the cyclotomic input polynomials.

## Lean 4

See lean/README.md for the theorem map, the formal hypotheses and further
comparisons with the Python data. To run a clean check with elan, Git and
the pinned version of mathlib, use the following commands.

~~~sh
cd lean
lake update
lake exe cache get
lake env python3 rebuild.py
~~~

The first two Lake commands need network access on a fresh installation.
The audit examines theorem dependencies, including those of generated lemmas.
The Lean results apply to the stated algebraic and combinatorial models.
They leave geometric inputs and several transfers to those models as hypotheses.
No claim of full formal verification of the paper is made.

OpenAI's ChatGPT assisted in writing and testing the Python and Lean sources.
