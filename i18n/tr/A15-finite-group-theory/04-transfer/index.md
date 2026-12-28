---
title: Transfer ve Burnside'ın normal p-tümleyeni teoremi
source: content/A15-finite-group-theory/04-transfer/index.md
source_hash: "0fb0dbdf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

2'den 1000'e kadar olan sayıların 831'i asal değildir. Bunların yalnızca beşi basit grupların mertebesidir: 60, 168, 360, 504 ve 660. Bütün grupların bir listesi olmadan bu nasıl bilinebilir? Sylow teoremleri sayıların çoğunu eler, ama bazıları direnir. Bir örnek 90 mertebesidir. Sylow teoremlerinin söyleyebildiği kadarıyla, bu mertebede bir grubun 6 Sylow 5-alt grubu, 10 Sylow 3-alt grubu ve 45 Sylow 2-alt grubu olabilir. Yine de böyle bir grup hiçbir zaman basit değildir ve @fig:tnsf-opening bunun nedenini gösterir.

::: figure fig:tnsf-opening {fig=a15-tnsf-opening width=0.95}
Mertebesi 2 olan bir $x$ elemanı, grubu üzerinde $g \mapsto xg$ ile etki eder ve elemanların yerlerini ikişer ikişer değiştirir. Mertebesi 90 olan bir grupta 45 çift vardır ve permütasyonun işareti $-1$'dir. Mertebesi 60 olan bir grupta 30 çift vardır ve işaret $+1$'dir.
:::

Mertebesi 90 olan bir grubun, mertebesi 2 olan bir grup üzerine bir homomorfizması vardır. Onu, bir permütasyonun işaretini hesaplayabildiğimiz için buluruz. Bir $p > 2$ asalı için böyle bir işaret yoktur. Onun yerini ne alır?

Cevap transferdir: sonlu indeksli her $H$ alt grubu için, bir $G$ grubundan değişmeli $H/H'$ grubuna bir homomorfizma. Her grupta vardır, ama aşikâr olabilir. Bölümün sorusu, ne zaman aşikâr olmadığıdır. $H$ bir Sylow $p$-alt grubu ise aşikâr olmayan bir transfer, indeksi $p$ olan bir normal alt grup verir ve $|G| = p$ olmadıkça $G$ basit değildir.

Kısım 4.1, 90 mertebesinin durumunu açıklar. Kısım 4.2 transferi tanımlar ve nasıl hesaplanacağını gösterir. Kısım 4.3'te alt grup merkezin içindedir ve transfer bir kuvvet dönüşümüdür. Kısım 4.4, ana sonuç olan Burnside teoremini içerir: bir Sylow $p$-alt grubu kendi normalleyeninin merkezindeyse, mertebesi $p$ ile aralarında asal olan elemanlar bir normal alt grup oluşturur. Kısım 4.5, Sylow alt grupları devirli olan bütün grupları betimler. Kısım 4.6, değişmeli bir Sylow alt grubuna transferi tümüyle hesaplar. Kısım 4.7, 1000'den küçük mertebelerin üzerinden geçer. Kısım 4.8'de transfer, bir grubun merkezî genişlemelerini sınırlar. Kısım 4.9 programlar hakkındadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir elemanın transferini, bir alt grubun yan kümeleri üzerindeki devirlerinden hesaplamak;
- bir Sylow $p$-alt grubunun normalleyeninden, bir grubun normal bir $p$-tümleyeni olduğunu göstermek;
- bütün Sylow alt grupları devirli olan grupları betimlemek ve karesiz bir mertebedeki grupları saymak;
- birçok sayının hiçbir basit grubun mertebesi olmadığını belirlemek;
- mükemmel bir grubun Schur çarpanının ne olduğunu açıklamak ve onu $A_5$ için bulmak.

## Ön koşullar

A3'ten yan kümeler üzerindeki etki (@prop:act-coset-action), bir permütasyonun işareti (@prop:alt-sign-hom), komütatör alt grubu (@prop:hom-abelianization) ve Sylow teoremleri (@thm:syl-second, @thm:syl-third) gerekir. Devirli bir grubun otomorfizmaları (@prop:hom-aut-cyclic), yarı direkt çarpımlar (@def:sdp-semidirect, @prop:sdp-isomorphic-twists) ve çözülebilir gruplar (@thm:solv-closure) da gerekir. A3'ten daha küçük olgular Cauchy teoremi (@thm:act-cauchy), mertebesi $p^2$ olan gruplar (@cor:act-order-p-squared) ve nilpotent grupların yapısıdır (@thm:solv-finite-nilpotent). Kısım 4.7 basit gruplar için ilk testleri (@prop:syl-not-simple), Kısım 4.7 ve 4.8 de $S_n$'nin normal alt gruplarını (@cor:alt-normal-sn) kullanır. Kısım 4.9, Schreier ve Sims'in algoritmasını (@alg:alt-schreier-sims) kullanır. Bazı çözümler @cor:solv-pq ve @prop:solv-normalizers-grow ifadelerini kullanır. Kısım 4.8 serbest grupları (@thm:pres-universal), Kısım 4.3 de bunların sonlu indeksli alt gruplarını (@prop:pres-schreier-index) kullanır. $\mathrm{GL}_n(\mathbb{F}_q)$'nun mertebesi (@prop:syl-gl-order) Kısım 4.4 ve 4.8'de, $A_n$'nin basitliği Kısım 4.7 ve 4.8'de (@thm:alt-an-simple) kullanılır. A8'den elek, Burnside'ın iki asal üzerine teoremini (@thm:bpq-burnside) alır. Bölüm 1'den düzenli etkiler (@def:prim-regular) gerekir. Kısım 4.5 ve Gauss lemması, bir asal modülündeki tersinir elemanların devirli bir grup oluşturmasını (@prop:fab-field-cyclic) gerektirir. Kısım 4.5 ayrıca devirli bir grubun alt gruplarını (@thm:cos-cyclic-subgroups) ve bir çarpım modülündeki tersinir elemanları (@cor:sdp-units-crt) kullanır. İki açıklama, Bölüm 3'teki @thm:schz-abelian teoremine ve A10'daki grup homolojisine (@eq:grss-hopf) gönderme yapar. Hiçbir ispat bunları kullanmaz.
