---
title: Özet
source: content/F5-computability/12-kolmogorov-complexity/summary.md
source_hash: "f6669acd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $C(x)$, $U$ için $x$ dizgisini yazdıran en kısa programın uzunluğudur. Değişmezlik teoremi, onu bir sabit farkıyla $U$'dan bağımsız kılar (@def:kolm-complexity, @thm:kolm-invariance, @prop:kolm-upper).
- $n$'den kısa $2^n - 1$ program vardır. Bu yüzden sıkıştırılamaz dizgiler vardır ve çoğu dizgi sıkıştırılamaza yakındır (@def:kolm-incompressible, @thm:kolm-incompressible, @alg:kolm-count).
- Berry paradoksu, $C$'nin hesaplanabilir her alt sınırının sınırlı olduğunu gösterir. $C$ yukarıdan hesaplanabilirdir (@thm:kolm-uncomputable, @prop:kolm-from-above).
- $T \supseteq \mathsf{Q}$ olan tutarlı ve h.s. bir teori, $C(x) > L$ önermesini yalnızca $L < L_T$ için ispatlar (@thm:kolm-chaitin).
- Önek içermeyen makineler Kraft eşitsizliğini sağlar. $\Omega$'nın ilk $n$ biti, uzunluğu en çok $n$ olan programlar için durma sorusuna karar verir (@def:kolm-prefix-free, @prop:kolm-kraft, @def:kolm-omega, @thm:kolm-omega-halting).
- Sıkıştırılamaz dizgiler, sonsuz çoklukta asal sayı olduğunu ve tek şeritli bir makinenin palindromlar için $n^2$ mertebesinde adıma ihtiyaç duyduğunu ispatlar (@prop:kolm-primes, @thm:kolm-palindromes).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{str}(n)$, $\mathrm{num}(x)$ | $n$ numaralı dizgi, $x$ dizgisinin numarası | @sec:kolm-descriptions |
| $\hat{s}$ | $1^{\lvert s \rvert} 0 s$ kodu | @sec:kolm-descriptions |
| $C_M(x)$, $C(x)$ | $M$ için ve $U$ için karmaşıklık | @sec:kolm-descriptions |
| $C_s(x)$ | $C(x)$'in $s$ aşamasındaki yaklaşımı | @sec:kolm-uncomputable |
| $L_T$ | $T$ için Chaitin'in teoreminin sınırı | @sec:kolm-chaitin |
| $K_M(x)$, $K(x)$ | önek içermeyen karmaşıklık | @sec:kolm-prefix |
| $\Omega_M$, $\Omega$ | durma olasılığı | @sec:kolm-prefix |
