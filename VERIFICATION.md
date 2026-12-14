# Verification notes

The draft asks whether a smooth simply connected projective threefold over the complex numbers with trivial canonical bundle and Picard number at least two contains a rational curve. Theorem 1.1 is the proposed answer. The covering curves in Proposition 1.3 are auxiliary curves. No assertion about their genus is needed.

## Questions for mathematical review

| Passage | What to check |
| --- | --- |
| Lemma 2.1 | For fixed $L$ and rational $t$ below the Seshadri constant, check the jet order on the blowup and independence of the products with initial exponents $ka+u$. Only after passage to the limit in $k$ does $t$ tend to the Seshadri constant. |
| Theorem 2.2 and Lemma 2.3 | Check the exceptional set in [Ein–Küchle–Lazarsfeld, Theorem 3.1](https://arxiv.org/pdf/alg-geom/9408003#page=14). The criterion applies to every subvariety not contained in the countable union, including the threefold itself. |
| Lemma 3.1 | Check the order of the pullback along the entire smooth normalisation fibre, the trivial conormal bundle and passage back to the image curve. The point where propagation starts may be singular on that image. The family is shrunk before choosing the divisor. |
| Lemma 3.2 | Check that the second family gives infinitely many distinct curves meeting a fixed member of the first family when the numerical classes differ. The high-multiplicity locus then contains a surface. The strict inequality uses a section of $L$ itself. |
| Proposition 1.3 | Verify the direction of the nef comparison. Curves chosen for $L_{i+1}$ have bounded $L_i$-degree. Equality of numerical classes for every sufficiently large pair of consecutive indices gives a single fixed class. |
| Lemma 4.1 and Proposition 4.2 | Check the signed approximation error on both sides. On the negative side, the fixed surface is used to prove vanishing of the second and third cohomology. The estimate for the full sequence of convergents then controls consecutive upper approximants. |
| Section 5 | Check [Diverio–Ferretti, Theorem 2.2](https://ems.press/content/serial-article-files/43344#page=5) and [Liu–Svaldi, Lemma 2.2](https://ems.press/content/serial-article-files/26684#page=6) under the stated hypotheses. Only the two-dimensional section of the nef cone is used. The classification of the flat cases enters the last assertion of Corollary 1.2. |

## Scope of the checks

The draft has undergone AI-assisted mathematical review, compilation with BibTeX, checks of the internal references and visual inspection of the PDF. Independent mathematical verification is still needed. The argument does not depend on a computer search, a numerical experiment or another unpublished manuscript.

For a report of a gap, please identify the commit, statement and precise implication at issue.
