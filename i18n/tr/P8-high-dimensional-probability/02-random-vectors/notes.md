---
title: Notlar
source: content/P8-high-dimensional-probability/02-random-vectors/notes.md
source_hash: "2f991e42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1860'ta James Clerk Maxwell bir gazdaki hızlar için normal dağılımı türetti [@maxwell1860]. Bileşenlerin bağımsız olduğunu ve dağılımın dönmeler altında değişmez olduğunu kullandı. Toplam enerjisi sabit olan bir gaz, yüksek boyutlu bir küre üzerinde bir nokta verir. Bir molekülün hızı bu noktanın birkaç koordinatıdır. Émile Borel bu problemi 1914'te ele aldı ve bir koordinat için limit yasasını ispatladı. Teorem sık sık Henri Poincaré'ye atfedildi. Persi Diaconis ve David Freedman teoremi onun eserlerinde bulamadılar ve bildikleri en eski kaynak olarak Borel'i gösterirler [@diaconisfreedman1987]. @thm:rvd-maxwell içindeki üç ad, kullanımda olan adlardır.

Alexander Grothendieck eşitsizliğini Banach uzaylarının tensör çarpımları üzerine bir makalede ispatladı ve en iyi sabiti sordu [@grothendieck1953]. Jean-Louis Krivine $\pi / (2 \log(1 + \sqrt2))$ sabitini veren ispatı buldu ve bu sayının en iyi sabit olduğu sanısını ortaya attı [@krivine1979]. Sanı, Mark Braverman, Konstantin Makarychev, Yury Makarychev ve Assaf Naor en iyi sabitin kesin olarak daha küçük olduğunu ispatlayana kadar çözülmemiş kaldı [@braverman2013]. Bu sabitin değeri bilinmiyor.

Michel Goemans ve David Williamson, bir yarı tanımlı programın rastgele bir hiperdüzlemle yuvarlanmasını 1995'te, en büyük kesim için $0.878$ çarpanıyla ortaya koydu [@goemanswilliamson1995]. Noga Alon ve Assaf Naor, bir matrisin kesim normuna yaklaşmak için Grothendieck eşitsizliğini kullandı ve Krivine'in ispatını bir algoritmaya dönüştürdü [@alonnaor2006].

## Buradan nereye

Bölüm 3 aynı yoğunlaşmayı uzunluktan başka fonksiyonlar için ispatlar. Bölüm 6 bağımsız izotrop alt Gauss vektörlerini bir matrisin satırlarına koyar. Bölüm 11'de vektörler örneklemlerdir ve soru, $\Sigma$'yı kestirmek için bunlardan kaç tane gerektiğidir. Cilt C4, @sec:rvd-grothendieck kısmındaki yarı tanımlı programları inceler.

## Başka kitaplar

Roman Vershynin'in kitabında aynı konular Bölüm 3'te yer alır [@vershynin2018, Bölüm 3]. Martin Wainwright alt Gauss ve alt üstel değişkenleri ele alır [@wainwright2019, Bölüm 2].

## Lean

Mathlib'de Gauss vektörleri `EuclideanSpace ℝ ι` üzerinde `ProbabilityTheory.multivariateGaussian μ S` olarak, yüzey ölçüsü de `MeasureTheory.Measure.toSphere` olarak vardır [@mathlib2026]. $\lVert \cdot \rVert_{\psi_2}$ normu, alt Gauss vektörleri, izotrop vektörler, Poincaré-Maxwell-Borel teoremi ve Grothendieck eşitsizliği orada bulunamadı. @exr:rvd-lean-trace, iz özdeşliğini ikinci momentlerin matrisi üzerine bir varsayımdan ispatlar.
