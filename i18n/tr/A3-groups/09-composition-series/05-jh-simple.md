---
title: Basit gruplar yapı taşları olarak
source: content/A3-groups/09-composition-series/05-jh-simple.md
source_hash: "1407abc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:jh-existence ve @thm:jh-jordan-holder gereğince, her sonlu grubun iyi tanımlı bir bileşim çarpanları listesi vardır ve her çarpan bir basit gruptur. Basit gruplar asal sayıların rolünü oynar ve sonlu bir grup onlardan katman katman kurulur. Bu yüzden önce iki soru gelir: hangi sonlu gruplar basittir ve basit gruplar nasıl bir araya getirilebilir?

## Şimdiye kadar karşılaşılan basit gruplar

Bir değişmeli grup, ancak ve ancak asal mertebeli devirli grup ise basittir (@sec:alt-simplicity). Demek ki değişmeli bileşim çarpanları $\mathbb{Z}/p$ gruplarıdır. Bu ciltte karşılaşılan diğer basit gruplar şunlardır.

1. $n \geq 5$ için $A_n$ alterne grupları (@thm:alt-an-simple). En küçüğü, mertebesi 60 olan $A_5$'tir.
2. @sec:syl-matrix kısmındaki, mertebesi 168 olan $\mathrm{GL}_3(\mathbb{F}_2)$ grubu. Bu grup basittir, ama burada ispatlamıyoruz. Fano düzleminin simetri grubudur ve $\mathbb{F}_7$ üzerinde determinantı 1 olan $2 \times 2$ matrislerin, $M$ ile $-M$ özdeşleştirilerek elde edilen $\mathrm{PSL}_2(\mathbb{F}_7)$ grubuna izomorftur.

Bileşim çarpanlarının hepsi asal mertebeli olan bir grup, değişmeli parçalardan kurulmuştur. Bölüm 10 bu tür gruplara çözülebilir der ve $S_4$'ün çözülebilir, $S_5$'in çözülebilir olmadığını gösterir. $S_5$'in $A_5$ çarpanı engeldir ve A5 cildi, 5. dereceden genel denklemin köklerle çözülemeyeceğini göstermek için bunu kullanır.

## Sınıflandırma

Sonlu basit gruplar bilinmektedir. Her sonlu basit grup şunlardan biridir [@wilson2009]:

1. asal mertebeli bir $\mathbb{Z}/p$ devirli grubu;
2. $n \geq 5$ için bir $A_n$ alterne grubu;
3. $\mathrm{PSL}_n(\mathbb{F}_q)$ grupları gibi, sonlu cisimler üzerindeki matris gruplarının 16 sonsuz ailesinden birinde yer alan bir Lie tipi grup;
4. bu ailelerin hiçbirine uymayan 26 sporadik gruptan biri.

Bu sınıflandırmanın ispatı, birçok yazarın kaleminden çıkmış, binlerce dergi sayfasını doldurur ve biz onu bu kitapta kullanmıyoruz. İlk iki ailesi bu cildin konusudur. Yukarıdaki $\mathrm{GL}_3(\mathbb{F}_2)$ grubu, $\mathrm{PSL}_3(\mathbb{F}_2)$ olarak üçüncü ailede yer alır.

## Parçaları bir araya getirmek

Bileşim çarpanları grubu belirlemez (@fig:jh-factor-bars). İki çarpan olsa bile seçenekler farklıdır. $\mathbb{Z}/4$ ve $\mathbb{Z}/2 \times \mathbb{Z}/2$ gruplarının ikisinin de çarpanları $\mathbb{Z}/2, \mathbb{Z}/2$'dir. $\mathbb{Z}/6$ ve $S_3$ gruplarının ikisinin de çarpanları $\mathbb{Z}/2, \mathbb{Z}/3$'tür. $S_5$ ve $A_5 \times \mathbb{Z}/2$ gruplarının ikisinin de çarpanları $\mathbb{Z}/2, A_5$'tir.

Bu yüzden sonlu grupların incelenmesi iki parçaya ayrılır: basit gruplar ve bir $N$ normal alt grubu ile bir $G/N$ bölüm grubundan bir $G$ grubu kurmanın yolları. Bölüm 7 bu tür grupları direkt ve yarı direkt çarpımlar olarak kurdu. Bölüm 12, mertebesi en çok 15 olan bütün grupları listeler ve bu iki parçayı da küçük ölçekte ele alır.

::: check chk:jh-simple
1. Hangi sonlu grupların tek bir bileşim çarpanı vardır?
2. $S_5 \times \mathbb{Z}/6$ grubunun bileşim çarpanlarını bulun.
3. İzomorf olmayan ve ikisinin de bileşim çarpanları $\mathbb{Z}/3, \mathbb{Z}/3$ olan iki grup bulun.
:::
