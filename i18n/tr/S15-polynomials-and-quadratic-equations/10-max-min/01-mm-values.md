---
title: En büyük ve en küçük değer
source: content/S15-polynomials-and-quadratic-equations/10-max-min/01-mm-values.md
source_hash: "38dadb66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyonun en büyük değeri, en küçük değeri, ikisi birden ya da hiçbiri olabilir. İkinci dereceden bir fonksiyonda parabolün tepe noktası belirleyicidir. Bu kısımda sözcükleri kesinleştiriyoruz ve cevabı her ikinci dereceden fonksiyon için ispatlıyoruz.

## En büyük ve en küçük

::: definition def:mm-values (En büyük ve en küçük değer)
$f$ bir fonksiyon olsun ve $S$, $f$'nin tanımlı olduğu bir sayı kümesi olsun.

1. $S$ içindeki her $x$ için $f(x) \le M$ ise ve $S$ içinde en az bir $x_0$ için $f(x_0) = M$ ise $M$ sayısına $f$'nin $S$ üzerindeki **en büyük değer**i (ya da maksimum değeri) denir.
2. $S$ içindeki her $x$ için $f(x) \ge m$ ise ve $S$ içinde en az bir $x_0$ için $f(x_0) = m$ ise $m$ sayısına $f$'nin $S$ üzerindeki **en küçük değer**i (ya da minimum değeri) denir.

$S$ verilmediğinde $S$, bütün gerçek sayıların kümesidir.
:::

Tanımın iki parçası vardır ve ikisi de gereklidir. $f(x) = x^2$ için her değer en az $-1$'dir ama $-1$ en küçük değer değildir: hiçbir $x$ için $x^2 = -1$ olmaz. En küçük değer $0$'dır ve $x = 0$ noktasında elde edilir.

Bir en büyük ya da en küçük değer probleminin cevabı iki parçalıdır: değer ve yer. Bölüm başındaki ağıl örneğinde en büyük alan $200\ \text{m}^2$'dir ve $x = 10$ m genişliğinde elde edilir.

::: pitfall pit:mm-value-place
Değeri ve yeri karıştırmayın. $f(x) = (x - 3)^2 + 2$ için en küçük değer $2$'dir ve $x = 3$ noktasında elde edilir. “En küçük değer 3'tür” cevabı yanlıştır.
:::

## İkinci dereceden fonksiyonlar

Bölüm 7, $a > 0$ için $a(x - h)^2 + k$ ifadesinin en küçük değerini buldu (@prop:cs-least). Şimdi genel biçimi ve öbür uç sorusunu ekliyoruz.

::: theorem thm:mm-quadratic-extreme (İkinci dereceden bir fonksiyonun uç değerleri)
$f(x) = ax^2 + bx + c$ ve $a \ne 0$ olsun, $D = b^2 - 4ac$ ve $h = -\frac{b}{2a}$ olsun.

1. $a > 0$ ise $f$'nin en küçük değeri $f(h) = -\frac{D}{4a}$'dır ve yalnızca $x = h$ noktasında elde edilir. $f$ fonksiyonunun en büyük değeri yoktur.
2. $a < 0$ ise $f$'nin en büyük değeri $f(h) = -\frac{D}{4a}$'dır ve yalnızca $x = h$ noktasında elde edilir. $f$ fonksiyonunun en küçük değeri yoktur.
:::

::: proof
@prop:cs-general-form gereği $k = -\frac{D}{4a}$ olmak üzere $f(x) = a(x - h)^2 + k$ ve $f(h) = k$'dır.

1. $a > 0$ olsun. @prop:cs-least gereği her $x$ için $f(x) \ge k$'dır ve eşitlik yalnızca $x = h$ için sağlanır. Demek ki $k$ en küçük değerdir. $f$'nin bir en büyük değeri $M$ olduğunu varsayalım. O zaman $M \ge f(h) = k$ olur. $t = \sqrt{\frac{M - k}{a}} + 1$ alalım. O zaman $t > \sqrt{\frac{M - k}{a}} \ge 0$ olur, yani $t^2 > \frac{M - k}{a}$ ve
$$ f(h + t) = at^2 + k > (M - k) + k = M. $$
bulunur. $M$ en büyük değer olduğu için bu mümkün değildir. Demek ki $f$'nin en büyük değeri yoktur.

2. $a < 0$ olsun. O zaman $-f(x) = (-a)x^2 - bx - c$ ifadesinin baş katsayısı $-a > 0$ olur ve $h$ değeri aynıdır. 1. maddeye göre $-f$'nin en küçük değeri $-k$'dır, yalnızca $h$ noktasında elde edilir ve en büyük değeri yoktur. Demek ki $f$'nin en büyük değeri $k$'dır, yalnızca $h$ noktasında elde edilir ve en küçük değeri yoktur.
:::

Teorem, @fig:mm-values ile gösterilen durumu söyler. Yukarı açılan bir parabolün en alçak noktası, yani tepe noktası vardır ve iki yanda sonsuza kadar yükselir. Aşağı açılan bir parabolün en yüksek noktası vardır ve sonsuza kadar alçalır.

::: figure fig:mm-values {fig=s15-mm-values width=1}
(a) $a > 0$ için tepe noktası en alçak noktadır ve kesikli $y = k$ doğrusu, tepe noktası dışında grafiğin tamamının altındadır. Grafik sınırsız yükselir. (b) $a < 0$ için tepe noktası en yüksek noktadır.
:::

Uç değeri uygulamada bulmak için $h = -\frac{b}{2a}$ değerini hesaplayın, sonra $f(h)$ değerini doğrudan hesaplayın. $-\frac{D}{4a}$ formülü aynı sayıyı verir ama doğrudan hesapta işaret hatası yapma ihtimali daha azdır.

::: example ex:mm-find
(a) $f(x) = x^2 - 6x + 11$. Burada $a = 1 > 0$ ve $h = 3$'tür. En küçük değer $f(3) = 9 - 18 + 11 = 2$'dir ve $x = 3$ noktasında elde edilir. En büyük değer yoktur.

(b) $g(x) = -3x^2 + 12x - 5$. Burada $a = -3 < 0$ ve $h = \frac{-12}{-6} = 2$'dir. En büyük değer $g(2) = -12 + 24 - 5 = 7$'dir ve $x = 2$ noktasında elde edilir. En küçük değer yoktur.

(c) $p(x) = (x - 1)(x - 5)$. Kökler $1$ ve $5$'tir, bu yüzden @prop:par-factored-axis gereği tepe noktası $x = 3$ noktasındadır. En küçük değer $p(3) = 2 \cdot (-2) = -4$'tür.
:::

## Bir yerine koyma

Aynı teorem, ikinci dereceden olmayan bazı fonksiyonlarda da işe yarar.

::: example ex:mm-quartic
$q(x) = x^4 - 4x^2 + 1$ fonksiyonunun en küçük değerini bulun.

$t = x^2$ alın. O zaman $q(x) = t^2 - 4t + 1 = (t - 2)^2 - 3$ olur. Demek ki her $x$ için $q(x) \ge -3$'tür ve eşitlik $t = x^2 = 2$ olduğunda, yani $x = \sqrt2$ ya da $x = -\sqrt2$ olduğunda sağlanır. En küçük değer $-3$'tür ve iki yerde elde edilir.
:::

::: example ex:mm-quartic-edge
$r(x) = x^4 + 2x^2 + 3$ fonksiyonunun en küçük değerini bulun.

$t = x^2$ ile: $r = t^2 + 2t + 3 = (t + 1)^2 + 2$. $t$ cinsinden bu parabolün tepe noktası $t = -1$ noktasındadır. Ama $t = x^2$ hiçbir zaman negatif olmaz, bu yüzden $t = -1$ kabul edilemez. $t \ge 0$ için $(t + 1)^2 \ge 1$ olur, yani $r \ge 3$'tür ve eşitlik $t = 0$ olduğunda, yani $x = 0$ noktasında sağlanır. En küçük değer $2$ değil, $3$'tür.
:::

::: pitfall pit:mm-forbidden-vertex
Bir yerine koymadan sonra, tepe noktasının yeni değişkenin kabul edilebilir bir değeri olup olmadığını kontrol edin. @ex:mm-quartic-edge içinde $t = -1$ tepe noktası $x^2$'nin bir değeri değildir ve $2$ cevabı yanlış olurdu. Bu tür kısıtlamaları Kısım 5 genel olarak ele alır.
:::

::: check chk:mm-values
1. En büyük ya da en küçük değeri ve nerede elde edildiğini bulun: (a) $x^2 + 10x$ (b) $-x^2 + 4x + 5$ (c) $2x^2 - 2x + 1$.
2. $f(x) = 7 - 2x^2$ fonksiyonunun en küçük değeri var mı? En büyük değeri var mı?
3. $-1$ sayısı, $x^2 + 1$ ifadesinin her değerinden küçüktür. Neden $x^2 + 1$ ifadesinin en küçük değeri değildir?
4. $(x^2 - 3)^2 + 1$ ve $(x^2 + 3)^2 + 1$ ifadelerinin en küçük değerini bulun.
:::
