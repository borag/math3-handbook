---
title: Özet
source: content/D12-algorithms/05-union-find/summary.md
source_hash: "e2e75044"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ayrık küme yapısı, MakeSet, Find ve Union işlemleri altında bir bölüntüyü tutar (@def:dsu-disjoint-sets). Kısa listeyi yeniden adlandıran bağlı listelerin maliyeti $O(m + n \log n)$'dir (@prop:dsu-lists).
- Ranka göre birleştirmeli bir ormanda (@def:dsu-rank, @alg:dsu-union) ranklar yollar boyunca artar, rankı $r$ olan köklerin ağaçlarında en az $2^r$ düğüm bulunur ve ranklar en çok $\log_2 n$ olur (@prop:dsu-rank-properties). Rankı $r$ olan düğümlerin sayısı en çok $n/2^r$'dir (@lem:dsu-rank-count). Sıkıştırmasız bir bulma işleminin maliyeti $O(\log n)$'dir.
- Yol sıkıştırma (@alg:dsu-find), bir bulma yolundaki her düğümü kökün altına asar. Yinelenen logaritma $\log^{*}$ (@def:dsu-log-star) ve rank blokları ile $m$ işlemin maliyeti $O(m \log^{*} n)$ olur (@thm:dsu-log-star).
- Ackermann fonksiyonu $A_0(j) = j + 1$, $A_k(j) = A_{k-1}^{(j+1)}(j)$ (@def:dsu-ackermann) için $A_1(j) = 2j + 1$, $A_2(j) = 2^{j+1}(j + 1) - 1$, $A_3(1) = 2047$ ve $A_4(1) > 2^{2048}$ olur (@prop:dsu-ackermann-values). Tersi $\alpha(n)$ (@def:dsu-inverse-ackermann), $n \le 2^{2048}$ için en çok 4'tür (@prop:dsu-alpha-small).
- Bir düğümün düzeyi ve yinelemesi (@def:dsu-level), $(\alpha(n) - \mathrm{level}(x)) \, \mathrm{rank}(x) - \mathrm{iter}(x)$ potansiyelini verir. Bu potansiyel kök olmayan bir düğümde hiç artmaz (@lem:dsu-potential-drop). Amortize olarak bir bağlama en çok $\alpha(n) + 1$, bir bulma en çok $\alpha(n) + 2$ maliyetlidir. Böylece $m$ işlemin maliyeti $O(m \, \alpha(n))$ olur (@thm:dsu-alpha).
- Yol yarılama (@alg:dsu-halving) ve yol bölme sınırı korur. İşaretçi algoritmaları ve hücre sorgusu modeli $\Omega(m \, \alpha(m, n))$ ister (@thm:dsu-lower-bound).
- Birleştir-bul yapısı Kruskal algoritmasını $O(m \log m)$ sürede, çevrimdışı en küçük ortak atalar problemini $O((n + q) \, \alpha(n))$ sürede (@alg:dsu-offline-lca, @thm:dsu-lca) ve bir ızgara üzerindeki perkolasyonu (@alg:dsu-percolation) çalıştırır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\log^{*} x$ | yinelenen logaritma; $\log_2$ işleminin $x$'i en çok 1'e indirmek için kaç kez uygulanması gerektiği | @sec:dsu-log-star |
| $A_k(j)$ | Ackermann fonksiyonu, $A_0(j) = j + 1$ ve $A_k(j) = A_{k-1}^{(j+1)}(j)$ | @sec:dsu-ackermann |
| $\alpha(n)$ | ters Ackermann fonksiyonu; $A_k(1) \geq n$ olan en küçük $k$ | @sec:dsu-ackermann |
