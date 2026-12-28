---
title: Parabolü ötelemek
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/02-par-shifts.md
source_hash: "4c5a3f71"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x^2 + 3$ fonksiyonunun grafiği, $y = x^2$ grafiğinin 3 birim yukarı kaldırılmış hâlidir: her $x$ için değer 3 fazladır. Peki $y = (x - 3)^2$ fonksiyonunun grafiği nasıldır? Değerleri $x^2$ ile aynıdır ama 3 adım sonra gelir: $(x - 3)^2$ ifadesinin $x = 5$ için değeri, $x^2$ ifadesinin $x = 2$ için değeridir.

## Yukarı ve aşağı, sola ve sağa

| $x$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
|---|---|---|---|---|---|---|---|
| $y = (x - 3)^2$ | 9 | 4 | 1 | 0 | 1 | 4 | 9 |

$y = (x - 3)^2$ tablosu, $y = x^2$ tablosunun 3 birim sağa ötelenmiş hâlidir. Tepe noktası $x = 0$ değil, $x = 3$ noktasındadır (@fig:par-shifts).

::: figure fig:par-shifts {fig=s15-par-shifts width=1}
(a) $y = x^2 + 3$ grafiği, $y = x^2$ grafiğinin 3 birim yukarı ötelenmiş hâlidir. (b) $y = (x - 3)^2$ grafiği, $y = x^2$ grafiğinin 3 birim sağa ötelenmiş hâlidir. Oklar $(-1, 1)$, $(0, 0)$ ve $(2, 4)$ noktalarının nereye gittiğini gösterir.
:::

Bunu her noktayı izleyerek ispatlarız. $y = x^2$ grafiğinin bir $(u, u^2)$ noktasını alın. Onu 3 birim sağa öteleyin: nokta $(u + 3, u^2)$ olur. Bu nokta $y = (x - 3)^2$ grafiği üzerindedir, çünkü $\big((u + 3) - 3\big)^2 = u^2$. Tersine, $y = (x - 3)^2$ grafiğinin her $(x, y)$ noktası, $y = x^2$ grafiğinin $(x - 3, y)$ noktasından gelir. Yani ötelenmiş grafik yeni grafiğin tamamıdır ve fazlası değildir.

::: pitfall pit:par-shift-direction
$y = (x - 3)^2$ grafiği sağa, $y = (x + 3)^2$ grafiği sola ötelenmiştir. Eksi işareti sağa ötelemeyle birlikte gelir. Tepe noktasıyla kontrol edin: $(x - 3)^2 = 0$ ifadesi $x = 3$ için sıfırdır ve bu nokta 0'ın sağındadır.
:::

## Tepe noktası biçimi

Yukarı ve sağa ötelemeler birlikte genel resmi verir.

::: definition def:par-vertex-form (Tepe noktası biçimi)
İkinci dereceden bir fonksiyonun **tepe noktası biçimi** $f(x) = a(x - h)^2 + k$ ifadesidir. Burada $a \ne 0$, $h$ ve $k$ sayılardır.
:::

Bu, Bölüm 7'deki tam kareye tamamlanmış biçimdir. Adı bir sonraki önermeden gelir.

::: proposition prop:par-vertex-form (Tepe noktası biçiminin grafiği)
$a \ne 0$ olsun. $y = a(x - h)^2 + k$ grafiği, $y = ax^2$ grafiğinin $h$ kadar sağa ve $k$ kadar yukarı ötelenmiş hâlidir. Bu grafik, tepe noktası $(h, k)$ ve simetri ekseni $x = h$ olan bir paraboldür. $a > 0$ ise yukarı, $a < 0$ ise aşağı açılır.
:::

::: proof
$y = ax^2$ grafiğinin bir $(u, au^2)$ noktasını alın. Bu nokta $(u + h, au^2 + k)$ noktasına gider. Bu nokta yeni grafik üzerindedir, çünkü $a\big((u + h) - h\big)^2 + k = au^2 + k$. Tersine, yeni grafiğin bir $(x, y)$ noktası $(x - h, y - k)$ noktasından gelir ve $y - k = a(x - h)^2$ olduğundan bu nokta $y = ax^2$ grafiği üzerindedir. Yani yeni grafik, ötelenmiş grafiktir.

Öteleme, $y = ax^2$ grafiğinin tepe noktası $(0, 0)$ noktasını $(h, k)$ noktasına, $x = 0$ eksenini $x = h$ doğrusuna götürür. Sayılarla: her $t$ için
$$ f(h + t) = at^2 + k = a(-t)^2 + k = f(h - t), $$
yani $x = h$ doğrusunun iki yanında aynı $t$ uzaklığındaki noktaların yüksekliği aynıdır. $a > 0$ ise $f(x) - k = a(x - h)^2 \ge 0$ olur ve eşitlik yalnızca $x = h$ için sağlanır, bu yüzden $(h, k)$ en alçak noktadır. $a < 0$ ise aynı fark $\le 0$ olur ve $(h, k)$ en yüksek noktadır.
:::

::: example ex:par-read-vertex
Tepe noktasını, ekseni ve açılma yönünü okuyun.

(a) $y = 2(x - 1)^2 - 3$: tepe noktası $(1, -3)$, eksen $x = 1$, yukarı açılır.

(b) $y = -(x + 2)^2 + 4$: burada $x + 2 = x - (-2)$ olduğundan $h = -2$. Tepe noktası $(-2, 4)$, eksen $x = -2$, aşağı açılır.

(c) $y = \frac{1}{2}x^2 - 5$: burada $h = 0$. Tepe noktası $(0, -5)$, eksen $x = 0$, yukarı açılır.

(d) $y = 3(x - 4)^2$: burada $k = 0$. Tepe noktası $(4, 0)$, eksen $x = 4$, yukarı açılır. Tepe noktası $x$ ekseni üzerindedir.
:::

@fig:par-vertex-form, (a) şıkkındaki parabolü tepe noktasıyla, eksenle ve iki simetrik noktayla gösteriyor.

::: figure fig:par-vertex-form {fig=s15-par-vertex-form width=0.75}
$y = 2(x - 1)^2 - 3$ grafiği, tepe noktası $(1, -3)$ ve kesikli çizgiyle gösterilen $x = 1$ ekseniyle. $(0, -1)$ ve $(2, -1)$ noktaları eksenin iki yanında aynı yüksekliktedir. Grafik $x$ ekseniyle $1 \pm \sqrt{1.5}$ noktalarında kesişir.
:::

Tepe noktası biçiminden eksenleri kestiği noktalar da bulunur. (a) şıkkında $x = 0$ için $y = 2 \cdot 1 - 3 = -1$. $x$-kesenleri için $2(x - 1)^2 - 3 = 0$ denklemini çözün: $(x - 1)^2 = \frac{3}{2}$, yani $x = 1 \pm \sqrt{1.5}$, yaklaşık $-0.22$ ve $2.22$. (b) şıkkında $-(x + 2)^2 + 4 = 0$ denkleminden $(x + 2)^2 = 4$ bulunur, yani $x = 0$ ya da $x = -4$.

## Resimden denkleme

Tepe noktasını ve bir noktayı daha biliyorsak parabolü biliriz.

::: example ex:par-from-vertex
Bir parabolün tepe noktası $(3, -2)$ ve parabol $(5, 6)$ noktasından geçiyor. Denklemini bulun.

@prop:par-vertex-form gereği bir $a$ için $y = a(x - 3)^2 - 2$ olur. $(5, 6)$ noktası $6 = a \cdot 4 - 2$ verir, yani $a = 2$. Denklem $y = 2(x - 3)^2 - 2$ ya da açılmış hâliyle $y = 2x^2 - 12x + 16$ olur.
:::

::: example ex:par-arch
Bir köprünün kemeri parabol biçimindedir. Su seviyesinde 20 m genişliğinde ve ortasında 5 m yüksekliğindedir. Bir ucundan 4 m uzaklıkta yüksekliği kaçtır?

Orijini su çizgisinin ortasına koyun. Tepe noktası $(0, 5)$'tir ve kemer suyla $(-10, 0)$ ve $(10, 0)$ noktalarında buluşur. Böylece $y = a x^2 + 5$ olur ve $0 = 100a + 5$ denkleminden $a = -\frac{1}{20}$ bulunur. Uçtan 4 m uzaklıkta $x = 6$ olur: $y = -\frac{36}{20} + 5 = 3.2$. Kemer orada 3.2 m yüksekliğindedir.
:::

Orijini seçmek işi kısalttı. Orijin bir uçta olsaydı tepe noktası $(10, 5)$ olurdu ve $y = -\frac{1}{20}(x - 10)^2 + 5$ denklemi $x = 4$ için aynı 3.2 yüksekliğini verirdi.

::: check chk:par-shifts
1. Tepe noktasını, ekseni ve açılma yönünü yazın: (a) $y = (x - 5)^2 + 1$ (b) $y = -3(x + 1)^2$ (c) $y = 4 - x^2$.
2. $y = x^2$ grafiği 2 birim sola ve 3 birim aşağı öteleniyor. Yeni grafiğin denklemini yazın.
3. Bir parabolün tepe noktası $(-1, 4)$ ve parabol $(1, 0)$ noktasından geçiyor. Denklemini bulun.
4. $y = (x - 2)^2 - 9$ fonksiyonunun $x$-kesenlerini bulun.
:::
