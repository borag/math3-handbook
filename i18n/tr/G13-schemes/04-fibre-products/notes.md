---
title: "Notlar"
source: content/G13-schemes/04-fibre-products/notes.md
source_hash: "ed66b260"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Weil, soyut varyetelerin çarpımlarını ve cismin genişletilmesini bir evrensel bölgeyle, bütün koordinatları içeren tek bir büyük cebirsel kapalı cisimle ele aldı [@weil1946]. Grothendieck bunun yerine tabanın değiştirilmesini koydu. *Éléments*'ın ilk cildinde lif çarpımı merkezî yerdedir ve bir taban üzerindeki bir şema ana nesnedir [@grothendieck1960]. Bu, $p$ modülünde bir indirgemeyi ve cismin bir genişletilmesini tek bir kuruluşun iki durumu yaptı. @exr:fpr-field-dimension alıştırmasının boyut formülü zaten Grothendieck'in *Éléments*'ındaydı. Sharp onu ayrı olarak ele aldı [@sharp1977].

## Buradan nereye

Bu bölümün taban değişimi, Kesim II'nin temelidir. Bölüm 5 bir morfizmanın sonluluğunu sorar, Bölüm 6 ise köşegeni ve kapalı daldırmaları kullanır. Bölüm 8 kapalı alt şemaları kuazi koherent ideal demetleriyle betimler. Bölüm 10 ve 11, lifleri pürüzsüz olan ya da sıçramasız değişen aileleri inceler. Bir geri çekmenin genel kavramı F6'nın Bölüm 5'inde, tensör çarpımı ise A6'nın Bölüm 5'indedir.

Mathlib'de [@mathlib2026] lif çarpımı `CategoryTheory.Limits.pullback`, @lem:fpr-affine ise `AlgebraicGeometry.pullbackSpecIso`'dur. Kapalı daldırmalar `AlgebraicGeometry.IsClosedImmersion`'dır. Kapalı bir küme üzerindeki indüklenmiş indirgenmiş yapının idealleri `AlgebraicGeometry.Scheme.IdealSheafData.vanishingIdeal`, bir cisim üzerindeki, taban değişimleri indirgenmiş olan bir şema ise `AlgebraicGeometry.GeometricallyReduced`'dür.

## Başka kitaplar

Hartshorne'da lif çarpımları, lifler ve daldırmalar Bölüm II, Kısım 3'tedir [@hartshorne1977]. Görtz ve Wedhorn lif çarpımlarını Bölüm 4'te, bir cisim üzerindeki şemaların geometrik özelliklerini Bölüm 5'te ele alır [@gortzwedhorn2010]. Vakil'de lif çarpımı örneklerinin uzun bir listesi ve bir morfizmanın görüntüsünün özenli bir anlatımı vardır [@vakil2025]. Eisenbud ve Harris birçok lifi ve katlılıklı kesişimi hesaplar [@eisenbudharris2000].
