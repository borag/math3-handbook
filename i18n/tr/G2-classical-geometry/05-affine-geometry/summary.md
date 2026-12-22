---
title: Özet
source: content/G2-classical-geometry/05-affine-geometry/summary.md
source_hash: "7398d40a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Afin uzay, ötelemelerden oluşan bir vektör uzayıyla birlikte verilen bir nokta kümesidir (@def:afg-affine-space). Ağırlıklarının toplamı $1$ olan noktaların toplamı bir noktadır ve bir afin taban, tek türlü barisentrik koordinatlar verir (@prop:afg-combination-origin, @thm:afg-barycentric-unique).
- Afin alt uzay, bir nokta artı yönlerden oluşan bir alt uzaydır ve afin bileşimler altında kapalıdır (@def:afg-affine-subspace, @prop:afg-subspace-combinations). Paralel alt uzayların yönleri iç içedir (@def:afg-parallel).
- Afin dönüşüm, bir doğrusal dönüşüm artı bir ötelemedir ve bir afin tabanın görüntüleri onu belirler (@def:afg-affine-map, @thm:afg-maps-basis). $\mathrm{AGL}_n(F) \cong F^n \rtimes \mathrm{GL}_n(F)$ (@prop:afg-semidirect) ve afin dönüşümler paralel doğru parçalarının oranını korur (@prop:afg-ratio-kept).
- $n \ge 2$ için, doğruları doğruların üzerine gönderen $\mathbb{R}^n$ üzerindeki her birebir örten fonksiyon afindir (@thm:afg-fundamental), çünkü $\mathbb{R}$ cisminin tek otomorfizması birim dönüşümdür (@lem:afg-real-automorphism).
- İşaretli oranların çarpımı $1$ olduğunda üç Ceva doğrusu noktadaştır ya da paraleldir (@thm:afg-ceva). Çarpım $-1$ olduğunda, kenar doğruları üzerindeki üç nokta doğrusaldır (@thm:afg-menelaus).
- Dışbükey örtü, dışbükey bileşimlerin kümesidir (@def:afg-convex-hull) ve $n + 1$ nokta yeter (@thm:afg-caratheodory). Herhangi $n + 2$ noktanın bir Radon ayrımı vardır (@thm:afg-radon) ve her $n + 1$ tanesi kesişen dışbükey kümelerin hepsi kesişir (@thm:afg-helly).
- @alg:afg-hull, düzlemdeki $N$ noktanın dışbükey örtüsünü $N \log N$ ile orantılı sürede hesaplar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(x : y : z)$ | barisentrik koordinatları $(x, y, z)$ ile orantılı olan nokta | @sec:afg-ceva-menelaus |
| $\operatorname{aff} X$ | $X$'in afin germesi | @sec:afg-subspaces |
| $S \vee T$ | iki afin alt uzayın birleşimi | @sec:afg-subspaces |
| $\mathrm{AGL}_n(F)$ | $F^n$'in afin grubu | @sec:afg-maps |
| $\operatorname{conv} X$ | $X$'in dışbükey örtüsü | @sec:afg-convexity |
