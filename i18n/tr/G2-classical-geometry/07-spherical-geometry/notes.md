---
title: Notlar
source: content/G2-classical-geometry/07-spherical-geometry/notes.md
source_hash: "6c432207"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Arşimet, MÖ 225 yıllarında bir kürenin alanının bir büyük çemberin alanının dört katı olduğunu ispatladı [@heath1897]. Albert Girard 1629'da, bir küresel üçgenin alanının açı fazlalığına eşit olduğunu, @exr:sph-girard-invention alıştırmasındaki orantı biçiminde ifade etti [@girard1629].

Leonhard Euler 1758'de çokyüzlüler için $V - E + F = 2$ formülünü ifade etti [@euler1758]. 1782'de küresel trigonometriyi birkaç temel ilkeden türetti [@euler1782]. Makalesi, kenarlar için $a$, $b$, $c$ harflerini ve karşı açılar için $A$, $B$, $C$ harflerini kalıcı kıldı. Adrien-Marie Legendre 1794'te, Euler formülünün Girard teoremiyle ispatını verdi. Bu ispatı @thm:sph-legendre-euler teoreminde verdik [@legendre1794]. Felix Klein 1871'de, antipodal noktaları özdeşleştirilmiş kürenin, iki doğrunun her zaman kesiştiği bir geometri olduğunu gördü ve ona eliptik adını verdi [@klein1871].

## Buradan nereye

Bölüm 3, dönmelerin $\mathrm{SO}(3)$ grubunu inceler. Bölüm 8, eliptik düzlemin gerçek projektif düzlem olduğunu gösterir. Bölüm 10 ve 11, kosinüs teoremlerinde $\cos$ yerine $\cosh$ bulunan ve bir üçgenin alanının açı eksikliği olduğu hiperbolik düzlemi kurar. Bölüm 12, küreyi, düzlemi ve hiperbolik düzlemi sabit eğrilikli geometriler olarak birleştirir. G3'te küre, eğriliği $1$ olan yüzeydir ve eğriliğin integraline ilişkin bir teorem, @thm:sph-girard teoremini her yüzeye genişletir.

## Başka kitaplar

[@vanbrummelen2013], küresel trigonometriyi astronomi ve denizcilikteki tarihinden başlayarak öğretir. [@needham2023, Bölüm 3], stereografik izdüşümün özelliklerini bizim hesaplarımızın yerine geometrik argümanlarla ispatlar. Mathlib'de küresel üçgenler, Girard teoremi ve küresel kosinüs ile sinüs teoremleri yoktur [@mathlib2026]. Birim küre `Metric.sphere 0 1` olarak, küresel uzaklık `InnerProductGeometry.angle` olarak, ortogonal grup `Matrix.orthogonalGroup` olarak, bir alt uzaya göre yansıma `reflection` olarak ve stereografik izdüşüm `stereographic` olarak vardır.
