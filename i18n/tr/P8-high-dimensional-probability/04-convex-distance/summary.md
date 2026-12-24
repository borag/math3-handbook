---
title: Özet
source: content/P8-high-dimensional-probability/04-convex-distance/summary.md
source_hash: "64cb65bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Dışbükey uzaklık (@def:tcd-convex-distance), $0$'ın fark örüntülerinin dışbükey örtüsüne uzaklığıdır: $d_T(x, A) = \min \{ \lvert v \rvert : v \in V(x, A) \}$ (@prop:tcd-hull).
- Bağımsız koordinatlar ve boş olmayan her kompakt $A$ için $\mathbb{P}(A) \, \mathbb{E} \, e^{d_T(X, A)^2/4} \le 1$ olur (@thm:tcd-talagrand); bunun iki Borel kümesi için bir biçimi de vardır (@cor:tcd-borel).
- $[0, 1]^n$ üzerinde dışbükey ve $1$-Lipschitz bir fonksiyon, her çarpım dağılımı için $\mathbb{P}(\lvert f(X) - Mf \rvert \ge t) \le 4e^{-t^2/4}$ eşitsizliğini sağlar (@thm:tcd-convex) ve bu, rastgele matrislerin normları için $t^2/16$ ile geçerlidir (@cor:tcd-matrix-norm).
- $f(x) \le f(y) + \sum \alpha_i(x) \mathbf{1}_{x_i \ne y_i}$ ise pencerenin mertebesi, $\lvert \alpha(x) \rvert \le \sigma$ olduğunda $\sigma$ (@thm:tcd-weights), $\lvert \alpha(x) \rvert^2 \le f(x)$ olduğunda $\sqrt{Mf}$ olur (@prop:tcd-self).



- $n$ rastgele noktanın en uzun artan zincirinin dalgalanmaları en çok $n^{1/4}$ mertebesindedir (@cor:tcd-increasing) ve gerçek mertebe $n^{1/6}$'dır (@thm:tcd-bdj).
- En kısa tur için $\mathbb{P}(\lvert T(X) - M \rvert \ge t) \le 4e^{-t^2/64}$ olur (@thm:tcd-tour); turun ortalaması ise düzgün dağılımlı noktalar için $\sqrt N$ mertebesindedir (@prop:tcd-tour-mean).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $d_T(x, A)$ | $x$'in $A$'ya dışbükey uzaklığı | @sec:tcd-distance |
| $h(x, y)$ | koordinatları $\mathbf{1}_{x_i \ne y_i}$ olan fark örüntüsü | @sec:tcd-distance |
| $U(x, A)$ | $y \in A$ olmak üzere $h(x, y)$ örüntülerinin kümesi | @sec:tcd-distance |
| $V(x, A)$ | $U(x, A)$ kümesinin dışbükey örtüsü | @sec:tcd-distance |
| $\alpha(x)$ | $f(x)$ değerini sertifikalayan ağırlıklar | @sec:tcd-certificate |
| $L_n$ | $n$ düzgün dağılımlı noktanın artan bir zincirinin en büyük büyüklüğü | @sec:tcd-certificate |
| $T(x)$ | $x$'in noktalarından geçen en kısa turun uzunluğu | @sec:tcd-tour |
