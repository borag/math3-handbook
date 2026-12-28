---
title: Değişmez integraller
source: content/N10-dynamical-systems/11-ergodic-basics/02-erg-invariant-integrals.md
source_hash: "06202fba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:erg-two-integrals içinde $0.45$ noktasının yörüngesi her $\varphi$ için $A_n \varphi(0.45) \to \varphi(0)$ verir, $0.55$ noktasının yörüngesi ise $\varphi(1)$ verir. Her limit, bir fonksiyonu bir sayıya çeviren bir kuraldır. Bu kural doğrusaldır, $\ge 0$ olan fonksiyonlarda $\ge 0$ değerini alır, $1$ sabit fonksiyonunda $1$ verir ve @eq:erg-shift gereğince $\varphi$ yerine $\varphi \circ f$ yazılınca değişmez. Önemli olan bu dört özelliktir.

::: definition def:erg-invariant-integral (Değişmez integral)
$f$ dönüşümünün **değişmez integral**i (invariant integral), şu koşulları sağlayan doğrusal bir $J \colon C(X) \to \mathbb{R}$ dönüşümüdür:

1. $\varphi \ge 0$ olduğunda $J(\varphi) \ge 0$ ve $J(1) = 1$;
2. Her $\varphi \in C(X)$ için $J(\varphi \circ f) = J(\varphi)$.
:::

$\|\varphi\| \pm \varphi \ge 0$ olduğundan birinci koşul $|J(\varphi)| \le \|\varphi\|$ verir, yani $J$ süreklidir. Model Riemann integralidir: çember üzerinde $J(\varphi) = \int_0^1 \varphi(x) \, dx$, her dönme altında değişmezdir, çünkü periyodik bir fonksiyonun kaydırılması integralini değiştirmez. Bağlantı kısmı bu adı açıklar. Burada $C(X)$ üzerindeki fonksiyonellerle kalıyoruz.

::: proposition prop:erg-periodic-integral (Periyodik yörüngenin integrali)
$x$, periyodu $p$ olan bir periyodik nokta olsun. O zaman
$$ J_x(\varphi) = \frac1p \sum_{k=0}^{p-1} \varphi\bigl(f^k(x)\bigr) $$
$f$'nin bir değişmez integralidir ve her $\varphi \in C(X)$ için $A_n \varphi(x) \to J_x(\varphi)$ olur. $t_j \ge 0$ ve $\sum_j t_j = 1$ olmak üzere, değişmez integrallerin her $\sum_j t_j J_j$ dışbükey bileşimi de yine bir değişmez integraldir.
:::

::: proof
$J_x$ doğrusaldır, pozitiftir ve $J_x(1) = 1$ olur. $\varphi$ yerine $\varphi \circ f$ yazmak, çevrimin her noktasını bir sonrakine kaydırır ve $f^p(x) = x$ olduğundan toplam aynı kalır. $0 \le r < p$ olmak üzere $n = qp + r$ için $n A_n \varphi(x)$ toplamı, $q p J_x(\varphi)$ ile her biri en çok $\|\varphi\|$ olan $r$ teriminin toplamıdır. Dolayısıyla $|A_n \varphi(x) - J_x(\varphi)| \le 2p \|\varphi\| / n$ olur. Son iddia, @def:erg-invariant-integral içindeki her koşulun dışbükey bileşimlerde korunmasından çıkar.
:::

Böylece @fig:erg-two-integrals içindeki $S$ dönüşümünün, $t \in [0, 1]$ için $(1 - t) \varphi(0) + t \varphi(1)$ biçiminde değişmez integralleri vardır ve ayrıca $\varphi(\frac12)$ de bir değişmez integraldir. İkiye katlama dönüşümünün her çevrim için bir değişmez integrali vardır, bir de $\int_0^1 \varphi \, dx$ integrali vardır. $[0, 1]$ aralığının her yarısında $u = 2x$ ya da $u = 2x - 1$ değişken değiştirmesi şunu verir:
$$ \int_0^1 \varphi(D x) \, dx = \frac12 \int_0^1 \varphi(u) \, du + \frac12 \int_0^1 \varphi(u) \, du = \int_0^1 \varphi(u) \, du . $$
Aynı bölme, iki kolunun eğimleri $\pm 2$ olan $T(y) = 1 - |2y - 1|$ çadır dönüşümü için de işler.

@fig:erg-histogram içindeki histogram bir tane daha önerir.

::: proposition prop:erg-logistic-density (Lojistik dönüşümün değişmez yoğunluğu)
Şu has olmayan integral
$$ J(\varphi) = \int_0^1 \frac{\varphi(x)}{\pi \sqrt{x(1 - x)}} \, dx $$
$L(x) = 4x(1 - x)$ dönüşümünün bir değişmez integralidir. $J(x) = \frac12$ ve $J(\cos 2\pi x) = -J_0(\pi) = 0.30424$ değerlerini verir.
:::

::: proof
$h(y) = \sin^2(\pi y/2)$ olsun. Bu, $[0, 1]$ aralığının artan bir birebir örten dönüşümüdür ve @prop:orb-tent-logistic gereğince $L \circ h = h \circ T$ olur. $x = h(y)$ için $dx = \pi \sin(\pi y/2) \cos(\pi y/2) \, dy = \pi \sqrt{x(1 - x)} \, dy$ bulunur. Böylece her $\psi \in C[0, 1]$ için şu eşitlik vardır:
$$ \int_0^1 \frac{\psi(x)}{\pi \sqrt{x(1 - x)}} \, dx = \int_0^1 \psi\bigl(h(y)\bigr) \, dy , $$ {#eq:erg-change}
Ayrıca has olmayan integral yakınsar. $\psi = 1$ ile $J(1) = 1$ elde ederiz, ayrıca $J$ doğrusal ve pozitiftir. $\psi = \varphi \circ L$ ile $J(\varphi \circ L) = \int_0^1 \varphi(h(T y)) \, dy$ bulunur. $\int_0^1 dy$ integralinin $T$ altında değişmezliği gereğince bu, $\int_0^1 \varphi(h(y)) \, dy = J(\varphi)$ eder. $J(x) = \frac12$ değeri, $\rho$ yoğunluğunun $x \mapsto 1 - x$ simetrisinden çıkar. Kosinüs için $2 h(y) = 1 - \cos \pi y$ olduğundan @eq:erg-change şunu verir: $\int_0^1 \cos(\pi - \pi \cos \pi y) \, dy = -\frac1\pi \int_0^\pi \cos(\pi \cos t) \, dt = -J_0(\pi)$.
:::

Bu kısımdaki her dönüşümün bir değişmez integrali vardır. Krylov ve Bogolyubov, ortalamaların limitlerini alarak her dönüşümün en az bir değişmez integrali olduğunu ispatladı.

::: theorem thm:erg-krylov-bogolyubov (Krylov ve Bogolyubov)
$x_1, x_2, \ldots$, $X$'in noktaları olsun ve $n_i \to \infty$ olsun. Öyle bir $i_1 < i_2 < \cdots$ alt dizisi vardır ki her $\varphi \in C(X)$ için $J(\varphi) = \lim_{j \to \infty} A_{n_{i_j}} \varphi(x_{i_j})$ mevcuttur. Böyle her limit, $f$'nin bir değişmez integralidir. Özel olarak, kompakt bir metrik uzayın her sürekli dönüşümünün bir değişmez integrali vardır.
:::

::: proof
@cor:sw-separable gereğince $C(X)$ uzayının yoğun bir $\varphi_1, \varphi_2, \ldots$ dizisi vardır. $A_{n_i} \varphi_1(x_i)$ sayıları $[-\|\varphi_1\|, \|\varphi_1\|]$ aralığındadır, dolayısıyla bunların yakınsayan bir alt dizisi vardır. Bundan, $\varphi_2$ ortalamalarının yakınsadığı bir alt dizi daha seçin ve böyle sürdürün. Köşegen dizi, yani $j$-inci alt dizinin $j$-inci terimi, sonunda bu alt dizilerin her birinin bir alt dizisidir. Bu dizi boyunca her $\varphi_m$ fonksiyonunun ortalamaları yakınsar.

Köşegen dizi boyunca ortalamaları $a_j(\varphi)$ ile gösterelim. $\varphi \in C(X)$ ve $\varepsilon > 0$ alın ve $\|\varphi - \varphi_m\| < \varepsilon$ olacak biçimde $m$ seçin. O zaman tüm $j$ için $|a_j(\varphi) - a_j(\varphi_m)| < \varepsilon$ olur ve $a_j(\varphi_m)$ yakınsar. Böylece $a_j(\varphi)$ dizisinin üst ve alt limitleri en çok $2\varepsilon$ kadar farklıdır. Bu her $\varepsilon$ için geçerlidir, dolayısıyla $J(\varphi) = \lim a_j(\varphi)$ mevcuttur.

Her $a_j$ doğrusal ve pozitiftir ve $a_j(1) = 1$ olur, bu yüzden bu özellikler $J$ için de geçerlidir. @eq:erg-shift gereğince $|a_j(\varphi \circ f) - a_j(\varphi)| \le 2\|\varphi\|/n_{i_j}$ olur ve bu $0$'a yakınsar. Böylece $J(\varphi \circ f) = J(\varphi)$ elde edilir. Son iddia için herhangi bir $x$ alın ve $x_i = x$, $n_i = i$ seçin.
:::

İspat, $J$'yi hesaplamanın bir yolunu vermez ve farklı başlangıçlar, $S$ örneğinde olduğu gibi farklı limitler verebilir. İspat ayrıca şunu da gösterir: her $\varphi$ için var olan bir zaman ortalaması bir değişmez integraldir. Bir sonraki kısım, ne zaman yalnızca bir tane olduğunu sorar.

::: check chk:erg-invariant-integrals
1. $[0, 1]$ aralığının $x \mapsto x^2$ dönüşümünün bütün değişmez integrallerini bulun.
2. @thm:erg-krylov-bogolyubov ispatı neden bütün $C(X)$ uzayını bir anda değil de sayılabilir yoğun bir küme kullanır?
3. $\varphi \mapsto \varphi(\frac12)$ çadır dönüşümünün bir değişmez integrali midir? $L$'nin midir?
:::
