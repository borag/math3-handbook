---
title: Çitler ve alanlar
source: content/S15-polynomials-and-quadratic-equations/10-max-min/02-mm-fences.md
source_hash: "3fec6783"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En büyük değerle ilgili birçok problem, belli uzunlukta bir çitle çevrilebilen en büyük alanı sorar. Önce bölümün başındaki ağıl problemini çözeriz, sonra dikdörtgenler hakkında iki genel sonucu ispatlarız.

## Duvara dayalı ağıl

::: example ex:mm-pen
Bölümün başındaki ağıllar arasında alanı en büyük olanı bulun.

$x$ genişliği pozitif olmalıdır ve $40 - 2x$ uzunluğu da pozitif olmalıdır, yani $0 < x < 20$. Alan şudur:
$$ A(x) = x(40 - 2x) = -2x^2 + 40x. $$
$A$'nın kökleri $0$ ve $20$'dir, bu yüzden @prop:par-factored-axis gereği tepe noktası $x = 10$'dadır. Tepe noktası izin verilen aralıktadır ve $a = -2 < 0$'dır. @thm:mm-quadratic-extreme gereği en büyük alan $A(10) = 10 \cdot 20 = 200\ \text{m}^2$'dir. En iyi ağıl 10 m genişliğinde ve 20 m uzunluğundadır (@fig:mm-pen-graph).
:::

::: figure fig:mm-pen-graph {fig=s15-mm-pen-graph width=0.8}
Ağılın $A(x) = x(40 - 2x)$ alanının $x$ genişliğine göre grafiği, $0 < x < 20$ için. En yüksek nokta $(10, 200)$'dür. Noktalar, bölümün başındaki tablonun beş genişliğidir.
:::

En iyi ağıl bir kare değildir. Uzunluğu, genişliğinin iki katıdır. Duvar olan kenara çit gerekmez, bu yüzden o kenarı uzun tutmak kazandırır.

Bu bölümdeki her problem aynı üç adımla çözülür.

1. Bir değişken seçin ve değişkenin alabileceği değerleri bulun.
2. En büyük ya da en küçük yapılmak istenen niceliği değişkenin bir fonksiyonu olarak yazın.
3. Tepe noktasını bulun, izin verilen aralıkta olduğunu kontrol edin ve değerle yeri söyleyerek cevap verin.

## En büyük alanı kare verir

Duvar yoksa dört kenarın hepsi için çit gerekir. O zaman en iyisi karedir.

::: proposition prop:mm-square-largest (En büyük alanı kare verir)
Çevre uzunluğu $P$ olan bütün dikdörtgenler arasında alanı en büyük olan, kenarı $\frac{P}{4}$ olan karedir. Alanı $\frac{P^2}{16}$'dir ve çevre uzunluğu $P$ olan her başka dikdörtgenin alanı bundan küçüktür.
:::

::: proof
*Birinci ispat.* Bir kenar $x$ olsun. İki kenarın toplamı çevre uzunluğunun yarısıdır, bu yüzden diğer kenar $\frac{P}{2} - x$'tir. Alan şudur:
$$ x\left(\frac{P}{2} - x\right) = -x^2 + \frac{P}{2}x = -\left(x - \frac{P}{4}\right)^2 + \frac{P^2}{16}. $$
@prop:cs-least gereği alan en fazla $\frac{P^2}{16}$'dir ve eşitlik yalnızca $x = \frac{P}{4}$ için sağlanır. O zaman diğer kenar da $\frac{P}{4}$ olur ve dikdörtgen bir karedir.

*İkinci ispat.* Kenarlar $a$ ve $b$ olsun, yani $a + b = \frac{P}{2}$. O zaman
$$ (a + b)^2 - 4ab = a^2 - 2ab + b^2 = (a - b)^2 \ge 0, $$
Bu yüzden $4ab \le (a + b)^2 = \frac{P^2}{4}$ ve $ab \le \frac{P^2}{16}$ olur. Eşitlik yalnızca $a = b$ için sağlanır.
:::

İkinci ispat, @prop:sp-square-nonneg-sum önermesinin yeni bir biçimidir. Ünlü bir eşitsizliğe götürür.

::: proposition prop:mm-mean (Aritmetik ortalama ve geometrik ortalama)
$a \ge 0$ ve $b \ge 0$ olan bütün sayılar için
$$ \frac{a + b}{2} \ge \sqrt{ab}, $$
ve eşitlik ancak ve ancak $a = b$ ise sağlanır.
:::

::: proof
$a, b \ge 0$ olduğu için $\sqrt a$ ve $\sqrt b$ sayıları vardır. Bir kare hiçbir zaman negatif değildir:
$$ 0 \le \left(\sqrt a - \sqrt b\right)^2 = a - 2\sqrt a \sqrt b + b = a + b - 2\sqrt{ab}. $$
Demek ki $a + b \ge 2\sqrt{ab}$'dir. Eşitlik ancak ve ancak $\sqrt a - \sqrt b = 0$ ise, yani $\sqrt a = \sqrt b$ ise sağlanır ve bu da ancak ve ancak $a = b$ ise gerçekleşir.
:::

$\frac{a + b}{2}$ sayısı $a$ ile $b$'nin aritmetik ortalamasıdır. $\sqrt{ab}$ ise bu sayıların geometrik ortalamasıdır: alanı $a \times b$ boyutlarındaki dikdörtgenin alanına eşit olan karenin kenarıdır. Böylece @prop:mm-mean, dikdörtgenler hakkındaki ters soruyu da cevaplar.

::: example ex:mm-least-perimeter
Alanı $36\ \text{m}^2$ olan bütün dikdörtgenler arasında hangisinin çevre uzunluğu en küçüktür?

Kenarlar $a$ ve $b$ olsun, $ab = 36$. @prop:mm-mean gereği $a + b \ge 2\sqrt{36} = 12$'dir, bu yüzden $2(a + b)$ çevre uzunluğu en az 24 m'dir. Eşitlik yalnızca $a = b = 6$ için sağlanır. Çevre uzunluğu en küçük olan, kenarı 6 m olan karedir.
:::

## İçinde çit olan bir tarla

::: example ex:mm-field
Bir çiftçinin 120 m çiti var. Dikdörtgen bir tarla yapıyor ve kenarlardan ikisine paralel bir çitle tarlayı iki parçaya bölüyor (@fig:mm-field). Hangi tarlanın alanı en büyüktür?

Üç paralel çitin uzunluğu $x$, diğer iki kenarın uzunluğu $y$ olsun. O zaman $3x + 2y = 120$'dir, yani $y = 60 - \frac{3}{2}x$ ve $0 < x < 40$'tır. Alan şudur:
$$ A = xy = x\left(60 - \frac32 x\right) = -\frac32 x^2 + 60x. $$
Kökler $0$ ve $40$'tır, bu yüzden tepe noktası $x = 20$'dedir. O zaman $y = 60 - 30 = 30$ olur ve en büyük alan $20 \cdot 30 = 600\ \text{m}^2$'dir.
:::

::: figure fig:mm-field {fig=s15-mm-field width=0.7}
İçinde bir çit olan tarla. Uzunluğu $x$ olan üç çit paraleldir ve uzunluğu $y$ olan iki kenar bunlara diktir. Toplamda $3x + 2y = 120$'dir.
:::

@ex:mm-field içinde çit iki doğrultu arasında eşit bölüşülür: uzunluğu $x$ olan üç kenar 60 m, uzunluğu $y$ olan iki kenar da 60 m çit harcar. Bu, duvara dayalı ağılda da olur: 10 m'lik iki genişlik 20 m, uzunluk da 20 m çit harcar. @exr:mm-half-half bunun nedenini sorar.

::: pitfall pit:mm-always-square
En iyi dikdörtgen, yalnızca dört kenarın hepsi aynı çiti harcıyorsa bir karedir. Bir duvar, içeride bir çit ya da bazı kenarlar için farklı bir fiyat varsa en iyi biçim kare değildir. Fonksiyonu her seferinde kurun.
:::

::: check chk:mm-fences
1. Çevre uzunluğu 30 cm olan bütün dikdörtgenler arasında hangisinin alanı en büyüktür? Alan kaçtır?
2. Duvara dayalı bir ağıl, üç kenar için 60 m çit kullanıyor. En büyük alanı bulun.
3. @prop:mm-mean ile her $x > 0$ için $x + \frac{1}{x} \ge 2$ olduğunu gösterin. Eşitlik ne zaman sağlanır?
4. İki sayının toplamı 10'dur. Karelerinin toplamının en küçük değerini bulun.
:::
