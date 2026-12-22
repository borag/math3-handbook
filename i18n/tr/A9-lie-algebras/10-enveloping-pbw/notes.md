---
title: "Notlar"
source: content/A9-lie-algebras/10-enveloping-pbw/notes.md
source_hash: "1c13a961"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré 1900'de sürekli bir grubun sonsuz küçük dönüşümleriyle çalıştı. Bağıntıların, bunlardaki her polinomu tek bir normal biçime getirdiğini ifade etti [@poincare1900a]. Onun normal biçimleri @exr:pbw-poincare alıştırmasındaki simetrik tensörlerdir. 1937'de Birkhoff ve Witt, daha eski çalışmayı anmadan teoremi bir cisim üzerindeki Lie cebirleri için ispatladı [@tonthattran1999]. Birkhoff kelimeleri @alg:pbw-rewrite algoritmasındaki gibi yeniden yazdı ve yeniden yazmanın iki yolunun her zaman yine buluştuğunu gösterdi [@birkhoff1937]. Witt simetrik gruptaki transpozisyonlar arasındaki bağıntıları kullandı. Aynı makalede serbest Lie cebirini serbest birleşmeli cebirin içine gömdü ve Kısım 10.6'daki formülü buldu [@witt1937a]. Cartan ve Eilenberg 1956'da ona Poincaré-Witt teoremi dedi; üç kişinin hepsini içeren ad ise 1960'ta Bourbaki'den geliyor gibi görünür [@tonthattran1999]. Grivel bu tarihi ayrıntılarıyla anlatır [@grivel2004].

## Buradan nereye

Bölüm 11, $U(L)$'nin sol ideallere göre bölüm modülleri olan Verma modüllerini kurmak için PBW tabanını kullanır. A10 Homolojik Cebir onu Lie cebirlerinin kohomolojisi için kullanır.

Mathlib'de [@mathlib2026] cebir, `UniversalEnvelopingAlgebra.ι` dönüşümüyle birlikte `UniversalEnvelopingAlgebra`'dır. @thm:pbw-universal, `UniversalEnvelopingAlgebra.ι_comp_lift` ve `UniversalEnvelopingAlgebra.lift_unique` ile birlikte `UniversalEnvelopingAlgebra.lift`'tir. Serbest Lie cebiri, `FreeLieAlgebra.lift` evrensel özelliğiyle birlikte `FreeLieAlgebra`'dır. @thm:pbw-free-envelope teoreminin birinci maddesi `FreeLieAlgebra.universalEnvelopingEquivFreeAlgebra`'dır. @thm:pbw-theorem, @prop:pbw-witt ve @prop:pbw-center-sl2 henüz Mathlib'de yoktur.

## Başka kitaplar

[@humphreys1972, Bölüm V] PBW teoremini Kısım 17'de, polinomlar üzerindeki aynı etkiyle ispatlar. Teoremi Kısım 18'de Serre bağıntıları için kullanır. [@jacobson1962, Bölüm V] zarf cebirini ve serbest Lie cebirlerini, karakteristik $p$ ile birlikte, herhangi bir cisim üzerinde ele alır.
