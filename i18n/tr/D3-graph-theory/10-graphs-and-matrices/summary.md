---
title: Özet
source: content/D3-graph-theory/10-graphs-and-matrices/summary.md
source_hash: "c01d3607"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir çizgenin spektrumu $n$, $m$ ve üçgen sayısını verir ama çizgenin kendisini vermez: $K_{1,4}$ ve $C_4 + K_1$ eşspektrumludur.
- Cauchy-Binet: $\det(MN) = \sum_S \det M_S \det N^S$. $L_v = B_v^{\mathsf T}B_v$ ile bu formül matris-ağaç teoremini ispatlar: $\tau(G)$, $L$'nin her kofaktörüdür ve $\tau(G) = \mu_2 \cdots \mu_n/n$. Buradan $\tau(K_n) = n^{n-2}$ ve $\tau(Q_3) = 384$ bulunur.
- Yönlü bir çizge için $\tau_r(D) = \det L^{+}_r$. BEST: bağlantılı ve dengeli bir $D$ için $\operatorname{ec}(D) = \tau_r(D)\prod_v(\deg^{+}(v) - 1)!$. $(k!)^{k^{n-1}}/k^n$ tane de Bruijn dizisi vardır.
- Tutte: ancak ve ancak $G$'nin bir mükemmel eşlemesi varsa $\det T(G) \ne 0$ olur. Schwartz-Zippel ile, bir $q$ asalına göre mod alınan rastgele değerler, mükemmel eşleme için hatası en çok $n/q$ olan bir test verir. $T(G)$'nin rankı $2\nu(G)$'dir. Kasteleyn bir dikdörtgenin domino döşemelerini saydı.
- $\bar d \le \lambda_1 \le \Delta$. Bağlantılı $G$ için Perron vektörü pozitiftir ve $\lambda_1$ basittir. İki parçalı çizgelerin spektrumları simetriktir. Birbirinden farklı özdeğerlerin sayısı çaptan fazladır. Üretilmiş alt çizgeler iç içe geçer.
- Wilf: $\chi \le 1 + \lambda_1$. Hoffman: $\chi \ge 1 - \lambda_1/\lambda_n$. Oran sınırı: $k$-düzenli $G$ için $\alpha \le n(-\lambda_n)/(k - \lambda_n)$. Petersen çizgesi için $\alpha = 4$ ve $\chi = 3$.
- Cebirsel bağlantılılık $\mu_2$, ancak ve ancak çizge bağlantılı ise pozitiftir ve tam olmayan çizgeler için $\mu_2 \le \kappa$ olur. Bir Fiedler vektörü spektral bir kesim verir ve Cheeger eşitsizliği $\mu_2$'yi darboğazlara bağlar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lambda_i$ | bir çizgenin komşuluk matrisinin $i$-inci en büyük özdeğeri | @sec:gmx-matrices |
| $\mu_i$ | bir çizgenin Laplace matrisinin $i$-inci en küçük özdeğeri | @sec:gmx-matrices |
| $\tau(G)$ | bir çizgenin kapsayan ağaç sayısı | @sec:gmx-matrix-tree |
| $\tau_r(D)$ | $D$'nin $r$'ye yönelen köklü yönlü ağaçlarının sayısı | @sec:gmx-best |
| $\operatorname{ec}(D)$ | yönlü bir çizgenin Euler devresi sayısı | @sec:gmx-best |
| $T(G)$ | bir $G$ çizgesinin Tutte matrisi; her $ij$ ayrıtı için $(i, j)$ konumunda $x_{ij}$ değişkeni, $(j, i)$ konumunda $-x_{ij}$ bulunur | @sec:gmx-tutte-matrix |
