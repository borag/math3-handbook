---
title: "Runge-Lenz vektörü"
source: content/C8-classical-mechanics/01-newton-two-body/07-nwtn-runge-lenz.md
source_hash: "710d6def"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kepler probleminde yörüngenin en yakın noktası sabit kalır. Onu gösteren bir vektör, hareketin yeni bir sabitidir ve yörüngeyi hiç integral almadan verir [@goldsteinpoolesafko2002, Bölüm 3].

## Vektör ve sabitliği

::: definition def:nwtn-runge-lenz (Runge-Lenz vektörü)
Kepler probleminin, açısal momentumu $\mathbf{M} = m\,\mathbf{x} \times \mathbf{x}'$ olan bir hareketi için şu vektöre **Runge-Lenz vektörü** (Runge-Lenz vector) denir:
$$ \mathbf{A} = \mathbf{x}' \times \mathbf{M} - k \frac{\mathbf{x}}{\lvert \mathbf{x} \rvert} . $$
Ona Laplace-Runge-Lenz vektörü, $k$'ye bölündüğünde de dış merkezlik vektörü denir.
:::

::: lean def:nwtn-runge-lenz
:::

::: theorem thm:nwtn-runge-lenz (Runge-Lenz vektörü sabittir)
Kepler probleminin her hareketi boyunca:

1. $\mathbf{A}$ vektörü sabittir;
2. $\mathbf{A} \cdot \mathbf{M} = 0$'dır, dolayısıyla $\mathbf{M} \ne \mathbf{0}$ için $\mathbf{A}$ vektörü yörüngenin düzlemindedir.
:::

::: proof
Madde 1 @exr:nwtn-runge-lenz alıştırmasıdır. Madde 2 için, @prop:cross-orthogonal gereğince $(\mathbf{x}' \times \mathbf{M}) \cdot \mathbf{M} = 0$ ve aynı nedenle $\mathbf{x} \cdot \mathbf{M} = m\,\mathbf{x} \cdot (\mathbf{x} \times \mathbf{x}') = 0$'dır.
:::

::: lean thm:nwtn-runge-lenz
:::

::: corollary cor:nwtn-orbit-from-a (Runge-Lenz vektöründen yörünge)
$M > 0$ olsun, $p$ ve $e$ de @eq:nwtn-p-e içindeki gibi olsun. O zaman:

1. hareket boyunca $\mathbf{A} \cdot \mathbf{x} = M^2/m - k\lvert\mathbf{x}\rvert$'dir;
2. $\lvert \mathbf{A} \rvert = k e$'dir;
3. $e > 0$ ise $\mathbf{A}$, merkezden yörüngenin en yakın noktasına doğru yönelir ve $\theta$ açısı $\mathbf{A}$'dan ölçüldüğünde yörünge $r = p/(1 + e\cos\theta)$'dır.
:::

::: proof
1. @prop:triple-product gereğince $(\mathbf{x}' \times \mathbf{M}) \cdot \mathbf{x} = \mathbf{M} \cdot (\mathbf{x} \times \mathbf{x}') = \mathbf{M} \cdot \mathbf{M}/m$'dir. Ayrıca $\mathbf{x} \cdot \mathbf{x}/\lvert\mathbf{x}\rvert = \lvert\mathbf{x}\rvert$'dir.

2 ve 3. $\mathbf{A} = \mathbf{0}$ ise 1. madde $r = p$ çemberini verir ve @thm:nwtn-kepler-orbit gereğince $e = 0$'dır. $\mathbf{A} \ne \mathbf{0}$ ise $\theta$, yörünge düzleminde $\mathbf{A}$'dan $\mathbf{x}$'e olan açı olsun. Madde 1, $\lvert\mathbf{A}\rvert r\cos\theta = M^2/m - kr$ der, dolayısıyla
$$ r = \frac{p}{1 + (\lvert\mathbf{A}\rvert/k)\cos\theta} . $$
@thm:nwtn-kepler-orbit gereğince $r = p/(1 + e\cos(\theta - \theta_0))$ da geçerlidir. Demek ki bir açı aralığında $e\cos(\theta - \theta_0) = (\lvert\mathbf{A}\rvert/k)\cos\theta$'dır. Derecesi 1 olan ve bir aralıkta uyuşan iki trigonometrik polinom her yerde uyuşur, dolayısıyla $e = \lvert\mathbf{A}\rvert/k$'dir ve $e > 0$ olduğundan $\theta_0 = 0$'dır. O zaman $r$, $\theta = 0$'da, yani $\mathbf{A}$ yönünde en küçüktür.
:::

::: lean cor:nwtn-orbit-from-a
:::

Demek ki @eq:nwtn-p-e gereğince $\lvert\mathbf{A}\rvert^2 = k^2 + 2EM^2/m$'dir ve $E$, $\mathbf{M}$, $\mathbf{A}$ yedi sabiti bağımsız değildir.

::: example ex:nwtn-orbit-from-a (Örnek yörünge iki satırda)
Örnek yörünge için $\mathbf{x}_0' \times \mathbf{M} = (0, 1.2, 0) \times (0, 0, 1.2) = (1.44, 0, 0)$'dır, dolayısıyla $\mathbf{A} = (0.44, 0, 0)$'dır. O zaman @cor:nwtn-orbit-from-a sonucunun 1. maddesi $0.44\,r\cos\theta = 1.44 - r$, yani $r = 1.44/(1 + 0.44\cos\theta)$ der; en yakın nokta pozitif $x$ ekseni üzerindedir.
:::

@fig:nwtn-runge-lenz, $\mathbf{A}$'yı örnek yörünge üzerinde sekiz anda çiziyor.

::: figure fig:nwtn-runge-lenz {fig=c8-nwtn-runge-lenz width=0.8}
Örnek yörünge üzerinde Runge-Lenz vektörü, eşit aralıklı sekiz anda hareket eden noktadan başlatılarak çizilmiştir (vurgu renginde). Her zaman $(0.44, 0)$'dır ve en yakın noktaya doğru yönelir. Bir noktada $\mathbf{x}' \times \mathbf{M}$ ve $-\mathbf{x}/\lvert\mathbf{x}\rvert$ terimlerinin ikisi de gri çizilmiştir. Program, bir Runge-Kutta hesabı boyunca $\mathbf{A}$'nın $10^{-8}$ duyarlıkla sabit kaldığını kontrol eder.
:::

## Bir durumdan yörünge elemanları

Go paketi `kepler`, birim kütle başına alanı $-\mathrm{gm}\,\mathbf{x}/\lvert\mathbf{x}\rvert^3$ olarak yazar, dolayısıyla $k = \mathrm{gm} \cdot m$'dir.

::: algorithm alg:nwtn-orbit-elements (Bir durumdan yörünge elemanları)
1. girdi: $\mathrm{gm} > 0$ ve $m > 0$ sabitleri, $\mathbf{x} \times \mathbf{v} \ne \mathbf{0}$ olan bir $\mathbf{x}$ konumu ve bir $\mathbf{v}$ hız vektörü
2. $r = \lvert\mathbf{x}\rvert$, $k = \mathrm{gm} \cdot m$ ve $E = \frac12 m\lvert\mathbf{v}\rvert^2 - k/r$ olsun
3. $\mathbf{M} = m\,\mathbf{x} \times \mathbf{v}$ ve $\mathbf{A} = \mathbf{v} \times \mathbf{M} - k\,\mathbf{x}/r$ olsun
4. $p = \lvert\mathbf{M}\rvert^2/(mk)$, $e = \lvert\mathbf{A}\rvert/k$ ve $r_{\min} = p/(1 + e)$ olsun
5. $E < 0$ ise:
6. $\quad$ $a = -k/(2E)$, $T = 2\pi\sqrt{a^3/\mathrm{gm}}$ ve $r_{\max} = p/(1 - e)$ olsun
7. $E$, $\mathbf{M}$, $\mathbf{A}$, $p$, $e$, $r_{\min}$'i, $E < 0$ için ayrıca $a$, $T$ ve $r_{\max}$'ı döndürün
:::

Adımlar @thm:nwtn-kepler-orbit, @cor:nwtn-orbit-from-a ve @prop:nwtn-third-law sonuçlarını izler. Adım 4 $\lvert\mathbf{A}\rvert/k$'yi kullanır, çünkü $e = 0$ yakınında @eq:nwtn-p-e içindeki karekök basamak kaybeder. `OrbitElements`'in şu satırları 2-6. adımları yapar.

```go file=examples/C8/kepler/kepler.go region=elements
r := x.Norm()
var el Elements
el.E = m*v.Dot(v)/2 - gm*m/r
el.M = x.Cross(v).Scale(m)
el.A = v.Cross(el.M).Add(x.Scale(-gm * m / r))
el.P = el.M.Dot(el.M) / (gm * m * m)
el.Ecc = el.A.Norm() / (gm * m)
el.RMin = el.P / (1 + el.Ecc)
if el.E < 0 {
    el.Axis = -gm * m / (2 * el.E)
    el.Period = 2 * math.Pi * math.Sqrt(el.Axis*el.Axis*el.Axis/gm)
    el.RMax = el.P / (1 - el.Ecc)
}
```

Örnek yörüngede program $E = -0.28$, $e = 0.44$, $a = 1.785714$, $T = 14.993321$, $r_{\min} = 1$ ve $r_{\max} = 2.571429$ döndürür. Pakette, @exr:nwtn-compute alıştırmasının kullandığı, @alg:foe-rk4 ile verilen Runge-Kutta adımı da vardır.

## Bertrand teoremi

Genel bir merkezî alanda, sınırlı bir yörüngenin @sec:nwtn-central kısmındaki gibi $r_{\min} < r_{\max}$ iki dönüş noktası olsun. O zaman $r$ bunların arasında salınır ve açı bir salınımda bir $\Phi$ kadar büyür. Yörünge yalnızca $\Phi$, $2\pi$'nin rasyonel bir katı olduğunda kapanır. @fig:nwtn-rosette içindeki alanda, @exr:nwtn-rosette gereğince $\Phi = 2\pi\sqrt{72/67}$'dir; bu, $2\pi$'nin irrasyonel bir katıdır, dolayısıyla yörünge hiçbir zaman kapanmaz.

::: figure fig:nwtn-rosette {fig=c8-nwtn-rosette width=1.0}
(a) $U = -1/r - 0.05/r^2$ içinde bir birim kütlenin, $(1, 0)$'dan $(0, 1.2)$ hız vektörüyle başlayan yörüngesi, $70$ anına kadar. $r = 1$ ve $r = 67/33$ çemberleri arasında dolanır ve @exr:nwtn-rosette alıştırmasının gösterdiği gibi en yakın noktası her turda $0.230229$ kadar döner. (b) Aynı başlangıçtan çıkan ve bir periyot sonra kapanan örnek Kepler yörüngesi.
:::

İki alan, $\mathbf{M} \ne \mathbf{0}$ olan her sınırlı yörüngeyi kapatır: Kepler alanı ve bir yayın $U = ar^2$ alanı; ikincisinin yörüngeleri, merkezi orijinde olan elipslerdir. Bertrand başkasının olmadığını ispatladı [@bertrand1873].

::: theorem thm:nwtn-bertrand (Bertrand teoremi) {lean="none: the book states the theorem without a proof, and Mathlib does not have it"}
$U$, $r > 0$ üzerinde pürüzsüz bir fonksiyon olsun ve $U$ potansiyel enerjili merkezî alanın, $\mathbf{M} \ne \mathbf{0}$ olan sınırlı yörüngeleri bulunsun. Bunların hepsi kapalıysa, toplamsal bir sabit farkıyla, $a > 0$ ile $U = ar^2$ ya da $k > 0$ ile $U = -k/r$'dir.
:::

Burada ispatsız ifade edilen bu teoreme **Bertrand teoremi** (Bertrand's theorem) denir. @exr:nwtn-bertrand, [@arnold1989, §8]'in ipuçlarını izler.

::: pitfall pit:nwtn-a-other-fields (Vektör 1/r'ye özgüdür)
$\mathbf{A}$ vektörü yalnızca $-k/r$ potansiyeli için sabittir. @fig:nwtn-rosette içindeki alanda en yakın noktayla birlikte, her turda $0.230229$ kadar döner.
:::

::: check chk:nwtn-runge-lenz
1. $k = 1$ ile, $(1, 0, 0)$'da hız vektörü $(0, 1, 0)$ olan bir birim kütle için $\mathbf{A}$'yı hesaplayın. Yörünge nedir?
2. $m = k = 1$ ile, $(1, 0, 0)$ başlangıcı ve $(0, 1.6, 0)$ hız vektörü için $\mathbf{A}$'yı hesaplayın ve $e$'yi okuyun.
3. $m = 1$ ile $U = r^2$ alanı için $\mathbf{x}' \times \mathbf{M} - k\mathbf{x}/\lvert\mathbf{x}\rvert$ bir $k$ için sabit midir?
:::
