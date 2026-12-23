---
title: "Notlar"
source: content/A9-lie-algebras/03-nilpotent-solvable/notes.md
source_hash: "db6a09e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Lie, dönüşüm gruplarını sonsuz küçük dönüşümleri, yani bugün bir Lie cebirinin betimlediği vektör alanları yoluyla inceledi. Engel ile birlikte yazdığı eserin birinci cildi 1888'de çıktı [@lie1888]. Lie, bir gruba, karşılık gelen diferansiyel denklemleri integral alma işlemleriyle çözülebilir kılan bir alt gruplar zinciri varsa integrallenebilir dedi. Bu gruplar, bu bölümün çözülebilir olanlarıdır. Lie, karmaşık dönüşümlerden oluşan böyle bir grubun üçgen biçime getirilebileceğini gösterdi; bu, @thm:nsol-lie ile @cor:nsol-triangular sonucunun içeriğidir. Doğru üzerindeki vektör alanlarının Lie cebirlerinin boyutunun en çok $3$ olduğunu da buldu; bu, @exr:nsol-vector-fields alıştırmasının sonucudur [@hawkins2000].

Killing, $\mathbb{C}$ üzerindeki basit Lie cebirlerini sınıflandırmaya 1888'de başladı [@killing1888]. Bir cebirin en büyük çözülebilir idealiyle çalıştı; bu, radikalin ve @sec:nsol-semisimple kısmındaki yarı basit cebirlerin başlangıcıdır. Engel, Temmuz 1890'da Killing'e yazdığı bir mektupta @thm:nsol-engel teoreminin bir ispatının taslağını verdi ve öğrencisi Umlauf 1891 tarihli doktora tezinde tam bir ispat yayımladı [@hawkins2000].

Jacobson, Engel teoremine, nilpotent dönüşümlerden oluşan zayıf kapalı kümeler için genel biçimini verdi [@jacobson1962, Bölüm II]. @exr:nsol-weakly-closed onun ispatını izler.

## Buradan nereye

Bölüm 4, çözülebilirliği ve yarı basitliği $\operatorname{tr}(xy)$ iz formuyla test eden Cartan ölçütlerini verir. Bunlardan biri, karakteristik $0$ iken $L$'nin ancak ve ancak Killing formu dejenere değilse yarı basit olduğunu söyler ve ispat @prop:nsol-no-abelian önermesini kullanır. Bölüm 4 ayrıca her yarı basit cebirin basit ideallerin bir direkt toplamı olduğunu gösterir. Bölüm 5, tam indirgenebilirlik üzerine Weyl teoremini ispatlar ve Levi teoremine geri döner. Bölüm 6 Cartan alt cebirlerini kurar. Bunlar nilpotent alt cebirlerdir, dolayısıyla Engel teoremi ve Lie teoreminin ağırlık uzayları orada işe karışır.

Mathlib'de [@mathlib2026] iki seri `LieAlgebra.derivedSeries` ve `LieModule.lowerCentralSeries`'tir. Çözülebilir ve nilpotent cebirler `LieAlgebra.IsSolvable` ve `LieRing.IsNilpotent`, radikal ise `LieAlgebra.radical`'dır. @lem:nsol-ad-of-nilpotent, `LieAlgebra.isNilpotent_ad_of_isNilpotent` teoremidir; @thm:nsol-engel, `LieAlgebra.isNilpotent_iff_forall` teoremidir. @thm:nsol-lie, `LieModule.exists_nontrivial_weightSpace_of_isSolvable` teoremidir. Bu bölümdeki anlamıyla yarı basit cebirler `LieAlgebra.HasTrivialRadical`'dır; `LieAlgebra.IsSemisimple` ise Bölüm 4'teki biçim, yani basit ideallerin bir toplamıdır. Ayrıca @prop:nsol-no-abelian, `LieAlgebra.hasTrivialRadical_iff_no_abelian_ideals` teoremidir. @prop:nsol-char-p ve @prop:nsol-dim-three henüz Mathlib'de yoktur.

## Başka kitaplar

[@humphreys1972, Bölüm I ve II] çözülebilir ve nilpotent cebirleri ele alır, Engel ve Lie teoremlerini Kısım 3 ve 4'te, bu bölümdekiyle aynı tümevarımla ispatlar. [@erdmannwildon2006] küçük boyutlu cebirleri Bölüm 3'te sınıflandırır, çözülebilir ve nilpotent cebirleri Bölüm 4'te ele alır, Engel ve Lie teoremlerini Bölüm 6'da ispatlar. [@jacobson1962, Bölüm II] aynı sonuçları, Engel teoremini zayıf kapalı kümeler için vererek, herhangi bir cisim üzerinde ele alır.
