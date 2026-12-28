---
title: Notlar
source: content/P7-mathematical-statistics/04-optimal-tests/notes.md
source_hash: "b3acb528"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Jerzy Neyman ve Egon Pearson lemmalarını 1933'te yayımladı [@neyman1933]. Neyman'ın güven aralıkları üzerine makalesi 1937'de geldi [@neyman1937]. Ronald Fisher kesin testini 1930'larda anlattı ve deneyler üzerine kitabının ikinci bölümü çay tadan hanımla başlar [@fisher1935]. İki taraf arasındaki uzun tartışma, Erich Lehmann'ın bir makalesinin konusudur [@lehmann1993]. Lehmann ve Henry Scheffé tam istatistikleri adlandırdı ve benzer testler için kullandı [@lehmann1950]. Gilbert Hunt ve Charles Stein teoremlerini 1940'larda, Stein'ın en erken çalışmalarının bazılarında buldu [@eatongeorge2021]. Onu hiç yayımlamadılar ve teorem ilk kez Lehmann'ın 1959 tarihli kitabında basıldı [@lehmann2009]. Jack Kiefer 1957'de genel karar problemleri için koşullar verdi [@kiefer1957]. Ernst Hellinger, kuadratik formlar üzerine bir makalede $\int \sqrt{pq}$ türünden integraller kullandı [@hellinger1909].

## Buradan nereye

Kısım 8.4, bir testin hatalarının en küçük toplamını kestirimlerin hatası için alt sınırlarda kullanır. Kısım 10.2, parametreleri yakın olan büyük örneklemlerin dağılımlarını karşılaştırmak için afiniteyi kullanır. Kısım 9.7 lemmayı aynı anda birçok test için bir kural olarak kullanır.

## Başka kitaplar

Lehmann ve Romano bu bölümün bütün testlerini daha çok modelle ele alır [@lehmannromano2022]. Van der Vaart'ta afinite ve testlerin büyük örneklemlerde karşılaştırılması vardır [@vandervaart1998].

## Lean

Mathlib'de göreli entropi `InformationTheory.klDiv`, `InformationTheory.klDiv_map_le` eşitsizliği ve log-olabilirlik oranı `MeasureTheory.llr` vardır [@mathlib2026]. Testler, yansız testler ve Hellinger uzaklığı orada yoktur.
