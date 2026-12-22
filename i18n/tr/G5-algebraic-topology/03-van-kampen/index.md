---
title: "Seifert-van Kampen teoremi"
source: content/G5-algebraic-topology/03-van-kampen/index.md
source_hash: "9859165c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 2 çemberin, kürelerin ve çarpımların temel grubunu hesapladı. Bu cildin uzaylarının çoğu bunlardan değildir. Sekiz şekli bir noktada yapıştırılmış iki çemberdir, simit kenarları yapıştırılmış bir karedir (@fig:svk-opening), bir düğümün tümleyeni ise bir eğrisi çıkarılmış uzaydır. Her biri, gruplarını bildiğimiz parçalardan yapıştırılmıştır. Bu bölüm, bir birleşimin grubunu parçalarının gruplarından hesaplayan Seifert-van Kampen teoremini ispatlar. Sonra cilt boyunca geri gelen altı uzayın, bütün sonlu çizgelerin, kapalı yüzeylerin ve yonca düğümünün gruplarını bulur.

::: figure fig:svk-opening {fig=g5-svk-opening width=0.9}
$x_0$ noktasındaki $a$ ve $b$ ilmekleriyle $S^1 \vee S^1$ sekiz şekli. (a) $a \cdot b$ ilmeği önce sol çemberi, sonra sağ çemberi dolanır. (b) $b \cdot a$ ilmeği iki çemberi öteki sırayla dolanır. (c) Simit, $a b a^{-1} b^{-1}$ kelimesiyle verilen karedir. Simitte iki ilmek, karenin üzerinden homotoptur.
:::

Yanıtlar, üreteçler ve bağıntılarla verilen gruplardır, yani A3'teki sunumlardır. Sekiz şekli üzerindeki iki ilmek değişmeli değildir ve sekiz şeklinin grubu iki harf üzerindeki serbest gruptur. Bir uzaya bir disk yapıştırmak bir bağıntı ekler ve her grup, 2 boyutlu bir uzayın temel grubudur.

Kısım 3.1 sekiz şeklinin iki ilmeğinin değişmeli olup olmadığını sorar ve serbest grupları ve sunumları hatırlatır. Kısım 3.2 grupların serbest çarpımını ve birleştirilmiş serbest çarpımını kurar. Kısım 3.3 teoremi ifade eder ve ispatlar. Kısım 3.4 onu çizgelere uygular: bağlantılı bir çizgenin grubu serbesttir ve rankı $E - V + 1$'dir. Kısım 3.5 hücreler yapıştırır. Kısım 3.6 yüzeylerin gruplarını kelimelerinden bulur, onları değişmelileştirmeleriyle birbirinden ayırır ve yonca düğümünün grubunu hesaplar. Kısım 3.7 teoremi bir ileri itme olarak, yani F6'nın diliyle ifade eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- serbest çarpımlarda ve birleştirilmiş serbest çarpımlarda, indirgenmiş kelimelerle ve sunumlarla hesap yapmak;
- açık kümelerden oluşan bir örtü için Seifert-van Kampen teoremini ifade etmek ve varsayımlarını kontrol etmek;
- bağlantılı bir çizgenin temel grubunu bir maksimal ağaçtan bulmak;
- bir çizgeden diskler yapıştırılarak kurulan bir uzayın, özellikle de bir kelimeyle verilen her yüzeyin grubunu bulmak;
- grupları değişmelileştirmeleriyle, elle ve Go paketi `freegroup` ile birbirinden ayırmak;
- $\mathbb{R}^3$'te bir çemberin ve yonca düğümünün tümleyeninin grubunu hesaplamak.

## Ön koşullar

Bölüm 2'den temel gruba ve indüklenmiş homomorfizmalarına (@def:fgrp-fundamental-group, @def:fgrp-induced), taban noktası değişimine (@thm:fgrp-basepoint) ve homotopi değişmezliğine (@thm:fgrp-homotopy-invariance) ihtiyacınız var. Çemberin (@thm:fgrp-circle), bir çarpımın (@prop:fgrp-product) ve kürelerin (@prop:fgrp-sphere) gruplarını da bilmeniz gerekir. Bölüm 1'den deformasyon retraksiyonlarına (@lem:htpy-deformation-equivalence), bölümler üzerindeki homotopilere (@cor:htpy-quotient-homotopy) ve büzülebilir bir alt uzayın çökertilmesine (@thm:htpy-collapse) ihtiyacınız var. A3'ten [[free-group|serbest gruplara]] ve [[group-presentation|sunumlara]] (@def:pres-free-group, @def:pres-presentation, @thm:pres-dyck, @prop:pres-every-group), değişmelileştirmeye (@prop:hom-abelianization) ve Smith biçimiyle sonlu üreteçli değişmeli grupların yapısına (@thm:fab-smith, @thm:fab-structure) ihtiyacınız var. G1'den [[quotient-topology|bölüm uzaylarına]] (@thm:spq-quotient-universal), kama toplamlarına ve yapıştırma uzaylarına (@def:spq-wedge, @def:spq-adjunction) ve çokgenlerin yapıştırılmasına (@fig:spq-gluing-words) ihtiyacınız var. N3'ten Lebesgue sayısı lemmasını (@thm:cpt-lebesgue-number), F3'ten Zorn lemmasını (@thm:cho-zorn) bilmeniz gerekir.
