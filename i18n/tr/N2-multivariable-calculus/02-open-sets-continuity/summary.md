---
title: Özet
source: content/N2-multivariable-calculus/02-open-sets-continuity/summary.md
source_hash: "da20fc1b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Açık yuvar $B(\mathbf{a}, r)$, $\mathbf{a}$ noktasına uzaklığı $r$'den küçük olan noktaların kümesidir. Bir küme, her noktasının çevresinde bir yuvar içeriyorsa açıktır. Kapalı küme, tümleyeni açık olan kümedir (@def:open-set, @def:closed-set).
- Açık kümelerin birleşimleri ve sonlu kesişimleri açık kümelerdir. Kapalı kümelerin kesişimleri ve sonlu birleşimleri kapalı kümelerdir (@prop:top-unions-intersections).
- İç $\operatorname{int} A$, $A$'nın içindeki en büyük açık kümedir. Kapanış $\overline{A}$, $A$'yı içeren en küçük kapalı kümedir. Sınır ise $\partial A = \overline{A} \setminus \operatorname{int} A$ kümesidir (@prop:top-interior-closure).
- $\mathbb{R}^n$ içindeki bir dizi, ancak ve ancak her koordinatı yakınsaksa yakınsaktır (@prop:coordinatewise-convergence). Bir küme, ancak ve ancak yakınsak dizilerinin limitlerini içeriyorsa kapalıdır (@prop:top-closed-sequences) ve her Cauchy dizisi yakınsar (@prop:top-cauchy-complete).
- $\mathbb{R}^n$ içindeki her sınırlı dizinin yakınsak bir alt dizisi vardır (@thm:bolzano-weierstrass-rn). Bir kümedeki her dizinin, kümenin içinde yakınsayan bir alt dizisi varsa küme kompakttır ve kompakt kümeler, kapalı ve sınırlı kümelerdir (@thm:heine-borel).
- Limitleri ve sürekliliği, N1'deki gibi normlarla tanımlarız. Sürekli fonksiyonların toplamları, çarpımları, oranları ve bileşkeleri süreklidir (@prop:top-continuity-rules). Bir limit, yalnızca doğrular boyunca değil, noktaya giden bütün yollar boyunca geçerli olmalıdır (@ex:top-limit-along-lines).
- Sürekli dönüşümlerde açık kümelerin ters görüntüleri açıktır ve aynısı kapalı kümeler için de geçerlidir (@prop:top-preimages). Bu yüzden $\{g < c\}$ gibi kümeler açıktır ve sürekli bir $g$ fonksiyonunun $\{g = c\}$ düzey kümeleri kapalı kümelerdir.
- Boş olmayan bir kompakt küme üzerindeki sürekli bir fonksiyonun bir en büyük ve bir en küçük değeri vardır (@thm:extreme-value-rn) ve bu fonksiyon düzgün süreklidir (@thm:uniform-continuity-rn).
- Bir kümenin herhangi iki noktasını kümenin içindeki bir yol birleştiriyorsa küme yol bağlantılıdır. Her dışbükey küme bu özelliği taşır ve yol bağlantılı bir küme üzerindeki sürekli bir fonksiyon, aldığı iki değer arasındaki her değeri alır (@prop:path-connected-ivt).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $B(\mathbf{a}, r)$ | $\mathbb{R}^n$ içindeki bir $\mathbf{a}$ noktasının çevresindeki $r$ yarıçaplı açık yuvar | @sec:top-open-sets |
| $\overline{B}(\mathbf{a}, r)$ | $\mathbb{R}^n$ içindeki bir $\mathbf{a}$ noktasının çevresindeki $r$ yarıçaplı kapalı yuvar | @sec:top-open-sets |
| $\operatorname{int} A$ | $\mathbb{R}^n$ içindeki bir $A$ kümesinin içi | @sec:top-open-sets |
| $\overline{A}$ | $\mathbb{R}^n$ içindeki bir $A$ kümesinin kapanışı | @sec:top-open-sets |
| $\partial A$ | $\mathbb{R}^n$ içindeki bir $A$ kümesinin sınırı | @sec:top-open-sets |
