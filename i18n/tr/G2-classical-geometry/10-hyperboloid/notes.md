---
title: Notlar
source: content/G2-classical-geometry/10-hyperboloid/notes.md
source_hash: "d5e6d635"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Girolamo Saccheri 1733'te dar açı durumunu inceledi ve onu çürüttüğüne inandı [@saccheri1733]. Nikolai Lobaçevski 1829'dan başlayarak çok sayıda paraleli olan bir geometri yayımladı; 1840 tarihli Almanca özeti @thm:hyb-angle-of-parallelism teoremindeki paralellik açısını verir [@lobachevsky1840]. János Bolyai aynı geometriyi buldu ve 1832'de babasının bir kitabına ek olarak bastırdı [@bolyai1832]. İkisinin de bir modeli yoktu, bu yüzden geometrinin çelişkisiz olduğunu hiçbiri gösteremedi.

Felix Klein 1871'de diskin projektif modelini kurdu [@klein1871]. Bu model, geometrinin Öklid geometrisi kadar çelişkisiz olduğunu gösterir. Wilhelm Killing 1880'de hiperboloit üzerindeki noktalarla hesap yaptı [@killing1880]. Henri Poincaré 1881'de kuadratik formları incelemek için hiperboloiti ve Lorentz grubunu kullandı [@poincare1881]. Hermann Minkowski, 1908 tarihli konuşmasında formu fizikte yerine oturttu [@minkowski1909]. William Reynolds 1993'te öğrenciler için modelin kısa bir anlatımını yazdı [@reynolds1993]. İspatlarımız onun planını izler.

## Buradan nereye

Bölüm 11 düzlemi, açıların doğru göründüğü Poincaré diskine ve üst yarı düzleme taşır ve bir üçgenin alanının eksikliğine eşit olduğunu ispatlar. Bölüm 12, @sec:hyb-parallels kısmındaki kirişleri Klein modeli olarak alır ve üç geometrinin hepsini Klein'ın programı içine yerleştirir. G3, $\mathbf{H}^2$'yi eğriliği $-1$ olan tam yüzey olarak yeniden bulur.

## Başka kitaplar

Ratcliffe (2019), hiperboloit modelini her boyutta, Lorentz grubuyla birlikte Bölüm 3 ve 4'te geliştirir [@ratcliffe2019]. Cannon, Floyd, Kenyon ve Parry (1997), hiperbolik düzlemin beş modelini karşılaştırır ve modeller arasında geçiş için formüller verir [@cannon1997]. Stillwell (2005), bizim yaptığımız gibi, hiperbolik düzleme küreden ulaşır [@stillwell2005].

Mathlib'de `Real.arcosh` ile `Real.cosh_arcosh`, `QuadraticForm.sigPos` ve `QuadraticForm.sigNeg` üzerinden bir kuadratik formun imzası ve `Module.reflection` olarak yansımalar vardır. Uzaklığıyla birlikte üst yarı düzlem de vardır: `UpperHalfPlane.dist_eq`. Henüz hiperboloit modeli ve Lorentz grubu yoktur [@mathlib2026].
