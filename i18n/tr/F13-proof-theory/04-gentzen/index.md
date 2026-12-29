---
title: "Gentzen'in Peano aritmetiği için tutarlılık ispatı"
source: content/F13-proof-theory/04-gentzen/index.md
source_hash: "c07e9029"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Peano aritmetiği $0 = 1$'i ispatlayabilir mi? Bunu kimse beklemez ve bir kümeler teorisi uzmanının bunun için kısa bir argümanı vardır. Bütün aksiyomlar doğal sayılar için doğrudur, mantığın kuralları doğruluğu korur ve $0 = 1$ yanlıştır. Argüman doğrudur. Ama istenen sayıda niceleyici içeren cümlelerin doğruluğunu kullanır ve bu, $\mathsf{PA}$'nın kendisinin söz edebildiğinden fazladır. $\mathsf{PA}$'dan kuşku duyuyorsanız bu argüman size yardımcı olmaz.

G. Gentzen 1936'da başka bir ispat verdi. Bu ispat sonlu nesnelerle ve $\mathsf{PA}$'da bulunmayan tek bir ilkeyle çalışır: $\varepsilon_0$'ın altındaki kodlardan oluşan bir dizi sonsuza kadar azalmaz. Fikir, $0 = 1$'in bir ispatından Bölüm 2'deki kesmeleri kaldırmak ve bu işin her aşamasına küçülen bir ordinal vermektir. @fig:gent-opening, Bölüm 2'nin yönteminin neden yetmediğini gösterir. Tümevarım kuralı onu durdurur.

::: figure fig:gent-opening {fig=f13-gent-opening width=1.0}
Tümevarım kuralının altında bir kesme. Soldaki $0 + z = z$ öncülü tümevarımdan gelir, sağdaki öncül onu bir adım için kullanır. Kesmenin formülü bir literaldir, yani bir formülün olabileceği kadar küçüktür. Ama kesme solda yukarı taşınamaz, çünkü tümevarımın öncülleri $z$ değişkeni için $0 + z = z$ formülünü içermez.
:::

Çıkış yolu, sonsuz dallı türetimlerden geçen bir dolambaçtır. Değişkenin yerine bütün sayıları, bir öncülün yerine sonsuz sayıda öncül koyarız. @sec:gent-omega-rule ve @sec:gent-embedding kısımlarında $\mathsf{PA}$'daki her ispat böyle bir türetime dönüşür, @sec:gent-elimination kısmında ise kesmeler ortadan kalkar. Yükseklikler artık ordinaldir ve $\varepsilon_0$'ın altında kalırlar. Yükseklikler ayrıca $\mathsf{PA}$'nın neyi ispatlayamayacağını söyler (@sec:gent-boundedness) ve Gentzen'in bir kuruluşu hiçbir şeyin kaybolmadığını gösterir (@sec:gent-jump). @sec:gent-names kısmında sonsuz dallı türetimler sonlu adlar alır ve dolambaç bir programa dönüşür. Sonuç, zayıf $\mathsf{PRA}$ teorisinde, bir ilkenin daha, yani @sec:onot-arithmetic kısmındaki iniş ilkesinin tek bir fonksiyon için eklenmesiyle yapılan bir tutarlılık ispatıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Bölüm 2'deki kesme elemesinin tümevarım kuralında neden durduğunu ve ω-kuralının bu engeli nasıl kaldırdığını açıklamak;
- Peano aritmetiğindeki bir ispatı sonsuz dallı bir türetime dönüştürmek ve yüksekliğini ve kesme rankını vermek;
- kesmelerin elenmesi boyunca yükseklikleri izlemek ve neden $\varepsilon_0$'ın altında kaldıklarını söylemek;
- küme değişkenli $\mathsf{PA}$'nın $\varepsilon_0$'a kadar sonlu ötesi tümevarımı ispatlamadığını ispatlamak;
- $\varepsilon_0$'ın altında verilen bir koda kadar sonlu ötesi tümevarımın $\mathsf{PA}$ içinde bir ispatını yazmak;
- sonsuz dallı türetimlerin sonlu adlarıyla hesap yapmak ve azalan ordinalleri izlemek;
- $\mathsf{PA}$'nın tutarlılığını tam olarak hangi teorinin ispatladığını ve hangi ilkeye ihtiyaç duyduğunu söylemek.

## Ön koşullar

Bölüm 2'den @sec:focl-calculus kısmındaki hesaba ve kesme elemesinin ispatına (@thm:focl-cut-elimination) ihtiyacınız vardır. Bölüm 3'ten kodlara (@def:onot-code), doğal toplama (@prop:onot-natural-sum), $\mathsf{PRA}$'nın kodlar hakkında ispatladığı olgulara (@prop:onot-arithmetization) ve sıralamanın bir iyi sıralama olduğunu söylemenin iki yoluna (@def:onot-ti-schema ve @def:onot-descent) ihtiyacınız vardır. Bölüm 1'den $\mathsf{PRA}$ teorisine, onun $\mathsf{PA}$'ya çevirisine (@def:hilp-contains-pra) ve ikinci eksiklik teoremine (@thm:hilp-second) ihtiyacınız vardır. F2'den $\mathsf{PA}$ aksiyomlarına (@def:pa-peano-arithmetic) ihtiyacınız vardır. F3'ten ordinaller boyunca özyinelemeye (@thm:tfr-recursion) ve $2^\alpha$ kuvvetinin yasalarına (@prop:oar-exp-laws) ihtiyacınız vardır.

Yalnızca tutarlılık ispatını istiyorsanız Kısım 4.1-4.5'i, sonra Kısım 4.8'i okuyun. Kısım 4.7, son sonucuna kadar Kısım 4.6'yı gerektirmez.
