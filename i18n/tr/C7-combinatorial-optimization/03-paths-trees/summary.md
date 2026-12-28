---
title: Özet
source: content/C7-combinatorial-optimization/03-paths-trees/summary.md
source_hash: "b5abc567"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Olurlu bir potansiyel, her yay boyunca en çok yayın maliyeti kadar artar (@def:spst-potential). Ancak ve ancak negatif döngü yoksa böyle bir potansiyel vardır.
- $s$'den $t$'ye uzaklık, en büyük $\pi(t) - \pi(s)$ farkıdır (@thm:spst-duality). Bir yol, ancak ve ancak bütün yayları bir optimal potansiyel için sıkıysa en kısadır.
- Kalan uzaklığın bir $h$ tahminine, $-h$ bir olurlu potansiyelse izin verilir. Daha büyük bir tahmin, beraberlikler dışında, daha çok köşe bitirmez (@thm:spst-astar).
- Negatif olmayan tam sayı maliyetler için uzaklık, maliyetlere sığan kesimlerin en büyük sayısıdır (@thm:spst-cut-packing).
- Karp formülü, bir döngünün en küçük ortalamasını, tam olarak $k$ yaylı yürüyüşlerin maliyetlerinden $O(nm)$ adımda bulur (@thm:spst-karp).
- Kapsayan ağaç politopunun her köşe kümesi için bir eşitsizliği vardır (@thm:spst-tree-polytope). Kruskal algoritması bir dual çözüm verir.
- Kesim gevşetmesi $2(1 - 1/n)$'ye varan bir çarpan kaybettirebilir (@prop:spst-cut-gap). Kesimlerin yerine bölüntüler konduğunda hiçbir şey kaybolmaz (@thm:spst-partition).
- Döngülerin daraltılması, kesimlerin bir paketlemesiyle birlikte bir en ucuz köklü yönlü ağaç bulur (@alg:spst-edmonds-arborescence, @thm:spst-arborescence).
- Ancak ve ancak $r$'yi içermeyen ve boş olmayan her kümeye en az $k$ yay giriyorsa, $r$ köklü ve ortak yayı olmayan $k$ köklü yönlü ağaç vardır (@thm:spst-disjoint-arborescences).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\pi$ | bir olurlu potansiyel | @sec:spst-potentials |
| $c_\pi(a)$ | $a = (v, w)$ yayının $c(a) + \pi(v) - \pi(w)$ indirgenmiş maliyeti | @sec:spst-potentials |
| $\delta(s, v)$ | $s$'den $v$'ye uzaklık | @sec:spst-potentials |
| $\delta^+(U)$ | $U$'dan çıkan yayların kümesi | @sec:spst-cut-packing |
| $\delta^-(U)$ | $U$'ya giren yayların kümesi | @sec:spst-cut-packing |
| $\mu^*$ | bir döngünün en küçük ortalaması | @sec:spst-mean-cycle |
| $d_k(v)$ | $s$'den $v$'ye giden tam olarak $k$ yaylı bir yürüyüşün en küçük maliyeti | @sec:spst-mean-cycle |
| $E[U]$ | iki ucu da $U$'da olan ayrıtların kümesi | @sec:spst-tree-polytope |
| $\delta(U)$ | tam olarak bir ucu $U$'da olan ayrıtların kümesi | @sec:spst-cut-relaxation |
| $\delta(\mathcal{P})$ | $\mathcal{P}$ bölüntüsünün farklı sınıfları arasındaki ayrıtların kümesi | @sec:spst-cut-relaxation |
