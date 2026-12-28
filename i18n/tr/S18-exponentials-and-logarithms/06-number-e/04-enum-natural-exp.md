---
title: e üzeri x fonksiyonu
source: content/S18-exponentials-and-logarithms/06-number-e/04-enum-natural-exp.md
source_hash: "af68ceff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$e$ sayısı 2 ile 3 arasındadır, yani o da bir taban olabilir ve Bölüm 3 her gerçek sayı $x$ için $e^x$ kuvvetini tanımlar. Sonuç, tüm [[exp-function|üstel fonksiyonların]] en önemlisidir.

::: definition def:enum-natural-exp (Doğal üstel fonksiyon)
Tanım kümesi bütün gerçek sayılar olan $x \mapsto e^x$ fonksiyonuna **doğal üstel fonksiyon** denir. $\exp x$ diye de yazılır.
:::

$2 < e < 3$ olduğundan “taban büyüdükçe kuvvet büyür” kuralı (@prop:rexp-base-order) $x > 0$ için $2^x < e^x < 3^x$ verir. $x < 0$ için sıralama tersine döner. Böylece $y = e^x$ grafiği, $y = 2^x$ ile $y = 3^x$ grafiklerinin arasından geçer ve üçü de $(0, 1)$ noktasından geçer (@fig:enum-graphs).

::: figure fig:enum-graphs {fig=s18-enum-graphs width=1}
(a) $y = 2^x$, $y = e^x$ ve $y = 3^x$ grafikleri. Üçü de $(0, 1)$ noktasından geçer ve $e^x$ grafiği diğer ikisinin arasından geçer. (b) $(0, 1)$ yakınında her grafik, bu noktadaki teğetine (kesikli doğrular) yakındır. Doğruların eğimleri $2^x$ için yaklaşık 0.69, $e^x$ için tam 1, $3^x$ için yaklaşık 1.10'dur.
:::

## (0, 1) noktasındaki eğim

@fig:enum-graphs içindeki resmin (b) kısmına bakın. $(0, 1)$ noktasının yakınında her grafik neredeyse düz görünür. Orada ne kadar diktir? Grafiğin aynı yerinden iki nokta alamayız. Bu yüzden $(0, 1)$ noktasına yakın ikinci bir $(h, b^h)$ noktası alırız ve aralarındaki kirişin eğimini hesaplarız:
$$ \text{kirişin eğimi} = \frac{b^h - 1}{h}. $$

| $h$ | 0.1 | 0.01 | 0.001 |
|---|---|---|---|
| $\frac{2^h - 1}{h}$ | 0.7177 | 0.6956 | 0.6934 |
| $\frac{e^h - 1}{h}$ | 1.0517 | 1.0050 | 1.0005 |
| $\frac{3^h - 1}{h}$ | 1.1612 | 1.1047 | 1.0992 |

Taban 2 için eğimler $0.693$ civarında, taban 3 için $1.099$ civarında kalır. Taban $e$ için 1'e yaklaşır. Şimdi bunu taban $e$ için, $h = \frac1k$ biçimindeki sayılarla, hesap makinesi kullanmadan ispatlayalım; bütün $h$ sayıları için ispat N1 Analiz'dedir.

::: proposition prop:enum-chord (e üzeri x'in (0, 1) noktasındaki kirişleri)
$k \ge 2$ bir doğal sayı ve $h = \frac1k$ olsun. O zaman şunlar doğrudur:
$$ 1 + h < e^h < \frac{1}{1 - h}, \qquad \text{yani} \qquad 1 < \frac{e^h - 1}{h} < \frac{1}{1 - h}. $$
:::

::: proof
Soldaki eşitsizlik için @def:enum-e gereğince $a_k < e$ olur. İki tarafın $\frac1k$ kuvvetini @prop:rexp-base-order önermesiyle alın:
$$ e^{1/k} > a_k^{1/k} = \left(\left(1 + \tfrac1k\right)^k\right)^{1/k} = 1 + \tfrac1k = 1 + h. $$
Sağdaki eşitsizlik için üstteki diziyi, en az 1 olan $k - 1$ doğal sayısıyla kullanın: $e < b_{k-1} = \left(1 + \frac{1}{k-1}\right)^k$. İki tarafın $\frac1k$ kuvvetini alın:
$$ e^{1/k} < 1 + \frac{1}{k-1} = \frac{k}{k-1} = \frac{1}{1 - \frac1k} = \frac{1}{1 - h}. $$
Eğimler için 1 çıkarın ve $h > 0$ sayısına bölün. Solda $\frac{(1 + h) - 1}{h} = 1$ olur. Sağda $\frac{1}{1 - h} - 1 = \frac{h}{1 - h}$ olur ve $h$'ye bölmek $\frac{1}{1 - h}$ verir.
:::

$h = \frac{1}{100}$ için kirişin eğimi 1 ile $\frac{100}{99} \approx 1.0101$ arasındadır. $h = \frac{1}{1000}$ için 1 ile $\frac{1000}{999} \approx 1.001$ arasındadır. İkinci nokta yaklaştıkça kirişler, $(0, 1)$ noktasından geçen ve eğimi 1 olan doğruya, yani $y = 1 + x$ doğrusuna doğru döner (@fig:enum-chords). Bu doğru grafiğe $(0, 1)$ noktasında değer: orada grafiğin teğetidir. N1 Analiz, bu eğime $e^x$ fonksiyonunun 0'daki türevi der.

::: figure fig:enum-chords {fig=s18-enum-chords width=0.8}
$y = e^x$ fonksiyonunun $(0, 1)$ noktasından $h = 1$, $\frac12$ ve $\frac14$ noktalarına çizilen kirişleri. Eğimleri $1.72$, $1.30$ ve $1.14$'tür. $h$ küçüldükçe kirişler, $(0, 1)$ noktasındaki teğet olan kesikli $y = 1 + x$ doğrusuna doğru döner.
:::

Aynı adımlar $(0, 1)$ noktasının solundaki kirişler için de işler (@exr:enum-left-chords). 2 ve 3 tabanları için $(0, 1)$ noktasındaki eğimler 1 değildir. Bölüm 7, bunların $\ln 2 \approx 0.693$ ve $\ln 3 \approx 1.099$ sayıları olduğunu gösterir.

## e neden doğaldır

Bütün tabanlar arasında $e$, grafiği $y$ eksenini 1 eğimle kesen tek tabandır (bunu Bölüm 7 gösterir). Bu özelliğin güçlü bir sonucu vardır: $y = e^x$ grafiğinin her noktasında eğim yüksekliğe eşittir. Nedeni şudur. Kuvvetlerin çarpımı kuralına göre $e^{x + h} = e^x \cdot e^h$ olur. Bu yüzden $(x, e^x)$ noktasından $(x + h, e^{x+h})$ noktasına giden kirişin eğimi şudur:
$$ \frac{e^{x+h} - e^x}{h} = e^x \cdot \frac{e^h - 1}{h}. $$
İkinci çarpan, $(0, 1)$ noktasındaki bir kirişin eğimidir ve 1'e yaklaşır. Böylece $(x, e^x)$ noktasındaki eğim $e^x$ olur. Büyüme hızı her an kendi değerine eşit olan bir nicelik, büyümenin en basit modelidir ve N1 Analiz bunu kullanır.

$(0, 1)$ noktasındaki teğet, @fig:enum-above içinde görüldüğü gibi, değme noktası dışında grafiğin altında kalır.

::: figure fig:enum-above {fig=s18-enum-above width=0.75}
$y = e^x$ grafiği ve $(0, 1)$ noktasındaki teğeti $y = 1 + x$. Grafik ile doğrunun tek ortak noktası $(0, 1)$'dir; grafik öbür her yerde doğrunun yukarısındadır.
:::

::: proposition prop:enum-above (Teğetinin yukarısındaki grafik)
$k \ge 1$ bir doğal sayı ve $h = \frac1k$ olsun. O zaman $e^h > 1 + h$ ve $e^{-h} > 1 - h$ olur.
:::

::: proof
$k = 1$ için $e > a_1 = 2$ ve $e^{-1} > 0$ olur. $k \ge 2$ için birinci eşitsizlik @prop:enum-chord önermesinin sol kısmıdır. Sağ kısım $e^h < \frac{1}{1 - h}$ der. İki taraf da pozitiftir ve iki tarafın çarpmaya göre tersini almak sıralamayı çevirir, bu yüzden $e^{-h} > 1 - h$ olur.
:::

Demek ki grafiğin $x = \pm \frac1k$ noktaları teğetin yukarısındadır. N1 Analiz, her gerçek sayı $x$ için $e^x \ge 1 + x$ olduğunu ve eşitliğin yalnızca $x = 0$ için sağlandığını ispatlar.

::: check chk:enum-natural-exp
1. Hesap makinesi kullanmadan $2^{0.5}$, $e^{0.5}$ ve $3^{0.5}$ sayılarını sıralayın. Aynısını $2^{-1}$, $e^{-1}$ ve $3^{-1}$ için yapın.
2. @prop:enum-chord önermesini $h = \frac15$ ile kullanarak $e^{0.2}$ için bir aralık verin.
3. $y = e^x$ fonksiyonunun $(0, 1)$ noktasından $(1, e)$ noktasına giden kirişinin eğimini hesaplayın. 1'den büyük mü, küçük mü?
4. $y = e^x$ fonksiyonunun $(0, 1)$ noktasındaki teğetinin denklemini yazın ve $(1, e)$ noktasının onun yukarısında olduğunu kontrol edin.
:::
