---
title: Küre Gauss gibi görünür
source: content/P8-high-dimensional-probability/02-random-vectors/06-rvd-maxwell.md
source_hash: "a9386b61"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yarıçapı $\sqrt n$ olan kürenin rastgele bir noktasının ilk $k$ koordinatını alın. Önceki kısma göre bunların kuyrukları alt Gauss'tur. Üstelik bütün dağılımları Gauss dağılımına yakındır: @lem:rvd-direction gereğince $\sqrt n \, \theta$'nın koordinatları, $g$'nin koordinatlarının $\sqrt n / \lvert g \rvert$ ile çarpımıdır ve bu çarpan $1$'e yakındır. Ne kadar yakın olduğunu söylemek için yoğunluğu hesaplarız.

::: proposition prop:rvd-coordinates (Birkaç koordinatın dağılımı) {lean="none: the marginals of the surface measure are not in Mathlib"}
$1 \le k < n$ olsun ve $\theta$, $S^{n-1}$ üzerinde düzgün dağılsın. $(\theta_1, \ldots, \theta_k)$ vektörünün yoğunluğu şudur:
$$ \frac{\Gamma(\frac n2)}{\pi^{k/2} \, \Gamma(\frac{n-k}{2})} \, \big( 1 - \lvert y \rvert^2 \big)^{(n-k)/2 - 1} \qquad (y \in \mathbb{R}^k , \ \lvert y \rvert < 1) , $$ {#eq:rvd-coordinates}
ve $\lvert y \rvert \ge 1$ için yoğunluk $0$'dır. $n \ge 2$ için $\sqrt n \, \theta$'nın bir koordinatının yoğunluğu şudur:
$$ c_n \Big( 1 - \frac{x^2}{n} \Big)^{(n-3)/2} \quad (\lvert x \rvert < \sqrt n) , \qquad c_n = \frac{\Gamma(\frac n2)}{\sqrt{\pi n} \; \Gamma(\frac{n-1}{2})} . $$ {#eq:rvd-one-coordinate}
:::

::: proof
$f \ge 0$, $\mathbb{R}^k$ üzerinde bir Borel fonksiyonu olsun. $f(x' / \lvert x \rvert) \, e^{-\lvert x \rvert^2}$ fonksiyonunun $x = (x', x'') \in \mathbb{R}^k \times \mathbb{R}^{n-k}$ üzerindeki $I$ integralini iki yolla hesaplarız. $\mathbb{R}^n$'deki kutupsal koordinatlar (@thm:cvar-polar) $I = \sigma(S^{n-1}) \; \mathbb{E} f(\theta_1, \ldots, \theta_k) \; J$ verir; burada $J = \int_0^\infty e^{-\rho^2} \rho^{n-1} \, d\rho$. İkinci yol için Tonelli teoremini (@thm:fub-tonelli) ve $r = \lvert x'' \rvert$ olmak üzere yalnızca $x''$ değişkeninde kutupsal koordinatları kullanın:
$$ I = \sigma(S^{n-k-1}) \int_0^\infty \int_{\mathbb{R}^k} f\Big( \frac{x'}{\sqrt{\lvert x' \rvert^2 + r^2}} \Big) e^{-\lvert x' \rvert^2 - r^2} \, dx' \; r^{n-k-1} \, dr . $$
$r$'yi sabit tutalım ve $\lvert y \rvert < 1$ olmak üzere $x' = r y / \sqrt{1 - \lvert y \rvert^2}$ koyalım. O zaman $\lvert x' \rvert^2 + r^2 = r^2 / (1 - \lvert y \rvert^2)$ olur ve $f$'nin argümanı $y$'dir. Bu dönüşüm $y$ yönünde $r (1 - \lvert y \rvert^2)^{-3/2}$ çarpanıyla, buna ortogonal olan $k - 1$ yönde ise $r (1 - \lvert y \rvert^2)^{-1/2}$ çarpanıyla uzatır. Bu yüzden Jacobi determinantı $r^k (1 - \lvert y \rvert^2)^{-(k+2)/2}$ olur ve @thm:cvar-change-of-variables gereğince şunu buluruz:
$$ I = \sigma(S^{n-k-1}) \int_{\lvert y \rvert < 1} f(y) \, (1 - \lvert y \rvert^2)^{-(k+2)/2} \int_0^\infty e^{-r^2/(1 - \lvert y \rvert^2)} \, r^{n-1} \, dr \, dy . $$
İçteki integral, $r = \rho \sqrt{1 - \lvert y \rvert^2}$ ile $(1 - \lvert y \rvert^2)^{n/2} J$ olur. İki sonucu karşılaştırın. Yoğunluk, $(1 - \lvert y \rvert^2)^{(n - k - 2)/2}$ ile $\sigma(S^{n-k-1}) / \sigma(S^{n-1})$ oranının çarpımıdır ve bu oranı @prop:cvar-sphere-area verir. İkinci formül için $k = 1$ ve $y = x / \sqrt n$ alın.
:::

$\frac{n-3}{2}$ üssü $n = 3$ için $0$'dır. Demek ki bildiğimiz küre üzerinde bir koordinat düzgün dağılımlıdır. Bu, Arşimet'in kuşak alanları üzerine teoremidir (@exr:rvd-archimedes). Daha büyük $n$ için yoğunluk, @fig:rvd-sphere-density ile gösterildiği gibi çan eğrisine yaklaşır.

::: figure fig:rvd-sphere-density {fig=p8-rvd-sphere-density width=0.9}
$\sqrt n \, \theta$'nın bir koordinatının $n = 3$, $5$ ve $20$ için yoğunluğu ve $N(0, 1)$ dağılımının yoğunluğu (kesikli çizgi). $n = 3$ için koordinat $[-\sqrt3, \sqrt3]$ üzerinde düzgün dağılımlıdır.
:::

$x$ sabit tutulduğunda $(1 - \frac{x^2}{n})^{(n-3)/2} \to e^{-x^2/2}$ olur. Bunu dağılımlar üzerine bir önermeye dönüştüren sonuç, **Poincaré-Maxwell-Borel teoremi**dir (Poincaré-Maxwell-Borel theorem).

::: theorem thm:rvd-maxwell (Poincaré-Maxwell-Borel teoremi) {lean="none: the surface measure in the limit is not in Mathlib"}
$k \ge 1$ sabit olsun ve $n > k$ için $\theta^{(n)}$, $S^{n-1}$ üzerinde düzgün dağılsın. $f_n$, $\sqrt n \, \theta^{(n)}$ vektörünün ilk $k$ koordinatının yoğunluğu olsun ve $\varphi_k(x) = (2\pi)^{-k/2} e^{-\lvert x \rvert^2/2}$ olsun. O zaman şu geçerlidir:
$$ \int_{\mathbb{R}^k} \lvert f_n(x) - \varphi_k(x) \rvert \, dx \longrightarrow 0 \qquad (n \to \infty) . $$ {#eq:rvd-maxwell}
Özel olarak, $\sqrt n \, \theta^{(n)}$ vektörünün ilk $k$ koordinatı $\mathbb{R}^k$'deki bir standart Gauss vektörüne dağılımda yakınsar.
:::

::: proof
@prop:rvd-coordinates gereğince $f_n = a_n h_n$ olur; burada $a_n$ bir sabittir, $\lvert x \rvert < \sqrt n$ için $h_n(x) = (1 - \lvert x \rvert^2/n)^{(n-k)/2 - 1}$, diğer durumlarda ise $h_n(x) = 0$'dır. $n \ge 2k + 4$ olsun. O zaman $\frac{n-k-2}{2}$ üssü en az $\frac n4$'tür ve $1 - u \le e^{-u}$ eşitsizliği $0 \le h_n(x) \le e^{-\lvert x \rvert^2/4}$ verir; bu, $n$ içermeyen integrallenebilir bir sınırdır. $x$ sabit tutulduğunda $\log h_n(x) = \frac{n-k-2}{2} \log(1 - \lvert x \rvert^2/n) \to -\lvert x \rvert^2/2$ olur. Bu yüzden @thm:mct-dominated gereğince $\int h_n \, dx \to \int e^{-\lvert x \rvert^2/2} \, dx = (2\pi)^{k/2}$ olur. $\int f_n \, dx = 1$ olduğundan bu, $a_n \to (2\pi)^{-k/2}$ demektir. Dolayısıyla her noktada $f_n \to \varphi_k$ olur. $a_n$ sayıları sınırlıdır, sınırları $a$ olsun. Bu yüzden $\lvert f_n - \varphi_k \rvert \le a e^{-\lvert x \rvert^2/4} + \varphi_k$ olur ve baskın yakınsaklık bir kez daha @eq:rvd-maxwell ifadesini verir. Böylece her sınırlı sürekli fonksiyonun beklenen değerleri yakınsar.
:::

::: remark rem:rvd-diaconis-freedman (Kaç koordinat)
Teoremde $k$ sabittir. Diaconis ve Freedman, @eq:rvd-maxwell içindeki integralin en çok şu kadar olduğunu ispatladı:
$$ \frac{2(k+3)}{n - k - 3} \qquad (1 \le k \le n - 4) $$ {#eq:rvd-diaconis-freedman}
[@diaconisfreedman1987]. Demek ki $k/n \to 0$ olduğu sürece $k$, $n$ ile birlikte büyüyebilir. $k/n$ mertebesinin doğru olduğunu da gösterirler. @exr:rvd-total-variation, $40 k/n$ sınırını gama fonksiyonları olmadan @eq:rvd-coordinates formülünden ispatlar.
:::

Rastgele bir yönün izdüşümü de nadiren $1/\sqrt n$'den çok daha küçüktür. $\log \Gamma$ fonksiyonu dışbükeydir, bu yüzden $\Gamma(\frac n2)^2 \le \Gamma(\frac{n-1}{2}) \, \Gamma(\frac{n+1}{2}) = \frac{n-1}{2} \, \Gamma(\frac{n-1}{2})^2$ olur. @eq:rvd-one-coordinate ile birlikte şunu buluruz:
$$ c_n \le \sqrt{\frac{n-1}{2 \pi n}} < \frac{1}{\sqrt{2\pi}} < 0.4 . $$ {#eq:rvd-density-bound}
$n \ge 3$ için $\langle \sqrt n \, \theta, x \rangle$ iç çarpımının yoğunluğu en çok $c_n$'dir, bu yüzden her $x$ birim vektörü için $\mathbb{P}(\lvert \langle \theta, x \rangle \rvert \le t / \sqrt n) \le 0.8 \, t$ olur. $t = \frac12$ için olasılık en çok $0.4$'tür. Bölüm 6'da bir matrisin en küçük tekil değeri için buna ihtiyaç vardır.

::: check chk:rvd-maxwell
1. $\theta$'nın ilk $n$ koordinatı için, yani $k = n$ durumunda, bir yoğunluk var mıdır? $k = n - 1$ için yoğunluk nerede büyüktür?
2. $n = 5$ için $\theta$'nın bir koordinatının yoğunluğunu yazın ve $\mathbb{P}(\lvert \theta_1 \rvert \le \frac12)$ olasılığını hesaplayın.
3. $S^{999}$ küresinin yüzeyi, merkezin karşıt taraflarında bulunan ve her biri merkeze $0.0316$ uzaklıkta olan iki paralel hiperdüzlemle kesiliyor. Yüzeyin yaklaşık olarak ne kadarı bunların arasındadır?
:::
