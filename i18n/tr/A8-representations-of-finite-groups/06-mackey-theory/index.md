---
title: "Mackey teorisi"
source: content/A8-representations-of-finite-groups/06-mackey-theory/index.md
source_hash: "156ece0c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5, $H = \{1, (1\ 2)\}$'nin $\varepsilon$ karakterini $S_3$'e indükledi ve indirgenebilir olan $\operatorname{Ind}\varepsilon = \operatorname{sgn} + \chi$'yi buldu. $C_3$'ün bir karakterini de indükledi ve indirgenemez olan $\chi$'yi buldu. Bu iki durumdan hangisinin gerçekleşeceğini ne belirler? $S_3$'ün altı elemanını $HgH$ kümelerine göre ayırın. $H$ kümesinin $2$ elemanı vardır, $H(1\ 3)H$ kümesi ise öteki $4$ elemanı içerir (@fig:mck-opening). Böyle her küme, indüklenmiş bir karakterin normunda bir terim verir ve $H$ kümesi her zaman $\langle \psi, \psi \rangle$'yi verir. Norm yalnızca öteki terimler $0$ iken $1$'dir.

::: figure fig:mck-opening {fig=a8-mck-opening width=0.95}
$S_3$'ün altı elemanı bir ızgarada; $H = \{1, (1\ 2)\}$'nin her $gH$ sol yan kümesi için bir satır, her $Hg$ sağ yan kümesi için bir sütun vardır. $H$ çift yan kümesi, büyüklüğü $2$ olan renklendirilmiş hücredir; $H(1\ 3)H$ çift yan kümesi öteki $4$ elemanı içerir. Yan kümelerden farklı olarak, iki çift yan kümenin büyüklükleri farklıdır.
:::

Bu bölüm, indüklenmiş bir temsilin ikinci bir alt gruba kısıtlamasını hesaplar. Mackey'nin cevabı $KsH$ çift yan kümeleri üzerinden bir toplamdır ve indüklenmiş bir temsilin indirgenemezliği için bir test verir. Alt grup normal olduğunda Clifford teoremi, indirgenemez bir temsilin kısıtlamasını betimler; bir karakterin eylemsizlik grubu ise $G$'nin incelenmesini daha küçük bir gruba indirger. Değişmeli bir normal alt grupla kurulan bir yarı direkt çarpım için bu, her indirgenemez karakteri verir: küçük gruplar yöntemi. Son kısımlar, A4, Kısım 10.8'in söz verdiği gibi, sonlu bir cisim üzerindeki $\mathrm{GL}_2$'nin bütün indirgenemez karakterlerini ve derecelerini bulur. Bir Go paketi çift yan kümeleri ve küçük asallar için dereceleri bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki alt grubun çift yan kümelerini bulmak ve elemanlarını saymak;
- Mackey formülünü karakterler ve modüller için ifade etmek ve ispatlamak;
- indüklenmiş bir temsilin indirgenemez olup olmadığını Mackey ölçütüyle test etmek;
- Clifford teoremini ve eylemsizlik grubunu, bir temsili normal bir alt gruba kısıtlamak için kullanmak;
- değişmeli bir normal alt grupla kurulan bir yarı direkt çarpımın indirgenemez karakterlerini listelemek;
- sonlu bir cisim üzerindeki $\mathrm{GL}_2$'nin indirgenemez karakterlerini ve derecelerini bulmak.

## Ön koşullar

Bölüm 3'ten karakterler ve iç çarpımları (@def:chor-character, @def:chor-inner-product) ile ortogonallik bağıntıları (@thm:chor-orthogonality) gerekir. Ayrıca $\langle \chi, \chi \rangle = 1$ testi (@thm:chor-irreducibility), indirgenemez karakterlerin sayısı (@thm:chor-basis) ve derecelerin karelerinin toplamı (@cor:chor-sum-squares) gerekir. Bölüm 4'ten bir bölüm grubundan yükseltmeler (@prop:ctab-lift) ve çekirdekler (@def:ctab-kernel) gerekir. Bölüm 5'ten indüklenmiş karakterler (@thm:indr-induced-character), Frobenius karşılıklılığı (@thm:indr-frobenius-reciprocity), çarpım formülü (@prop:indr-push-pull) ve iki kat geçişli etkiler (@thm:indr-doubly-transitive) gerekir. A3'ten [[coset|yan kümeler]], yörünge-sabitleyen teoremi (@thm:act-orbit-stabilizer) ve [[semidirect-product|yarı direkt çarpımlar]] (@def:sdp-semidirect) gerekir. A4'ten sonlu bir cisim üzerindeki $\mathrm{GL}_2$'nin sınıfları (@prop:canf-classes-gl2), A6'dan [[induced-module|indüklenmiş modül]] (@def:hadj-induced-module) gerekir.
