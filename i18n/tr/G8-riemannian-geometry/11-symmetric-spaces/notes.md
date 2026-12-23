---
title: "Notlar"
source: content/G8-riemannian-geometry/11-symmetric-spaces/notes.md
source_hash: "80b4c619"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Cartan [@cartan1926], eğriliğini paralel taşımanın koruduğu Riemann uzaylarını inceledi ve bunlardan çarpım olmayanların hepsini bulmaya girişti. Onu bu uzaylara, Schouten'in ve kendisinin mutlak paralellik üzerine bir probleminin götürdüğünü yazar. Levy bu uzayları bağımsız olarak sormuş ve yalnızca sabit eğrilikli olanları belirtmişti. Cartan, böyle bir uzayın her noktada bir simetrisi olduğunu ve karşıtını ispatlar; bu @thm:rsym-parallel-curvature teoremidir. İki yönteminden biri, 1914'te yapmış olduğu basit gerçek gruplar listesini kullanır. @thm:rsym-maximal-flats teoreminin ispatı, Hunt'ın kompakt gruplar üzerine kısa notuna [@hunt1956b] dayanır. Helgason'un kitabı [@helgason2001] teorinin standart anlatımıdır.

Karcher [@karcher2014] kütle merkezinin tarihçesini anlatır. Cartan'ın, negatif eğrilikli manifoldlar üzerindeki dışbükey fonksiyonların minimumlarını çok daha önce kullandığını bildirir. Grove ve Karcher bu kuruluşu 1973'te genel manifoldlardaki küçük kümeler için verdi; [@karcher1977] daha iyi kestirimler içerir. Moakher [@moakher2005] matrislerin iki ortalamasını karşılaştırır: aritmetik ortalama Öklid metriğine, geometrik ortalama ise @eq:rsym-spd-metric metriğine aittir.

## Buradan nereye

Bölüm 12, kompakt bir manifoldun harmonik formlarını ve Killing alanlarını bulur ve simetrik uzaylar onun test örnekleridir. Planlanan G30 cildi, kompakt olmayan tipten uzayların hacmi sonlu olan bölüm uzaylarını inceler. G12, maksimal simitleri ve rankı buradan alır.

## Başka kitaplar

[@helgason2001, Bölüm IV] simetrik uzayları tanıtır, Bölüm V onları parçalarına ayırır, Bölüm VI ve VII ise kompakt olmayan tipi ve kompakt tipi ele alır. [@oneill1983, Bölüm 8 ve 11] ve [@petersen2016, Bölüm 10] daha kısadır. [@milnor1963, Kesim IV], simetriyi kompakt grupların jeodezikleri için kullanır. [@kobayashinomizu1963] de Rham teoremini ispatlar.

Mathlib'de `LieAlgebra` olarak Lie cebirleri, `LieHom` olarak onların homomorfizmaları ve `Matrix.PosDef` olarak pozitif tanımlı matrisler vardır. Henüz simetrik uzaylar yoktur [@mathlib2026].
