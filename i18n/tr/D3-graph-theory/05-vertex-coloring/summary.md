---
title: Özet
source: content/D3-graph-theory/05-vertex-coloring/summary.md
source_hash: "ac87a82f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\omega(G) \le \chi(G)$ ve $n/\alpha(G) \le \chi(G) \le \Delta(G) + 1$ sınırları D1'den gelir. En küçük en sonda sırası $\chi(G) \le \operatorname{col}(G) = 1 + \max_H \delta(H)$ verir. Aralık çizgelerinde sol uçlara göre açgözlü boyama ile $\chi = \omega$ olur.
- Brooks teoremi: tam çizge ya da uzunluğu tek sayı olan bir döngü olmayan bağlantılı bir çizgede $\chi \le \Delta$ olur. Lovász'ın ispatı önce $x$'in komşu olmayan iki komşusunu, en son da $x$'i boyar.
- Mycielski çizgesi $M(G)$ için $\chi(M(G)) = \chi(G) + 1$ ve $\omega(M(G)) = \omega(G)$ olur. Dolayısıyla her kromatik sayı için üçgensiz çizgeler vardır.
- Erdős teoremi: her $k$ ve $g$ için çevresi $g$'den büyük ve $\chi > k$ olan bir çizge vardır. İspat, rastgele bir çizgenin her kısa döngüsünden bir köşe siler.
- $k$-kritik bir çizgede $\delta \ge k - 1$ olur, ayırıcı klik yoktur ve çizge $(k - 1)$-ayrıt-bağlantılıdır. Hajós birleşimi $\chi \ge k$ özelliğini korur ve $\chi \ge k$ olan bütün çizgeleri kurar.
- Kromatik polinom $P(G, k) = P(G - e, k) - P(G/e, k)$ eşitliğini sağlar. Polinom $n$ dereceli ve monik olup ikinci katsayısı $-m$'dir, katsayılarının işaretleri dönüşümlüdür. Ağaçlar $k(k - 1)^{n-1}$, döngüler $(k - 1)^n + (-1)^n (k - 1)$ verir.
- Bir çizgenin her üretilmiş alt çizgesi $H$ için $\chi(H) = \omega(H)$ ise çizgeye mükemmel denir. İki parçalı çizgeler, bunların tümleyenleri ve kirişli çizgeler mükemmeldir. Bir çizge ancak ve ancak mükemmel bir eleme sıralaması varsa kirişlidir ve sözlük sıralı genişlik öncelikli arama böyle bir sıralama bulur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{col}(G)$ | $G$ çizgesinin boyama sayısı | @sec:vcol-degeneracy |
| $g(G)$ | $G$ çizgesinin çevresi | @sec:vcol-mycielski |
| $M(G)$ | $G$'nin Mycielski çizgesi | @sec:vcol-mycielski |
| $P(G, k)$ | $G$'nin kromatik polinomunun $k$'deki değeri | @sec:vcol-chromatic-polynomial |
