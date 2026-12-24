---
title: "Özet"
source: content/N16-ergodic-theory/02-recurrence/summary.md
source_hash: "74803d97"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $T$ sonlu bir ölçüyü koruyorsa $A$'nın hemen hemen her noktası $A$'ya sonsuz kez geri döner (@thm:prc-poincare). Kompakt bir metrik uzayda hemen hemen her nokta tekrarlayan bir noktadır (@cor:prc-recurrent-points).
- $T_A$ indüklenmiş dönüşümü $\mu_A$'yı korur (@prop:prc-induced). $r_A$'nın $A$ üzerindeki integrali, $A$'ya herhangi bir anda giren noktaların kümesinin ölçüsüdür, dolayısıyla ergodik bir sistemde ortalama dönüş zamanı $1/\mu(A)$'dır (@thm:prc-kac).
- Atomu olmayan ergodik bir sistemin, küçük bir küme farkıyla, her yükseklikte bir Rokhlin kulesi vardır (@thm:prc-rokhlin).
- $A$, bir $n \le 1/\mu(A)$ için $T^{-n}A$ ile pozitif ölçüde kesişir (@prop:prc-soon) ve $\mu(A \cap T^{-n}A) > 0$ olan bütün $n$'lerin kümesi sindetiktir (@thm:prc-difference).
- Kompakt bir metrik uzayın sürekli bir dönüşümünün, $n, 2n, \dots, kn$ anlarında başlangıçlarının yakınında olan noktaları vardır (@thm:prc-multiple-recurrence). Bu, van der Waerden teoremini verir (@thm:prc-vdw).
- σ-sonlu bir ölçüyü koruyan bir dönüşüm, korunumlu bir kısma ve kayıplı bir kısma ayrılır (@thm:prc-hopf).
- Bir dönüş zamanının dağılımı ve $W(r, k)$ sayıları hesaplanabilir (@alg:prc-returns, @alg:prc-vdw).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $r_A$ | $A$ kümesine dönüş zamanı | @sec:prc-return |
| $T_A$ | $T$'nin $A$ üzerindeki indüklenmiş dönüşümü | @sec:prc-return |
| $\mu_A$ | $A$ üzerinde, $\mu(A)$'ya bölünmüş $\mu$ ölçüsü | @sec:prc-return |
| $R_A$ | $A$'nın ölçüsü pozitif olan bir parçasının yeniden $A$'da olduğu anların kümesi | @sec:prc-return-bounds |
| $W(r, k)$ | $r$ renk ve $k$ terim için van der Waerden sayısı | @sec:prc-vdw |
