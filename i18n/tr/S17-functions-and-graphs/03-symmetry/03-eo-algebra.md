---
title: "Toplamlar ve çarpımlar"
source: content/S17-functions-and-graphs/03-symmetry/03-eo-algebra.md
source_hash: "70a26b7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Adlar kuvvetlerden gelir. $x^n$ fonksiyonu, $n$ üssü çift olduğunda çift, $n$ tek olduğunda tektir, çünkü $(-x)^n = (-1)^n x^n$ ve $(-1)^n$ sayısı $1$ ya da $-1$'dir. @fig:eo-powers iki aileyi gösteriyor. Bu kısımda toplamlar, çarpımlar ve bölümlerle bunlardan daha fazla çift ve tek fonksiyon kuracağız.

::: figure fig:eo-powers {fig=s17-eo-powers width=1}
(a) $y = x^2$ ve $y = x^4$ çift kuvvetleri: $y$ eksenine göre simetriktir. (b) $y = x$ ve $y = x^3$ tek kuvvetleri: orijine göre simetriktir. Dört grafik de $(1, 1)$ noktasından geçer.
:::

## Toplamlar ve çarpımlar için kurallar

Çift fonksiyonu $+1$ işaretli, tek fonksiyonu $-1$ işaretli bir fonksiyon gibi düşünün. O zaman çarpımlar için kurallar, işaretlerin çarpımı için kurallardır.

::: proposition prop:eo-rules (Çift ve tek için kurallar)
$f$ ve $g$ aynı simetrik $D$ tanım kümesine sahip olsun.

1. $f$ ve $g$ çift ise $f + g$, $f - g$ ve $fg$ çifttir.
2. $f$ ve $g$ tek ise $f + g$ ve $f - g$ tektir, $fg$ ise çifttir.
3. $f$ çift ve $g$ tek ise $fg$ tektir.
4. Her $c$ sayısı için, $f$ çift olduğunda $cf$ fonksiyonu çifttir, $f$ tek olduğunda tektir.
:::

::: proof
$x$, $D$ içinde olsun.

1. $(f + g)(-x) = f(-x) + g(-x) = f(x) + g(x) = (f + g)(x)$. $f - g$ ve $fg$ için ispatlar aynıdır.
2. $(f + g)(-x) = -f(x) - g(x) = -(f + g)(x)$ ve $f - g$ için de aynıdır. Çarpım için $(fg)(-x) = \big(-f(x)\big)\big(-g(x)\big) = f(x)g(x)$.
3. $(fg)(-x) = f(x)\big(-g(x)\big) = -(fg)(x)$.
4. Çift durumda $c f(-x) = c f(x)$, tek durumda $c f(-x) = -c f(x)$.
:::

Aynı ispatlar bölümler için de işler. $g(x) \ne 0$ olan yerlerde $\frac fg$ bölümü, $fg$ çarpımı için olan kuralı izler.

::: example ex:eo-rules-use
(a) $x^3 \cdot x^2 = x^5$: tek ile çiftin çarpımı tektir.

(b) $\frac{x}{x^2 + 1}$: tekin çifte bölümü tektir. Bu, @ex:eo-range-odd içindeki fonksiyondur.

(c) $x \ne 0$ için $x \cdot \frac1x = 1$: tek ile tekin çarpımı çifttir, gerçekten de sabit fonksiyon çifttir.

(d) $x^3 + x^2$, tek fonksiyon ile çift fonksiyonun toplamıdır. Önerme böyle bir toplam için bir şey söylemez ve gerçekten de toplam ne çifttir ne de tektir.
:::

## Polinomlar

::: proposition prop:eo-polynomial (Çift ve tek polinomlar)
$x$'in her kuvvetinin üssü çift sayı olan bir polinom, çift fonksiyondur. $x$'in her kuvvetinin üssü tek sayı olan bir polinom, tek fonksiyondur.
:::

::: proof
Kısmın başındaki not ve 4. kural gereği, $n$ çift olmak üzere her $a x^n$ terimi çifttir. Çift fonksiyonların toplamı, 1. kural gereği çifttir. Tek durum, 2. kuralla aynı biçimde gösterilir. Sabit terim $a x^0$ biçimindedir ve $0$ üssü çifttir.
:::

Yani $x^6 - 2x^2 + 7$ çifttir, $4x^5 - x^3 + x$ ise tektir. Karşıtı da doğrudur: çift bir polinomun, derecesi tek sayı olan terimi yoktur. İspat için her $x$'te $0$ olan bir polinomun bütün katsayılarının $0$ olduğu bilgisi gerekir. Bölüm 8 bu bilgiyi ispatlar. Her iki türden terimi de içeren ve katsayıları sıfırdan farklı olan bir polinom ne çifttir ne de tektir.

## Tek fonksiyonlarda işin yarısı

Tek fonksiyonu çizmek için grafiği $x \ge 0$ için çizin ve onun orijin etrafında yarım dönüşle elde edilen görüntüsünü ekleyin. $x < 0$ için değerler, $x > 0$ için değerlerin ters işaretlisidir.

::: example ex:eo-half-turn
$f(x) = \frac{x}{x^2 + 1}$ fonksiyonunu çizin. $x \ge 0$ için fonksiyon $0$'da sıfırdır ve sonrasında pozitiftir. Bölüm 1, en büyük değerinin $x = 1$'de $\frac12$ olduğunu gösterdi: gerçekten de $\frac12 - \frac{x}{x^2 + 1} = \frac{(x - 1)^2}{2(x^2 + 1)} \ge 0$. Büyük $x$ için değerler $0$'a yaklaşır, çünkü $x > 0$ için $\frac{x}{x^2 + 1} < \frac{x}{x^2} = \frac1x$ olur. Örneğin $f(10) = \frac{10}{101}$'dir. @fig:eo-half önce sağ yarıyı, sonra bütün grafiği gösteriyor. En küçük değer $f(-1) = -\frac12$'dir.
:::

::: figure fig:eo-half {fig=s17-eo-half width=1}
(a) $x \ge 0$ için $y = \frac{x}{x^2 + 1}$ grafiği ve en yüksek noktası $\left(1, \frac12\right)$. (b) Orijin etrafındaki yarım dönüş, sol yarıyı (kesikli) ve en alçak noktayı $\left(-1, -\frac12\right)$ ekler.
:::

::: pitfall pit:eo-sum-odd-even (Çift fonksiyon ile tek fonksiyonun toplamı)
Çift fonksiyon ile tek fonksiyonun toplamı çoğunlukla ne çifttir ne de tektir. Tam sayılardaki benzerliğe bakıp “çift artı tek tektir” diye düşünmeyin. $x^2 + x$ için benzerlik tutmaz: fonksiyon ne çifttir ne de tektir.
:::

::: check chk:eo-algebra
1. Her fonksiyonun çift mi, tek mi, yoksa ikisi de değil mi olduğuna karar verin: $x^7 - 3x$, $x^4 + x^2 - 1$, $x^5 + 1$, $\frac{x^2}{x^4 + 1}$, $\frac{x^3}{x^2 - 1}$.
2. $f$ tek ve $g$ çift olsun. $f^2$ çift mi, tek mi? $f g^2$ çift mi, tek mi?
3. $y = 2x^4 - x^2$ grafiğinin neden $y$ eksenine göre simetrik olduğunu açıklayın.
4. $x^3 + a x^2 + x$ fonksiyonunun tek fonksiyon olduğu bütün $a$ sayılarını bulun.
:::
