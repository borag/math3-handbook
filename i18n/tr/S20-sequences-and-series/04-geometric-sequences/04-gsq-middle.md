---
title: "Ortadaki terim"
source: content/S20-sequences-and-series/04-geometric-sequences/04-gsq-middle.md
source_hash: "8293a24d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir aritmetik dizide her terim, iki komşusunun aritmetik ortalamasıdır. Terimleri pozitif olan bir geometrik dizide ise [[mean|aritmetik ortalamanın]] yerini geometrik ortalama alır.

## Geometrik ortalama

::: proposition prop:gsq-middle (Ortadaki terimin karesi)
$a$, $b$, $c$ sıfırdan farklı sayılar olsun. O zaman $a, b, c$ sayıları, ancak ve ancak $b^2 = ac$ ise bir geometrik dizinin ardışık üç terimidir. $a$, $b$, $c$ pozitifse bu, $b = \sqrt{ac}$ demektir.
:::

::: proof
$a, b, c$ oranı $r$ olan ardışık terimlerse $b = ar$ ve $c = ar^2$ olur, bu yüzden $b^2 = a^2 r^2 = a \cdot ar^2 = ac$. Tersine, $b^2 = ac$ olsun ve $r = \frac{b}{a}$ alın. O zaman $ar = b$ ve $br = \frac{b^2}{a} = \frac{ac}{a} = c$ olur. Demek ki $a, b, c$ oranı $r$ olan ardışık üç terimdir. Pozitif sayılar için $b^2 = ac$ ve $b > 0$ koşulları $b = \sqrt{ac}$ verir.
:::

$\sqrt{ac}$ sayısı, S17'den bildiğiniz $a$ ile $c$ sayılarının [[geometric-mean|geometrik ortalamasıdır]]. Yani terimleri pozitif olan bir geometrik dizide her terim, komşularının geometrik ortalamasıdır. Ad buradan gelir. Bu sayı, $a$ çarpı $c$ boyutlarındaki bir dikdörtgenle aynı alana sahip karenin kenarıdır: $4 \times 9$ boyutlarındaki dikdörtgenin ve $6 \times 6$ boyutlarındaki karenin alanı da 36'dır.

Öklid'in *Elemanlar* adlı eserinin VIII. kitabı, iki kare sayı arasında tek bir orta orantılı sayı bulunduğunu ispatlar [@joyce1996viii11]. Bizim sözlerimizle: $c$ ve $d$ doğal sayıları için $c^2$, $cd$, $d^2$ sayıları oranı $\frac{d}{c}$ olan bir geometrik dizi oluşturur.

::: pitfall pit:gsq-opposite (İki işaret, ortalama yok)
$-2, b, 8$ biçiminde bir geometrik dizi yoktur. Bunun için $b^2 = -16$ olmalıdır. Dıştaki terimlerin işareti aynıysa iki tane orta terim vardır: $2, b, 8$ için hem $b = 4$ hem $b = -4$ uygundur.
:::

Önerme, Bölüm 2'deki @prop:ari-pairs gibi, birbirinden daha uzak terimler için de bir biçime sahiptir.

::: proposition prop:gsq-pairs (Eşit çarpımlar)
$a_n$ bir geometrik dizi olsun. $k + l = m + n$ ise $a_k a_l = a_m a_n$ olur.
:::

::: proof
@thm:gsq-nth gereğince $a_k a_l = a_1 r^{k-1} \cdot a_1 r^{l-1} = a_1^2 r^{k + l - 2}$. Aynı biçimde $a_m a_n = a_1^2 r^{m + n - 2}$. $k + l = m + n$ olduğu için üsler eşittir.
:::

Örneğin $2, 6, 18, 54, 162$ dizisinde $a_1 a_5 = a_2 a_4 = a_3^2 = 324$ olur.

## Geometrik ortalamaları araya yerleştirmek

Bölüm 2'de iki sayının arasına eşit adımlarla sayılar koyduk. Burada eşit çarpanlar kullanırız.

::: proposition prop:gsq-insert (Geometrik ortalamaları araya yerleştirmek)
$a > 0$ ve $b > 0$ olsun, $k \ge 1$ de bir doğal sayı olsun. $r = \left(\frac{b}{a}\right)^{1/(k+1)}$ için şu sayılar bir geometrik dizi oluşturur:
$$ a, \; ar, \; ar^2, \; \dots, \; ar^k, \; b $$
Bu dizide $a$ ile $b$ arasında $k$ terim vardır ve terimleri pozitif olan böyle bir dizi yalnızca budur.
:::

::: proof
Liste, $ar^k$ terimine kadar her adımda $r$ oranına sahiptir ve $ar^k \cdot r = ar^{k+1} = a \cdot \frac{b}{a} = b$ olur. Yani son adımın oranı da $r$'dir. Terimleri pozitif olan başka bir geometrik dizi $a$'dan $b$'ye $k + 1$ adımda gidiyorsa, oranı $s > 0$ için $as^{k+1} = b$ olur. O zaman $s^{k+1} = r^{k+1}$ olur ve $x > 0$ için $x \mapsto x^{k+1}$ fonksiyonu artan olduğundan $s = r$ bulunur.
:::

::: example ex:gsq-insert (Üç ortalama)
2 ile 162 arasına üç sayı koyarak bir geometrik dizi oluşturun.

4 adım gerekir, bu yüzden $r^4 = \frac{162}{2} = 81$ ve $r = 3$ olur. Sayılar 6, 18 ve 54'tür. Negatif oranla, $r = -3$ ikinci bir cevap olarak $-6$, 18 ve $-54$ sayılarını verir. @fig:gsq-insert bunları 42, 82 ve 122 aritmetik ortalamalarıyla karşılaştırıyor.
:::

::: figure fig:gsq-insert {fig=s20-gsq-insert width=1}
2 ile 162 arasındaki üç sayı. Doğrunun yukarısında: aralıkları eşit olan 42, 82, 122 aritmetik ortalamaları. Doğrunun aşağısında: aralıkları 3 çarpanıyla büyüyen 6, 18, 54 geometrik ortalamaları.
:::

## İki ortalamanın karşılaştırılması

İki pozitif sayının aritmetik ortalaması, S15'teki @prop:mm-mean gereğince geometrik ortalamalarından küçük değildir: $\frac{a + c}{2} \ge \sqrt{ac}$ ve eşitlik ancak ve ancak $a = c$ ise sağlanır. @fig:gsq-semicircle bu gerçeğin eski bir resmini gösteriyor.

::: figure fig:gsq-semicircle {fig=s20-gsq-semicircle width=0.55}
Uzunluğu $a + c$ olan bir çap üzerinde bir yarım çember, burada $a = 4$ ve $c = 9$. Yarıçap, $\frac{a + c}{2} = 6.5$ ortalamasıdır. Çapı $a$ ve $c$ parçalarına bölen noktadaki yarım kirişin uzunluğu $\sqrt{ac} = 6$'dır. Bu uzunluk hiçbir zaman yarıçaptan büyük değildir.
:::

Yarım kiriş neden $\sqrt{ac}$ olur? Çapı bir kenar kabul eden ve bir köşesi yarım çember üzerinde olan üçgenin, o köşede bir dik açısı vardır (S16'daki @cor:cir-semicircle). Yarım kiriş, bu dik üçgenin hipotenüse ait yüksekliğidir, bu yüzden karesi S16'daki @thm:pyt-altitude gereğince $ac$ olur.

Bir geometrik dizi için bu eşitsizlik, bir orta terimin komşularının aritmetik ortalamasından büyük olmadığını söyler.

::: proposition prop:gsq-below-mean (Komşuların ortalamasından büyük değil)
$a_n$ terimleri pozitif bir geometrik dizi olsun. O zaman her $n \ge 2$ için $a_n \le \frac{a_{n-1} + a_{n+1}}{2}$ olur ve eşitlik yalnızca oran 1 olduğunda sağlanır.
:::

::: proof
@prop:gsq-middle gereğince $a_n = \sqrt{a_{n-1} a_{n+1}}$ olur. @prop:mm-mean gereğince bu sayı en çok $\frac{a_{n-1} + a_{n+1}}{2}$ kadardır ve eşitlik ancak ve ancak $a_{n-1} = a_{n+1}$ ise sağlanır. Pozitif terimler için bu, $r^2 = 1$ yani $r = 1$ demektir.
:::

Böylece pozitif bir geometrik dizinin $(n, a_n)$ noktaları yukarı doğru bükülür: her nokta, komşularını birleştiren doğru parçasının üzerinde ya da aşağısında bulunur.

::: check chk:gsq-middle
1. $3, x, 27$ bir geometrik dizi olacak biçimde pozitif $x$ sayısını bulun.
2. $5, x, -20$ biçiminde bir geometrik dizi var mı? $-5, x, -20$ biçiminde var mı?
3. Bir geometrik dizide $a_2 a_9 = 50$ olsun. $a_4 a_7$ ve $a_1 a_{10}$ değerlerini bulun.
4. 5 ile 40 arasına iki sayı koyarak terimleri pozitif bir geometrik dizi oluşturun.
:::
