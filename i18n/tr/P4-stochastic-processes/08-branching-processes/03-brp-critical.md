---
title: "Kritik bir soy ne kadar hızlı tükenir"
source: content/P4-stochastic-processes/08-branching-processes/03-brp-critical.md
source_hash: "e3b021b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kritik bir soy hemen hemen kesin olarak tükenir, ama ortalama büyüklüğü 1 kalır. Dolayısıyla $n$ anında hayatta olan az sayıdaki soy büyük olmalıdır. Bu kısım ne kadar az ve ne kadar büyük olduklarını bulur.

::: example ex:brp-geometric (Geometrik yavrular)
$k \ge 0$ için $p_k = 2^{-k-1}$ olsun: hilesiz bir madenî paranın ilk yazısından önceki turaları sayın. O zaman $f(s) = \frac{1}{2 - s}$, $m = 1$ ve $\sigma^2 = 2$'dir. Tümevarım yinelemeleri verir:
$$ f_n(s) = \frac{n - (n - 1) s}{n + 1 - n s} , \qquad \mathbb{P}(Z_n > 0) = 1 - f_n(0) = \frac{1}{n + 1} . $$
$\mathbb{E}[Z_n] = 1$ olduğundan $n$ anında hayatta olan bir soyun ortalama büyüklüğü $n + 1$'dir.
:::

$1/(1 - f_n(0)) = n + 1$'e baktığımızda örnek basitleşir. Her adımda 1 artar. Genel bir kritik dağılım için $1/(1 - f_n(s))$ her adımda yaklaşık $\sigma^2/2$ artar.

::: lemma lem:brp-iterates (Kritik bir dağılımın yinelemeleri) {lean="none: the proof needs a Taylor estimate of the iterates of the generating function near 1, a long estimate that is not in Lean yet"}
$m = 1$ ve $0 < \sigma^2 < \infty$ olsun. O zaman $s \in [0, 1)$'e göre düzgün olarak
$$ \frac1n \Big( \frac{1}{1 - f_n(s)} - \frac{1}{1 - s} \Big) \to \frac{\sigma^2}{2} \qquad (n \to \infty) . $$
:::

::: proof
*Tek adım.* $s < 1$ için şunu koyun:
$$ g(s) = \frac{1}{1 - f(s)} - \frac{1}{1 - s} = \frac{f(s) - s}{(1 - s)(1 - f(s))} . $$
$s \uparrow 1$ iken, monoton yakınsaklık gereğince, $f'(s) \uparrow \mathbb{E}[\xi] = 1$ ve $f''(s) \uparrow \mathbb{E}[\xi(\xi - 1)] = \sigma^2$'dir. $s > 1$ için $f(s) = s + \frac{\sigma^2}{2} (1 - s)^2$ koyun. O zaman $f$'nin $(0, \infty)$ üzerinde iki sürekli türevi vardır ve 1 noktasında Taylor teoremi (@thm:taylor-lagrange), $0 < s < 1$ için, $s < \theta < 1$ olmak üzere $f(s) = s + \frac12 f''(\theta) (1 - s)^2$ verir. O zaman
$$ g(s) = \tfrac12 f''(\theta) \, \frac{1 - s}{1 - f(s)} \to \tfrac12 \sigma^2 \qquad (s \uparrow 1) , $$
çünkü $\frac{1 - f(s)}{1 - s} \to f'(1) = 1$'dir. $g$ fonksiyonu $[0, 1)$ üzerinde süreklidir ve 1'de sonlu bir limiti vardır, dolayısıyla sınırlıdır.

*Çok adım.* $g(f_j(s)) = \frac{1}{1 - f_{j+1}(s)} - \frac{1}{1 - f_j(s)}$'nin $j = 0, \ldots, n - 1$ üzerinden toplamı teleskopik olarak sadeleşir:
$$ \frac{1}{1 - f_n(s)} - \frac{1}{1 - s} = \sum_{j=0}^{n-1} g(f_j(s)) . $$
$\varepsilon > 0$ olsun. $f_j(s) \ge f_j(0) \to q = 1$ olduğundan, bütün $j \ge J$ ve bütün $s \in [0, 1)$ için $\lvert g(f_j(s)) - \frac{\sigma^2}{2} \rvert < \varepsilon$ olan bir $J$ vardır. Dolayısıyla $n$ terimin ortalaması $\frac{\sigma^2}{2}$'den en çok $\varepsilon + \frac{J}{n} \sup \lvert g - \frac{\sigma^2}{2} \rvert$ kadar farklıdır ve bu, bütün büyük $n$'ler ve bütün $s$'ler için $2 \varepsilon$'nun altındadır.
:::

$s = 0$ için lemma Kolmogorov'un bir teoremidir.

::: theorem thm:brp-kolmogorov-critical (Kritik bir soyun hayatta kalması) {lean="none: the proof rests on the estimate for the iterates of a critical law, which is not in Lean yet"}
$m = 1$ ve $0 < \sigma^2 < \infty$ olsun. O zaman
$$ n \, \mathbb{P}(Z_n > 0) \to \frac{2}{\sigma^2} , \qquad \text{dolayısıyla} \qquad \frac1n \, \mathbb{E}[Z_n \mid Z_n > 0] \to \frac{\sigma^2}{2} . $$
:::

::: proof
$s = 0$ ile @lem:brp-iterates gereğince $\frac{1}{n \, \mathbb{P}(Z_n > 0)} = \frac{1}{n (1 - f_n(0))} \to \frac{\sigma^2}{2}$'dir. İkinci limit için $1 = \mathbb{E}[Z_n] = \mathbb{E}[Z_n \mid Z_n > 0] \, \mathbb{P}(Z_n > 0)$'dır.
:::

İspatın kullandığı, sonlu bir varyansla birlikte $m = 1$ koşuludur ve üçüncü bir moment gerekmez. @fig:brp-critical iki dağılım gösterir. $\sigma^2 = 1$ olan $p_0 = p_2 = \frac12$ için $n \, \mathbb{P}(Z_n > 0)$ çarpımı, 2'ye giderken, $n = 100$'de $1.879$, $n = 1000$'de $1.983$'tür.

::: figure fig:brp-critical {fig=p4-brp-critical width=1.0 panels=2}
(a) İki kritik dağılım için $n \, \mathbb{P}(Z_n > 0)$ çarpımı. $2/\sigma^2$'ye yakınsar; bu, geometrik dağılım için 1, $p_0 = p_2 = \frac12$ dağılımı için 2'dir. (b) Simüle edilmiş 20 000 soyda $p_0 = p_2 = \frac12$ dağılımı: $n = 100$'de hayatta olan soyların $Z_{100}/50$ değerleri, $e^{-x}$ yoğunluğuyla. 5 ile 7 arasındaki altı değer resmin dışında kalır.
:::

\(b) panelinde, simüle edilmiş 20 000 soyun $407$'si $n = 100$'de hayattadır. Kesin $0.01879$ olasılığı, $19$ standart sapmayla, $376$ öngörür. Ortalama büyüklükleri $58.7$'dir ve kesin ortalama $1/0.01879 = 53.2$'dir. Demek ki $n = 100$'deki bütün nüfus kurucuların yaklaşık yüzde ikisinden gelir.

Lemma yalnızca $s = 0$ için değil, bütün $s$'ler için geçerlidir, dolayısıyla ortalamadan fazlasını verir. Büyüklüğün limit dağılımını verir.

::: proposition prop:brp-yaglom (Yaglom dağılımı) {lean="none: the proof rests on the estimate for the iterates of a critical law, which is not in Lean yet"}
$m = 1$ ve $0 < \sigma^2 < \infty$ olsun. O zaman her $x \ge 0$ için
$$ \mathbb{P}\Big( \frac{Z_n}{n} > x \;\Big|\; Z_n > 0 \Big) \to e^{-2x/\sigma^2} : $$
$n$ anına kadar hayatta kalma verildiğinde, ölçeklenmiş $Z_n/n$ büyüklüğünün limitte dağılımı, ortalaması $\frac{\sigma^2}{2}$ olan üstel dağılımdır.
:::

::: proof
$a = \frac{\sigma^2}{2}$ ve $u > 0$ olsun ve $s_n = e^{-u/n}$ koyun. O zaman $n (1 - s_n) \to u$'dur ve lemma, $s$'ye göre düzgünlüğüyle, $\frac{1}{n (1 - f_n(s_n))} \to \frac1u + a$ verir. Dolayısıyla
$$ \mathbb{E}\big[ e^{-u Z_n/n} \,\big|\, Z_n > 0 \big] = \frac{f_n(s_n) - f_n(0)}{1 - f_n(0)} = 1 - \frac{1 - f_n(s_n)}{1 - f_n(0)} \to 1 - \frac{a}{1/u + a} = \frac{1}{1 + a u} . $$
Bu, ortalaması $a$ olan üstel bir $Y$ değişkeni için $\mathbb{E}[e^{-uY}]$'dir.

Bu ortalamalardan olasılıklara geçmek kalır. $Y_n$'nin dağılımı, $Z_n > 0$ verildiğinde $Z_n/n$'nin dağılımı olsun. $k = 0, 1, 2, \ldots$ olmak üzere $h(y) = y^k$ için, dolayısıyla her $h$ polinomu için, $\mathbb{E}[h(e^{-Y_n})] \to \mathbb{E}[h(e^{-Y})]$ olduğunu biliyoruz. $[0, 1]$ üzerinde her sürekli $h$, polinomların düzgün bir limitidir (@thm:sw-weierstrass), dolayısıyla yakınsama onun için de geçerlidir. $x > 0$ ve $0 < \delta < x$ için, değerleri $[0, 1]$'de olan, $[0, e^{-x}]$ üzerinde 1 ve $[e^{-(x - \delta)}, 1]$ üzerinde $0$ olan sürekli bir $h$ alın. O zaman
$$ \limsup_n \mathbb{P}(Y_n > x) \le \lim_n \mathbb{E}[h(e^{-Y_n})] = \mathbb{E}[h(e^{-Y})] \le \mathbb{P}(Y \ge x - \delta) . $$
Aynı şekilde $\liminf_n \mathbb{P}(Y_n > x) \ge \mathbb{P}(Y > x + \delta)$'dır. $\delta \to 0$ alın: $Y$'nin dağılımının atomu yoktur. $x = 0$ için iki taraf da 1'dir.
:::

Varyans sonsuzsa soylar daha hızlı tükenir: $n \, \mathbb{P}(Z_n > 0) \to 0$ (@exr:brp-infinite-variance).

::: check chk:brp-critical
1. Kritik bir dağılımın $\sigma^2 = 0.5$ varyansı vardır. Bir soyun 200 kuşak sonra hayatta olması yaklaşık ne kadar olasıdır ve o zaman ortalama ne kadar büyüktür?
2. Geometrik dağılım için, $Z_n > 0$ verildiğinde $Z_n$'nin kesin dağılımı nedir?
3. Soy kritiktir ve tek bir birey yerine $n$ bireyle başlar. $n$ anında hayatta olma olasılığının limiti nedir?
:::
