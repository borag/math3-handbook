---
title: Zincir koşulları ve kardinallerin korunması
source: content/F9-forcing/07-chain-conditions/index.md
source_hash: "acd93dd9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zorlama kardinalleri yok edebilir. Bir $M[G]$ genişlemesinde $\omega$'dan $\omega_1^M$ üzerine örten yeni bir fonksiyon bulunabilir ve o zaman eski $\omega_1$ sayılabilir bir ordinaldir. Bölüm 6'da bunu sayılabilir zincir koşulu önledi. Bu koşul Cohen'in kısmi sıralı kümesi için işe yarar, ama başka birçok kısmi sıralı küme bu koşulu sağlamaz. Bu bölüm, genel durumda hangi kardinallerin ayakta kaldığını ortaya çıkarır.

İki yöntem vardır. Birincisi antizincirleri sayar. Bütün antizincirlerin büyüklüğü $\theta$'dan küçükse, $\theta$'dan başlayarak bütün kardinaller güvendedir. İkincisi azalan dizilerin alt sınırlarını alır. $\kappa$'dan kısa bütün dizilerin alt sınırı varsa, $\kappa$ dahil $\kappa$'ya kadar olan kardinaller güvendedir. $\kappa$ ile $\theta$ arasında bir boşluk olabilir ve bazen böyle bir boşluk isteriz.

@fig:pcar-opening, $\omega_1$'i yok eden bir kısmi sıralı küme ile onu koruyan bir kısmi sıralı kümeyi gösteriyor.

::: figure fig:pcar-opening {fig=f9-pcar-opening width=0.95}
İki kısmi sıralı küme ve $\omega_1^M$ ordinali. Solda: $\omega$'dan $\omega_1$'e giden sonlu koşullar, değerleri $\omega_1^M$ içinde kofinal olan bir fonksiyon verir, bu yüzden $\omega_1^M$ sayılabilir olur. Sağda: $\omega_1$'den $2$'ye giden sayılabilir koşullar, $\omega_1^M$'nin altındaki doğruyu sıfırlar ve birlerle doldurur ve $\omega_1^M$ bir kardinal olarak kalır.
:::

Kısım 7.1, $\omega_1$'e farklı biçimlerde davranan iki kısmi sıralı kümeyi karşılaştırır. Kısım 7.2'de $\theta$-zincir koşulu yer alır ve Kısım 7.3 bu koşulu, kısmi fonksiyonlardan oluşan kısmi sıralı kümeler için genel bir Δ-sistemi lemmasıyla ispatlar. Kısım 7.4'te kapalı ve dağılmalı kısmi sıralı kümeler yer alır ve bu kısım bir kardinale birçok alt küme ekler. Kısım 7.5 aynı anda iki kısmi sıralı kümeyle zorlar. Kısım 7.6, bir çarpımın sayılabilir zincir koşulunu kaybedebileceğini bir Suslin ağacıyla gösterir. Kısım 7.7, ana örnek Lévy çökertmesi olmak üzere, kardinalleri bilerek ortadan kaldırır. Kısım 7.8, $\omega_1$'in bütün bu durumlarda ayakta kalması için ortak bir neden verir: kısmi sıralı küme hastır. Kısım 7.9'da bir program Δ-sistemleri bulur ve kaybolan kardinallerin bir tablosunu yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kısmi sıralı kümenin antizincirleri için bir üst sınır bulmak ve bunun hangi kardinalleri koruduğunu söylemek;
- büyüklüğü $\kappa$'dan küçük kümeler için Δ-sistemi lemmasını ispatlamak ve varsayımlarını GCH ile ve GCH olmadan kontrol etmek;
- bir kısmi sıralı kümenin $\kappa$-kapalı olup olmadığına karar vermek ve hangi yeni fonksiyonları ekleyemeyeceğini söylemek;
- $2^{\aleph_0} = \aleph_1$ ve $2^{\aleph_1} = \aleph_3$ olan bir model vermek;
- bir çarpım üzerindeki jenerik filtreyi iki adıma ayırmak;
- bir çökertme için $M[G]$'nin kardinallerini bulmak ve erişilemez bir kardinali $\omega_2$'ye dönüştürmek;
- $\omega_1$'in ve durağan alt kümelerinin ayakta kaldığını göstermek için sayılabilir bir elemanter alt model ve bir ana koşul kullanmak.

## Ön koşullar

Bölüm 4-6'ya ihtiyacınız var: kısmi sıralı kümeler ve jenerik filtreler (@def:fpos-generic), zorlama bağıntısı üzerine teoremler (@thm:fnam-truth, @thm:fnam-definability), güzel adlar (@def:fnam-nice-name) ve ccc (@def:cnch-ccc). Bölüm 3'ten Suslin ağaçlarına (@thm:gchl-suslin-tree), Bölüm 1'den sayılabilir elemanter alt modellere (@prop:absm-submodels) ihtiyacınız var. F3'ten kofinaliteye (@def:cof-regular), GCH altında kardinallerin kuvvetlerine (@prop:cof-gch-powers), durağan kümelere (@def:club-stationary) ve Fodor lemmasına (@thm:club-fodor) ihtiyacınız var.
