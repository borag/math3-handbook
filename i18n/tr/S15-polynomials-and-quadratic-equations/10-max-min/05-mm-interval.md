---
title: Bir aralıkta
source: content/S15-polynomials-and-quadratic-equations/10-max-min/05-mm-interval.md
source_hash: "49f19b2d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek problemlerde değişkenin çoğu zaman sınırları vardır. Bir genişlik iki değer arasında kalır ya da bir zaman, bir hareketin başlangıcı ile sonu arasında kalır. O zaman tepe noktası izin verilen değerlerin dışında olabilir ve cevap değişir. $p$ sayısından $q$ sayısına kadar olan sayıların aralığını $p \le x \le q$ ile yazarız.

## Artma ve azalma

Yukarı açılan bir parabol, tepe noktasının solunda azalır, sağında artar. Önce bunu ispatlayalım.

::: proposition prop:mm-monotone (Önce azalan, sonra artan)
$a > 0$ olsun, $f(x) = ax^2 + bx + c$ olsun ve $h = -\frac{b}{2a}$ olsun.

1. $h \le x_1 < x_2$ ise $f(x_1) < f(x_2)$ olur: $h$'nin sağında fonksiyon artar.
2. $x_1 < x_2 \le h$ ise $f(x_1) > f(x_2)$ olur: $h$'nin solunda fonksiyon azalır.
:::

::: proof
$f(x) = a(x - h)^2 + k$ yazın. O zaman
$$ f(x_2) - f(x_1) = a\left((x_2 - h)^2 - (x_1 - h)^2\right) = a(x_2 - x_1)(x_2 + x_1 - 2h). $$
Burada $a > 0$ ve $x_2 - x_1 > 0$ olur. 1. maddede $x_2 > h$ ve $x_1 \ge h$ olduğu için $x_2 + x_1 - 2h > 0$ olur ve fark pozitiftir. 2. maddede $x_1 < h$ ve $x_2 \le h$ olduğu için $x_2 + x_1 - 2h < 0$ olur ve fark negatiftir.
:::

$a < 0$ için sözcükler yer değiştirir: fonksiyon $h$'nin solunda artar, sağında azalır. @prop:mm-monotone önermesini $-f$ için uygulayın.

## Üç durum

::: theorem thm:mm-interval (Bir aralıktaki uç değerler)
$a > 0$ olsun, $f(x) = ax^2 + bx + c$ olsun, $h = -\frac{b}{2a}$ olsun ve $p < q$ olsun. $p \le x \le q$ aralığında:

1. $f$'nin en küçük değeri, $p \le h \le q$ ise $f(h)$, $h < p$ ise $f(p)$, $h > q$ ise $f(q)$ olur.
2. $f$'nin en büyük değeri, $f(p)$ ve $f(q)$ sayılarından büyük olandır.
:::

::: proof
*$h < p$ durumu.* Aralığın tamamı $h$'nin sağındadır. @prop:mm-monotone önermesine göre $f$ orada artar, bu yüzden $p \le x \le q$ için $f(p) \le f(x) \le f(q)$ olur. En küçük değer $f(p)$, en büyük değer büyük olan $f(q)$ olur.

*$h > q$ durumu.* Aralığın tamamı $h$'nin solundadır ve $f$ orada azalır. En küçük değer $f(q)$, en büyük değer büyük olan $f(p)$ olur.

*$p \le h \le q$ durumu.* @thm:mm-quadratic-extreme teoremine göre her $x$ için $f(x) \ge f(h)$ olur ve $h$ aralıktadır. Bu yüzden en küçük değer $f(h)$ olur. En büyük değer için $x$ aralıkta olsun. $x \le h$ ise $f$, $p \le x \le h$ üzerinde azalır, bu yüzden $f(x) \le f(p)$ olur. $x \ge h$ ise $f$, $h \le x \le q$ üzerinde artar, bu yüzden $f(x) \le f(q)$ olur. Her iki durumda da $f(x)$, $f(p)$ ve $f(q)$ sayılarından büyük olanı geçmez ve bu sayı $f$'nin aralıktaki bir değeridir.
:::

$a < 0$ için, tepe noktası aralıktaysa en büyük değer $f(h)$ olur, en küçük değer ise $f(p)$ ve $f(q)$ sayılarından küçük olandır.

::: example ex:mm-interval
$f(x) = x^2 - 4x + 1$ olsun. $h = 2$ ve $f(2) = -3$ olur (@fig:mm-interval).

(a) $0 \le x \le 5$ üzerinde: tepe noktası içeridedir. En küçük değer $x = 2$ için $-3$ olur. Uçlar $f(0) = 1$ ve $f(5) = 6$ verir, bu yüzden en büyük değer $x = 5$ için $6$ olur.

(b) $3 \le x \le 5$ üzerinde: tepe noktası soldadır. Fonksiyon artar, bu yüzden en küçük değer $f(3) = -2$, en büyük değer $f(5) = 6$ olur.

(c) $-2 \le x \le 1$ üzerinde: tepe noktası sağdadır. Fonksiyon azalır, bu yüzden en küçük değer $f(1) = -2$, en büyük değer $f(-2) = 13$ olur.
:::

::: figure fig:mm-interval {fig=s15-mm-interval width=1}
$y = x^2 - 4x + 1$ fonksiyonu üç aralıkta düz çizgiyle çizilmiştir. Parabolün geri kalanı kesik çizgilidir. (a) $0 \le x \le 5$: en alçak nokta tepe noktasıdır. (b) $3 \le x \le 5$: en alçak nokta sol uçtur. (c) $-2 \le x \le 1$: en alçak nokta sağ uçtur.
:::

::: pitfall pit:mm-vertex-outside
Tepe noktası, bir aralıkta en küçük değeri yalnızca aralıkta olduğunda verir. $f(h)$ değerini kullanmadan önce $h$'nin nerede olduğunu her zaman kontrol edin.
:::

## Kısa bir duvar

::: example ex:mm-wall
Bölümün başındaki çiftçi, ahırın duvarının yalnızca 16 m uzunluğunda olduğunu öğrenir. Şimdi en büyük ağıl hangisidir?

Duvar boyunca olan kenar sığmalıdır: $40 - 2x \le 16$, yani $x \ge 12$. Ayrıca $x < 20$ olur. $A(x) = -2x^2 + 40x$ fonksiyonunun tepe noktası olan $x = 10$, izin verilen değerlerin solundadır. $a < 0$ olduğu için $A$ fonksiyonu tepe noktasının sağında azalır. Bu yüzden en büyük alan sol uçtadır: $A(12) = 12 \cdot 16 = 192\ \text{m}^2$ (@fig:mm-wall).
:::

::: figure fig:mm-wall {fig=s15-mm-wall width=0.8}
Ağılın $A(x) = x(40 - 2x)$ alanı, izin verilen $12 \le x < 20$ değerlerinde düz çizgiyle çizilmiştir. Tepe noktası $(10, 200)$ bunların dışındadır ve izin verilen en büyük alan $A(12) = 192$ olur.
:::

## Bir doğrunun en yakın noktası

::: example ex:mm-distance
$y = 10 - 2x$ doğrusunun hangi noktası $O$ orijinine en yakındır?

Doğrunun bir noktası $P = (x, 10 - 2x)$ olsun. Pisagor bağıntısına göre bu noktanın $O$'ya uzaklığının karesi şudur:
$$ d^2 = x^2 + (10 - 2x)^2 = 5x^2 - 40x + 100 = 5(x - 4)^2 + 20. $$
$d^2$ değerinin en küçüğü $x = 4$ için $20$ olur. Bir uzaklık hiçbir zaman negatif olmaz, bu yüzden en küçük $d^2$ en küçük $d$ değerini verir. En yakın nokta $(4, 2)$ noktasıdır ve orijine uzaklığı $\sqrt{20} = 2\sqrt5$ olur (@fig:mm-distance).
:::

::: figure fig:mm-distance {fig=s15-mm-distance width=0.7}
$y = 10 - 2x$ doğrusu, $O$ orijini ve $O$'dan doğrunun üç noktasına giden üç doğru parçası. En kısa olan $(4, 2)$ noktasına gider ve uzunluğu $2\sqrt5$ olur. Doğruyla dik açı yaparak kesişir.
:::

Şekil, en kısa doğru parçasının doğruyla dik açı yaparak kesiştiğini gösteriyor. $OP$ doğrusunun eğimi $\frac{2}{4} = \frac12$, doğrunun eğimi ise $-2$ olur. Çarpımları $-1$ eder.

::: pitfall pit:mm-distance-square
En küçük uzaklığı bulmak için uzaklığın karesini en küçük yapın. Karenin kök işareti yoktur ve ikinci dereceden bir fonksiyondur. Bu işe yarar, çünkü $d \ge 0$ için daha küçük bir $d^2$, daha küçük bir $d$ demektir.
:::

::: check chk:mm-interval
1. $x^2 - 2x - 3$ ifadesinin (a) $-2 \le x \le 2$ ve (b) $2 \le x \le 4$ aralıklarındaki en büyük ve en küçük değerini bulun.
2. $-x^2 + 6x$ ifadesinin $0 \le x \le 2$ aralığındaki en büyük değerini bulun.
3. $y = x + 2$ doğrusunun orijine en yakın noktasını bulun.
:::
