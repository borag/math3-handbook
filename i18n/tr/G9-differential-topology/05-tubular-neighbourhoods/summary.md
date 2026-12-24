---
title: Özet
source: content/G9-differential-topology/05-tubular-neighbourhoods/summary.md
source_hash: "e9caa3f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $M$'nin kapalı bir alt küme olan her $S$ altmanifoldunun bir tüpü vardır: normal demet, $S$'nin bir açık komşuluğuna difeomorftur ve $S$ sıfır kesitine karşılık gelir (@thm:tubn-tubular). $M$ ve $S$ kompakt olduğunda normal demet ancak ve ancak $S$ bir $M \to S^k$ dönüşümünün bir regüler değerinin ters görüntüsü ise aşikârdır (@prop:tubn-framed).
- Kompakt bir altmanifoldun bir izotopisi, çevreleyen uzayın kompakt destekli bir izotopisine genişler (@thm:tubn-isotopy-extension). Bu yüzden izotop kompakt altmanifoldların tümleyenleri difeomorftur (@cor:tubn-complements). Kompakt olmayan altmanifoldlar için ve yalnızca sürekli olan aileler için bu yanlıştır (@ex:tubn-long-knot, @ex:tubn-pulled-knot).
- Kompakt bir altmanifoldun iki tüpü, çevreleyen uzayın bir izotopisi ve normal demetin bir izomorfizması kadar farklıdır (@thm:tubn-uniqueness).
- Bir manifoldun sınırının bir yakası vardır (@thm:tubn-collar). Sınırlar boyunca yapıştırılan manifoldların, bir difeomorfizma farkıyla biricik olan bir pürüzsüz yapısı vardır (@prop:tubn-gluing) ve izotop yapıştırma dönüşümleri difeomorf sonuçlar verir (@prop:tubn-isotopic-gluing).
- Bağlantılı bir manifoldda tam boyutlu, gömülü iki kapalı disk, yönlendirilmiş durumda her ikisi de yönü koruyorsa ya da her ikisi de yönü değiştiriyorsa, çevreleyen uzayın bir izotopisiyle birbirine taşınır (@thm:tubn-disc).
- Boyutu $n \geq 2$ olan bağlantılı yönlendirilmiş manifoldların bağlantılı toplamı iyi tanımlıdır, değişmelidir ve birleşmelidir; etkisiz elemanı $S^n$'dir (@def:tubn-connected-sum, @thm:tubn-connected-sum). Kapalı manifoldlar için $0$ ile $n$ dereceleri arasındaki kohomoloji direkt toplamdır (@prop:tubn-sum-homology).
- Bir çarpımın köşeleri yuvarlanabilir ve sonuç bir difeomorfizma farkıyla biriciktir (@prop:tubn-corners).
- Bağlantılı bir manifold üzerine örten bir has batırma, pürüzsüz bir lif demetidir. Sınır varsa, sınıra kısıtlama da bir batırma olmalıdır (@thm:tubn-ehresmann).
- $\mathbb{R}^n$'nin kompakt bir altmanifoldunun $\tau$ erişimi, normal disklerle kurulan bir tüpün en büyük sabit yarıçapıdır. Erişim, $\varrho(x, y)$ sayılarının en büyük alt sınırıdır (@thm:tubn-reach) ve en büyük eğrilik $\kappa$ ile en kısa darboğaz $\beta$ için $1/\kappa$ ve $\beta/2$ sayılarının minimumudur (@prop:tubn-bottleneck).
- Teğet uzaylarıyla birlikte verilen bir nokta örneklemi, erişim için bir üst sınır verir (@alg:tubn-reach). Kesilip sıfırlanan bir alanın integrallenmesi, çevreleyen uzayın bir izotopisini sayılarla verir (@alg:tubn-flow).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\overline{D}_c\nu_S$ | $S$'nin uzunluğu en çok $c$ olan normal vektörleri | @sec:tubn-tubes |
| $X_1 \cup_\varphi X_2$ | iki manifoldun, sınırlarının bir parçası boyunca bir difeomorfizmayla yapıştırılmasından elde edilen manifold | @sec:tubn-gluing |
| $D(X)$ | sınırı olan bir $X$ manifoldunun çiftlenmişi | @sec:tubn-gluing |
| $M \# N$ | aynı boyutlu iki bağlantılı yönlendirilmiş manifoldun bağlantılı toplamı | @sec:tubn-discs |
| $\tau$ | bir Öklid uzayının bir altmanifoldunun erişimi | @sec:tubn-computing |
| $\varrho(x, y)$ | $y$'den geçen ve $x$'teki teğet uzaya teğet olan çemberin yarıçapı | @sec:tubn-computing |
