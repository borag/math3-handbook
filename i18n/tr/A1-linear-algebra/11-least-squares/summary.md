---
title: Özet
source: content/A1-linear-algebra/11-least-squares/summary.md
source_hash: "a8361b02"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bilinmeyenlerden daha fazla denklemi olan bir $A\mathbf{x} = \mathbf{b}$ sisteminin genellikle çözümü yoktur. Bir en küçük kareler çözümü $\hat{\mathbf{x}}$, $\mathbf{r} = \mathbf{b} - A\mathbf{x}$ artığının uzunluğunu, dolayısıyla hataların karelerinin toplamını mümkün olduğunca küçük yapar.
- $A\hat{\mathbf{x}}$, $\mathbf{b}$'nin $C(A)$ üzerindeki ortogonal izdüşümü $\mathbf{p}$'dir ve $\mathbf{b} - \mathbf{p}$ artığı $C(A)$'ya ortogonaldir. En küçük kareler çözümleri her zaman vardır.
- En küçük kareler çözümleri, $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$ normal denklemlerinin çözümleridir (@thm:normal-equations).
- $N(A^{\mathsf T}A) = N(A)$ ve $\operatorname{rank}(A^{\mathsf T}A) = \operatorname{rank} A$. En küçük kareler çözümü, ancak ve ancak $A$'nın sütunları bağımsız olduğunda tektir ve o zaman $\hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}$ olur. Genel durumda çözümler $\hat{\mathbf{x}} + N(A)$ kümesini oluşturur.
- $\sqrt{\det(A^{\mathsf T}A)}$, $A$'nın bağımsız sütunlarının gerdiği paralelotopun hacmidir.
- Regresyon doğrusu ortalama noktadan geçer ve eğimi $\sum (t_i - \bar t)(y_i - \bar y) / \sum (t_i - \bar t)^2$ ifadesidir. Bilinmeyenler doğrusal olarak girdiğinde polinomlar, çemberler ve konikler de aynı yolla uydurulur.
- $A = QR$ ile en küçük kareler çözümü $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ denklemini çözer. QR, normal denklemlerin yaklaşık yarısı kadar basamak kaybeder.
- Eşit aralıklı $N$ örnekte, $j < N/2$ için örneklenmiş $1, \cos jt, \sin jt$ vektörleri ortogonaldir. En iyi trigonometrik polinomun katsayıları ayrık Fourier katsayılarıdır ve her biri tek bir iç çarpımdır.
- Bir $\delta\mathbf{b}$ değişimi $\hat{\mathbf{x}}$'i en çok $\kappa(A)\lVert \delta\mathbf{b} \rVert / \lVert \mathbf{p} \rVert$ bağıl miktarında kaydırır. Burada $\kappa(A)$, $A$'nın en büyük uzatmasının en küçük uzatmasına oranıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat{\mathbf{x}}$ | $A\mathbf{x} = \mathbf{b}$ sisteminin bir en küçük kareler çözümü | @sec:inconsistent-systems |
| $\mathbf{r}$ | $\mathbf{b} - A\mathbf{x}$ artığı | @sec:inconsistent-systems |
