---
title: Özet
source: content/N16-ergodic-theory/11-multiple-recurrence/summary.md
source_hash: "33a2a961"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $E \subseteq \mathbb{Z}$ için bir sistem ve $\mu(A) = d^*(E)$ olan bir $A$ kümesi vardır. $A$'nın $n_1, \dots, n_k$ zamanlarındaki dönüşleri, $E$'nin aralarında bu uzaklıklar olan elemanlarını verir.
- Üç terim için ortalamalar yalnızca Kronecker çarpanı üzerine izdüşümlere bağlıdır. Bu, Roth teoremini ispatlar.
- Çoklu tekrarlama, çarpanların zincirleri, zayıf karıştırıcı genişlemeleri ve kompakt genişlemeleri boyunca yukarı geçer. Son adım, lifler üzerinde van der Waerden teoremini kullanır.
- Zayıf karıştırıcı olmayan bir genişleme, kompakt bir genişleme içerir. Demek ki maksimal bir SZ σ-cebiri $\mathcal{B}$'nin tamamıdır ve Furstenberg teoremi her sistem için doğrudur.
- $d^*(E) > 0$ olan bir tam sayılar kümesi her uzunlukta aritmetik dizi içerir. Her $k$ için $r_k(N)/N$ sayıları $0$'a yakınsar.
- Behrend'in kümeleriyle $r_3(N) \ge N e^{-4\sqrt{\log N}}$'dir.

| $\mathcal{Y}$'nin genişlemesi | Tanım | Tekrarlama neden yukarı geçer |
| --- | --- | --- |
| bir zincirin birleşimi | üyeler üretir | bir üye, bazı lifler üzerinde $A$'nın büyük kısmını görür |
| zayıf karıştırıcı | $T \times T$, $\mu \times_{\mathcal{Y}} \mu$ için ergodiktir | $f$ yerine $\mathbb{E}[f \mid \mathcal{Y}]$ konabilir |
| kompakt | hemen hemen bütün liflerde yörünge için aynı sonlu ağ | zamanlar ağla boyanır |

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $r_k(N)$ | $\{1, \dots, N\}$'nin $k$ terimli aritmetik dizi içermeyen alt kümelerinin en büyük eleman sayısı | @sec:fmr-opening |
| $\overline{d}(E)$, $d^*(E)$ | üst yoğunluk, üst Banach yoğunluğu | @sec:fmr-opening |
| $\mathcal{K}$ | Kronecker çarpanı | @sec:fmr-roth |
| $\mathcal{Y}$ | $\mathcal{B}$ içinde değişmez σ-cebir | @sec:fmr-chains |
| $\mathcal{Z}$ | $\mathcal{Y}$'yi içeren değişmez σ-cebir | @sec:fmr-dichotomy |
| $\mathfrak{S}$ | bütün SZ σ-cebirlerinin kümesi | @sec:fmr-dichotomy |
| $\lambda = \mu \times_{\mathcal{Y}} \mu$ | göreli bağımsız birleştirme | @sec:fmr-weak-mixing-extensions |
| $\lVert \cdot \rVert_x$ | $L^2(\mu_x)$'in normu | @sec:fmr-compact-extensions |
| $W(r, k)$ | van der Waerden sayısı | @sec:fmr-compact-extensions |
