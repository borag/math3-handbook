---
title: "Frobenius grupları"
source: content/A15-finite-group-theory/06-frobenius-groups/index.md
source_hash: "31d3ad09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

72 permütasyondan oluşan bir grup dokuz noktayı hareket ettirir ve farklı noktalardan oluşan herhangi bir sıralı ikiliyi herhangi başka bir böyle ikiliye tam olarak bir elemanla götürür. Bu türden, birbirine izomorf olmayan iki grup vardır. @fig:frbg-opening her grubun ortadaki noktayı sabit bırakan parçasını gösterir. Bir grupta bu parça devirlidir. Ötekinde kuaterniyon grubudur.

::: figure fig:frbg-opening {fig=a15-frbg-opening width=0.95}
$\mathbb{F}_9$ cisminin dokuz noktası $s + ti$ ve 0'ı sabit bırakan permütasyonlar. Halkanın noktaları, 1'den başlayarak saat yönünde, $1 + i$'nin kuvvetleridir. Solda: $x \mapsto (1 + i)x$ dönüşümünün mertebesi 8'dir ve kuvvetleri sabitleyenin tamamıdır. Sağda: $x \mapsto ix$ (düz oklar) ve $x \mapsto (1 + i)x^3$ (kesikli oklar) dönüşümlerinin mertebesi 4'tür ve birlikte bir kuaterniyon grubu üretirler.
:::

İki grupta da sabit noktası olmayan elemanlar birim elemanla birlikte bir alt grup oluşturur. Frobenius'un 1901 tarihli bir teoremi, iki noktayı yalnızca birim eleman sabit bıraktığında bunun her zaman olduğunu söyler. A8 bunu karakterlerle ispatladı. Bu bölüm bu özelliği olan grupları, Frobenius gruplarını inceler. Böyle bir grubun bir $N$ normal alt grubu, yani çekirdeği, ve bir $H$ alt grubu, yani tümleyeni vardır. $H$'nin 1'den farklı her elemanı $N$ üzerinde, 1'den başka sabit noktası olmadan etki eder. Bu, $H$ hakkında ve $N$ hakkında ne söyler?

Kısım 6.1 mertebesi 72 olan iki grubu inceler, Kısım 6.2 ise bir Frobenius grubunun üç betimlemesini verir. Kısım 6.3 Frobenius teoremini genelleştirir. Kısım 6.4 $H$ hakkındadır, Kısım 6.5 sabit noktasız tek bir otomorfizma hakkındadır ve Kısım 6.6 $N$'nin nilpotent olduğunu ispatlar. Kısım 6.7 kesin 2 kat geçişli grupları yakın cisimlere dönüştürür. Kısım 6.8 karakterleri kullanır, Kısım 6.9 ise çekirdeği bulan bir program içerir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Frobenius grubunu alt gruplarından, etkisinden ya da bir yarı direkt çarpımdan tanımak, çekirdeğini ve tümleyenini bulmak;
- bir normal alt grup bulmak için Frobenius-Wielandt teoremini kullanmak;
- verilen bir grubun bir Frobenius tümleyeni olmadığını ya da bir Frobenius çekirdeği olmadığını göstermek;
- sonlu bir grubun özelliklerini, sabit noktasız bir otomorfizmadan ispatlamak;
- cisim olmayan bir yakın cisim ve ona ait kesin 2 kat geçişli grubu kurmak;
- aşikâr kesişimli bir alt grubun normalleyeninden sınıf fonksiyonları indüklemek ve bunlardan karakterlerin derecelerini bulmak.

## Ön koşullar

A8'den Frobenius grupları ve çekirdek üzerine teorem (@def:bpq-frobenius-group, @thm:bpq-frobenius-kernel, @exr:bpq-frobenius-count) gerekir. Kısım 6.3 ve 6.8 ortogonallik bağıntılarını (@thm:chor-orthogonality, @thm:ctab-column-orthogonality), sanal karakterleri (@prop:chor-virtual-irreducible), karakterlerin çekirdeklerini (@prop:ctab-kernel) ve indüklenmiş karakterleri (@def:indr-induced-character, @thm:indr-induced-character, @thm:indr-frobenius-reciprocity) kullanır. Bir örnek $A_5$'in karakter tablosunu (@thm:ctab-a5) kullanır.

A3'ten yörünge-sabitleyen teoremi (@thm:act-orbit-stabilizer), bir $p$-grubunun merkezi (@prop:act-p-group-center), Sylow teoremleri (@thm:syl-second), yarı direkt çarpımlar (@def:sdp-semidirect) ve çözülebilir ve nilpotent gruplar (@thm:solv-closure, @thm:solv-finite-nilpotent) gerekir. Daha küçük bir olgu, bir cismin tersinir elemanlarından oluşan sonlu bir grubun devirli olmasıdır (@prop:fab-field-cyclic). Kısım 6.9 Schreier-Sims algoritmasını (@alg:alt-schreier-sims) kullanır.

Bu cildin önceki bölümlerinden nokta sabitleyenleri ve çok kat geçişli etkiler (@lem:prim-transitive, @def:prim-multiply-transitive) ile karakteristik alt gruplar (@lem:prim-characteristic) gerekir. Mertebesi $p$ olan bir tek alt grubu bulunan $p$-grupları (@thm:pgrp-unique-subgroup) ve Thompson alt grubu (@prop:pgrp-thompson) da gerekir. Kısım 6.4 ve 6.6 aralarında asal etkiyi (@thm:schz-coprime-action), Sylow alt grupları devirli olan grupları (@thm:tnsf-metacyclic) ve Thompson'ın normal $p$-tümleyen teoremini (@thm:fusn-thompson) kullanır. Bir örnek $A_5$'in örtüsünü (@prop:tnsf-a5-cover) kullanır. Bazı alıştırmalar komütatörleri (@lem:pgrp-commutator-rules, @lem:pgrp-hall-witt, @thm:pgrp-lower-central), $\mathrm{PGL}_2(q)$ grubunu (@prop:prim-pgl2, @lem:prim-one-point-more) ve eşlenik tümleyenleri (@thm:schz-conjugacy) kullanır.
