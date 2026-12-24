---
title: Özet
source: content/D1-discrete-mathematics/13-colorings-planar/summary.md
source_hash: "148d99bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $k$ renkli bir boyama, köşelere $\{1, \dots, k\}$ kümesinden renkler verir ve her ayrıtın iki ucunun renkleri farklı olur (@def:coloring). Kromatik sayı $\chi(G)$, böyle en küçük $k$ sayısıdır (@def:chromatic-number).
- Bir klik $\chi(G) \ge \omega(G)$ eşitsizliğini zorunlu kılar, küçük bağımsız kümeler ise $\chi(G) \ge n / \alpha(G)$ eşitsizliğini zorunlu kılar (@prop:col-lower-bounds).
- Açgözlü algoritma köşeleri belirli bir sırayla boyar ve her köşeye boş olan en küçük rengi verir (@alg:greedy-coloring). En çok $\Delta(G) + 1$ renk kullanır (@thm:greedy-bound). Sıra önemlidir (@ex:col-crown).
- Bir çizge ancak ve ancak iki parçalıysa 2-boyanabilir; bu da ancak ve ancak çizgenin, uzunluğu tek sayı olan döngüsü yoksa olur (@thm:col-two-colorable). $C_n$ döngüsü için çift $n$ olduğunda $\chi = 2$, tek $n$ olduğunda $\chi = 3$ olur (@prop:odd-cycle-chromatic).
- Brooks teoremi: tam çizge de uzunluğu tek sayı olan bir döngü de olmayan bağlantılı bir çizge için $\chi(G) \le \Delta(G)$ olur (@thm:brooks).
- Düzlem çizgesi, kesişmeden çizilmiş bir çizgedir ve çizimi düzlemi yüzlere böler (@def:plane-graph, @def:face).
- Euler formülü: bağlantılı bir düzlem çizgesi için $v - e + f = 2$ olur (@thm:euler-formula).
- $v \ge 3$ olan bağlantılı bir düzlemsel çizgede $e \le 3v - 6$ olur, üçgensiz ise $e \le 2v - 4$ olur (@prop:planar-edge-bound). Bu yüzden $K_5$ ve $K_{3,3}$ düzlemsel değildir (@cor:col-k5-k33) ve her düzlemsel çizgenin derecesi en çok 5 olan bir köşesi vardır (@cor:col-degree-five).
- Her düzlemsel çizge 5 renkle boyanabilir (@thm:five-color). İspat, tümevarımla ve bir Kempe zinciri boyunca iki rengin bir kez değiştirilmesiyle yapılır (@lem:col-kempe-swap). Dört renk de yeter (@thm:four-color) ama bilinen bütün ispatlar bilgisayar kullanır.
- Ayrıt boyama, komşu ayrıtlara farklı renkler verir (@def:edge-coloring). Kromatik indeks $\Delta \le \chi'(G) \le \Delta + 1$ eşitsizliğini sağlar (@thm:col-vizing) ve çift $n$ için $\chi'(K_n) = n - 1$ olur, bu da herkesin herkesle oynadığı bir turnuvanın fikstürüyle görülür (@prop:col-round-robin).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\chi(G)$ | bir $G$ çizgesinin kromatik sayısı, $G$'nin $k$ renkle uygun bir boyamasının bulunduğu en küçük $k$ | @sec:vertex-colorings |
| $\alpha(G)$ | bir $G$ çizgesinin bağımsızlık sayısı, bağımsız bir köşe kümesinin en büyük eleman sayısı | @sec:vertex-colorings |
| $\chi'(G)$ | bir $G$ çizgesinin kromatik indeksi, $G$'nin $k$ renkle uygun bir ayrıt boyamasının bulunduğu en küçük $k$ | @sec:edge-colorings |
