---
title: "Füzyon ve Alperin füzyon teoremi"
source: content/A15-finite-group-theory/05-fusion/index.md
source_hash: "6c05607f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir karenin simetrileri, mertebesi 8 olan $D_4$ grubunu oluşturur. Bunun beş elemanının mertebesi 2'dir: yarım dönüş ve dört yansıma. Bunlar $D_4$ içinde üç eşlenik sınıfı oluşturur. Şimdi grubu, mertebesindeki 2 kuvvetini büyütmeden büyütün. $S_4$ içinde yarım dönüş, yansımaların ikisiyle eşlenik olur; $\mathrm{GL}_3(2)$ içinde ise beş elemanın hepsi eşleniktir. @fig:fusn-opening bu örüntüleri gösterir. Kaç örüntü olabilir ve büyük grubun hangi parçası onları üretir?

::: figure fig:fusn-opening {fig=a15-fusn-opening width=1.0}
$D_4$ grubu beş grubun Sylow 2-alt grubudur. Her panel, mertebesi 4 olan $r$ ve bir $s$ yansıması ile onun sekiz elemanını gösterir. Çemberlerin içindeki eşit sayılar, iki elemanın büyük grup içinde eşlenik olduğu anlamına gelir.
:::

Bunun neden önemli olduğunu Bölüm 4'te gördük. Değişmeli bir $P$ Sylow alt grubunun farklı hiçbir iki elemanı $G$ içinde eşlenik değilse Burnside teoremi bir normal $p$-tümleyeni verir. $P$ değişmeli değilse de transferin, $P$'nin hangi elemanlarının $G$ içinde eşlenik olduğunu bilmesi gerekir. Bu bağıntıya füzyon denir.

Bölümün ana sonucu, füzyonun yerel olduğunu söyler. $G$'nin bir elemanı $P$'nin bir alt grubunu $P$'nin içine götürüyorsa bu dönüşüm daha basit dönüşümlerin çarpımıdır. Her çarpan, $P$'nin bir alt grubunun normalleyeninden gelir. Demek ki normalleyenlerin sonlu bir listesi bütün füzyonu içerir. $D_4$ için mertebesi 4 olan yalnızca iki alt grup önemlidir ve üç örüntü vardır.

Kısım 5.1 beş grubu karşılaştırır. Kısım 5.2 füzyonu tanımlar ve onu tek bir normalleyenin denetlediği iki durumu gösterir. Kısım 5.3 $P \cap G'$ grubunu füzyondan hesaplar. Kısım 5.4 Alperin teoremini içerir, Kısım 5.5 ise hangi normalleyenlerin gerektiğini gösterir. Kısım 5.6 Frobenius'un normal $p$-tümleyenleri üzerine teoremini ispatlar. Kısım 5.7, tek sayı olan $p$ için yalnızca iki alt grup gerektiren Thompson teoremini ispatlar. Kısım 5.8 füzyonu, çevresinde bir grup olmayan bir kategori olarak ele alır. Kısım 5.9 programlar hakkındadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük bir grupta bir Sylow alt grubunun füzyon sınıflarını bulmak ve bunlara hangi alt grupların yol açtığını söylemek;
- $P \cap G'$ odak alt grubunu ve en büyük değişmeli $p$-bölüm grubunu hesaplamak;
- bir eşlemeyi, $P$'nin alt gruplarının normalleyenlerinden gelen dönüşümlerin çarpımı olarak yazmak;
- bir grubun esas alt gruplarını bulmak;
- bir grubun normal $p$-tümleyeni olup olmadığına Frobenius ve Thompson teoremleriyle karar vermek;
- doygun füzyon sisteminin ne olduğunu açıklamak.

## Ön koşullar

A3'ten Sylow teoremleri (@thm:syl-second), Frattini argümanı (@prop:syl-frattini), bir $p$-grubunun sabit noktaları (@prop:act-fixed-points-mod-p) ve normalleyenlerin büyümesi (@prop:solv-normalizers-grow) gerekir. Kısım 5.7'nin bir adımı, bir $F$ cismi için $F^\times$'in sonlu bir alt grubunun devirli olduğunu (@prop:fab-field-cyclic), bir başka adımı ise A8'deki Maschke teoremini (@thm:msk-maschke) kullanır. Aynı kısım, A4'ten verilen bir polinomun kökünü içeren bir cismi (@cor:rquo-root-exists) ve A2'den ortak özvektörleri (@thm:inv-simultaneous-diagonal) kullanır. Bazı çözümler devirli bir grubun otomorfizmalarını (@prop:hom-aut-cyclic), $\mathrm{GL}_n(\mathbb{F}_p)$'nin mertebesini (@prop:syl-gl-order) ve nilpotent grupların yapısını (@thm:solv-finite-nilpotent) kullanır.

Bölüm 1'den, bir normal alt grubun karakteristik bir alt grubunun normal olduğu (@lem:prim-characteristic) gerekir. Bölüm 2'den $p$-grupları üzerine temel olgular (@lem:pgrp-basic), indeksi 2 olan devirli bir alt grubu bulunan 2-grupları (@prop:pgrp-two-groups) ve $J(P)$ Thompson alt grubu (@def:pgrp-thompson-subgroup, @prop:pgrp-thompson) gelir. Bölüm 3'ten Dedekind özdeşliği (@lem:schz-dedekind), değişmeli bir normal alt grup durumuyla (@thm:schz-abelian, @cor:schz-abelian-split) birlikte Schur-Zassenhaus teoremi (@thm:schz-existence) ve aralarında asal etki (@thm:schz-coprime-action) gerekir. Bölüm 4'ten transfer ve hesaplanması (@def:tnsf-transfer, @lem:tnsf-evaluation), Burnside teoremi ve lemması (@thm:tnsf-burnside, @lem:tnsf-burnside-fusion), değişmeli bir Sylow alt grubuna transfer (@thm:tnsf-abelian-sylow) ve $O^p(G)$ alt grubu (@exr:tnsf-kernel) gerekir. Kısım 5.8 bir örnekte @cor:tnsf-smallest-prime sonucunu kullanır.
