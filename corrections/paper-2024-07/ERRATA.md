# Errata and corrigenda

**An agent‑based simulation model for the growth of the Sydney Trains network**

Environment and Planning B 51(8):1873–1894 (2024), CC BY 4.0

[Article](<https://doi.org/10.1177/23998083231224831>)

These AI-assisted notes compare the published article with the available source material. They have no formal journal status.

Arrows show the change from the published reading to the suggested correction. Some excerpts use LaTeX notation. The symbol ∅ indicates an insertion or deletion.

## Errata

These discrepancies appear only in the published version.

### p. 4 Table 1, row BCR; p. 7 equation (3)

<p>The active branch prints an empty denominator for the BCR unit. Equation (3) divides access in ppl by cost in \$, so the unit is ppl/\$.</p>

- ∅ → <code>\$</code>

<!-- paper-2024-07-006 -->

### p. 4 Table 1, row w; p. 8 equation (5)

<p>The active branch prints an empty numerator for the link weight unit. Equation (5) multiplies weight by length in km to give cost in \$, so the unit is \$/km.</p>

- ∅ → <code>\$</code>

<!-- paper-2024-07-007 -->

## Corrigenda

These discrepancies appear in both the manuscript and published article.

### p. 4 Table 1; p. 7 equation (4); p. 8 definitions; p. 9 Constraints

<p>Table 1 defines N as stations per line. Equation (4) also uses N as the upper limit of a sum of cells. A separate symbol M removes the second meaning.</p>

- <code>transit lines &amp; \# \\</code> → <code>transit lines &amp; \# \\ $M$ &amp; Number of cells in the access sum &amp; \# \\</code>
- <code>stations per line &amp; \# \\</code> → <code>stations per line &amp; \# \\ $n$ &amp; Index for cells &amp; -- \\</code>
- <code>\sum_{n=1}^N</code> → <code>\sum_{n=1}^{M}</code>
- <code>$f(T_{S_j-n} )$ is the impedance function.</code> → <code>$f(T_{S_j-n} )$ is the impedance function, and $M$ is the number of cells in the sum.</code>

<!-- paper-2024-07-011 -->

### p. 3 Agent-based model; p. 19 conclusion

<p>The conclusion says the passive land use agent changed endogenously. The abstract, the method and the framework say land use changes exogenously, and the next sentence proposes an active agent.</p>

- <code>was passive and changed endogenously</code> → <code>was passive and changed exogenously</code>

<!-- paper-2024-07-020 -->
