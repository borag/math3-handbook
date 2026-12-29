---
title: "Özet"
source: content/C7-combinatorial-optimization/06-matching-polytope/summary.md
source_hash: "c5d933a1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Yalnızca $x \ge 0$ ve köşelerin denklemleri varken bir doğrusal program yarımlar seçebilir. Bir tek pariteli kesim, böyle bir noktayı bütün mükemmel eşlemelerden ayırır (@def:mpol-perfect).
- Çift stokastik matrisler, permütasyon matrislerinin karışımlarıdır (@thm:mpol-birkhoff). İki parçalı bir çizge için köşelerin eşitsizlikleri bütün eşlemeleri betimler (@thm:mpol-bipartite).
- Tek pariteli kesimlerle birlikte denklemler her çizgenin mükemmel eşlemelerini betimler (@thm:mpol-edmonds). Bir ispat Bölüm 5'in algoritmasını kullanır, öbürü iki karışımı sıkı bir kesimde yapıştırır.
- Çiçek eşitsizlikleriyle birlikte köşelerin eşitsizlikleri bütün eşlemeleri betimler (@thm:mpol-matching-polytope). Tam sayı olan ağırlıklar için dual programın tam sayılı bir optimal çözümü vardır (@thm:mpol-cunningham-marsh).
- $n \ge 6$ çift olmak üzere $K_n$ için her $x_e \ge 0$ ve iki tarafında da en az üç köşe olan her tek pariteli kesim bir fasettir (@thm:mpol-facets).
- $T$-bağlarının karışımlarının üstündeki noktaları $T$-kesimleri verir (@thm:mpol-t-join).
- Bir Gomory-Hu ağacının $n - 1$ kesimi arasında bir en küçük tek pariteli kesim vardır (@thm:mpol-padberg-rao, @alg:mpol-odd-cut).
- Bir genişletilmiş formülasyonun en küçük büyüklüğü, gevşeklik matrisinin negatif olmayan rankıdır (@thm:mpol-yannakakis).
- Birkaç kesim eklenmiş bir doğrusal program bir en ucuz mükemmel eşleme bulur. Rastgele ağırlıklar bir eşlemeyi yalıtır (@sec:mpol-computing).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{PM}(G)$ | $G$'nin mükemmel eşleme politopu | @sec:mpol-opening |
| $D_n$ | çift stokastik $n \times n$ matrislerin kümesi | @sec:mpol-bipartite |
| $\operatorname{M}(G)$ | $G$'nin eşleme politopu | @sec:mpol-bipartite |
| $Q(G)$ | Edmonds'ın sisteminin çözümleri | @sec:mpol-edmonds |
| $E[U]$ | iki ucu da $U$'da olan ayrıtların kümesi | @sec:mpol-matching |
| $\widehat{G}$ | $G$'nin iki kopyası ve her köşe ile kopyası arasında bir ayrıt | @sec:mpol-matching |
| $R(G, T)$ | her $T$-kesiminde toplamı en az 1 olan $x \ge 0$ noktaları | @sec:mpol-t-join |
| $\operatorname{xc}(P)$ | $P$'nin genişletme karmaşıklığı | @sec:mpol-extension |
| $S$ | gevşeklik matrisi | @sec:mpol-extension |
| $\operatorname{rk}_+(S)$ | $S$'nin negatif olmayan rankı | @sec:mpol-extension |
