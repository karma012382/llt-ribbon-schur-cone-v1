# Ribbon Schur positivity of unicellular LLT polynomials through degree eight

We determine which unit interval graphs on at most eight vertices have a unicellular LLT polynomial that is a nonnegative combination of ribbon Schur functions at every power of q. Of the 2,055 naturally ordered graphs, 1,266 pass and 789 fail. The smallest failures have five vertices. One of them is the chain K₂∨K₃∨K₂ of cliques glued at single vertices. Michael Kim's smallest example is the six-vertex chain K₂∨K₄∨K₂ (arXiv:2612.40046, §3). Exactly 1,250 graphs avoid the five minimal failures, and these are the disjoint unions of graphs that pass by a theorem of Victor Wang (arXiv:2504.08187); 16 others pass as well. We also prove that K_{p+1}∨K_{2k+1}∨K_{s+1} fails for all p, k, s ≥ 1. The computer-assisted proof also gives the number of facets of the cone spanned by the ribbon Schur functions: 134 in degree 7 and 50,173 in degree 8. The counts 6, 9 and 34 in degrees 4 to 6 follow from work of Billera, Thomas and van Willigenburg (arXiv:math/0405434v3, §6). The facet lists also confirm, for all degrees up to 8, the conjecture of Billera, Thomas and van Willigenburg that distinct ribbon Schur functions give distinct facets of the cone of F-positive symmetric functions, those with nonnegative coefficients in Gessel's fundamental quasisymmetric functions (arXiv:math/0405434v3, Conjecture 6.1).

Kangsu Kim | ORCID 0009-0003-3133-8151 | KΛRMA Research | KARMA082@proton.me

## Reproduce the results

Use Python 3.10 or newer with the standard library. No download or package installation is needed. Run from the directory containing this file.

    python -I -B -X utf8 verify.py
    python -I -B -X utf8 verify.py --force-fail
    python -I -B -X utf8 verify.py --show 12110
    python -I -B -X utf8 verify.py --show all > coefficients.txt

On the reference machine with Python 3.13, full verification took about 80 seconds and `--force-fail` took less than one second.

The ordinary run ends with BAD=0 and exits 0. The negative control replaces the separating normal at q² in 12110, removes tight normals for one ribbon and removes one graph from the Wang comparison. It must report all three detections, print BAD=1 and exit 1. Each summary row gives graphs, graphs that fail, graph and power pairs, failing pairs, facets and pairs of a facet and one of its ridges. Degree eight takes most of the time. For dimensions one and two the last entry is a zero placeholder because the verifier uses a direct orthant check.

The last two commands run the same proof and print coefficients for one graph or for every graph. Each expansion lists pairs (descent mask, multiplicity). Bit i-1 marks descent i. A failing coefficient instead gets a separating normal in the printed partition order. See the last page of the manuscript for a worked example.

The Conjecture 6.1 lines give the number of extreme rays and the rank of the normals vanishing on each ribbon. The Wang comparison tests equality of sets in each degree. It reports 1,250 graphs and lists the 16 additional graphs that pass.

## Scope and files

Theorem 1 is an exact integer computation and Theorem 2 a written proof. The program also checks 1,728 triples of positive parameters. No Lean formalization is included. Results for larger degrees are outside the classification.

Read MANUSCRIPT.pdf or MANUSCRIPT.md for the proofs and SUMMARY_KO.md for a Korean overview. The TeX source uses Times New Roman and Arial. To rebuild in a separate directory, set SOURCE_DATE_EPOCH=1798329600 and run Tectonic 0.17.0 on MANUSCRIPT.tex. SHA256SUMS.txt covers the eight other files. CITATION.cff supplies citation details. Version 1.0.0, 2026-12-27, MIT license.

## Disclosure

Large language models (Claude Opus, Gemini, and GPT/Codex) were used in proof search, exact-integer verification, and drafting. I directed the research, set the verification standards, reviewed all results, and take full responsibility for the content.
