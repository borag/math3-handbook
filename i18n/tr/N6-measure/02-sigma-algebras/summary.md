---
title: Özet
source: content/N6-measure/02-sigma-algebras/summary.md
source_hash: "43ee04c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir küme cebiri $X$'i, üyelerinin tümleyenlerini ve iki üyenin birleşimlerini içerir. Bir σ-cebir ayrıca sayılabilir birleşimleri de içerir (@def:salg-algebra, @def:salg-sigma-algebra). Kuvvet kümesi, bir bölüntünün hücrelerinin birleşimleri ile sayılabilir ve tümleyeni sayılabilir kümeler σ-cebirdir (@ex:salg-examples). $(a, b]$ aralıklarının sonlu birleşimleri, σ-cebir olmayan bir cebir oluşturur (@prop:salg-intervals-algebra).
- Bir ailenin ürettiği σ-cebir $\sigma(\mathcal{C})$, aileyi içeren bütün σ-cebirlerin kesişimidir (@def:salg-generated). Sonlu bir aile için bu σ-cebir, ailenin $k$ atomunun $2^k$ birleşiminden oluşur (@prop:salg-atoms, @alg:salg-generate).
- Açık kümeler Borel kümeleri $\mathcal{B}(X)$'i üretir (@def:salg-borel). $\mathbb{R}$ üzerinde bunları açık aralıklar üretir; $(a, b]$ aralıkları, $(-\infty, x]$ yarı doğruları ve kapalı kümeler de üretir (@prop:salg-borel-generators). $\mathbb{R}^n$ üzerinde bunları dyadik kutular üretir (@prop:salg-dyadic).
- Bir ölçü, $\mu(\emptyset) = 0$ olan, sayılabilir toplamsal bir $\mu : \mathcal{A} \to [0, \infty]$ fonksiyonudur (@def:salg-measure). Sayma ölçüsü, Dirac ölçüsü $\delta_a$ ve nokta kütlelerinin toplamları örnektir (@ex:salg-measure-examples).
- Bir ölçü monoton ve sayılabilir alt toplamsaldır (@prop:salg-subadditive). Artan dizilerde süreklidir. Kümelerden birinin ölçüsü sonluysa azalan dizilerde de süreklidir (@thm:salg-continuity). $\{n, n + 1, \dots\}$ kümeleri bu koşulun gerekli olduğunu gösterir.
- Sıfır kümelerinin alt kümeleri ölçülebilirse ölçü tamdır (@def:salg-null-set, @def:salg-complete). Her ölçünün bir tamlaması vardır. Bu, ölçüyü genişleten en küçük tam ölçüdür (@thm:salg-completion).
- Bir π-sistemi, iki üyesinin kesişimini içerir. Bir Dynkin sistemi ise tümleyenleri ve sayılabilir ayrık birleşimleri içerir (@def:salg-pi-system, @def:salg-dynkin). Bir π-sistemini içeren Dynkin sistemi, bu π-sisteminin ürettiği σ-cebiri de içerir (@thm:salg-pi-lambda, @alg:salg-classify).
- Toplam kütleleri aynı olan ve bir π-sistemi üzerinde eşit olan iki sonlu ölçü, bu π-sisteminin ürettiği σ-cebir üzerinde de eşittir (@thm:salg-uniqueness). Aynısı σ-sonlu ölçüler için de geçerlidir (@prop:salg-sigma-finite-uniqueness). Sınırlı aralıklarda sonlu olan, $\mathbb{R}$ üzerindeki bir Borel ölçüsü, Borel kümelerindeki değerlerini $(a, b]$ aralıklarındaki değerlerinden alır (@cor:salg-line).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu(.)$ | bir ölçüye göre bir kümenin ölçüsü | @sec:salg-measures |
| $\sigma(.)$ | bir küme ailesinin ürettiği σ-cebir | @sec:salg-generated |
| $\mathcal{B}(.)$ | bir topolojik uzayın Borel kümelerinin σ-cebiri | @sec:salg-generated |
| $\delta_{.}$ | bir noktadaki Dirac ölçüsü | @sec:salg-measures |
