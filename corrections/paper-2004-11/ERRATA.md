# Errata and corrigenda

**Optimal Freeway Ramp Control without Origin-Destination Information**

TRB 38(10):869–887 (2004)

[Article](<https://doi.org/10.1016/j.trb.2003.11.003>)

These AI-assisted notes compare the published article with the available source material. They have no formal journal status.

Arrows show the change from the published reading to the suggested correction. Some excerpts use LaTeX notation.

## Errata

These discrepancies appear only in the published version.

### Page 882, section 4.4, case (a); preceding sentence on the same page.

<p>Printed case (a) has no relation symbol between M'_2 and M_2. The sentence before case (a) and the author manuscripts give M'_2 \leqslant M_2.</p>

- <code>M'_2</code> → <code>M'_2\leqslant</code>

<!-- paper-2004-11-021 -->

## Corrigenda

These discrepancies appear in both the manuscript and published article.

### Page 878 (Q definition); page 879, equations (2)–(4); page 881 (weights).

<p>Equation (3) integrates a rate, so it counts departures equally. Equation (4) weights each departure by T - t. The area under the departure curve needs that weight.</p>

- <code>the integral of departure rates over the whole control period</code> → <code>the integral over the whole control period of departure rates weighted by the remaining time $T-t$</code>
- <code>Q_t\,\mathrm{d}t</code> → <code>(T-t)\,Q_t\,\mathrm{d}t</code>

<!-- paper-2004-11-015 -->

### Page 880, equation (7) and prose; page 881, equation (14); page 882, backward test.

<p>Equations (7) and (14) and the backward test permit M = 0. The prose says "positive", which excludes the ramp closure that the paper supports.</p>

- <code>must be positive</code> → <code>must be non-negative</code>

<!-- paper-2004-11-017 -->

### Page 883, first paragraph and the Q lines; page 882, Fig. 4 values.

<p>An increase of n in M'_1 needs B_2 to decrease by n. M'_2 must then decrease by n/(1 - \alpha_2), not n/\alpha_2. The Q lines already agree.</p>

- <code>M_2-n/\alpha_2</code> → <code>M_2-n/(1-\alpha_2)</code>

<!-- paper-2004-11-022 -->

## Corrections of uncertain origin

The available evidence does not establish when these discrepancies arose.

### Page 879, Fig. 3; page 880, equation (11) and prose; page 882, text below Fig. 4.

<p>Figure 3 puts section K upstream and section 1 downstream. Equation (11) reads from section k - 1, the downstream section. Figure 4 calculates B_2 from B_3.</p>

- <code>B_{k-1,t-\Delta_{k,k-1}}</code> → <code>B_{k+1,t-\Delta_{k+1,k}}</code>
- <code>X_{j,t-\Delta_{k,k-1}}</code> → <code>X_{j,t-\Delta_{k+1,k}}</code>
- <code>M_{i,t-\Delta_{k,k-1}}</code> → <code>M_{i,t-\Delta_{k+1,k}}</code>

<!-- paper-2004-11-018 -->
