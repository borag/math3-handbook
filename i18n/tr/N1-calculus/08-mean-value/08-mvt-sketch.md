---
title: Grafik çizimi
source: content/N1-calculus/08-mean-value/08-mvt-sketch.md
source_hash: "cf634bb6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün sonuçları, bir grafiğin biçimini $f'$ ile $f''$ türevlerinin işaretlerinden verir. $f' > 0$ olan yerde fonksiyon artar, $f' < 0$ olan yerde azalır (@prop:derivative-sign-monotone). $f'' > 0$ olan yerde fonksiyon dışbükeydir, $f'' < 0$ olan yerde içbükeydir (@prop:convex-second-derivative). Birkaç hesaplanmış değer de grafiği kâğıt üzerinde sabitler.

::: definition def:mvt-inflection-point (Büküm noktası)
$f$, $c$ noktasını içeren açık bir aralıkta türevlenebilir olsun. Öyle bir $\delta > 0$ varsa ki $f$, $(c - \delta, c]$ üzerinde dışbükey ve $[c, c + \delta)$ üzerinde içbükey ya da birincisinde içbükey ve ikincisinde dışbükey ise $c$ noktasına $f$ fonksiyonunun **büküm noktası** (inflection point) denir.
:::

::: lean def:mvt-inflection-point
:::

Bir büküm noktasında grafik, teğet doğrusunu keser. $f''$ sürekliyse ve $c$ noktasında işaret değiştiriyorsa, @thm:intermediate-value gereğince $c$ bir büküm noktasıdır ve $f''(c) = 0$ olur. Ama $f''(c) = 0$ koşulu yeterli değildir: $x^4$ için $f''(0) = 0$ olur ve fonksiyon bütün $\mathbb{R}$ üzerinde dışbükeydir.

$f$ fonksiyonunun grafiğini çizmek için şu adımları izleyin.

1. Tanım kümesini bulun ve $f$ fonksiyonunun çift ya da tek olup olmadığını kontrol edin.
2. $f$ fonksiyonunun köklerini ve işaretini bulun.
3. $f'$ ifadesini hesaplayın, köklerini ve işaretini bulun, $f$ fonksiyonunun nerede arttığını ve azaldığını ve yerel ekstremumlarını okuyun.
4. $f''$ ifadesini hesaplayın, işaretini bulun, $f$ fonksiyonunun nerede dışbükey ya da içbükey olduğunu ve büküm noktalarını okuyun.
5. $f$ fonksiyonunun tanım kümesinin uçlarındaki ve tanımlı olmadığı noktalardaki limitlerini bulun.
6. Bulunan noktaları işaretleyin ve doğru yönde ve doğru eğrilikte bir eğriyle birleştirin.

::: example ex:mvt-sketch-cubic (Üçüncü dereceden $x^3 - 3x$ fonksiyonu)
$\mathbb{R}$ üzerinde $f(x) = x^3 - 3x$ olsun. $f(-x) = -f(x)$ olduğundan $f$ tek fonksiyondur ve kökleri $0$ ile $\pm\sqrt3$'tür. Sonra $f'(x) = 3x^2 - 3 = 3(x - 1)(x + 1)$ ve $f''(x) = 6x$ olur. Tablo işaretleri toplar.

| $x$ | $(-\infty, -1)$ | $-1$ | $(-1, 0)$ | $0$ | $(0, 1)$ | $1$ | $(1, \infty)$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $f'$ | $+$ | $0$ | $-$ | $-3$ | $-$ | $0$ | $+$ |
| $f''$ | $-$ | $-6$ | $-$ | $0$ | $+$ | $6$ | $+$ |
| $f$ | artar, içbükey | maks $2$ | azalır, içbükey | büküm | azalır, dışbükey | min $-2$ | artar, dışbükey |

Demek ki $f$ fonksiyonunun yerel maksimumu $f(-1) = 2$, yerel minimumu $f(1) = -2$ ve 0 noktasında bir büküm noktası vardır. Bu noktada $y = -3x$ teğet doğrusu grafiği keser. $x \to \infty$ iken $f(x) = x^3(1 - 3/x^2) \to \infty$ ve $x \to -\infty$ iken $f(x) \to -\infty$ olur. Bu yüzden iki yerel ekstremumun hiçbiri global değildir. @fig:mvt-curve-sketch sonucu gösteriyor.
:::

::: figure fig:mvt-curve-sketch {fig=n1-curve-sketch width=0.8}
$f(x) = x^3 - 3x$ fonksiyonunun grafiği ve @ex:mvt-sketch-cubic içindeki özellikler: $0$ ile $\pm\sqrt3$ kökleri, $(-1, 2)$ noktasındaki yerel maksimum, $(1, -2)$ noktasındaki yerel minimum ve orijindeki büküm noktası. Orijindeki $y = -3x$ teğet doğrusu kesik çizgiyle çizilmiştir. Grafik 0'ın solunda içbükey, sağında dışbükeydir. Dışbükey kısım renkli çizilmiştir.
:::

::: example ex:mvt-sketch-rational (Bir rasyonel fonksiyon)
$\mathbb{R}$ üzerinde $f(x) = x/(1 + x^2)$ olsun. $f$ tek fonksiyondur, 0'dan başka kökü yoktur ve $x > 0$ için $f(x) > 0$ olur. Bölüm kuralı şunu verir:
$$ f'(x) = \frac{1 - x^2}{(1 + x^2)^2} , \qquad f''(x) = \frac{2x(x^2 - 3)}{(1 + x^2)^3} . $$
Demek ki $f$, $(-\infty, -1]$ üzerinde azalır, $[-1, 1]$ üzerinde artar ve $[1, \infty)$ üzerinde azalır. Yerel minimumu $f(-1) = -\tfrac12$, yerel maksimumu $f(1) = \tfrac12$'dir. $f''$ işareti $-\sqrt3$, $0$ ve $\sqrt3$ noktalarında değişir ve bunlar büküm noktalarıdır. $x \to \pm\infty$ iken $f(x) = (1/x)/(1/x^2 + 1) \to 0$ olur, dolayısıyla $x$ ekseni bir yatay asimptottur. Burada yerel ekstremumlar globaldir: $|x|/(1 + x^2) \le \tfrac12$ eşitsizliği $(|x| - 1)^2 \ge 0$ ile aynıdır.
:::

Bölüm 9 bir kritik noktada hızlı bir test ekler: $f'(c) = 0$ ve $f''(c) > 0$ ise $f$ fonksiyonunun $c$ noktasında yerel minimumu vardır. Bölüm 9 ayrıca, bir büküm noktasında grafik ile teğet doğrusu arasındaki temas mertebesini de açıklar.

::: check chk:mvt-sketch
1. $f(x) = x^4 - 4x^3$ için $f$ fonksiyonunun nerede arttığını ve azaldığını, nerede dışbükey ve içbükey olduğunu, yerel ekstremumlarını ve büküm noktalarını bulun.
2. $x^4 - 4x^3$ fonksiyonunun 0 kritik noktası bir yerel ekstremum mudur?
:::
