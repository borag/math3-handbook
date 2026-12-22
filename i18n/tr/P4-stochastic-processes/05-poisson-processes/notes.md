---
title: "Notlar"
source: content/P4-stochastic-processes/05-poisson-processes/notes.md
source_hash: "a3b935cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Ladislaus von Bortkiewicz, 1898 tarihli kitabında Poisson dağılımını, aralarında at tekmeleri de olan nadir olayların sayılarına uydurdu [@bortkiewicz1898]. Filip Lundberg bir sigortacının rezervini 1903'te, süreçlerin genel teorisinden önce modelledi [@lundberg1903]. Agner Krarup Erlang 1909'da telefon çağrılarının bir Poisson akışı olarak geldiğini gösterdi [@erlang1909]. Paul Lévy'nin 1937 tarihli kitabı rastgele değişkenlerin toplamlarını ele alır [@levy1937]. R. D. Clarke uçan bombalar sayımını 1946'da, tek bir sayfada yayımladı [@clarke1946]. R. G. Jarrett 1979'da maden felaketlerinin listesini düzeltti ve genişletti [@jarrett1979]. J. F. C. Kingman'ın 1993 tarihli kısa kitabı genel uzaylar üzerindeki Poisson süreçlerini ele alır [@kingman1993].

## Buradan nereye

Bölüm 6 bir Markov zincirini sıçramaları arasında üstel süreler bekletir ve Bölüm 7 üstel boşlukların yerine herhangi bir dağılımlı boşluklar koyar.

## Başka kitaplar

Günter Last ve Mathew Penrose (2017) teoriyi ölçülebilir uzaylar üzerinde verir [@lastpenrose2017, Bölüm 2, 3, 5 ve 6]. David Applebaum (2009) Lévy süreçlerini ele alır [@applebaum2009].

## Lean

Mathlib'de Poisson dağılımı `ProbabilityTheory.poissonMeasure` olarak vardır. İki değişken için @lem:ppp-poisson-sum, `ProbabilityTheory.poissonMeasure_conv_poissonMeasure` ve `ProbabilityTheory.IndepFun.hasLaw_add_poissonMeasure`'dur; @exr:ppp-lean-sum birincisini kullanır. Karakteristik fonksiyon `ProbabilityTheory.charFun_map_cast_poissonMeasure`'dur. Binom dağılımlarının Poisson limiti `tendsto_choose_mul_pow_of_tendsto_mul_atTop`'tur. Üstel ve gama dağılımları, yoğunluk fonksiyonu `ProbabilityTheory.exponentialPDF` olan `ProbabilityTheory.expMeasure` ve `ProbabilityTheory.gammaMeasure`'dur. Bağımsız artımlar `ProbabilityTheory.HasIndepIncrements`'tir. Mathlib'de @def:ppp-point-process, @thm:ppp-existence, @thm:ppp-mapping, @thm:ppp-marking ve @thm:ppp-campbell yoktur.
