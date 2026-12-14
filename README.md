# Rational curves on Calabi–Yau threefolds of Picard number at least two

**Haoran Zhu · Research draft · 14 December 2026**

[Read the manuscript](rational-curves.pdf) · [View the LaTeX source](rational-curves.tex) · [Bibliography](rational-curves.bib) · [Verification notes](VERIFICATION.md)

> **Status**  
> This is an AI-generated proof attempt awaiting independent mathematical verification. Please cite it as a proposed argument.

Does every smooth simply connected projective threefold with trivial canonical bundle contain a rational curve? This draft treats Picard number at least two, including the rank-two question of Sano recorded by [Oguiso, Question 1.7(2)](https://arxiv.org/pdf/1206.1649#page=3).

## Main statements

**Theorem 1.1.** Let $X$ be a smooth simply connected complex projective threefold with $K_X\sim 0$ and $\rho(X)\ge 2$. Then $X$ contains a rational curve.

**Corollary 1.2.** For a smooth complex projective threefold with $K_X\sim 0$ and $\rho(X)\ge 2$, the proposed criterion is $c_2(X)\not\equiv 0$ as a numerical curve class. The exceptions are precisely the threefolds admitting a finite étale cover by an abelian threefold. Even with zero irregularity there are such examples of Picard numbers two and three, as shown by [Oguiso and Sakurai, Theorem 0.1](https://arxiv.org/pdf/math/9909175#page=2).

The case of Picard number one remains open. The argument makes no assumption that the nef boundary contains a nonzero rational class.

## Idea of the proof

Suppose there is no rational curve. On a rational plane through an ample class, approximate an irrational nef boundary ray by ample Cartier divisors. Riemann–Roch supplies enough sections to find a covering family of curves of small degree for each polarisation. The key comparison in Proposition 1.3 shows that for successive polarisations these curves have the same numerical class. A fixed curve would then have bounded degree, although its degree tends to infinity by construction.

## Origin and review

Dot developed the proposed argument during an autonomous AI investigation. Codex prepared the shorter comparison of successive polarisations, the count using initial monomials and the text of this draft. The initial checks were AI-assisted. The [verification notes](VERIFICATION.md) identify the steps most in need of independent review.

Corrections are welcome in [Issues](https://github.com/team096/Rational-Curves-on-Calabi-Yau-Threefolds/issues). Please include the commit and the relevant statement or page.

## Building the PDF

With a TeX distribution including BibTeX, run the following in the repository root.

```sh
latexmk -pdf rational-curves.tex
```

## Citation

Haoran Zhu. *Rational curves on Calabi–Yau threefolds of Picard number at least two*. AI-generated proof attempt, research draft of 14 December 2026. [GitHub archive](https://github.com/team096/Rational-Curves-on-Calabi-Yau-Threefolds). Please identify the version by its commit hash.

## Rights

© 2026 Haoran Zhu. All rights reserved. Public reading and scholarly citation are permitted. No additional permission to redistribute or adapt this work is granted. See [LICENSE](LICENSE).
