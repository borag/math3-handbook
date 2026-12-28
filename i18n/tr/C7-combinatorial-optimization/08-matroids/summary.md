---
title: Özet
source: content/C7-combinatorial-optimization/08-matroids/summary.md
source_hash: "9a80fb49"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir matroidin rank fonksiyonu, bağımsız bir alt kümenin en büyük büyüklüğünü verir (@def:mati-rank). Böyle fonksiyonları üç aksiyom betimler ve üçüncüsü alt modülerliktir (@thm:mati-rank-axioms).
- Bağımsız bir küme artı bir eleman en çok bir devre içerir. Bu devrenin elemanları, değiştirebileceğimiz elemanlardır (@lem:mati-unique-circuit).
- Tabanların tümleyenleri dual matroidin tabanlarıdır (@thm:mati-dual). Bağlantılı bir düzlem çizgesi için bu, dual çizgenin matroididir (@prop:mati-planar-dual).
- $x \ge 0$ ve $x(S) \le r(S)$ eşitsizlikleri matroid politopunu betimler ve açgözlü algoritma tam sayılı bir dual çözüm verir (@thm:mati-polytope).
- İki matroid için bir ortak bağımsız kümenin en büyük büyüklüğü, $r_1(S) + r_2(E \setminus S)$'nin minimumudur (@thm:mati-intersection). Bu, renkleri farklı bir ağacın var olup olmadığına karar verir (@cor:mati-rainbow).
- Değiştirme çizgesindeki bir en kısa yol bir ortak bağımsız kümeyi büyütür. Yol olmadığında son arama $S$ kümesini verir (@alg:mati-intersection, @thm:mati-algorithm).
- Birkaç matroidin bağımsız kümelerinin birleşimleri bir matroid oluşturur (@thm:mati-union). Bu bize bir çizgenin kaç ayrık kapsayan ağacı olduğunu (@thm:mati-tree-packing) ve onu kaç ormanın örttüğünü (@thm:mati-arboricity) söyler.
- İki matroidin eşitsizlikleri birlikte ortak bağımsız kümelerini betimler (@thm:mati-intersection-polytope). Üç matroid için bu yanlıştır (@ex:mati-three-polytopes).
- Bir ortak taban, ancak ve ancak ağırlıklar onu her matroidde en ağır bir taban yapacak biçimde bölünebiliyorsa en ağırdır (@thm:mati-weight-splitting).
- Üç matroid için problem NP-tamdır (@prop:mati-three).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $r(S)$ | bir $S$ kümesinin bir matroiddeki rankı; iki matroid için $r_1$, $r_2$ | @sec:mati-rank |
| $S + e$, $S - e$ | $e$ elemanı eklenmiş ya da çıkarılmış $S$ kümesi | @sec:mati-rank |
| $c(S)$ | $(V, S)$ çizgesinin bileşen sayısı | @sec:mati-rank |
| $M^*$ | $M$'nin dual matroidi | @sec:mati-dual |
| $r^*(S)$ | bir $S$ kümesinin dual matroiddeki rankı | @sec:mati-dual |
| $M \setminus S$ | $M$ matroidinde $S$'nin elemanlarının silinmesi | @sec:mati-dual |
| $M / S$ | $M$ matroidinde $S$'nin elemanlarının daraltılması | @sec:mati-dual |
| $x(S)$ | $e \in S$ olan $x_e$'lerin toplamı | @sec:mati-polytope |
| $M_1 \vee M_2$ | iki matroidin birleşimi | @sec:mati-union |
| $E[U]$ | iki ucu da $U$'da olan ayrıtların kümesi | @sec:mati-union |
