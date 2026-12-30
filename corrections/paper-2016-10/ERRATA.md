# Errata and corrigenda

**Is Bikesharing Contagious? Modeling its effects on System Membership and General Population Cycling**

TRR 2587:125–132 (2016)

[Article](<https://doi.org/10.3141/2587-15>)

These AI-assisted notes compare the published article with the available source material. They have no formal journal status.

Arrows show the change from the published reading to the suggested correction. Some excerpts use LaTeX notation.

## Errata

These discrepancies appear only in the published version.

### p. 128, below Equation 2b

<p>Equations 2a and 2b have no t_i. Table 1 note a gives the season indicators to t_1 only, and t_0 is the previous season.</p>

- <code>$t_0$ and $t_i$ are season binary indicators</code> → <code>$t_0$ is the previous season and $t_1$ is the current season, which enters Equation~\ref{eq:2a} as season binary indicators</code>

<!-- paper-2016-10-006 -->

### p. 129, Table 2, row t1 = 2011

<p>Model 1B has no season indicators, so Model 1B has no base season. The 2012 and 2013 rows show na for Model 1B.</p>

- <code>(Base case)</code> → <code>na</code>

<!-- paper-2016-10-009 -->

### p. 129, Table 3, note b

<p>A 1-unit change gives the Table 2 slope, 0.064. Table 3 prints 2.226, which is the slope times the mean of 35, the effect of a 100\% change.</p>

- <code>unit change in outcome for a 1-unit change in independent variable</code> → <code>unit change in outcome for a 100\% change in independent variable, so a 1\% change corresponds to one-hundredth of the value shown</code>

<!-- paper-2016-10-011 -->

## Corrigenda

These discrepancies appear in both the manuscript and published article.

### p. 129, Results, first paragraph; Table 2

<p>Table 1 defines the predictor as subscribers per 1,000 residents in t_0 for the same block group. This predictor is a previous level, not growth nearby.</p>

- <code>membership growth nearby</code> → <code>membership per 1,000 residents in the same block group in the previous season</code>

<!-- paper-2016-10-010 -->

### p. 129, Table 3; pp. 129–130, text

<p>The text gives the dy/ex values as effects of 1\% changes. The 1\% effects are 0.00095, 0.00019 and 0.02226 net subscribers per 1,000 residents.</p>

- <code>2.2 additional new members in a block group</code> → <code>about 0.022 additional net new members per 1,000 residents in a block group</code>
- <code>0.02 additional new members</code> → <code>about 0.0002 additional net new members per 1,000 residents</code>
- <code>0.1 additional new members</code> → <code>about 0.001 additional net new members per 1,000 residents</code>

<!-- paper-2016-10-012 -->

### p. 130, first column; Table 4, row ln(α)

<p>The α parameter was significant in the two negative binomial models (Models 2B and 2C), which suggested that the dependent variable h_rb was overdispersed, and negative binomial regression was appropriate (Table 4).</p>

<!-- paper-2016-10-014 -->
