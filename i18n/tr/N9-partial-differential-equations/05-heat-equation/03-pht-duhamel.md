---
title: "Kaynaklar"
source: content/N9-partial-differential-equations/05-heat-equation/03-pht-duhamel.md
source_hash: "1015b30f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir kaynak birçok başlangıçtır

Şimdi cismin içinde $f(x, t)$ hızıyla ısı üretiliyor. Şunun çözümünü arıyoruz:
$$ u_t = \Delta u + f \ \text{ şunun için: } t > 0 , \qquad u(x, 0) = 0 . $$ {#eq:pht-source}
$s$'den $s + ds$'ye kadar olan kısa sürede kaynak, $y$ noktasında sıcaklığa $f(y, s) \, ds$ ekler. Bu miktar, $s$ anındaki bir başlangıçmış gibi yayılır. Bütün $y$ ve $s$ üzerinden toplarız:
$$ u(x, t) = \int_0^t \int_{\mathbb{R}^n} K_{t-s}(x - y) f(y, s) \, dy \, ds . $$ {#eq:pht-duhamel}

::: definition def:pht-duhamel (Duhamel ilkesi) {lean="none: an informal description of a method, not a definition to state"}
**Duhamel ilkesi** (Duhamel's principle), kaynağı $f$ ve başlangıcı $0$ olan doğrusal bir evrim denklemini ele alır. Çözümün, $s$ anında $f(\cdot, s)$ verileriyle başlayan kaynaksız çözümlerin $s$ üzerinden integrali olduğunu söyler.
:::

Adi diferansiyel denklemlerin doğrusal sistemleri için bu, sabitlerin değişimidir (@thm:lsys-variation-constants). @fig:pht-duhamel ilkeyi dört başlangıçla gösteriyor.

::: figure fig:pht-duhamel {fig=n9-pht-duhamel width=0.8}
$0 \le s \le 2$ için $f(x, s) = e^{-x^2}$ kaynağı ve $t = 2$'deki sıcaklık. Kaynağın yerine, $s = \frac14, \frac34, \frac54, \frac74$ anlarında $\frac12 e^{-x^2}$ verileriyle dört başlangıç konmuştur. İnce eğriler ilk bir, iki, üç ve dört başlangıcın toplamlarıdır. Kalın eğri, @eq:pht-duhamel ile verilen kesin sıcaklıktır. $x = 0$'da dört başlangıç $0.984$ verir ve kesin değer $1$'dir.
:::

::: example ex:pht-duhamel (İki kaynak)
$n = 1$ olsun. $f(x, t) = \cos x$ için $s$ anındaki $\cos x$ başlangıcı $e^{-(t - s)} \cos x$ olmuştur. Demek ki $u(x, t) = \int_0^t e^{-(t-s)} \, ds \, \cos x = (1 - e^{-t}) \cos x$'tir.

$f(x, t) = e^{-x^2}$ için @eq:pht-gaussian-solution, $r = t - s$ ile $u(0, t) = \int_0^t \frac{dr}{\sqrt{1 + 4r}} = \frac12 \big( \sqrt{1 + 4t} - 1 \big)$ verir. $t = 2$'de bu $1$'dir. $0$'daki sıcaklık $\sqrt t$ gibi, sınırsız olarak büyür.
:::

## İspat

$c > 0$ bir sabit olmak üzere $\int |\partial_t K_r(z)| \, dz = \frac{c}{r}$'dir ve $\frac1r$, $r = 0$ yakınında integrallenebilir değildir. Demek ki @eq:pht-duhamel integralinin integral altında iki kez türevini alamayız ve bir türevi $f$'ye taşırız. Çekirdeğin birinci türevleri $r = 0$'a kadar integrallenebilirdir:
$$ \int_{\mathbb{R}^n} |\partial_{z_i} K_r(z)| \, dz = \frac{1}{2r} \int_{\mathbb{R}^n} |z_i| K_r(z) \, dz = \frac{1}{\sqrt{\pi r}} . $$ {#eq:pht-kernel-gradient}
Gerçekten de öteki değişkenler üzerinden integral alındıktan sonra son integral $2 \int_0^\infty \frac{z}{\sqrt{4\pi r}} e^{-z^2/(4r)} \, dz = \frac{4r}{\sqrt{4\pi r}}$'dir.

::: theorem thm:pht-duhamel (Duhamel formülü) {lean="none: Mathlib has no Duhamel formula and no differentiation of the parameter integral of a heat convolution"}
$f$, $\mathbb{R}^n \times [0, \infty)$ üzerinde sürekli ve sınırlı olsun; $f_{x_1}, \dots, f_{x_n}$ kısmi türevleri de orada sürekli ve sınırlı olsun. $u$, $t > 0$ için @eq:pht-duhamel ile verilsin ve $u(x, 0) = 0$ olsun.

1. $u$, $\mathbb{R}^n \times [0, \infty)$ üzerinde süreklidir ve $|u(x, t)| \le t \sup |f|$'dir.
2. $u_t$, $u_{x_i}$ ve $u_{x_i x_j}$ türevleri vardır ve $\mathbb{R}^n \times (0, \infty)$ üzerinde süreklidir.
3. $\mathbb{R}^n \times (0, \infty)$ üzerinde $u_t = \Delta u + f$'dir.
:::

::: proof
$|f| \le F$ ve bütün $i$'ler için $|f_{x_i}| \le F_1$ olsun. Plan. Adım 1-3 $u$'yu sınırlar ve bir türev çekirdekte, bir türev $f$'de olacak biçimde $u$'nun $x$'e göre türevlerini ele alır. Adım 4 son kısa $\varepsilon$ süresini keser, $t$'ye göre türevi hesaplar ve $\varepsilon \to 0$ yapar.

Adım 1. $0 \le s < t$ için şunu alın:
$$ h(x, t, s) = \int_{\mathbb{R}^n} K_{t-s}(x - y) f(y, s) \, dy = \int_{\mathbb{R}^n} K_{t-s}(z) f(x - z, s) \, dz . $$ {#eq:pht-one-start}
Bu, $s$ anında $f(\cdot, s)$ verileriyle başlayan çözümdür. @thm:pht-cauchy teoreminin 4. maddesi gereğince $|h| \le F$'dir. Demek ki $u(x, t) = \int_0^t h(x, t, s) \, ds$, $|u| \le tF$ eşitsizliğini sağlar; bu, $u$'nun $t = 0$ olan noktalarda sürekli olduğunu da gösterir.

Adım 2. $h$'nin ikinci biçiminde integral altında türev alabiliriz, çünkü $|f_{x_i}| \le F_1$'dir ve $K_{t-s}$ integrallenebilirdir. Demek ki şu geçerlidir:
$$ h_{x_i}(x, t, s) = \int_{\mathbb{R}^n} K_{t-s}(x - y) f_{x_i}(y, s) \, dy , \qquad |h_{x_i}| \le F_1 . $$
Bu, $f_{x_i}(\cdot, s)$ sınırlı sürekli verileriyle, yine @thm:pht-cauchy teoremindeki biçimdedir. Dolayısıyla şu elde edilir:
$$ h_{x_i x_j}(x, t, s) = \int_{\mathbb{R}^n} \partial_{x_j} K_{t-s}(x - y) \, f_{x_i}(y, s) \, dy , \qquad |h_{x_i x_j}| \le \frac{F_1}{\sqrt{\pi(t - s)}} $$ {#eq:pht-second-derivative}
Bu, @eq:pht-kernel-gradient eşitliğinden çıkar. İki sınır da $0 < s < t$ üzerinde integrallenebilirdir ve $x$'e bağlı değildir. İki kez kullanılan @thm:mct-parameter-derivative gereğince $u_{x_i} = \int_0^t h_{x_i} \, ds$ ve $u_{x_i x_j} = \int_0^t h_{x_i x_j} \, ds$'dir.

Adım 3. $r = t - s$ ve $z = x - y$ alın. O zaman şu geçerlidir:
$$ u_{x_i x_j}(x, t) = \int_0^\infty \int_{\mathbb{R}^n} \mathbf{1}_{\{r < t\}} \, \partial_{z_j} K_r(z) \, f_{x_i}(x - z, t - r) \, dz \, dr . $$
$t \le T$ olsun. İntegrant $r < T$ için en çok $F_1 \, |\partial_{z_j} K_r(z)|$, $r \ge T$ için $0$'dır. Bu fonksiyon integrallenebilirdir, çünkü integrali $F_1 \int_0^T \frac{dr}{\sqrt{\pi r}} = 2F_1 \sqrt{T/\pi}$'dir. $r \ne t_0$ olan $(r, z)$ sabit tutulduğunda integrant, $(x_0, t_0)$'da $(x, t)$'ye göre süreklidir. Demek ki @thm:mct-parameter-continuity gereğince $u_{x_i x_j}$ süreklidir. $\partial_{z_j} K_r$ yerine $K_r$ ile aynı akıl yürütme $u$ ve $u_{x_i}$'nin sürekliliğini verir.

Adım 4. $0 < t_0 < T$'yi sabitleyin, $0 < \varepsilon < t_0$ olsun ve $t_0 \le t \le T$ için $u_\varepsilon(x, t) = \int_0^{t - \varepsilon} h(x, t, s) \, ds$ alın. Burada $t - s \ge \varepsilon$'dur, dolayısıyla çekirdeğin tekilliği yoktur. @thm:pht-cauchy gereğince, Laplace operatörü $x$'e göre olmak üzere, $h_t = \Delta h$'dir. $h$ ve $h_t$ fonksiyonları, @eq:pht-envelope sınırıyla baskın yakınsaklık gereğince, $s \le t - \varepsilon$ için $(t, s)$'ye göre süreklidir. Demek ki integral altında türev alabiliriz ve üst sınır ile integrant için zincir kuralı şunu verir:
$$ \partial_t u_\varepsilon(x, t) = h(x, t, t - \varepsilon) + \int_0^{t - \varepsilon} \Delta h(x, t, s) \, ds . $$ {#eq:pht-cut-derivative}

$x$ sabit tutulurken $\varepsilon \to 0$ olsun. @eq:pht-second-derivative gereğince integralin $\int_0^t \Delta h \, ds = \Delta u(x, t)$'den farkı en çok $nF_1 \int_0^\varepsilon \frac{dr}{\sqrt{\pi r}} = 2nF_1 \sqrt{\varepsilon/\pi}$'dir. Birinci terim $\int_{\mathbb{R}^n} K_\varepsilon(z) f(x - z, t - \varepsilon) \, dz$'dir. $t_0 \le t \le T$ için düzgün olarak $f(x, t)$'ye yakınsar. Bunu görmek için, @eq:pht-near-far eşitsizliğindeki gibi, $|z| \le \delta$ için $f$'nin kompakt bir küme üzerindeki düzgün sürekliliğini, geri kalanı için $2F \int_{|z| > \delta} K_\varepsilon \, dz$ sınırını kullanın.

Demek ki $[t_0, T]$ üzerinde düzgün olarak $\partial_t u_\varepsilon \to \Delta u + f$ olur ve $|u_\varepsilon - u| \le \varepsilon F$'dir. @thm:uniform-limit-derivative gereğince $u_t$ vardır ve $\Delta u + f$'dir. Bu fonksiyon Adım 3 gereğince süreklidir.
:::

$f$ yalnızca sürekli ise $u$'nun ikinci türevleri olmayabilir. O zaman formül, daha zayıf bir anlamda çözümün tanımı olarak iş görür.

$g$, @thm:pht-cauchy teoremindeki gibi ve sürekli, $0 < T < T_a$ ve $f$, @thm:pht-duhamel teoremindeki gibi olsun. Doğrusallık gereğince, $t \le T$ için @eq:pht-solution ile @eq:pht-duhamel integrallerinin toplamı, $u_t = \Delta u + f$ denklemini $u(x, 0) = g(x)$ ile çözer.

::: check chk:pht-duhamel
1. $u_t = u_{xx} + e^{-t} \cos x$ denklemini $u(x, 0) = 0$ ile çözün.
2. İspat, $f_{x_i}$'nin sınırlı olduğunu nerede kullanır?
3. $f(x, t) = 1$ kaynağı $u = t$ verir. Bu durumda @eq:pht-cut-derivative eşitliğinin hangi terimleri $0$ değildir?
:::
