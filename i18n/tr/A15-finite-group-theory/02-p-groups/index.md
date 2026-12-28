---
title: p-grupları
source: content/A15-finite-group-theory/02-p-groups/index.md
source_hash: "0a951643"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi 16 olan kaç grup vardır? On dört tane vardır ve Kısım 2.8'de bunların bir tablosu bulunur. 32 mertebesi için 51, 64 mertebesi için 267, 128 mertebesi için 2328 grup vardır. 512 mertebesi için sayı 10 494 213'tür. @fig:pgrp-opening, 1000'e kadar her mertebe için grup sayısını gösterir. 2'nin kuvvetleri öne çıkar, bunların küçük bir sayıyla çarpımları da öyle.

::: figure fig:pgrp-opening {fig=a15-pgrp-opening width=0.95}
$1 \le n \le 1000$ için, izomorfizma farkıyla, mertebesi $n$ olan grupların sayısı. Düşey eksende her basamak 10 kat demektir. Kalın çubuklar 2'nin kuvvetlerine aittir ve en büyüklerinin üzerinde mertebeleri yazılıdır. 1000'e kadar bütün mertebelerde toplam 11 758 814 grup vardır ve bunların 10 494 213'ünün mertebesi 512'dir.
:::

Mertebesi bir $p$ asalının kuvveti olan bir gruba [[p-group|p-grubu]] denir. Her sonlu grubun [[sylow-subgroup|Sylow alt grupları]] böyle gruplardır, bu yüzden bu kitabın geri kalanı onları tanımak zorundadır. Ama kimse on milyon grubu aklında tutamaz ve 2048 mertebesi için sayı bile bilinmemektedir. Bunların hepsi hakkında ya da uygulamada karşılaşılanlar hakkında yine de ne söylenebilir?

Bu bölüm, bir liste yerine yapıyla cevap verir. Kısım 2.1'de sayılar ve her $p$-grubu hakkındaki ilk olgular vardır. Kısım 2.2, bir grubun değişmeli bir gruptan ne kadar uzak olduğunun ölçüsü olan komütatörlerle hesap yapar. Kısım 2.3, bir $p$-grubunun bir gölgesi olduğunu gösterir: $\mathbb{F}_p$ üzerinde, bütün üreteç kümelerinin okunabildiği bir vektör uzayı. Kısım 2.4 büyük değişmeli alt gruplar bulur. Kısım 2.5'te küçük bir aile için tam bir cevap vardır: indeksi $p$ olan devirli bir alt grubu olan gruplar. Kısım 2.6 ekstra özel grupları bir vektör uzayı üzerindeki bir formla betimler. Kısım 2.7 sayıların neden bu kadar hızlı büyüdüğünü açıklar. Kısım 2.8 öbür uca, alt merkezî serinin olabildiğince uzun olduğu yere gider. Kısım 2.9 simetrik grupların Sylow alt gruplarını kurar ve bir bilgisayarın bir $p$-grubunda nasıl çarpma yaptığını gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- komütatörlerle hesap yapmak ve iki alt grubun komütatörünü sınırlamak için üç alt grup lemmasını kullanmak;
- bir $p$-grubunun Frattini alt grubunu bulmak, maksimal alt gruplarını saymak ve bazı elemanların onu üretip üretmediğine karar vermek;
- dihedral, yarı dihedral ve genelleştirilmiş kuaterniyon gruplarını devirli alt gruplarından, involüsyonlarından ya da komütatör alt gruplarından tanımak;
- ekstra özel bir grubu simplektik bir uzaya çevirmek ve böyle iki grubun izomorf olup olmadığına tek bir sayımla karar vermek;
- mertebesi $p^n$ olan en az $p^{(2/27)n^3 - 2n^2}$ grup bulunmasının nedenini açıklamak;
- $S_n$'nin bir Sylow alt grubunu çelenk çarpımların bir çarpımı olarak yazmak ve bir $p$-grubunda derlemeyle çarpma yapmak.

## Ön koşullar

A3'ten sınıf denklemine ve bir $p$-grubunun merkezine (@prop:act-p-group-center), Frattini argümanıyla birlikte Sylow teoremlerine (@prop:syl-frattini) ihtiyacınız vardır. Merkezî serileriyle birlikte nilpotent gruplar da gerekir (@def:solv-lower-central, @thm:solv-finite-nilpotent). Sonra yarı direkt çarpımlar ve çelenk çarpımlar (@def:sdp-semidirect, @def:sdp-wreath), serbest gruplar (@thm:pres-universal) ve mertebesi $p^3$ olan gruplar (@prop:cls-p-cubed) gelir. A2'den alterne ve kuadratik formlar (@thm:form-symplectic-basis, @def:form-quadratic-field) gerekir. Bölüm 1'den karakteristik alt gruplar ve elemanter değişmeli gruplar gerekir; ikisi de @sec:prim-minimal-normal kısmındadır. Bazı ispatlar sonlu değişmeli grupların yapısını (@thm:fab-structure) ve von Dyck teoremini (@thm:pres-dyck) kullanır. Bir alıştırma Schur lemmasını (@thm:ssm-schur) ve ortogonallik bağıntılarını (@thm:chor-orthogonality) kullanır.
