---
title: "Her çıktı için bir sayı"
source: content/S21-counting-and-probability/11-numbers-from-chance/01-rvr-numbers.md
source_hash: "103b8164"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kırmızı ve bir mavi zar atın. Bölüm 7'deki örnek uzay $\Omega$, 36 tane $(r, b)$ ikilisinden oluşur. Birçok oyunda yalnızca bir sayı önemlidir: $r + b$ toplamı. Toplam bir çıktı değildir. Çıktıdan hesapladığımız bir sayıdır. $(2, 5)$ çıktısı 7 toplamını, $(6, 6)$ çıktısı 12 toplamını verir.

## Rastgele değişkenler

::: definition def:rvr-variable (Rastgele değişken) {lean="none: the school name for a real function on a finite sample space, a measurable map to the reals in Mathlib"}
$\Omega$ bir deneyin örnek uzayı olsun. $\Omega$ içindeki her $\omega$ çıktısına bir $X(\omega)$ sayısı veren bir $X$ kuralına **rastgele değişken** denir.
:::

Rastgele değişkenleri $X$, $Y$ ve $S$ gibi büyük harflerle yazarız. İki zar için toplam, $S(r, b) = r + b$ olan $S$ rastgele değişkenidir. Aynı örnek uzaydaki başka rastgele değişkenler şunlardır: iki sayının büyüğü $M(r, b) = \max(r, b)$, fark $D(r, b) = |r - b|$ ve altı gelen zarların sayısı.

Bu ad iyi seçilmiş değildir. Rastgele değişken ne rastgeledir ne de değişkendir. Sabit bir kuraldır, yani $\Omega$ üzerinde bir fonksiyondur. Yalnızca çıktı rastgeledir. Zarları her attığımızda şans $\omega$ çıktısını seçer ve kural $X(\omega)$ sayısını verir.

::: example ex:rvr-coins (Dört madenî para)
Dört madenî para atın. Örnek uzay, T ve Y harflerinden oluşan dört harfli $2^4 = 16$ dizgiden oluşur ve hepsi eş olasılıklıdır. $X$ tura sayısı olsun. O zaman $X(\mathrm{TTYT}) = 3$, $X(\mathrm{YYYY}) = 0$ ve $X(\mathrm{TYTY}) = 2$ olur. Yazı sayısını veren $Y$ rastgele değişkeni için her $\omega$ çıktısında $Y(\omega) = 4 - X(\omega)$ olur.
:::

## Rastgele değişkenden olaylar

Bir rastgele değişken yeni olaylar verir. “$X = 2$” olayı, $X(\omega) = 2$ olan $\omega$ çıktılarının kümesidir:
$$ \{X = 2\} = \{\omega \in \Omega : X(\omega) = 2\}. $$
Dört madenî para için bu, $\{\mathrm{TTYY}, \mathrm{TYTY}, \mathrm{TYYT}, \mathrm{YTTY}, \mathrm{YTYT}, \mathrm{YYTT}\}$ kümesidir. 2 tura içeren bir dizgi, 4 yerden 2 yer seçmektir. Bu yüzden kümenin $\binom{4}{2} = 6$ elemanı vardır ve $P(X = 2) = \frac{6}{16} = \frac{3}{8}$ olur.

Aynı biçimde “$X \ge 3$” olayı $\{\omega : X(\omega) \ge 3\}$, “$X$ tek sayıdır” olayı ise $\{\omega : X(\omega) \text{ tek}\}$ kümesidir. Bir olasılıkta küme parantezlerini atarız ve $P(X = 2)$ ile $P(X \ge 3)$ yazarız.

::: example ex:rvr-sum (İki zarın toplamı)
İki zarın toplamı $S$ için $S = 9$ olayı $\{(3, 6), (4, 5), (5, 4), (6, 3)\}$ kümesidir. Bu yüzden $P(S = 9) = \frac{4}{36} = \frac{1}{9}$ olur. $S \ge 11$ olayı $\{(5, 6), (6, 5), (6, 6)\}$ kümesidir. Bu yüzden $P(S \ge 11) = \frac{3}{36} = \frac{1}{12}$ olur.
:::

## Eskilerden yeni rastgele değişkenler

Aynı örnek uzaydaki rastgele değişkenler, çıktı çıktı toplanabilir ve çarpılabilir. $X$ ve $Y$, $\Omega$ üzerinde rastgele değişkenler ise $X + Y$, $\omega$ noktasında $X(\omega) + Y(\omega)$ değerini alan rastgele değişkendir. Aynı biçimde $3X$, $X - 2$, $X^2$ ve $XY$ de rastgele değişkenlerdir. Zarlar için $R(r, b) = r$ kırmızı zardaki sayı, $B(r, b) = b$ mavi zardaki sayı olsun. O zaman $S = R + B$ olur.

::: example ex:rvr-game (Panayırda bir oyun)
Panayırdaki bir tezgâh oynamak için 3 lira alıyor. Oyuncu iki zar atıyor ve toplam en az 10 ise 10 lira kazanıyor. $W$ lira olarak kazanç, $G$ ise kazançtan fiyatın çıkarılmasıyla bulunan kâr olsun. O zaman toplamı 10, 11 ya da 12 olan 6 çıktıda $W = 10$, diğer 30 çıktıda $W = 0$ olur. Kâr, $G = W - 3$ rastgele değişkenidir. 6 çıktıda 7, 30 çıktıda $-3$ değerini alır.
:::

::: pitfall pit:rvr-value (Bir değer bir çıktı değildir)
Pia şöyle diyor: “İki zarın toplamı 2'den 12'ye kadar 11 değer alır, o hâlde $P(S = 7) = \frac{1}{11}$.” Bu 11 değer eş olasılıklı değildir. 7 değeri, eş olasılıklı 36 çıktıdan 6'sından, 2 değeri ise yalnızca $(1, 1)$ çıktısından gelir. Yani $P(S = 7) = \frac{6}{36} = \frac{1}{6}$ ve $P(S = 2) = \frac{1}{36}$ olur. $P(X = x)$ değerini bulmak için çıktılara dönün ve $x$ değerini veren çıktıların olasılıklarını toplayın.
:::

::: check chk:rvr-numbers
1. İki zar atılıyor ve $D$, iki sayının farkıdır: büyük olandan küçük olan çıkarılır. $D(2, 5)$, $D(4, 4)$ ve $D(6, 1)$ değerlerini bulun. $D = 4$ olayını bir çıktı kümesi olarak yazın.
2. Üç madenî para atılıyor ve $X$, tura sayısından yazı sayısının çıkarılmasıyla bulunan sayıdır. $X$ hangi değerleri alabilir? $P(X = 1)$ değerini bulun.
3. Bir torbada 3 kırmızı ve 2 mavi bilye var. İlk bilye geri konmadan iki bilye çekiliyor. $X$ çekilen kırmızı bilye sayısı olsun. Çıktıları sıralı bilye ikilileri olarak listeleyin ve $P(X = 1)$ değerini bulun.
4. @ex:rvr-game örneğinde $G$ değişkenini $aW + b$ biçiminde yazın ve $P(G > 0)$ değerini bulun.
:::
