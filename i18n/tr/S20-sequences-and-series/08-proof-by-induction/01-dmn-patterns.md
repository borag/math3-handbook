---
title: "Başarısız olan örüntüler"
source: content/S20-sequences-and-series/08-proof-by-induction/01-dmn-patterns.md
source_hash: "c08119c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok durumda geçerli olan bir örüntü insanı şu tahmine götürür: örüntü her durumda geçerlidir. Bölüm 1, bir dizinin ilk terimlerinin kuralı hiçbir zaman belirlemediğini gösterdi (@pit:npt-few-terms). İşte uzun süre geçerli olup sonra bozulan iki ünlü örüntü.

## Üst üste kırk asal sayı

$p(n) = n^2 + n + 41$ ifadesinde sırasıyla $n = 0, 1, 2, \dots$ alın; şu sayılar çıkar:
$$ 41,\ 43,\ 47,\ 53,\ 61,\ 71,\ 83,\ 97,\ 113,\ 131,\ \dots $$
Bu sayıların her biri bir [[prime-number|asal sayıdır]]. Euler 1772 tarihli bir mektubunda aynı sayıları $41 - x + x^2$ biçiminde yazdı ve ifadenin 0'dan 40'a kadar her $x$ için bir asal sayı verdiğini belirtti [@euler1772]. Bizim biçimimizde $p(n)$, 0'dan 39'a kadar her $n$ için asaldır. Bu, üst üste 40 asal sayı demektir. İfade her $n$ için bir asal sayı verir mi?

::: proposition prop:dmn-forty (Asal sayı örüntüsü 40'ta bozulur)
$p(40) = 40^2 + 40 + 41$ sayısı asal değildir.
:::

::: proof
Son iki terimi toplayın: $40^2 + 40 + 41 = 40^2 + 81 = 40^2 + 2 \cdot 40 + 1 = (40 + 1)^2 = 41^2$. Böylece $p(40) = 1681 = 41 \cdot 41$ olur ve bu sayı asal değildir.
:::

@fig:dmn-euler, $n = 0$ ile $49$ arasındaki değerleri gösteriyor. İlk 40 değer asaldır. Ondan sonra örüntü giderek daha sık bozulur: $p(41) = 41 \cdot 43$ asal değildir, $p(44)$ ve $p(49)$ da asal değildir. 40 satırlık bir tablo hiçbir şeyi ispatlamaz, çünkü kırk birinci satır bir [[counterexample|karşı örnektir]].

::: figure fig:dmn-euler {fig=s20-dmn-euler width=0.85}
$n = 0$ ile $49$ arasında $n^2 + n + 41$ değerleri, her $n$ için bir kare. Açık renkli kare asal sayıyı, koyu renkli kare asal olmayan sayıyı gösterir. İlk 40 kare açık renklidir. $n = 40, 41, 44$ ve $49$ için kareler koyu renklidir.
:::

## Fermat sayıları

Üsleri 2'nin kuvvetleri olan $2^1 + 1$, $2^2 + 1$, $2^4 + 1$, $2^8 + 1$, $2^{16} + 1$ sayıları şunlardır:
$$ 3,\ 5,\ 17,\ 257,\ 65\,537. $$
Beşi de asaldır. Fermat, $2^{2^k} + 1$ biçimindeki her sayının asal olduğunu tahmin etti. Euler ise sonraki sayının, yani $2^{32} + 1$ sayısının 641 çarpanını buldu [@oconnor2018p; @euler1738]. Euler'in makalesi çarpanı nasıl bulduğunu söylemez. Çarpanı bildiğinizde kontrol etmek zor değildir.

::: proposition prop:dmn-641 (Euler'in çarpanı)
$2^{32} + 1 = 4\,294\,967\,297$ sayısı 641'e bölünebilir.
:::

::: proof
641 sayısının iki biçimi vardır: $641 = 5 \cdot 2^7 + 1 = 640 + 1$ ve $641 = 5^4 + 2^4$. İkinci biçimden $2^4 = 641 - 5^4$ olur. Böylece şu eşitlik geçerlidir:
$$ 2^{32} = 2^4 \cdot 2^{28} = 641 \cdot 2^{28} - 5^4 \cdot 2^{28} = 641 \cdot 2^{28} - (5 \cdot 2^7)^4 = 641 \cdot 2^{28} - 640^4. $$
O hâlde $2^{32} + 1 = 641 \cdot 2^{28} - (640^4 - 1)$ olur. İki kare farkı özdeşliğine göre $640^4 - 1 = (640^2 - 1)(640^2 + 1) = 639 \cdot 641 \cdot (640^2 + 1)$ eder. Her iki parça da 641'in katıdır, bu yüzden farkları olan $2^{32} + 1$ de 641'in katıdır.
:::

Diğer çarpan $6\,700\,417$'dir ve $641 \cdot 6\,700\,417 = 4\,294\,967\,297$ eder. Beş durum tahmine uydu, altıncı durum tahmini bozdu.

## Tablo bir ispat değildir

Şimdi başarısız olmayan bir örüntüye bakın. İlk tek sayıların toplamları şöyledir:
$$ 1 = 1^2,\quad 1 + 3 = 2^2,\quad 1 + 3 + 5 = 3^2,\quad 1 + 3 + 5 + 7 = 4^2. $$
Bölüm 3, ilk $n$ tek sayının toplamının $n^2$ olduğunu (@prop:gau-odd) bir resimle ve aritmetik serinin formülüyle ispatladı. Bir milyon satırlık bir tablo bunu ispatlamazdı. Bölüm 1'deki @fig:npt-circles içindeki daireler altıncı satırda, Fermat sayıları altıncıda, Euler'in asal sayıları kırk birinci satırda bozulur. Hiçbir tablo bize bir sonraki satırın da uyduğunu söylemez.

Bir ispat, bütün doğal sayılarla sonlu sayıda adımda ilgilenmelidir. Bir sonraki kısım, “her $n$ doğal sayısı için” biçimindeki birçok önerme için bir yöntem verir.

::: check chk:dmn-patterns
1. $p(n) = n^2 + n + 41$ ifadesini $n = 10$ ve $n = 11$ için hesaplayın.
2. $p(41)$ sayısının 41'e bölünebildiğini gösterin.
3. $2^{2^k} + 1$ ifadesini $k = 0, 1, 2, 3$ için hesaplayın.
4. Canan şöyle diyor: “$n \ge 1$ olan her doğal sayı için $n^2 - n + 11$ asaldır.” Bir karşı örnek bulun.
:::
