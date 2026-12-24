---
title: Özet
source: content/P8-high-dimensional-probability/07-matrix-concentration/summary.md
source_hash: "8815000a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $A \preceq B$, $B - A$'nın pozitif yarı tanımlı olduğu anlamına gelir. Logaritma ve $-A^{-1}$ bu sıralamayı korur (@thm:mci-log-monotone), kare ve üstel fonksiyon ise korumaz. $f(A)$'nın izi, artan her $f$ için bu sıralamayı korur (@prop:mci-trace-monotone).
- Simetrik matrisler için $\operatorname{tr} e^{A+B} \le \operatorname{tr}(e^A e^B)$ olur (@thm:mci-golden-thompson), ama üç çarpan için olmaz.
- $\operatorname{tr} e^{H + \log A}$, $A$'ya göre içbükeydir (@thm:mci-lieb). Bu yüzden $e^{X_i}$'lerin beklenen değerleri, bütün toplananlar için aynı anda izin içine girer (@thm:mci-master).
- Bernstein (@thm:mci-bernstein), Khinchin (@thm:mci-khinchin) ve Chernoff (@thm:mci-chernoff) eşitsizlikleri, boyut bir çarpan olarak gelmek üzere matrisler için de geçerlidir. Varyans, $\sum_i \mathbb{E} X_i^2$ toplamının normudur.
- Normun beklenen değeri en çok $\sigma \sqrt{2 \log(2n)} + \frac M3 \log(2n)$ olur (@cor:mci-expectation). Köşegen matrisler logaritmayı gerektirebilir, tam Gauss matrisi ise gerektirmez. Kuyrukta $n$'nin yerini etkin rank alabilir (@thm:mci-intrinsic).
- Kullanımlar: bir rastgele çizgenin komşuluk matrisi (@prop:mci-graph), terimlerinin bir örnekleminden bir çarpım (@prop:mci-product) ve elemanlarının bazılarından düşük ranklı bir matris (@prop:mci-completion).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f(A)$ | özvektörleri $A$'nın özvektörleri, özdeğerleri $f(\lambda_i)$ olan matris | @sec:mci-opening |
| $A \preceq B$ | $B - A$ pozitif yarı tanımlıdır | @sec:mci-order |
| $D(A \Vert B)$ | matrislerin göreli entropisi | @sec:mci-lieb |
| $\sigma$ | $\sum_i \mathbb{E} X_i^2$ toplamının, işaretler için ise $\sum_i A_i^2$ toplamının normunun karekökü | @sec:mci-bernstein |
| $M$ | bütün $\lVert X_i \rVert$ normları için bir sınır | @sec:mci-bernstein |
| $\mu_+$, $\mu_-$ | $\mathbb{E} S$'nin en büyük ve en küçük özdeğeri | @sec:mci-bernstein |
| $r(V)$ | etkin rank $\operatorname{tr} V/\lVert V \rVert$ | @sec:mci-logarithm |
