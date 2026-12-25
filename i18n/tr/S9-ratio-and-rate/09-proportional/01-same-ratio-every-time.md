---
title: Her seferinde aynı oran
source: content/S9-ratio-and-rate/09-proportional/01-same-ratio-every-time.md
source_hash: "606ebd24"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai limonata yapıyor. Her 2 limon için 5 bardak su kullanıyor. Bir parti için daha çok yapıyor: 4 limon ile 10 bardak, 6 limon ile 15 bardak, 10 limon ile 25 bardak. Limonata her seferinde aynı tadı veriyor, çünkü her karışımın oranı $2 : 5$'tir. Tek bir oranı böyle koruyan iki niceliğin bir adı vardır.

## Orantılı nicelikler

::: definition def:prp-proportional (Doğru orantı) {lean="none: school name for y = k x; the proposition of section 2 states the content"}
$x$ ve $y$ gibi iki niceliğin birbirine karşılık gelen bütün değer ikilileri $y : x$ biçiminde denk oranlarsa bu iki nicelik arasında **doğru orantı** vardır. Buna “$y$, $x$ ile orantılıdır” ya da “$x$ ile $y$ orantılıdır” da deriz.
:::

Bunu kontrol etmenin yeri bir oran tablosudur. $x$ değerlerini bir satıra, $y$ değerlerini öbür satıra yazın. Her sütun aynı orandaysa nicelikler orantılıdır. @prop:eqr-values sayesinde bunu her sütunda tek bir bölmeyle kontrol edebilirsiniz: $y \div x$ değeri her sütunda aynı olmalıdır. @fig:prp-table içindeki resim, baştaki elmaları kontrol ediyor.

::: figure fig:prp-table {fig=s9-prp-table width=1}
Elma fiyatı için bir oran tablosu. Her sütunun altında oranın değeri, yani fiyat bölü kütle var. Bu değer her sütunda 4'tür, bu yüzden fiyat kütleyle orantılıdır.
:::

::: example ex:prp-lemonade (Limonata orantılı mı?)
Mai'nin tablosunda (limon, bardak su) ikilileri $(2, 5)$, $(4, 10)$, $(6, 15)$ ve $(10, 25)$ var. Su, limonla orantılı mı?

$y \div x$ değerleri $5 \div 2 = 2.5$, $10 \div 4 = 2.5$, $15 \div 6 = 2.5$ ve $25 \div 10 = 2.5$'tir. Hepsi eşittir, yani evet. Her limon için 2.5 bardak su vardır.
:::

## Orantılı olmayan bir ilişki

Leo 5 yaşında, ağabeyi Eren 8 yaşında. Leo 10 yaşında olunca Eren 13 yaşında olur. Leo 20 yaşında olunca Eren 23 yaşında olur. İki yaş da artıyor. Orantılılar mı? @fig:prp-not-table içindeki resim bunu kontrol ediyor.

::: figure fig:prp-not-table {fig=s9-prp-not-table width=1}
Leo ile Eren'in yaşları. Eren'in yaşı bölü Leo'nun yaşı değerleri 1.6, 1.3 ve 1.15'tir. Eşit değiller, bu yüzden yaşlar orantılı değildir. Aynı kalan şey farktır: Eren her zaman 3 yaş büyüktür.
:::

Değerler eşit değildir, bu yüzden yaşlar orantılı değildir. İki yaş da artar ama tek bir oranda artmaz. Leo'nun yaşı 5'ten 10'a iki katına çıkınca Eren'in yaşı iki katına çıkmaz: 8'den 13'e geçer. Demek ki “ikisi de artıyor” doğru orantı için yeterli değildir.

## Birini çarpınca öbürü de çarpılır

::: proposition prop:prp-times (İkisini de aynı sayıyla çarpın)
$y$, $x$ ile orantılı olsun ve değerler 0 olmasın. $x$'in bir değeri 0'dan büyük bir $n$ sayısıyla çarpılırsa ona karşılık gelen $y$ değeri de $n$ ile çarpılır. Özellikle $x$ iki katına çıkarsa $y$ de iki katına çıkar.
:::

::: proof
$(x_1, y_1)$ bir ikili, $(n \times x_1, y_2)$ de birinci değeri $n \times x_1$ olan ikili olsun. @prop:eqr-same-mix uyarınca $y_1 : x_1$ oranı $n \times y_1 : n \times x_1$ oranına denktir. İlişki orantılıdır, bu yüzden $y_2 : n \times x_1$ oranı da $y_1 : x_1$ oranına denktir. İkinci terimi aynı, yani $n \times x_1$ olan iki denk oranın birinci terimleri de aynıdır, çünkü değerleri olan $\tfrac{y_2}{n \times x_1}$ ve $\tfrac{n \times y_1}{n \times x_1}$ eşittir (@prop:eqr-values). Böylece $y_2 = n \times y_1$ olur.
:::

Bu, hızlı bir kontrol yolu verir. Bir niceliği iki katına çıkardığınızda öbürü iki katına çıkmıyorsa, ikisi orantılı değildir. Leo'nun yaşı 5'ten 10'a iki katına çıkar ama Eren'in yaşı 8'den 16'ya değil, 13'e geçer.

::: pitfall pit:prp-both-grow (İkisinin de artması orantılı olmak demek değildir)
Bir taksi açılış için 5 lira, her kilometre için 2 lira alıyor. Leo şöyle diyor: “Yolculuk uzadıkça daha çok öderim, yani fiyat mesafeyle orantılıdır.” Ama 1 km 7 lira, 2 km 9 lira tutar. Mesafe iki katına çıkıyor, fiyat çıkmıyor. Fiyat mesafeyle orantılı değildir.
:::

::: check chk:prp-same-ratio
1. $y$, $x$ ile orantılı mı? $(x, y)$ ikilileri: $(3, 12)$, $(5, 20)$, $(8, 32)$.
2. $y$, $x$ ile orantılı mı? $(x, y)$ ikilileri: $(2, 7)$, $(4, 14)$, $(6, 20)$.
3. Bir araba sabit bir [[rate|oranla]] her 100 km için 6 L yakıt kullanıyor. 100, 200 ve 300 km için bir oran tablosu yapın ve kontrol edin. 250 km için yakıtı bulun.
:::
