---
title: Friz grupları ve on yedi duvar kâğıdı grubu
source: content/G2-classical-geometry/04-wallpaper-groups/index.md
source_hash: "774cc3b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:wpg-opening içindeki resme bakın. Küçük bir şekil bütün düzlemde tekrar ediyor. Deseni iki doğrultuda kaydırarak kendi üzerine getirebilirsiniz ve her siyah noktanın çevresinde dik açıyla da döndürebilirsiniz. Bazı doğrular ayna gibi davranır. Başka doğrular boyunca ise desen, önce yansıtıp sonra kaydırdığınızda kendi üzerine gider.

::: figure fig:wpg-opening {fig=g2-wpg-opening width=0.5}
p4g grubuna sahip bir desen. Desen, her siyah noktanın çevresinde çeyrek dönüşle, her beyaz noktanın çevresinde yarım dönüşle kendi üzerine gider. Düz çizgiler aynadır. Kesikli çizgilerin her biri boyunca, bir yansıma ve ardından yarım adımlık bir kaydırma deseni kendi üzerine götürür. Hiçbir ayna siyah bir noktadan geçmez.
:::

Bir deseni kendi üzerine götüren hareketler bir grup oluşturur. Bu bölümde ortaya çıkabilecek bütün grupları buluruz. Bir kenar süsünde olduğu gibi tek doğrultuda tekrar eden desenler için yedi grup vardır. Bir duvar kâğıdında olduğu gibi iki doğrultuda tekrar eden desenler için on yedi grup vardır.

Araçlar kısadır. Hareketlerin doğrusal kısımları, ortogonal matrislerin sonlu bir grubunu, yani nokta grubunu oluşturur. Kaydırmalar bir kafes oluşturur ve nokta grubu kafesi kendi üzerine götürür. Bir kafesi kendi üzerine götüren dönmenin mertebesi 1, 2, 3, 4 ya da 6'dır. Bundan sonra sayım, durumların dikkatli bir incelemesidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- düzlemin bir hareketler grubunun öteleme alt grubunu ve nokta grubunu bulmak;
- $\mathbb{R}^2$'nin ayrık bir alt grubunun $\{0\}$, bir devirli grup ya da bir düzlem kafesi olduğunu ispatlamak;
- yedi friz grubunu adlandırmak ve bir kenar süsü deseninin grubunu bulmak;
- bir düzlem kafesinin tabanını indirgemek ve kafesin tipini bulmak;
- bir kafesi koruyan dönmenin mertebesinin 1, 2, 3, 4 ya da 6 olduğunu ispatlamak;
- tam olarak on yedi duvar kâğıdı grubu olduğunu ispatlamak;
- bir duvar kâğıdı deseninin grubunu bir soru şemasıyla adlandırmak ve orbifold imzasını vermek;
- bir desenin grubunu ve indirgenmiş bir tabanı bilgisayarla hesaplamak.

## Ön koşullar

A1'den [[orthogonal-matrix|ortogonal matrisleri]] ve bir matrisin [[trace|izini]] bilmeniz gerekir. A3'ten [[group-homomorphism|homomorfizmaları]], [[normal-subgroup|normal alt grupları]] ve [[quotient-group|bölüm gruplarını]] birinci izomorfizma teoremiyle (@thm:hom-first-isomorphism), [[dihedral-group|dihedral grupları]] (@def:grp-dihedral), [[group-action|grup etkilerini]] (@def:act-action), [[semidirect-product|yarı direkt çarpımı]] (@def:sdp-semidirect) ve [[free-abelian-group|serbest Abel gruplarını]] (@def:fab-free-abelian) bilmeniz gerekir. S12'den [[translation|ötelemeleri]], [[rotation-about-a-point|dönmeleri]] ve [[reflection-in-a-line|yansımaları]] bilmeniz gerekir.

Bölüm 2'den üç olguyu kullanırız. Düzlemin her izometrisi, $A$ matrisi $\mathrm{O}(2)$ içinde olmak üzere, $x \mapsto Ax + b$ biçimindedir (@thm:ipl-affine). Bu izometri bir öteleme, bir dönme, bir yansıma ya da bir kayan yansımadır (@thm:ipl-chasles). Sonlu bir izometri grubu devirli ya da dihedraldir (@thm:ipl-leonardo).
