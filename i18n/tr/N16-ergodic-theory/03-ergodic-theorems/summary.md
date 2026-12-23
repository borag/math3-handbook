---
title: "Özet"
source: content/N16-ergodic-theory/03-ergodic-theorems/summary.md
source_hash: "f381328a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Hilbert uzayının bir $U$ büzülmesi için $A_N f$, $f$'nin $Uf = f$ olan vektörler üzerine izdüşümüne, başlangıç anına göre düzgün biçimde yakınsar.
- $S_N f$ toplamları $L^2$ içinde ancak ve ancak $h \in L^2$ ile $f = h \circ T - h$ ise sınırlıdır.
- $\varepsilon > 0$ için, $\mu(A \cap T^{-n}A) > \mu(A)^2 - \varepsilon$ olan $n$ anlarının boşlukları sınırlıdır.
- $f$'nin, ortalamalardan birinin pozitif olduğu küme üzerindeki integrali negatif değildir. Demek ki $\mu \{ \sup_N \lvert A_N f \rvert > \lambda \} \le \lVert f \rVert_1 / \lambda$'dır.
- $f \in L^1$ için ortalamalar hemen her yerde ve $L^1$ içinde $\mathbb{E}[f \mid \mathcal{I}]$'ye yakınsar. Ergodik bir sistemde bu, $\int f \, d\mu$'dür.
- Hemen hemen her sayı her tabanda normaldir. Büyük sayıların güçlü yasası bir özel durumdur.
- $g_{m+n} \le g_m + g_n \circ T^m$ ve $g_1^+$ integrallenebilir ise $\frac{g_n}{n}$ hemen her yerde yakınsar. Demek ki rastgele matrislerin çarpımlarının bir en büyük Lyapunov üssü vardır.
- Bütün $f$ için bir hız yoktur ve yalnızca $f = 0$, $\frac1N$'den hızlıdır.

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $S_N f$, $A_N f$ | $f$'nin bir yörüngenin $N$ noktası üzerindeki toplamı ve ortalaması | @sec:bkh-opening |
| $\mathcal{I}$ | değişmez kümelerin σ-cebiri | @sec:bkh-opening |
| $H^U$ | $Uf = f$ olan vektörlerin uzayı | @sec:bkh-mean |
| $\lVert t \rVert_{\mathbb{Z}}$ | $t$'nin en yakın tam sayıya uzaklığı | @sec:bkh-khinchin |
| $T_b$ | $x \mapsto bx \bmod 1$ dönüşümü | @sec:bkh-ergodic |
| $M^{(n)}(x)$ | bir yörünge boyunca $n$ matrisin çarpımı | @sec:bkh-kingman |
| $\log^+ t$ | $\max(\log t, 0)$ | @sec:bkh-kingman |
| $\lambda$ | en büyük Lyapunov üssü | @sec:bkh-kingman |
