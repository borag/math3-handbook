---
title: Özet
source: content/D3-graph-theory/06-edge-coloring/summary.md
source_hash: "1bfa6bf4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $G$ çizgesinin bir ayrıt boyaması, $L(G)$ ayrıt çizgesinin bir köşe boyamasıdır, bu yüzden $\chi'(G) = \chi(L(G))$ olur. Açgözlü algoritma $\Delta \le \chi' \le 2\Delta - 1$ verir. Ayrıtlar için Menger teoremi, bir ayrıt çizgesinde köşeler için Menger teoremidir.
- Kőnig teoremi: iki parçalı çizgelerde $\chi' = \Delta$ olur. İki renkli bir alterne yol bir rengi boş yapar ve iki parçalılık, yolun ayrıtın öbür ucundan uzak durmasını sağlar.
- Vizing teoremi: basit çizgelerde $\chi' \le \Delta + 1$ olur. Misra-Gries adımı bir yelpaze, bir yol değişimi ve bir döndürmeyle bir ayrıtı daha boyar ve algoritmanın tamamı $O(mn)$ zamanda çalışır.
- $\chi' = \Delta$ ise çizge birinci sınıf, $\chi' = \Delta + 1$ ise ikinci sınıf bir çizgedir. En büyük derecesi aynı olan aşırı dolu bir alt çizge, çizgenin ikinci sınıf olmasını zorunlu kılar. Petersen çizgesi ikinci sınıftır ve en küçük snarktır. Sınıfı belirlemek, kübik çizgeler için bile NP-tamdır.
- İlmeği olmayan çoklu çizgelerde Shannon'a göre $\chi' \le \lfloor 3\Delta/2 \rfloor$ ve Vizing'e göre $\chi' \le \Delta + \mu$ olur. Shannon üçgeni, birinci sınırın en iyi mümkün sınır olduğunu gösterir.
- Tait teoremi: dört renk teoremi, ancak ve ancak köprüsü olmayan her kübik düzlem çizgesinin bir Tait boyaması varsa doğrudur. Renkler sıfırdan farklı bit ikilileridir ve iki yüzün renklerinin toplamı, aralarındaki ayrıtın rengini verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L(G)$ | $G$ çizgesinin ayrıt çizgesi | @sec:ecol-line-graphs |
| $\mu(G)$ | $G$ çoklu çizgesinin katlılığı | @sec:ecol-multigraphs |
