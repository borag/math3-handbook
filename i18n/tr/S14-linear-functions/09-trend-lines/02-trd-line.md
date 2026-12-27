---
title: Bir eğilim doğrusu çizmek
source: content/S14-linear-functions/09-trend-lines/02-trd-line.md
source_hash: "1351da97"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kulaç uzunluğu ve boy değerlerinin noktaları bir doğrunun yakınında yer alır ama hiçbir doğru hepsinin üzerinden geçmez. Örüntüyü izleyen tek bir doğru istiyoruz. Farklı kişiler gözle biraz farklı doğrular çizebilir. Bu kısımda iyi bir doğrunun ne olduğunu söyleyeceğiz ve her zaman aynı doğruyu veren bir yöntem vereceğiz.

## Eğilim doğruları

::: definition def:trd-line (Eğilim doğrusu) {lean="none: a line drawn to follow the pattern of the points of a scatter plot, judged by eye or by a method"}
Bir saçılım grafiğinin **eğilim doğrusu**, noktalarının örüntüsünü izleyen bir doğrudur. Nokta bulutunun ortasından geçer. Yukarısında ve altında yaklaşık aynı sayıda nokta bulunur.
:::

Eğilim doğrusu bir doğrudur, bu yüzden $y = mx + b$ denklemi vardır. Eğimi, örüntü boyunca $y$'nin $x$ ile ne kadar hızlı arttığını söyler. Denklemi, örüntüyü hesap yapabileceğimiz bir kurala dönüştürür.

## İki grup yöntemi

1. Noktaları $x$'e göre sıralayın ve aynı büyüklükte bir sol grup ile bir sağ gruba ayırın.
2. Her grubun ortalama noktasını bulun.
3. Bu iki noktadan geçen doğruyu çizin ve denklemini Bölüm 4'teki gibi bulun.

::: proposition prop:trd-groups (İki grubun doğrusu)
$2k$ nokta, her biri $k$ noktalı iki gruba ayrılmış olsun. $A = (p_1, q_1)$ ve $B = (p_2, q_2)$ grupların ortalama noktaları olsun ve $p_1 \neq p_2$ olsun. O hâlde $A$ ve $B$'den geçen doğru, $2k$ noktanın tümünün ortalama noktasından geçer.
:::

::: proof
Sol grubun birinci sayılarının toplamı $kp_1$, sağ grubunki $kp_2$'dir. Bu yüzden bütün birinci sayıların aritmetik ortalaması $p = \frac{kp_1 + kp_2}{2k} = \frac{p_1 + p_2}{2}$ olur. Aynı biçimde $q = \frac{q_1 + q_2}{2}$ bulunur.

$A$ ve $B$'den geçen doğrunun eğimi $m = \frac{q_2 - q_1}{p_2 - p_1}$, denklemi $y = q_1 + m(x - p_1)$'dir. $x = p$ için denklem şunu verir:
$$q_1 + m \times \frac{p_2 - p_1}{2} = q_1 + \frac{q_2 - q_1}{2} = \frac{q_1 + q_2}{2} = q.$$
Demek ki $(p, q)$ noktası doğru üzerindedir.
:::

Bütün verinin ortalama noktası, $A$ ile $B$'nin orta noktasıdır. @fig:trd-groups yöntemi sekiz öğrenci için gösteriyor.

::: figure fig:trd-groups {fig=s14-trd-groups width=0.6}
Dört öğrencilik sol grubun ortalama noktası $A = (156, 156)$, sağ grubunki $B = (168, 168)$'dir. $A$ ve $B$'den geçen eğilim doğrusu $y = x$'tir. Bu doğru, sekiz öğrencinin tümünün ortalama noktası $M = (162, 162)$'den geçer.
:::

::: example ex:trd-groups (Kulaç uzunluğu ve boy)
İki grup yöntemiyle sekiz öğrenci için bir eğilim doğrusu bulun.

Adım 1. Sol grubun kulaç uzunlukları 150, 154, 158 ve 162'dir. Sağ grubunki 164, 166, 168 ve 174'tür.

Adım 2. Sol grupta kulaç uzunluklarının toplamı 624, boyların toplamı $152 + 154 + 160 + 158 = 624$'tür. Yani $A = (156, 156)$. Sağ grupta kulaç uzunluklarının toplamı 672, boyların toplamı $163 + 170 + 166 + 173 = 672$'dir. Yani $B = (168, 168)$.

Adım 3. Eğim $\frac{168 - 156}{168 - 156} = 1$'dir ve doğru $y = 156 + 1 \times (x - 156)$, yani $y = x$'tir.

Eğilim doğrusu, boyun yaklaşık olarak kulaç uzunluğuna eşit olduğunu söyler. @prop:trd-groups önermesine göre doğru $(162, 162)$'den geçer. Üç nokta doğrunun yukarısında, dört nokta altında, bir nokta ise tam üzerindedir.
:::

::: example ex:trd-bad-line (Örnek olmayan bir durum: uçtaki iki noktadan geçen doğru)
Tuan, en soldaki iki noktadan, $(150, 152)$ ve $(154, 154)$'ten geçen doğruyu çiziyor. Eğimi $\frac{2}{4} = \frac{1}{2}$, denklemi $y = \frac{1}{2}x + 77$'dir. $x = 174$ için 164 verir, oysa en uzun öğrenci 173 cm'dir. Diğer altı noktanın beşi bu doğrunun yukarısında, biri tam üzerindedir. Doğru iki veri noktasından geçer ama örüntüyü izlemez, bu yüzden bir eğilim doğrusu değildir.
:::

::: pitfall pit:trd-origin (Orijinden geçmek zorunda değil)
Mai eğilim doğrusunu, her doğru oradan başlıyormuş gibi $(0, 0)$ noktasından çiziyor. Oysa veriler 0'dan uzakta, $x = 160$ civarındadır ve doğru orada noktaları izlemelidir. Eğilim doğrusu orijinden geçmek zorunda değildir. Doğrunun $y$-keseni $b$, iki grup yöntemiyle verilerden bulunur.
:::

::: check chk:trd-line
1. $(1, 2)$, $(2, 4)$, $(3, 3)$, $(4, 6)$, $(5, 6)$ ve $(6, 9)$ noktalarının eğilim doğrusunu iki grup yöntemiyle bulun.
2. 1\. soruda bulduğunuz doğrunun, altı noktanın ortalama noktasından geçtiğini kontrol edin.
3. Canan, öğrencilerin sekiz noktasının hepsinin altında kalan bir doğru çiziyor. Bu bir eğilim doğrusu mudur? Açıklayın.
4. Bir veri kümesinin iki grubunun ortalama noktaları $(2, 10)$ ve $(8, 4)$'tür. Eğilim doğrusunu bulun ve $x = 5$ için $y$'yi tahmin etmekte kullanın.
:::
