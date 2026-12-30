# Errata and corrigenda

**Ensemble methods for route choice**

TRC 167:104803 (Oct 2024)

[Article](<https://doi.org/10.1016/j.trc.2024.104803>)

These AI-assisted notes compare the published article with the available source material. They have no formal journal status.

Arrows show the change from the published reading to the suggested correction. Some excerpts use LaTeX notation.

## Corrigenda

These discrepancies appear in both the manuscript and published article.

### Page 8, item 9 and Equation (3); definitions on pages 8-9

<p>Equation (3) gives Z = 1 for a route that shares no link. Two identical routes give Z = 0.5. Z cannot be 0.</p>

- <code>is between 0 and 1 where 1 indicates that the two routes are the same as in</code> → <code>is greater than 0 and at most 1, where 1 indicates that the route shares no link with any other route in the choice set and smaller values indicate more overlap, as in</code>

<!-- paper-2024-14-020 -->

### Page 14, Equation (9) and its definitions; page 25, Table 7

<p>Table 7 uses the chosen route length: 14 / 2 = 7. The definition says predicted route, which gives 14 / 16. The table row also reuses the shared-length symbol.</p>

- <code>in the predicted route</code> → <code>in the chosen route</code>
- <code>in the predicted route</code> → <code>in the chosen route</code>
- <code>chosen route ($L_s$)</code> → <code>chosen route ($L_{k}$)</code>

<!-- paper-2024-14-030 -->

### Page 15, Table 3 and Section 3.6.3, item 4

<p>Table 3 puts a false negative under a negative prediction for an actual positive. The sentence says predicted-to-be-taken, which is a positive prediction.</p>

- <code>predicted-to-be-taken</code> → <code>predicted-to-be-untaken</code>

<!-- paper-2024-14-032 -->

### Page 20, Table 5, Validation Set 2, RMSE column

<p>Validation Set 2 RMSE order is 3595 &lt; 3696 &lt; 3715. Stacking-svm is second best, but the italics mark Ranked Choice.</p>

- <code>\textit{3715}</code> → <code>3715</code>
- <code>&amp;3696</code> → <code>&amp;\textit{3696}</code>

<!-- paper-2024-14-038 -->
