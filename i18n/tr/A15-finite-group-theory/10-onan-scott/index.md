---
title: "O'Nan-Scott teoremi"
source: content/A15-finite-group-theory/10-onan-scott/index.md
source_hash: "8100097d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

25 hücreli kare bir tahta alın. Bir grup beş satırı permüte eder, beş sütunu permüte eder ve satırlarla sütunların yerlerini değiştirebilir. İkinci bir grup aynı hücreleri $\mathbb{F}_5$ cismi üzerindeki düzlem olarak görür ve onları afin dönüşümlerle hareket ettirir. @fig:onan-opening her birinden bir eleman gösterir. İki grup da ilkeldir, yani ikisi de hücrelerin daha küçük parçalara bir bölünüşünü korumaz. Yine de ortak yanları azdır. Başka türden ilkel gruplar var mıdır, varsa kaç tür?

::: figure fig:onan-opening {fig=a15-onan-opening width=0.95}
25 hücreyi hareket ettirmenin iki yolu. Solda: satırların bir permütasyonu her hücreyi kendi sütunu içinde hareket ettirir. Üç kalın ok, birinci sütunda üç satırın bir devrini gösterir ve öbür bütün sütunlar aynı biçimde hareket eder. Sağda: $\mathbb{F}_5$ üzerindeki düzlemin $(x, y) \mapsto (x + y, y)$ afin dönüşümü. En alttaki satırı sabit bırakır ve $y$ satırını $y$ yer sağa kaydırır. Oklar bunu ortadaki sütun için gösterir. Tahtadan çıkan bir ok soldan yeniden girer.
:::

O'Nan-Scott teoremi beş tür olduğunu söyler. Teorem grubun $N$ kaidesine bakar. Bölüm 1 gereğince kaide, izomorf basit grupların bir $T_1 \times \dots \times T_k$ çarpımıdır. Grubun türü, bir noktanın sabitleyeninin bu çarpımla nasıl kesiştiğine bağlıdır. Teorem, bütün ilkel gruplar üzerine soruları basit gruplar ve doğrusal gruplar üzerine sorulara çevirir.

Kısım 10.1 tahta üzerindeki iki grubu karşılaştırır. Kısım 10.2, bir grubun ilkel olup olmadığını neden kaidenin belirlediğini açıklar. Kısım 10.3 bir çarpımın, her çarpan üzerine örten alt gruplarını betimler. Bundan sonra her tür ilkel gruba bir kısım ayrılır. Kısım 10.4'te afin ve hemen hemen basit gruplar, Kısım 10.5'te köşegen tipli gruplar vardır. Kısım 10.6 çarpım etkisi, Kısım 10.7 burulmuş çelenk çarpımlar üzerinedir. Kısım 10.8 başka tür olmadığını ispatlar. Kısım 10.9 teoremi, $A_n$ ve $S_n$'nin maksimal alt gruplarını betimlemek için kullanır ve bir grubun tipini bulan bir program içerir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- geçişli bir grubun ilkel olup olmadığına kaideden ve bir nokta sabitleyeninden karar vermek;
- değişmeli olmayan bir $T$ basit grubu için, $T^k$'nin her çarpan üzerine örten her alt grubunu betimlemek;
- afin, hemen hemen basit, köşegen, çarpım ve burulmuş çelenk tipli ilkel gruplar kurmak ve derecelerini hesaplamak;
- O'Nan-Scott teoremini ispatlamak ve hangi kısmının Schreier sanısını gerektirdiğini söylemek;
- permütasyonlarla verilen ilkel bir grubun tipini bulmak;
- $A_n$ ve $S_n$'nin maksimal alt gruplarını, hemen hemen basit olanlar dışında, listelemek.

## Ön koşullar

Bölüm 1'den bloklar ve ilkel gruplar (@lem:prim-transitive, @prop:prim-cosets, @thm:prim-blocks, @cor:prim-maximal, @thm:prim-normal-transitive, @pit:prim-quasiprimitive, @cor:prim-regular-primitive), geçişli bir grubun merkezleyeni (@thm:prim-centralizer) ve holomorf (@thm:prim-holomorph) gerekir. Ayrıca minimal normal alt gruplar ve kaide (@thm:prim-minimal-normal, @def:prim-socle, @thm:prim-two-minimal, @ex:prim-two-minimal, @thm:prim-affine) gerekir. Kısım 10.6 ve Kısım 10.9 ilkel olmayan çelenk çarpımları ve minimal blokların aranmasını kullanır (@thm:prim-imprimitive, @thm:prim-minimal-block). Bölüm 7'den hemen hemen basit gruplar (@def:gfit-almost-simple, @eq:gfit-inner-conjugate), $T^k$'nin otomorfizmaları (@thm:gfit-power) ve Kısım 7.7'nin ifade ettiği Schreier sanısı gelir. Kısım 10.7, aralarında asal etki üzerine bir olgu kullanır (@thm:schz-coprime-action). Alıştırmalar orbital çizgeleri (@thm:prim-higman), $\mathrm{PGL}_2(7)$ grubunu (@prop:prim-pgl2) ve Bölüm 4'ün, mertebesi küçük ya da karesiz olan gruplar üzerine iki sonucunu (@thm:tnsf-metacyclic, @thm:tnsf-below-168) kullanır. $A_5$ ve $A_6$'nın otomorfizmalarını da kullanırlar (@thm:gfit-aut-symmetric, @exr:gfit-aut-a5, @ex:gfit-a6).

A3'ten yan kümeler üzerindeki etkiler (@prop:act-coset-action), birinci izomorfizma teoremi (@thm:hom-first-isomorphism) ve sabit noktaların $p$ modülünde sayılması (@prop:act-fixed-points-mod-p) gerekir. Ayrıca direkt ve yarı direkt çarpımlar (@lem:sdp-commute, @thm:sdp-internal-semidirect) ve çelenk çarpımlar (@def:sdp-wreath, @eq:sdp-shuffle) gerekir. $A_n$ ve $S_n$ üzerine, $n \ge 5$ için $A_n$'nin basit olduğu (@thm:alt-an-simple), $A_n$'nin sınıfları (@prop:alt-class-split) ve $S_n$'nin normal alt grupları (@cor:alt-normal-sn) gerekir. Son noktalar, çözülebilir gruplar (@thm:solv-closure, @lem:solv-simple, @thm:solv-sn) ve mertebesi 60'tan küçük bir bileşik sayı olan hiçbir grubun basit olmadığı olgusudur (@prop:syl-not-simple). A8'den bir permütasyon etkisinin rankı gerekir (@def:indr-rank).
