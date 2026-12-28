---
title: "Geometrik dizilerin toplamları: birikim ve krediler"
source: content/S20-sequences-and-series/05-geometric-sums/index.md
source_hash: "f5c7e869"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sara, 10 yıl boyunca her ayın sonunda bir birikim planına 100 lira yatırıyor. Plan ayda %0.4 faiz ödüyor ve faizi her ayın sonunda ekliyor. Toplam olarak $120 \cdot 100 = 12\,000$ lira yatırıyor. Son ödemesinden sonra planda ne kadar para olur? 12 000 lira ve biraz faiz mi, yoksa daha fazlası mı?

::: figure fig:gsm-opening {fig=s20-gsm-opening width=0.9}
Sara'nın planı 120 ay boyunca. Düz çizgi, yatırdığı para: ayda 100 lira. Eğri, plandaki tutar. İkisi arasındaki fark faizdir ve her yıl daha hızlı büyür.
:::

@fig:gsm-opening cevabı gösteriyor: 10 yıl sonra planda yaklaşık 15 363 lira var, bunun 3363 lirası faizdir. İlk ödeme 119 ay, ikinci ödeme 118 ay büyüdü, son ödeme ise hiç büyümedi. Yani tutar, bir geometrik dizinin 120 teriminin toplamıdır. Bu bölümde herhangi bir uzunluktaki ve herhangi bir orandaki geometrik dizileri toplayacağız. Sonra bu toplamları bir hedef için birikim yapmakta, bir kredinin maliyetini bulmakta, geri ödeme tablosu hazırlamakta ve teklifleri karşılaştırmakta kullanacağız. Bu bölümdeki tutarlar lira cinsindendir. Hesap kolay olsun diye çoğu yerde küçük tutarlar ve düşük faiz oranları seçtik; gerçek fiyatlar ve oranlar daha yüksektir.

::: note {for=teachers}
S18 Bölüm 5, $1 + m + \dots + m^{n-1}$ toplamını ispatladı ve onu yıllık bir birikim planı ile yıllık bir kredi için kullandı (@prop:cmpd-sum, @prop:cmpd-savings, @prop:cmpd-loan). Bu bölüm o sonuçların üzerine kurulur ve onları yinelemez. @sec:gsm-formula, Rhind papirüsündeki eski bir örnekten başlayarak ilk terimi ve oranı ne olursa olsun bir geometrik dizinin terimlerini toplar. @sec:gsm-factor toplamı $x^n - 1 = (x - 1)(x^{n-1} + \dots + 1)$ çarpan kuralına dönüştürür ve negatif oranları kullanır. @sec:gsm-savings anüiteyi tanımlar ve değerini bulur, artan ödemeler için de bulur. @sec:gsm-loans bugünkü değeri tanımlar, bir kredinin ödemesini bulur ve bir geri ödeme tablosu kurar. @sec:gsm-how-long ödeme sayısını logaritmalarla bulur ve teklifleri karşılaştırır. İki hata sık görülür: terimlerin sayısını yanlış saymak ve bir ay için yıllık oranı kullanmak. Öğrencilerden bir formülü kullanmadan önce ilk terimi, son terimi ve bir dönemin oranını yazmalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. herhangi bir oran için bir geometrik dizinin ilk $n$ teriminin toplamını bulmak;
2. $x^n - 1$ ve $x^n - y^n$ ifadelerini çarpanlarına ayırmak ve bu çarpanlarla bazı sayıların asal olmadığını göstermek;
3. ödemeleri her dönemin sonunda ya da başında yapılan ve ödemeleri artan anüitelerin değerini bulmak;
4. bir ödemenin ve bir anüitenin bugünkü değerini, bir kredinin ödemesini ve bir geri ödeme tablosunun satırlarını bulmak;
5. bir hedefe ulaşmak ya da bir borcu kapatmak için gereken ödeme sayısını bulmak ve teklifleri bugünkü değerleriyle karşılaştırmak.

## Başlamadan önce

Bölüm 3'ten bir [[number-sequence|dizinin]] [[sum-of-first-terms|ilk n teriminin toplamı]] $S_n$ ile [[arithmetic-series|aritmetik seriyi]] bilmeniz gerekir. Bölüm 4'ten ilk terimi $a$, [[common-ratio|ortak oranı]] $r$ olan [[geometric-sequence|geometrik dizileri]] ve terimlerin $a_n = ar^{n-1}$ formülünü bilmeniz gerekir. S18'den bir [[compounding-period|faiz dönemi]] ve bir [[growth-factor|büyüme çarpanı]] ile [[compound-interest|bileşik faizi]] (S18 Bölüm 5) ve bir [[exponential-equation|üstel denklemi]] çözmek için [[logarithm|logaritmayı]] (S18 Bölüm 7 ve 9) bilmeniz gerekir.
