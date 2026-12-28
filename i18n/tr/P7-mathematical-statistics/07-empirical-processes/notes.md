---
title: Notlar
source: content/P7-mathematical-statistics/07-empirical-processes/notes.md
source_hash: "5e0785b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Kolmogorov en büyük uzaklığın limit dağılımını 1933'te verdi [@kolmogorov1933b], Smirnov 1948'de onun bir tablosunu yayımladı [@smirnov1948]. Donsker'in 1952 tarihli makalesinde ampirik dağılım fonksiyonu için olan teorem vardır [@donsker1952]. Dudley 1978'de genel küme sınıflarını ele aldı [@dudley1978]. Gill'in 1989 tarihli makalesi, yakınsayan yönler boyunca türevlerle delta yöntemi üzerinedir [@gill1989].

## Buradan nereye

Kısım 8.8, bir eğri kestiriminin birçok hatasının en büyüğünü ele alır. P15-P17 ciltleri bu sınıfları kullanır.

## Başka kitaplar

Van der Vaart'ın kitabının Bölüm 18-21'i bu bölüme yakındır [@vandervaart1998]. Van der Vaart ile Wellner'in kitabı teoriyi uzun uzun ele alır [@vandervaartwellner1996], Pollard'ın ders notları da aynı konuyu işler [@pollard1990].

## Lean

Mathlib'de `ProbabilityTheory.cdf`, örtme sayıları (`Metric.coveringNumber`) ve sonlu bir ailenin VC boyutu (`Finset.vcDim`) vardır [@mathlib2026]. Simetrileştirme ve iki sınıf türü orada yoktur.
