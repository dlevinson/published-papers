# Errata and corrigenda

**Estimating mode choice in decentralized shared mobility: A bagging-enhanced heterogeneous ensemble method**

TBS 44:101287 (Jul 2026)

[Article](<https://doi.org/10.1016/j.tbs.2026.101287>)

These AI-assisted notes compare the published article with the available source material. They have no formal journal status.

Arrows show the change from the published reading to the suggested correction. Some excerpts use LaTeX notation.

## Corrigenda

These discrepancies appear in both the manuscript and published article.

### Page 10, Section 5.1, paragraph 2; page 11, Table 4

<p>Text calls XGBoost the most accurate base model (75.63\%), but Table 4 lists CatBoost at 76.25\%. Recall values confirm 122 against 121 correct of 160.</p>

- <code>XGBoost demonstrates the highest accuracy (75.63\%), along with a balanced performance</code> → <code>CatBoost records the highest accuracy in Table~\ref{tab:base_model_performance} (76.25\%), while XGBoost follows at 75.63\% with a balanced performance</code>
- <code>making it the strongest overall performer in the base models</code> → <code>making it one of the strongest overall performers among the base models</code>

<!-- paper-2026-03-027 -->
