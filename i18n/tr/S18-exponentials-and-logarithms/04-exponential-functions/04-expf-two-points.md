---
title: "İki noktadan geçen eğri"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/04-expf-two-points.md
source_hash: "5e94ed91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki nokta bir doğruyu belirler. Bu kısımda, $x$ değerleri farklı ve yükseklikleri pozitif olan iki noktanın bir $y = a \cdot b^x$ eğrisini de belirlediğini göstereceğiz ve bu tür eğrilerle gerçek hayattaki büyümeyi ve azalmayı anlatacağız.

## Büyüme ve azalma modelleri

::: definition def:expf-model (Üstel model)
$t$ zamanına bağlı bir $Q$ niceliği için yazılan şu kurala **üstel model** denir:
$$ Q(t) = a \cdot b^t \qquad \text{burada } a > 0,\ b > 0,\ b \ne 1. $$
:::

İki sayının da bir anlamı vardır. $t = 0$ için model $Q(0) = a$ verir, bu [[initial-value|başlangıç değeridir]]. Birim zamanda nicelik $b$ ile çarpılır, çünkü $Q(t + 1) = b \cdot Q(t)$ olur. $b > 1$ için $b$ sayısı Bölüm 1'deki [[growth-factor|büyüme çarpanıdır]] ve model [[exponential-growth|üstel büyümeyi]] gösterir. $b < 1$ için $b$ sayısı [[decay-factor|azalma çarpanıdır]] ve model [[exponential-decay|üstel azalmayı]] gösterir.

Birim zamanda $\%p$ büyüme $b = 1 + \frac{p}{100}$ çarpanını, $\%p$ azalma ise $b = 1 - \frac{p}{100}$ çarpanını verir. Yılda $\%3$ büyüyen 20 000 kişilik bir kasabanın modeli $Q(t) = 20\,000 \cdot 1.03^t$ olur. Burada $t$ yıl cinsindendir.

## İki nokta eğriyi belirler

::: theorem thm:expf-two-points (İki noktadan geçen eğri)
$(x_1, y_1)$ ve $(x_2, y_2)$, $x_1 \ne x_2$, $y_1 > 0$ ve $y_2 > 0$ olan noktalar olsun. Grafiği her iki noktadan geçen, $a > 0$ ve $b > 0$ olmak üzere tek bir $f(x) = a \cdot b^x$ fonksiyonu vardır. Tabanı ve katsayısı şunlardır:
$$ b = \left(\frac{y_2}{y_1}\right)^{1/(x_2 - x_1)}, \qquad a = \frac{y_1}{b^{x_1}}. $$
:::

::: proof
$a \cdot b^{x_1} = y_1$ ve $a \cdot b^{x_2} = y_2$ olsun. İkinci denklemi birinciye bölün. $a$ çarpanı sadeleşir ve bölüm kuralı $b^{x_2 - x_1} = \frac{y_2}{y_1}$ verir. Her iki tarafın $\frac{1}{x_2 - x_1}$ kuvvetini alın. Kuvvet kuralına göre $b = \left(\frac{y_2}{y_1}\right)^{1/(x_2 - x_1)}$ olur. Sonra $a = \frac{y_1}{b^{x_1}}$ bulunur. Demek ki böyle en çok bir fonksiyon vardır.

Tersine, $b$ ve $a$ sayılarını bu formüllerle tanımlayalım. O zaman $b > 0$, $a > 0$ ve $a \cdot b^{x_1} = y_1$ olur. Ayrıca kuvvet kuralına göre $b^{x_2 - x_1} = \frac{y_2}{y_1}$ olduğundan $a \cdot b^{x_2} = a \cdot b^{x_1} \cdot b^{x_2 - x_1} = y_1 \cdot \frac{y_2}{y_1} = y_2$ olur.
:::

$y_1 = y_2$ ise formül $b = 1$ verir ve eğri $y = y_1$ yatay doğrusudur. Bu bir üstel model değildir ama bu doğru, iki noktadan geçen $a \cdot b^x$ biçimindeki tek eğridir.

::: example ex:expf-two-points
$(1, 6)$ ve $(3, 54)$ noktalarından geçen $y = a \cdot b^x$ eğrisini bulun.

Bölün: $\frac{a b^3}{a b} = b^2 = \frac{54}{6} = 9$. $b > 0$ olduğundan $b = 3$ olur. Sonra $a \cdot 3 = 6$ olduğundan $a = 2$ bulunur ve eğri $y = 2 \cdot 3^x$ olur. Kontrol edin: $2 \cdot 3^3 = 54$. @fig:expf-two-points eğriyi aynı noktalardan geçen doğruyla karşılaştırır.
:::

::: figure fig:expf-two-points {fig=s18-expf-two-points width=0.7}
$(1, 6)$ ve $(3, 54)$ noktalarından geçen $y = 2 \cdot 3^x$ eğrisi. $x = 1$ ile $x = 3$ arasında yükseklik $9 = 3^2$ ile çarpılır, bu yüzden her birim adım onu 3 ile çarpar. Aynı iki noktadan geçen kesikli doğru, doğrusal modeldir.
:::

::: example ex:expf-yeast
Bir biyolog bir kültür damlasındaki maya hücrelerini sayıyor. 2 saat sonra 240 hücre, 5 saat sonra 1920 hücre sayıyor. Bir üstel model, başlangıçtaki hücre sayısını ve 6 saat sonraki hücre sayısını bulun.

$Q(t) = a \cdot b^t$ olsun. O zaman $b^3 = \frac{1920}{240} = 8$ olduğundan $b = 2$ olur: hücre sayısı her saat iki katına çıkar. $a \cdot 2^2 = 240$ eşitliğinden $a = 60$ bulunur. Böylece $Q(t) = 60 \cdot 2^t$ olur, başlangıçtaki hücre sayısı 60'tır ve $Q(6) = 60 \cdot 64 = 3840$ olur.
:::

::: example ex:expf-car
Bir araba sıfırken 2 000 000 lira, 2 yıl sonra 1 280 000 lira değerindedir. Değeri her yıl aynı yüzdeyle düşüyor. Modeli ve yüzdeyi bulun.

$b^2 = \frac{1\,280\,000}{2\,000\,000} = 0.64$ olduğundan $b = 0.8$ ve $V(t) = 2\,000\,000 \cdot 0.8^t$ olur. Değer her yıl $\%20$ düşer. 5 yıl sonra değer $2\,000\,000 \cdot 0.8^5 = 655\,360$ lira olur. Bölüm 5 bu tür değer kaybına yeniden döner.
:::

## Doğrusal mı, üstel mi?

Veriler hangi modeli kullanacağımızı nadiren söyler. Bölüm 1'deki sabit oran koşulu yardımcı olur: zamanda eşit adımlarda eşit farklar doğrusal modeli, eşit oranlar üstel modeli gerektirir (@prop:dbl-ratio-test).

::: example ex:expf-which
İki tablo bir niceliği 0, 1, 2, 3 ve 4 zamanlarında verir.

| $t$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $A$ | 100 | 135 | 170 | 205 | 240 |
| $B$ | 100 | 135 | 182 | 246 | 332 |

$A$ için farkların hepsi 35'tir, bu yüzden $A(t) = 100 + 35t$ olur. $B$ için farklar 35, 47, 64 ve 86'dır ama $1.35$, $1.348$, $1.352$ ve $1.350$ oranlarının hepsi $1.35$'e yakındır. Bu yüzden $B(t) \approx 100 \cdot 1.35^t$ olur. $t = 10$ için iki model 450 ve yaklaşık 2011 verir. @fig:expf-data bunu gösterir.
:::

::: figure fig:expf-data {fig=s18-expf-data width=0.92}
@ex:expf-which örneğindeki tablolar. (a) $A$'nın verileri bir doğru üzerindedir ve yukarı doğru adımlar eşittir. (b) $B$'nin verileri $y = 100 \cdot 1.35^t$ eğrisinin çok yakınındadır ve yukarı doğru her adım bir önceki adımın yaklaşık 1.35 katıdır. (c) $t = 10$'a kadar iki model: eğri doğruyu çok geride bırakır.
:::

Model bir araçtır, doğa yasası değildir. Hiçbir koloni sonsuza kadar ikiye katlanmaz, çünkü besin ve yer tükenir. Birkaç veri noktasına göre bulunan bir model, bu noktaların yakınında iyi sonuç verir ama onlardan uzakta yanlış sonuç verebilir. Alıştırmalar sizden modelleri gerçek veriler üzerinde denemenizi ister.

::: check chk:expf-two-points
1. $(0, 5)$ ve $(2, 45)$ noktalarından geçen $y = a \cdot b^x$ eğrisini bulun.
2. $(2, 1)$ ve $(4, \frac{1}{4})$ noktalarından geçen $y = a \cdot b^x$ eğrisini bulun. Bu büyüme mi, azalma mı?
3. Bir kasabada 8000 kişi var ve nüfus yılda $\%2.5$ büyüyor. Modeli yazın ve 10 yıl sonraki nüfusu verin.
4. 50, 60, 72, 86.4 değerleri eşit zaman adımlarıyla ölçülmüştür. Doğrusal model mi, üstel model mi daha iyidir? Modeli verin.
:::
