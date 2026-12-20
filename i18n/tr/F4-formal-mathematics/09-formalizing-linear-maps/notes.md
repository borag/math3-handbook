---
title: Notlar
source: content/F4-formal-mathematics/09-formalizing-linear-maps/notes.md
source_hash: "fe1edd04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Halmos, sonlu boyutlu vektör uzayları üzerine kitabını vektör uzayları ve doğrusal dönüşümler diliyle yazdı. Matrisler, dönüşümlerden sonra gelen bir araçtı [@halmos1958]. A1, Bölüm 6 bu sırayı izler, bu bölümün dosyası da öyle: önce dönüşüm gelir, matrisi ise onun hakkında bir teoremdir. Axler daha da ileri gider. Determinantları ana çizginin dışında tutar ve rank-sıfırlık teoremine doğrusal dönüşümlerin temel teoremi der [@axler2024]. Mathlib üzerine makale, doğrusal cebirinin tasarımını anlatır: halkalar üzerinde modüller ve paketli yapılar olarak doğrusal dönüşümler [@mathlib2020]. Mathlib'de boyut bir kardinal sayıdır, böylece sonsuz boyutlu uzaylar da aynı teoriye sığar. `Module.finrank` için anlamsız `0` değeri bu seçimden gelir. Kısım 9.6'nın ispatları, ders kitaplarının verdiği iki ispatı izler: biri tümleyenle, öbürü bölüm uzayıyla.

## Buradan nereye

Bölüm 10, Kısım 9.1'in planını büyük projelere taşır. Orada @fig:fla-opening içindeki çizge bir blueprint olur. Bu belge, bir kitabın her önermesini Lean bildirimine bağlar ve hangi parçaların bittiğini gösterir. Bölüm 11, math3-lean'in teoremlerini bu kitabın etiketlerine nasıl bağladığını ve onları nasıl kontrol ettiğini gösterir. A2, A1'in doğrusal cebirini bölüm uzayları, dualite ve değişmez alt uzaylarla sürdürür. Mathlib bunların hepsini Kısım 9.5 ve 9.6'da kullanılan biçimlerde sunar.

## Başka kitaplar

*Mathematics in Lean* [@avigad2020mil] doğrusal cebir üzerine bir bölüm içerir; orada Mathlib'deki vektör uzayları, doğrusal dönüşümler, alt uzaylar, tabanlar ve boyut, bu bölümün kendi biçimleriyle karşılaştırdığı kütüphane biçimleriyle ele alınır. *Theorem Proving in Lean 4* [@avigad2024tpil], Kısım 9.2'nin `LinMap` için kullandığı yapıları ve tip sınıfı örneklerini açıklar.
