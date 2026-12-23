---
title: "Notlar"
source: content/G8-riemannian-geometry/12-bochner-method/notes.md
source_hash: "1a6a3735"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hodge, harmonik formlar teorisini kitabında geliştirdi [@hodge1941]. Kısım 12.3'ün formülü Weitzenböck'ün adını taşır. Bochner, Ricci eğriliğinin işaretinden sonuçlar çıkarmak için $\frac12\Delta|X|^2$'nin formülünü harmonik alanlar ve Killing alanları için kullandı [@bochner1946]. İkinci bir makale eğrilik ve Betti sayıları üzerinedir [@bochner1948]. [@yanobochner1953] kitabı aynı konu üzerinedir. Obata, @thm:boch-obata teoremini tam manifoldlar için, kestirimi ise kompakt Einstein manifoldları için ispatladı [@obata1962]. Kestirim, [@lichnerowicz1958] kitabını yazan Lichnerowicz'in adını taşır. Pozitif bir eğrilik operatörü için @thm:boch-meyer D. Meyer'e aittir [@meyer1971]. Negatif olmayan bir eğrilik operatörü durumu Gallot ve Meyer'e aittir [@gallotmeyer1975]. Tarihçede, operatör üzerindeki varsayımın zayıflatıldığı [@petersenwink2021] makalesini izliyoruz.

## Buradan nereye

Bu, son bölümdür. Artık bir metriğin eğriliğini hesaplayabilirsiniz ve manifoldun tamamı hakkında bir sonuç çıkarmak için üç yolunuz vardır: Jacobi alanları, ikinci varyasyon ve Bochner formülü. Kitabın sonundaki *Sonraki adım* bölümü buradan devam eden kitapları listeler.

Planlanan G15 cildi, Hodge teoreminin ispatsız ifade edilen kısmını N11'in eliptik kestirimleriyle ispatlar. Sonra Bochner yöntemini karmaşık manifoldlar üzerinde kullanır. Planlanan N19 cildi, $\Delta$'nın özdeğerlerinin sonsuz listesini ve bu listenin $M$ hakkında ne söylediğini inceler. Pozitif bir eğrilik operatörü için @thm:boch-meyer, bir kürede olduğu gibi, $0 < k < n$ için $b_k = 0$ olduğunu gösterir. Planlanan G20 cildi, metriklerin $\operatorname{Ric}$ ile akışını inceler; bu akış pozitif eğrilikten daha güçlü sonuçlar verir.

Formların topolojisi G4'te Bölüm 10'dadır. @ex:boch-list içindeki yüzeyler G5'te Bölüm 5'tedir.

## Başka kitaplar

[@petersen2016], Killing alanlarını Bölüm 8'de, Bochner tekniğini Bölüm 9'da ele alır. [@gallot2004] kitabının Bölüm 4'ü analiz ve Ricci eğriliği üzerinedir. [@demailly2012, Bölüm VI] Hodge teoremini ispatlar.

Mathlib'de henüz bir Riemann manifoldunun Hodge Laplasyeni ya da bu bölümün teoremleri yoktur [@mathlib2026].
