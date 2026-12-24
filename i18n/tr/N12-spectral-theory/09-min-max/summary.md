---
title: "Özet"
source: content/N12-spectral-theory/09-min-max/summary.md
source_hash: "209af578"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Öz-eşlenik ve alttan sınırlı $A$ için $\mu_k(A)$ min-maks değerleri, sırayla $\Sigma = \inf \sigma_{ess}(A)$'nın altındaki özdeğerler, sonra $\Sigma$'dır (@thm:mmax-min-max). Formun bir öz tanım kümesi aynı değerleri verir (@prop:mmax-core).
- Daha büyük bir form daha büyük min-maks değerleri verir (@cor:mmax-monotone). $N(\lambda, A)$, formun $\lambda$'nın altında kaldığı bir alt uzayın en büyük boyutudur (@lem:mmax-glazman).
- Dirichlet kesimleri özdeğerleri yükseltir, Neumann kesimleri alçaltır, dolayısıyla kutular sayma fonksiyonunu kıskaca alır (@thm:mmax-bracketing).
- Ritz değerleri $\mu_k(A)$'ları üstten sınırlar (@prop:mmax-ritz); Temple eşitsizliği, bir artıktan ve $\mu_2(A)$ için bir alt sınırdan, $\mu_1(A)$'yı alttan sınırlar (@thm:mmax-temple).
- Hidrojenin sonsuz sayıda bağlı durumu vardır (@thm:mmax-coulomb-infinite). Bir boyutta $\int V < 0$ olan zayıf bir $\lambda V$ kuyusu $-(\lambda^2/4)(\int V)^2 + O(\lambda^3)$ enerjisiyle bağlar (@prop:mmax-weak-coupling); üç boyutta zayıf kuyular bağlamaz.
- $-d^2/dx^2 + x^4$ için Jacobi döndürmeleri Ritz değerlerini, Hermite artıkları Temple sınırını verir (@alg:mmax-ritz, @alg:mmax-temple).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu_k(A)$ | $A$'nın $k$ numaralı min-maks değeri | @sec:mmax-principle |
| $\Sigma$ | $A$'nın esas spektrumunun alt ucu | @sec:mmax-principle |
| $N(\lambda, A)$ | $A$'nın özdeğer sayma fonksiyonu | @sec:mmax-consequences |
| $N_D(\lambda)$ | kutuların Dirichlet sayma fonksiyonlarının toplamı | @sec:mmax-bracketing |
| $N_N(\lambda)$ | kutuların Neumann sayma fonksiyonlarının toplamı | @sec:mmax-bracketing |
