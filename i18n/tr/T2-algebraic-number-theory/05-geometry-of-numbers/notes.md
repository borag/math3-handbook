---
title: "Notlar"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/notes.md
source_hash: "0d47de44"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarih

Lagrange ve Gauss, bir kuadratik formun tam sayılardaki en küçük değerini inceledi. 1831'de Gauss, Seeber'in üç değişkenli formlar üzerine bir kitabı için bir inceleme yazdı. İndirgenmiş bir formun üç köşegen katsayısının çarpımının determinantın en çok iki katı olduğunu cebirsel bir özdeşlikle ispatladı. Bu, uzaydaki kafesler için keskin sınırı, @exr:geon-dense alıştırmasındakinin benzerini verir. Formlara, uzayda eşit adımlarla duran noktalar olarak geometrik bir anlam da verdi [@gauss1831a].

Hermite, herhangi bir sayıda değişkeni olan formlar için sınırlar buldu. 1857 tarihli bir mektupta bunları, derecesi ve diskriminantı verilen denklemlerin yalnızca sonlu sayıda irrasyonel sayıya götürdüğünü göstermek için kullandı [@hermite1857]. Denklemlerinin katsayıları $\mathbb{Z}[i]$'dedir. @sec:geon-hermite kısmının teoremi onun adını taşır.

Minkowski formların yerine hacimleri koydu. 1891'de, @sec:geon-opening kısmındaki gibi, bir kafesin noktaları çevresine eşit dışbükey cisimler yerleştirdi ve her $K \neq \mathbb{Q}$ cisminin diskriminantının bir asal çarpanı olduğunu ispatladı. Kronecker'in bunu ifade etmiş olduğunu ve hiçbir ispatın yayımlanmamış olduğunu belirtir [@minkowski1891]. *Geometrie der Zahlen* adlı kitabı dışbükey cisimler üzerine teoremi, doğrusal formlar üzerine teoremi ve diskriminantlara uygulamayı içerir [@minkowski1896]. Önsözde, elipsoit için ispatın yalnızca onun yüzeyinin hiçbir yerde içbükey olmamasını ve bir merkezi olmasını kullandığını söyler.

Blichfeldt, artık alışılmış ilk adım olan lemmayı buldu [@blichfeldt1914]. Onu, bir bölgenin uygun bir ötelemeden sonra örttüğü kafes noktalarının sayısı için ifade eder.

## Buradan nereye

Bölüm 6, @thm:geon-small-element teoremini sınıf grubuyla birleştirir. O zaman her sınıf, normu en çok $M_K$ olan bir ideal içerir, dolayısıyla sınıf grubu sonludur. Bölüm 7, birimler bulmak için, @sec:geon-hermite kısmındaki gibi hacmi sabit olan ve bir yönde uzun olan kutular kullanır. Bölüm 10, $2^{-r_2}\sqrt{\lvert d_K \rvert}$ eş hacmiyle $K$'nin zeta fonksiyonunun rezidüsünde yeniden karşılaşır, çünkü @exr:geon-circle alıştırmasındaki gibi büyük bir dışbükey cisimdeki kafes noktalarını sayar.

Mathlib'de [@mathlib2026] bir kafes, `IsZLattice` sınıfıyla, geren bir ayrık alt gruptur. @lem:geon-blichfeldt `MeasureTheory.exists_pair_mem_lattice_not_disjoint_vadd`, @thm:geon-minkowski ise `MeasureTheory.exists_ne_zero_mem_lattice_of_measure_mul_two_pow_lt_measure`'dür. Her ikisi de Lebesgue ölçüsünü kullanır. Sayı cisimleri için, @thm:geon-covolume teoreminin iki iddiasına karşılık `NumberField.mixedEmbedding.covolume_integerLattice` ve `NumberField.mixedEmbedding.covolume_idealLattice`, @thm:geon-small-element için ise `NumberField.exists_ne_zero_mem_ideal_of_norm_le_mul_sqrt_discr` vardır. `NumberField.abs_discr_gt_two` ve `NumberField.finite_of_discr_bdd` adları diskriminantlar üzerine iki teoremin yerini tutar. Birincisi $K \neq \mathbb{Q}$ için $\lvert d_K \rvert > 2$ olduğunu söyler; bu, @eq:geon-lower eşitsizliğinden de çıkar.

## Başka kitaplar

[@stewarttall2015], cebirsel sayılardan sınıf grubuna giden ve onu Fermat'nın son teoremine uygulayan bir lisans kitabıdır. [@marcus2018, Bölüm 5], bir sayı halkasının kafesinden sınıf grubuna ve birimlere gider. [@neukirch1999, Bölüm I] hacmin öteki normalleştirmesini kullanır (@pit:geon-normalization).
