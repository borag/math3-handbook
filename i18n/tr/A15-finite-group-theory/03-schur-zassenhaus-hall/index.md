---
title: Schur-Zassenhaus teoremi ve Hall alt grupları
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/index.md
source_hash: "5391d077"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi 1001 olan bir grubun mertebesi 77 olan bir alt grubu vardır. Mertebesi 12 olan ve mertebesi 4 olan bir normal alt grubu bulunan bir grubun da mertebesi 3 olan bir alt grubu vardır. İkinci ifade için Cauchy teoremi yeter. Birincisinde ise, göreceğimiz gibi, belirleyici olan 1001 sayısıdır. Ama mertebesi 60 olan $A_5$ grubu için 15 sayısı bir alt grubun mertebesi değildir; oysa 15 ile $60/15 = 4$ sayısının ortak asal böleni yoktur. @fig:schz-opening, $A_5$'i mertebesi 60 olan başka bir grupla karşılaştırır.

::: figure fig:schz-opening {fig=a15-schz-opening width=0.95}
60'ın on iki böleni. Bir bölenden, onun bir asalla çarpımına yukarı doğru bir çizgi gider. Kalın bir çerçeve, $60/d$ ile aralarında asal olan $d$ bölenlerini işaretler. Dolu kutular alt grupların mertebeleridir: solda $A_5$ için, sağda $S_3 \times D_5$ için. Solda kalın çerçevelerin ikisi boştur.
:::

$d$ ile $|G|/d$ aralarında asalsa, bir grubun mertebesi $d$ olan bir alt grubu ne zaman vardır?

İyi bir cevabı olan iki durum vardır. Birincisinde grubun mertebesi $|G|/d$ olan bir normal alt grubu vardır. O zaman mertebesi $d$ olan bir alt grup, bu normal alt grubun bir [[semidirect-product|tümleyeni]]dir ve böyle bir alt grup her zaman vardır. İkincisinde grup çözülebilirdir. O zaman böyle her $d$ için bir alt grup vardır ve bunların hepsi eşleniktir. Üstelik bu özellik yalnızca çözülebilir gruplarda vardır.

Bölüm bu ifadeleri bu sırayla ispatlar. Kısım 3.1, mertebesi 60 olan iki grubu karşılaştırır. Kısım 3.2, değişmeli normal alt grupların tümleyenlerini yan kümeler üzerinden alınan bir ortalamayla bulur ve Kısım 3.3 bunu bütün normal alt gruplara genişletir. Kısım 3.4, mertebesi $|G|$ ile aralarında asal olan otomorfizmaları inceler. Bu, bölümün, kitabın geri kalanında en çok kullanılan aracıdır. Kısım 3.5 ve 3.6, P. Hall'un teoremini ve karşıtını içerir. Kısım 3.7, birbirine uyan Sylow alt gruplarına ve her çözülebilir gruptaki bir nilpotent alt gruplar sınıfına bakar. Kısım 3.8, bütün maksimal alt gruplarının indeksi asal olan grupları betimler. Kısım 3.9, tümleyenleri ve Hall alt gruplarını doğrusal cebirle bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir temsilciler kümesini bir ortalamayla düzeltmek ve değişmeli normal bir $p$-alt grubunun bir tümleyeni olup olmadığına bir Sylow alt grubuyla karar vermek;
- Schur-Zassenhaus teoremini ispatlamak ve hangi parçasının çözülebilir bir grup gerektirdiğini söylemek;
- bir grubu aralarında asal bir etki altında sabit noktalara ve komütatörlere ayırmak ve değişmez Sylow alt gruplarını bulmak;
- çözülebilir bir grubun Hall alt gruplarını bulmak ve bir grubun çözülebilir olmadığını göstermek için eksik Hall alt gruplarını kullanmak;
- süperçözülebilir bir grubu baş çarpanlarından ya da maksimal alt gruplarından tanımak;
- tümleyenleri doğrusal denklemlerden, bir Hall alt grubunu da bir baş seri boyunca hesaplamak.

## Ön koşullar

A3'ten grup etkileri (@prop:act-coset-action, @thm:act-orbit-stabilizer), Frattini argümanıyla birlikte Sylow teoremleri (@thm:syl-second, @prop:syl-frattini) ve tümleyenlerle birlikte yarı direkt çarpımlar (@def:sdp-complement) gerekir. Çözülebilir ve nilpotent gruplar (@def:solv-solvable, @thm:solv-closure, @thm:solv-finite-nilpotent) da gerekir. A8'den, Hall teoreminin karşıtı Burnside'ın iki asal üzerine teoremini (@thm:bpq-burnside), Kısım 3.8 de Maschke teoremini (@thm:msk-maschke) alır. Bölüm 1'den, ikisi de @sec:prim-minimal-normal kısmında bulunan minimal normal alt gruplar ve karakteristik alt gruplar gerekir. Bölüm 2'den komütatör kuralları (@lem:pgrp-commutator-rules) ve @thm:pgrp-coprime-automorphism ile birlikte bir $p$-grubunun Frattini alt grubu gerekir. Kısım 3.9 sunumları (@thm:pres-dyck) kullanır.
