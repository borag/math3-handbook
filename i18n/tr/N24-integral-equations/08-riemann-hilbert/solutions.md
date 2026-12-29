---
title: Çözümler
source: content/N24-integral-equations/08-riemann-hilbert/solutions.md
source_hash: "15c24f58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rhpr-opening
1. @eq:rhpr-first içinde $\infty$'daki değer $c_1$'dir. Demek ki $c_1 = 0$'dır ve çözümler içeride $\Phi = c_0$, dışarıda $\Phi(z) = \frac{c_0}{z}$'dir.
2. Şimdi dışarıdaki seride $b_1 z$ terimi de bulunabilir. Denklemler $n \ge 0$ için $a_n = b_{n+1}$ ve $n < 0$ için $b_{n+1} = 0$'dır. Demek ki $a_0 = b_1 = c$'dir ve bütün öteki katsayılar 0'dır. Çözümler içeride $\Phi = c$, dışarıda $\Phi(z) = cz$'dir.
3. $g$'nin katsayıları $g_3 = 1$ ve $g_{-3} = -1$'dir ve $g_{-1} = 0$'dır. Demek ki bir çözüm vardır. İçeride $\Phi(z) = z^3$'tür. Dışarıda $b_{-1} = -g_{-3} = 1$'dir, dolayısıyla $\Phi(z) = \frac1z$'dir. Kontrol: $t^{-2} \cdot t^{-1} + t^3 - t^{-3} = t^3$.
:::

::: answer chk:rhpr-index
1. Kutuplar 2 ve $-2$'dir. Birim çemberin içinde bunların hiçbiri yoktur, dolayısıyla indeks 0'dır. $|t| = 3$ çemberinin içinde ikisi de vardır, dolayısıyla indeks $-2$'dir.
2. Esas logaritma sağ yarı düzlemde süreklidir. Demek ki $\operatorname{Log} G$, $\Gamma$ üzerinde sürekli bir logaritmadır ve @prop:rhpr-index içindeki madde 5, indeksin 0 olduğunu verir.
3. O zaman @prop:rhpr-index içindeki madde 5 gereğince $t$ fonksiyonunun indeksi 0 olurdu. Oysa indeksi 1'dir.
:::

::: answer chk:rhpr-homogeneous
1. İndeks 0'dır ve içeride $X = 5$, dışarıda $X = 1$'dir. $\infty$'da sınırlı olan çözümler içeride $5c$, dışarıda $c$'dir.
2. 3 sıfırı dışarıda, $-\frac12$ kutbu içeridedir. Demek ki $\kappa = -1$'dir ve büyük $|z|$ için $X(z) \sim z$'dir. $G(t) = \frac{t - 3}{2} \cdot \frac{1}{t + 1/2}$ yazarız. Demek ki içeride $X(z) = \frac{z - 3}{2}$ ve dışarıda $X(z) = z + \frac12$'dir.
3. Yalnızca $\kappa = 0$ için. Çözüm $XP$'dir ve $P$'nin sıfırı yoktur, dolayısıyla $P$ bir $c \ne 0$ sabitidir. O zaman $z^\kappa \Phi(z) \to c$'dir ve $\Phi$'nin 0'dan farklı sonlu bir limiti olması için $\kappa = 0$ gerekir.
:::

::: answer chk:rhpr-nonhomogeneous
1. @thm:rhpr-nonhomogeneous gereğince sınırlı bir çözüm için $-\kappa - 1 = 3$, $\Phi(\infty) = 0$ olan bir çözüm için $-\kappa = 4$ koşul vardır.
2. Burada $\kappa = -1$, içeride $X = 1$ ve dışarıda $X = z$'dir. Demek ki $\frac{g}{X^+} = g$ ve içeride $\Psi = z$, dışarıda $\Psi(z) = -\frac1z$'dir. Çözüm içeride $\Phi = z$, dışarıda $\Phi = -1$'dir. Onun için $\Phi(\infty) = -1 \ne 0$'dır.
3. Evet. Sabit bir $P$ polinomuna izin vardır. $X(z_0) \ne 0$ olduğundan $P = -\Psi(z_0)$ alırız.
:::

::: answer chk:rhpr-dominant
1. $a + b = 2t^2$ ve $a - b = 2$'dir, dolayısıyla $G(t) = t^{-2}$ ve $\kappa = -2$'dir. $f$ üzerinde iki koşul vardır.
2. Burada $a = t$ ve $b = 1$'dir, dolayısıyla $a^2 - b^2 = t^2 - 1$'in $|t| = \frac12$ çemberi üzerinde sıfırı yoktur. $G(t) = \frac{t - 1}{t + 1}$ fonksiyonunun sıfırı ve kutbu dışarıdadır. Demek ki $\kappa = 0$'dır. Her $f$ için tam olarak bir çözüm vardır.
3. Böyle bir noktada $G = 0$'dır. Kanonik çözüm $\log G$'yi kullanır ve @exr:rhpr-zero, sıfırı olan bir katsayı için sayımların yanlış olduğunu gösterir.
:::

::: answer chk:rhpr-arcs
1. $e^{2\pi i\gamma} = i$, $\gamma = \frac14$ verir. $\{-1, 1\}$ sınıfında kanonik çözüm $(z + 1)^{3/4} (z - 1)^{1/4}$'tür. İki uçta da 0'dır ve $\kappa = -1$'dir.
2. $h$'yi gerçek alabiliriz. O zaman $\frac{h(a)}{2\pi i}$ ve $\frac{h(b)}{2\pi i}$ saf sanaldır, dolayısıyla $\operatorname{Re} \gamma_c = n_c$'dir. $n_c$ için iki kural da $n_c = 0$ verir. Demek ki $\kappa = 0$'dır ve $\infty$'da sınırlı olan çözümler $cX$'tir; bu, boyutu 1 olan bir uzaydır.
3. Evet. Koşul $\int_{-1}^1 \frac{x}{\sqrt{1 - x^2}} \, dx = 0$'dır ve integrali alınan fonksiyon tek fonksiyon olduğundan sağlanır.
:::

::: answer chk:rhpr-hilbert
1. Bu, $\lambda = 1$ ve $c = \operatorname{Re} t^2$ durumudur. Bir çözüm $z^2$'dir ve homojen problemin çözümleri $a \in \mathbb{R}$ ile $ia$'dır. Demek ki $F(z) = z^2 + ia$'dır.
2. $\kappa = 2$'dir, dolayısıyla 5 gerçek parametre vardır. $h_0, h_1 \in \mathbb{C}$ ve $h_2 \in i\mathbb{R}$ ile çözümler $F(z) = h_0 + h_1 z + h_2 z^2 - \overline{h_1} z^3 - \overline{h_0} z^4$'tür.
3. $\lambda = \bar\ell$'nin indeksi $\kappa = -2$'dir, dolayısıyla $-2\kappa - 1 = 3$ gerçek koşul vardır.
:::

::: answer chk:rhpr-matrix
1. Problem, indeksleri 1 ve $-2$ olan iki ayrı problemdir. Kısmi indeksler bunlardır. Bir çarpanlara ayırma, ortada $\operatorname{diag}(t, t^{-2})$ olmak üzere, $X^+ = \operatorname{diag} \big( \frac{2}{t + 3}, 1 \big)$ ve $X^- = \operatorname{diag} \big( 1 - \frac{1}{2t}, 1 \big)$'dir.
2. $m = -1$ ile @eq:rhpr-count gereğince boyut $2 + 0 + 0 = 2$'dir. $u_j$ değişkenleriyle üçüncü problemin indeksi $-3$'tür, dolayısıyla $g$ üzerinde 3 koşul vardır.
3. $t^k G$'nin çarpanları aynıdır, ortada ise $t^{\kappa_j + k}$ vardır. Demek ki kısmi indeksler $\kappa_j + k$'dir.
:::

::: answer chk:rhpr-small-norm
1. $\|\Delta F\| \le \delta \|F\|$ gerekir ve bunun için $|AB|_F \le |A| \, |B|_F$ yeterlidir. $|A| \le |A|_F$ olduğundan $|\Delta| < 1$ koşulu $|\Delta|_F < 1$ koşulundan daha zayıftır. $\Delta = \delta I$ için birinci sayı $\delta$, ikincisi $\delta \sqrt N$'dir.
2. İçeride $\Phi = 1$ ve dışarıda $\Phi(z) = \frac{1}{1 + \delta / z}$'dir. Bu fonksiyon $|z| > 1$ için holomorftur, çünkü $|\delta| < 1$'dir. İlk iki terim 1 ve $T1 = -P_-(\frac\delta t) = -\frac\delta t$'dir. Bunlar geometrik serinin ilk iki terimidir.
3. @eq:rhpr-small-split gereğince $\|\Phi^+ - I\|$ ve $\|\Phi^- - I\|$ normları en çok $\|\Delta\Phi^-\|$'dir. Demek ki $\|\Delta\Phi^-\| \le \|\Delta\| + \|\Delta(\Phi^- - I)\| \le \|\Delta\| + \delta \|\Delta\Phi^-\|$ ve $\|\Delta\Phi^-\| \le \frac{\|\Delta\|}{1 - \delta}$'dır. $|\Delta|_F \le \sqrt N |\Delta|$ olduğundan $\|\Delta\|^2 \le \frac{\eta}{2\pi} N\delta^2$'dir. Buradan $\|\Phi^+ - I\| \le \frac{\delta}{1 - \delta} \sqrt{\frac{N\eta}{2\pi}}$'dir.
:::

## Alıştırmalar

::: solution exr:rhpr-index-rational
1. @prop:rhpr-index içindeki madde 4 ile sayarız. Birim çemberin içinde $\frac12$ sıfırı ve mertebesi 3 olan 0 kutbu vardır. Demek ki $\kappa = 1 - 3 = -2$'dir.
2. $|t| = 3$'ün içinde iki sıfır da vardır, dolayısıyla $\kappa = 2 - 3 = -1$'dir.
3. Hayır. Birim çember üzerindeki $G(rt)$ fonksiyonları $r > 0$'a sürekli bağlıdır. @prop:rhpr-index içindeki madde 3 gereğince indeks, $G(rt)$'nin sıfırı olmayan her $r$ aralığında sabittir. Yalnızca $r = \frac12$ ve $r = 2$'de sıçrayabilir: önce $-3$, sonra $-2$, sonra $-1$'dir.
:::

::: solution exr:rhpr-t-squared
1. @eq:rhpr-two-series ile denklem $a_n = b_{n-2}$'dir; burada $n < 0$ için $a_n = 0$ ve $n > 0$ için $b_n = 0$'dır. Demek ki $n \ge 3$ için $a_n = 0$, $n \le -3$ için $b_n = 0$'dır ve $a_0 = b_{-2}$, $a_1 = b_{-1}$, $a_2 = b_0$ serbesttir. Çözümler şunlardır:
$$ \Phi(z) = c_0 + c_1 z + c_2 z^2 \quad \text{içeride} , \qquad \Phi(z) = \frac{c_0}{z^2} + \frac{c_1}{z} + c_2 \quad \text{dışarıda} . $$
$3 = \kappa + 1$ serbest sabit vardır.
2. $\Phi(\infty) = c_2 = 0$ ve $\Phi(0) = c_0 = 1$'dir. Geriye bir sabit kalır: içeride $\Phi(z) = 1 + c_1 z$ ve dışarıda $\Phi(z) = \frac{1}{z^2} + \frac{c_1}{z}$.
:::

::: solution exr:rhpr-additive
1. $\frac{1}{z - 3}$ fonksiyonu birim diskte holomorftur. Demek ki içeride $\Phi(z) = \frac{1}{z - 3}$ ve dışarıda $\Phi = 0$'dır.
2. Şimdi $\frac{1}{z - 3}$ çemberin dışında holomorftur ve $\infty$'da 0'a yakınsar. Demek ki içeride $\Phi = 0$ ve dışarıda $\Phi(z) = -\frac{1}{z - 3}$'tür.

@thm:plem-boundary-values içindeki madde 4 gereğince $\Phi(\infty) = 0$ olan yalnızca bir çözüm vardır. Sağ taraf iki maddede de aynı fonksiyondur, ama cevap kutbun yerine bağlıdır.
:::

::: solution exr:rhpr-zero
1. İçeride $Q = \Phi$ ve dışarıda $Q(z) = (z - 1)\Phi(z)$ olsun. $Q$'nun çember üzerindeki iki limiti de $\Phi^+(t) = (t - 1)\Phi^-(t)$'dir. Demek ki @lem:plem-glue gereğince $Q$ bir tam fonksiyondur. Büyük $|z|$ için $|Q(z)| \le M|z|$'dir, dolayısıyla $Q$, derecesi en çok 1 olan bir polinomdur. Dışarıdan $Q(1) = 0 \cdot \Phi^-(1) = 0$'dır. Demek ki $Q(z) = c(z - 1)$'dir ve
$$ \Phi(z) = c(z - 1) \quad \text{içeride} , \qquad \Phi(z) = c \quad \text{dışarıda} . $$
Bu fonksiyonlar çözümdür. Boyut 1'dir.
2. $t - (1 - \varepsilon)$'nun sıfırı içeridedir, dolayısıyla $\kappa = 1$ ve boyut 2'dir. $t - (1 + \varepsilon)$'nun sıfırı dışarıdadır, dolayısıyla $\kappa = 0$ ve boyut 1'dir. $\varepsilon = 0$ için $G(\Gamma)$ eğrisi 0'dan geçer ve orada bir indeks tanımlanamaz.
3. $\Phi$ bir çözüm olsun. $k(z) = \big( 1 - \frac1z \big)^{1/2}$ fonksiyonu $|z| > 1$ için holomorftur, çünkü $\operatorname{Re}(1 - \frac1z) > 0$'dır. Çembere kadar süreklidir ve oradaki değerleri $g$'dir. İçeride $Q = \Phi$ ve dışarıda $Q(z) = (z - 1)\Phi(z) + k(z)$ olsun. Çember üzerindeki limitler eşittir, dolayısıyla $Q$ bir tam fonksiyondur ve $\infty$'da sonlu dereceli olduğundan bir polinomdur. Dışarıdan $Q(1) = 0$'dır. Demek ki dışarıda, 1'in yakınındaki $z$ için
$$ |k(z)| = |Q(z) - (z - 1)\Phi(z)| \le M|z - 1| . $$
Ama $|k(z)| = |z|^{-1/2} |z - 1|^{1/2}$'dir ve $z$, 1'e yakınsa bu daha büyüktür. Demek ki çözüm yoktur.

$G$'nin sıfırı yoksa ve $\kappa \ge -1$ ise her $g$ için bir çözüm vardır. Homojen problem zararsız görünse de $G$'nin eğri üzerindeki sıfırı bunu bozar.
:::

::: solution exr:rhpr-rational-factor
1. @prop:rhpr-index gereğince $\kappa = m - n$'dir. Şöyle olsun:
$$ X(z) = c \, \frac{\prod_{j=1}^p (z - c_j)}{\prod_{j=1}^q (z - d_j)} \quad \text{içeride} , \qquad X(z) = \frac{\prod_{j=1}^n (z - b_j)}{\prod_{j=1}^m (z - a_j)} \quad \text{dışarıda} . $$
O zaman $X^+ = GX^-$'dir. İçerideki fonksiyonun sıfırları ve kutupları dışarıda, dışarıdakininkiler içeridedir. $z \to \infty$ için $z^{m-n} X(z) \to 1$'dir. Demek ki @thm:rhpr-canonical içindeki teklik gereğince $X$ kanonik çözümdür.
2. $G(t) = \frac32 \cdot \frac{t - 1/3}{t (t + 1/2)} \cdot (t - 2)$'dir. Demek ki $\kappa = 1 - 2 = -1$'dir ve
$$ X(z) = \tfrac32 (z - 2) \quad \text{içeride} , \qquad X(z) = \frac{z \big( z + \frac12 \big)}{z - \frac13} \quad \text{dışarıda} . $$
3. $\frac{g}{X^+} = \frac{2}{3t(t - 2)} = \frac13 \big( \frac{1}{t - 2} - \frac1t \big)$'dir. Birinci terim içeriye, ikincisi dışarıya aittir. Demek ki içeride $\Psi(z) = \frac{1}{3(z - 2)}$ ve dışarıda $\Psi(z) = \frac{1}{3z}$'dir. $\kappa = -1$ olduğundan tam olarak bir çözüm vardır, $\Phi = X\Psi$:
$$ \Phi(z) = \tfrac12 \quad \text{içeride} , \qquad \Phi(z) = \frac{2z + 1}{2(3z - 1)} \quad \text{dışarıda} . $$
Kontrol: $G\Phi^- + \frac1t = \frac{(3t - 1)(t - 2)}{t(2t + 1)} \cdot \frac{2t + 1}{2(3t - 1)} + \frac1t = \frac{t - 2}{2t} + \frac1t = \frac12$.
:::

::: solution exr:rhpr-conditions
1. $\kappa = -3$, içeride $X = 1$ ve dışarıda $X = z^3$'tür. @thm:rhpr-nonhomogeneous gereğince koşullar $\int_\Gamma g \, d\tau = 0$ ve $\int_\Gamma g \, \tau \, d\tau = 0$'dır.
2. Cauchy formülü gereğince $\frac{1}{2\pi i} \int_\Gamma g \, d\tau = 1 + p$ ve $\frac{1}{2\pi i} \int_\Gamma g \, \tau \, d\tau = \frac12 + q$'dur. Demek ki $p = -1$ ve $q = -\frac12$'dir. O zaman
$$ g(t) = \frac{1}{t - \frac12} - \frac1t - \frac{1}{2t^2} = \frac{1}{4t^2 \big( t - \frac12 \big)} . $$
Bu fonksiyon $\Gamma$'nın dışında holomorftur ve $\infty$'da 0'a yakınsar. Demek ki içeride $\Psi = 0$ ve dışarıda $\Psi = -g$'dir ve
$$ \Phi = 0 \quad \text{içeride} , \qquad \Phi(z) = -z^3 g(z) = -\frac{z}{4z - 2} \quad \text{dışarıda} . $$
3. Üçüncü koşul $\int_\Gamma g \, \tau^2 \, d\tau = 0$'dır. Burada $\frac{1}{2\pi i} \int_\Gamma g \, \tau^2 \, d\tau = \frac14$'tür, dolayısıyla koşul sağlanmaz. Bu, $\Phi(\infty) = -\frac14$ ile uyuşur.
:::

::: solution exr:rhpr-exponential
1. $\log G = t + \frac1t$ süreklidir, dolayısıyla $\kappa = 0$'dır. @ex:rhpr-exponential içindeki gibi içeride $X(z) = e^z$ ve dışarıda $X(z) = e^{-1/z}$'dir.
2. $\frac{g}{X^+} = 1$'dir, dolayısıyla içeride $\Psi = 1$ ve dışarıda $\Psi = 0$'dır. Sabit bir $c$ polinomuyla çözümler içeride $\Phi(z) = (1 + c) e^z$, dışarıda $\Phi(z) = c \, e^{-1/z}$'dir.
3. $\frac{g(t)}{X^+(t)} = \frac{e^{-t}}{t} = \frac{e^{-t} - 1}{t} + \frac1t$'dir. Birinci terim içeride, ikincisi dışarıda holomorftur. Demek ki
$$ \Phi(z) = \frac{1 - e^z}{z} \quad \text{içeride} , \qquad \Phi(z) = -\frac{e^{-1/z}}{z} \quad \text{dışarıda} . $$
Bu, $\Phi(\infty) = 0$ olan tek çözümdür. Kontrol: $G\Phi^- + g = -\frac{e^t}{t} + \frac1t = \Phi^+$.
:::

::: solution exr:rhpr-real
1. $\Gamma$ eğrisi bağlantılıdır, dolayısıyla ya $\Gamma$ üzerinde $G > 0$'dır ya da $\Gamma$ üzerinde $G < 0$'dır. $\log |G|$ ya da $\log |G| + \pi i$ fonksiyonu sürekli bir logaritmadır. @prop:rhpr-index içindeki madde 5 gereğince $\kappa = 0$'dır.
2. $h = \log G = \sum_k c_k t^k$ olsun. $h$ gerçek olduğundan $c_{-k} = \overline{c_k}$'dir. @eq:rhpr-fourier gereğince $|z| < 1$ için
$$ X(z) = \exp \Big( \sum_{k \ge 0} c_k z^k \Big) , \qquad \overline{X(1/\bar z)} = \exp \Big( -\sum_{k < 0} \overline{c_k} \, z^{-k} \Big) = \exp \Big( -\sum_{k > 0} c_k z^k \Big) . $$
Çarpım $e^{c_0}$'dır ve $c_0$, $h$'nin ortalama değeridir.
3. $z \to t$ için madde 2, $X^+ \, \overline{X^-} = e^{c_0}$ verir. $c_0$ gerçek olduğundan $\frac{1}{X^-} = e^{-c_0} \, \overline{X^+}$'dır. Demek ki $G = \frac{X^+}{X^-} = e^{-c_0} |X^+|^2$'dir. Diskte $f = e^{-c_0 / 2} X$ alın.
:::

::: solution exr:rhpr-segment
1. @thm:rhpr-arcs gereğince, @eq:rhpr-roots içindeki dört fonksiyonla $\Phi = XP$'dir. $\varnothing$ sınıfında $zX(z) \to 1$'dir. Demek ki $P = 1$'dir ve $\Phi(z) = \frac{1}{\sqrt{z^2 - 1}}$ tek çözümdür. Öteki üç sınıfta $X$ ya 1'e yakınsar ya da $z$ gibi davranır. O zaman $XP \to 0$ yalnızca $P = 0$ için geçerlidir. Demek ki bu sınıflarda çözüm yoktur.
2. Doğru parçasının üst tarafında $\sqrt{z^2 - 1}$'in limiti $i\sqrt{1 - x^2}$'dir. Demek ki $\Phi^+ = \frac{-i}{\sqrt{1 - x^2}}$ ve $\varphi = 2\Phi^+ = \frac{-2i}{\sqrt{1 - x^2}}$'dir. İntegral $-2i\pi$'dir. Bu, $\Phi = C\varphi$ ile uyuşur, çünkü $z \, (C\varphi)(z) \to -\frac{1}{2\pi i} \int \varphi \, dx = 1$'dir.
3. $\frac{z^2}{(z^2 - 1)^{3/2}}$ fonksiyonu da doğru parçası üzerinde işaret değiştirir ve $z\Phi(z) \to 1$'i sağlar. Uçların yakınında $|z \mp 1|^{-3/2}$ büyüklüğündedir. Demek ki @def:rhpr-class tanımının hiçbir sınıfında değildir.
:::

::: solution exr:rhpr-hilbert-negative
1. Burada $\kappa = -1$, $|\lambda| = 1$ ve $\omega = 0$'dır. Demek ki $q = 0$ ve $c_1 = c$'dir. @thm:rhpr-hilbert gereğince bir koşul vardır: $\int_0^{2\pi} c(e^{i\theta}) \, d\theta = 0$. O zaman tek çözüm
$$ F(z) = \frac{K(z)}{z} = 2 \sum_{k=0}^\infty \hat c_{k+1} z^k $$
fonksiyonudur.
2. Katsayılar $\hat c_1 = \frac12$ ve $\hat c_3 = \frac{2}{2i} = -i$'dir. Demek ki $F(z) = 1 - 2iz^2$'dir.
3. $\ell(t) = t$ ile @eq:rhpr-oblique formülü, $F = u_x - iu_y$'nin 1. maddedeki problemi çözdüğünü söyler. $F$ fonksiyonu $U(z) = z - \frac{2i}{3} z^3$'ün türevidir ve gerçek bir $C$ sabitiyle $u = \operatorname{Re} U + C$'dir. Demek ki kutupsal koordinatlarda
$$ u = r\cos\theta + \tfrac23 r^3 \sin 3\theta + C . $$
$r$'ye göre türevi $r = 1$'de $\cos\theta + 2\sin 3\theta$'dır.
:::

::: solution exr:rhpr-minus-one
1. $\kappa = -1$ ile @thm:rhpr-nonhomogeneous içindeki madde 2, tam olarak bir $\Phi = X\Psi$ çözümü verir. $z \to \infty$ için $\frac{X(z)}{z} \to 1$'dir ve @eq:rhpr-moment-series gereğince $z\Psi(z) \to -\frac{\mu_0}{2\pi i}$'dir. Çarpım, iddiadır.
2. İçeride $X = 1$ ve dışarıda $X = z$'dir. $\frac{1}{t - 3}$ terimi içeriye aittir. $\frac{1}{3t - 1}$ teriminin kutbu $\frac13$'tedir, dolayısıyla bu terim dışarıya aittir. Demek ki
$$ \Phi(z) = \frac{1}{z - 3} \quad \text{içeride} , \qquad \Phi(z) = -\frac{z}{3z - 1} \quad \text{dışarıda} , $$
ve $\Phi(\infty) = -\frac13$'tür. Moment $\mu_0 = \int_\Gamma \frac{d\tau}{3\tau - 1} = \frac{2\pi i}{3}$'tür ve bu aynı değeri verir.
3. Bir çözüm yalnızca $\mu_0 = 0$ ise vardır. $g$'nin hataları $\mu_0$'ı değiştirir, dolayısıyla, hatasız problemin bir çözümü olsa bile, verilen veriyle problemin genel olarak çözümü yoktur. Doğrusal denklemler çözen bir programda o zaman küçülmeyen bir kalan ortaya çıkar ya da program tekil bir matrisle durur. İyi bir program önce $\mu_0$'ı hesaplar. $\mu_0$ hatalar kadar küçükse problemi, momenti 0 olan $g - \frac{\mu_0}{2\pi i} \frac{X^+}{\tau}$ ile çözer. $\mu_0$ daha büyükse model yanlıştır.
:::

::: solution exr:rhpr-null-space
1. Burada $G = \frac{a - b}{a + b} = p$ ve $\kappa = m$'dir. $p = p_i p_o$ yazarız; burada $p_o$, sıfırları yalnızca $\Gamma$'nın dışında olan bir polinomdur. @exr:rhpr-rational-factor gereğince içeride $X = p_o$ ve dışarıda $X = \frac{1}{p_i}$'dir. Demek ki $Z = (a + b)X^+ = p_o$'dur. $f = 0$ ile @eq:rhpr-closed içinde $a^2 - b^2 = p$'dir ve
$$ \varphi = \frac{b Z Q}{a^2 - b^2} = \frac{b \, p_o \, Q}{p_i p_o} = \frac{bQ}{p_i} , \qquad \deg Q \le m - 1 . $$
$m = 0$ için çekirdek $\{0\}$'dır.
2. $a = \frac{1 + p}{2} = 2t^2$ ve $b = \frac{1 - p}{2} = 1 - 2t^2$'dir. $p$'nin $\pm\frac12$ sıfırlarının ikisi de içeridedir ve $p_i(t) = t^2 - \frac14$'tür. Çekirdek şu fonksiyonlardan oluşur:
$$ \varphi(t) = \frac{(1 - 2t^2)(c_0 + c_1 t)}{t^2 - \frac14} . $$
$c_0 = 1$ ve $c_1 = 0$ için $\varphi(t) = -2 + \frac{1/2}{t^2 - 1/4}$'tür. Sabit içeriye, kesir dışarıya aittir. Demek ki $P_+\varphi = -2$ ve $P_-\varphi = \frac{1/2}{t^2 - 1/4}$'tür. Denklem $(a + b)P_+\varphi + (a - b)P_-\varphi = -2 + (4t^2 - 1) \cdot \frac{1/2}{t^2 - 1/4} = -2 + 2 = 0$'dır.
:::

::: solution exr:rhpr-point
1. $t - z_0$ fonksiyonunun indeksi 1'dir, çünkü $z_0 \in D$'dir. Demek ki $(\tau - z_0)^{-\kappa} G(\tau)$'nun indeksi 0'dır ve bir $h_0 \in C^\alpha(\Gamma)$ logaritması vardır. İçeride $Y = e^{Ch_0}$ ve dışarıda $Y(z) = (z - z_0)^{-\kappa} e^{(Ch_0)(z)}$ olsun. @thm:rhpr-canonical içindeki madde 1 ve 2'nin ispatı değişmez, dolayısıyla $Y^+ = GY^-$'dir ve $Y$'nin ve limitlerinin sıfırı yoktur. $\infty$'da $(z - z_0)^\kappa Y(z) \to 1$'dir. $\big( \frac{z}{z - z_0} \big)^\kappa \to 1$ olduğundan $z^\kappa Y(z) \to 1$ de doğrudur. @thm:rhpr-canonical içindeki teklik gereğince $Y = X$'tir. Demek ki noktanın seçimi formülü değiştirir, ama fonksiyonu değiştirmez.
2. $z_0$, $\Gamma$'nın dışındaysa $t - z_0$'ın indeksi 0'dır. Demek ki $(\tau - z_0)^{-\kappa} G(\tau)$'nun indeksi hâlâ $\kappa$'dır ve $\kappa \ne 0$ için $\Gamma$ üzerinde sürekli bir logaritması yoktur.
3. $\Phi$, kutupları $w_1, \ldots, w_k$ olan böyle bir çözüm olsun; her kutup, mertebesi kaçsa o kadar kez yazılsın. $p(z) = \prod_j (z - w_j)$ olsun. O zaman $p\Phi$, $\Gamma$ üzerinde olmayan noktalarda holomorftur ve $(p\Phi)^+ = G(p\Phi)^-$'dir. @thm:rhpr-homogeneous gereğince bir $P$ polinomuyla $p\Phi = XP$'dir. Demek ki $R = \frac Pp$ ile $\Phi = XR$'dir ve $R$'nin $\Gamma$ üzerinde kutbu yoktur, çünkü hiçbir $w_j$, $\Gamma$ üzerinde değildir. Tersine, böyle bir $R$ ile her $XR$ bir çözümdür, çünkü $R$'nin sıçraması yoktur.
4. Madde 3 gereğince çözümler, bir $P$ polinomuyla $\frac{XP}{z - z_1}$'dir. Ancak ve ancak $\deg P \le \kappa + 1$ ise $\infty$'da sınırlıdırlar. Demek ki $\kappa + 2$ bağımsız çözüm vardır; bu, kutup olmadığı zamankinden bir fazladır.
:::

::: solution exr:rhpr-transposed
1. $\psi$ yerine $b\psi$ ile @eq:plem-pairing gereğince $\int_\Gamma b \, (S\varphi) \, \psi \, d\tau = -\int_\Gamma \varphi \, S(b\psi) \, d\tau$'dur. İki tarafa $\int_\Gamma a\varphi\psi \, d\tau$ ekleriz.
2. Yoğunluk $b\psi \in C^\alpha(\Gamma)$'dır, dolayısıyla $\Theta^+ - \Theta^- = b\psi$ ve $\Theta^+ + \Theta^- = S(b\psi) = a\psi$'dir. Toplamın yarısı ve farkın yarısı iki formülü verir. Demek ki
$$ \Theta^+ = \frac{a + b}{a - b} \, \Theta^- = G^{-1} \Theta^- , \qquad \Theta(\infty) = 0 . $$
3. $G^{-1}$ katsayısının indeksi $-\kappa$'dır ve @thm:rhpr-canonical içindeki teklik gereğince kanonik çözümü $\frac1X$'tir. @thm:rhpr-homogeneous gereğince $\deg P \le -\kappa - 1$ ile $\Theta = \frac PX$'tir ve $\kappa \ge 0$ ise $\Theta = 0$'dır. Demek ki $\psi = \frac{2\Theta^+}{a + b} = \frac{2P}{(a + b)X^+} = \frac{2P}{Z}$'dir. Tersine, $\deg P \le -\kappa - 1$ ile $\Theta = \frac PX$ ve $\psi = \frac{2P}{Z}$ olsun. O zaman $\Theta^+ = \frac12 (a + b)\psi$ ve $\Theta^- = \frac12 (a - b)\psi$'dir. Demek ki $\Theta$'nın sıçraması $b\psi$, $\infty$'daki limiti 0'dır ve @thm:plem-boundary-values içindeki madde 4 gereğince $\Theta = C(b\psi)$'dir. Buradan $S(b\psi) = \Theta^+ + \Theta^- = a\psi$, yani $A'\psi = 0$'dır. $Q = 2P$ ile bu, iddiadır.
4. $\kappa \ge 0$ için her zaman bir çözüm vardır ve $A'$ operatörünün çekirdeğinde yalnızca $\psi = 0$ vardır. $\kappa < 0$ için, $0 \le m \le -\kappa - 1$ olan $\psi = \frac{\tau^m}{Z}$ fonksiyonları için koşul @eq:rhpr-dominant-conditions koşuludur. Bu fonksiyonlar $A'$ operatörünün çekirdeğini gerer.
5. Madde 3'teki gibi çözümler $\deg P \le -\kappa - 1$ ile $\Theta = \frac PX$'tir. Demek ki bunların hepsi için $\int_\Gamma g \, \Theta^+ \, d\tau = 0$ olması, $m = 0, \ldots, -\kappa - 1$ için $\int_\Gamma \frac{g \, \tau^m}{X^+} \, d\tau = \mu_m = 0$ olması demektir. Bunlar @thm:rhpr-nonhomogeneous içindeki madde 4'ün koşullarıdır. $\kappa \ge 0$ için koşul yoktur.
:::

::: solution exr:rhpr-jump
1. $0 < \theta < 2\pi$ için $1 - e^{i\theta} = -2i \sin\frac\theta2 \, e^{i\theta/2} = 2\sin\frac\theta2 \, e^{i(\theta - \pi)/2}$'dir. $\frac{\theta - \pi}{2}$ açısı $-\frac\pi2$ ile $\frac\pi2$ arasındadır, dolayısıyla esas argümandır. $1 - e^{-i\theta}$ için eşleniği alırız. Demek ki
$$ X_0^+ = e^{i\pi\beta} \Big( 2\sin\frac\theta2 \Big)^\beta e^{i\beta(\theta - \pi)/2} , \qquad X_0^- = \Big( 2\sin\frac\theta2 \Big)^\beta e^{-i\beta(\theta - \pi)/2} . $$
Oran $e^{i\pi\beta} e^{i\beta(\theta - \pi)} = e^{i\beta\theta}$'dır.
2. $\Phi$ böyle bir çözüm ve $q = \frac{\Phi}{X_0}$ olsun. $X_0$ fonksiyonunun, çember üzerinde olmayan noktalarda ve çember üzerinde $t \ne 1$ için sıfırı yoktur. Demek ki $q$'nun sıçraması yoktur ve @lem:plem-glue gereğince $\mathbb{C} \setminus \{1\}$ üzerinde holomorftur. 1'in yakınında $X_0$'ın modülü en az, pozitif bir sayı çarpı $|z - 1|^\beta$'dır. Demek ki $|z - 1| \, |q(z)| \le M|z - 1|^{1 - \beta} |\Phi(z)| \to 0$'dır, çünkü $\beta < 1$'dir ve $\Phi$ hemen hemen sınırlıdır. 1'deki tekil nokta kaldırılabilirdir ve $q$ bir tam fonksiyondur. $\infty$'da $X_0 \to 1$ olduğundan $q$ sınırlıdır, dolayısıyla bir sabittir. Çözümler $cX_0$'dır. Boyut 1'dir ve bu sınıfın indeksi 0'dır.
3. $X_1(z) = \frac{X_0(z)}{z - 1}$ olsun. 1'in yakınında $|z - 1|^{\beta - 1}$ büyüklüğündedir, dolayısıyla $\delta = 1 - \beta < 1$ olabilir. Bu sınıfın bir $\Phi$ çözümü ve $q = \frac{\Phi}{X_1}$ için $|z - 1| \, |q(z)| \le M|z - 1|^{2 - \beta - \delta} \to 0$'dır, çünkü $\beta + \delta < 2$'dir. Demek ki $q$ bir tam fonksiyondur. $zX_1(z) \to 1$ olduğundan $q$, derecesi en çok 1 olan bir polinomdur. Çözümler $X_1(z)(c_0 + c_1 z)$'dir. Boyut 2'dir ve bu sınıfın indeksi 1'dir.
4. $\beta \to 1$ için katsayı $t$'ye, $X_1$ içeride 1'e ve dışarıda $\frac1z$'ye yakınsar. Bu, $G = t$ için kanonik çözümdür ve doğru indeks 1'dir. $X_0$ içeride $z - 1$'e ve dışarıda $\frac{z - 1}{z}$'ye yakınsar. Bu, $G = t$ için, $t = 1$'de 0 olan çözümdür. $\beta \to 0$ için katsayı 1'e ve $X_0$, $G = 1$ için indeksi 0 olan kanonik çözüme, yani 1'e yakınsar. $X_1$, $\frac{1}{z - 1}$'e yakınsar. Bu fonksiyon $\delta < 1$ olan hiçbir sınıfta değildir. Demek ki 0'a yakın $\beta$ için doğal olan birinci sınıf, 1'e yakın $\beta$ için ikinci sınıftır.
:::

::: solution exr:rhpr-determinant
1. @eq:rhpr-birkhoff gereğince $\det G(t) = \det X^+(t) \cdot t^{\kappa_1 + \dots + \kappa_N} \cdot \det X^-(t)$'dir. $(r, t) \mapsto \det X^+(rt)$ fonksiyonu $[0, 1] \times \Gamma$ üzerinde süreklidir ve sıfırı yoktur. $r = 0$ için $t$'ye göre sabittir, dolayısıyla indeksi 0'dır. @prop:rhpr-index içindeki madde 3 gereğince $\operatorname{wind} \det X^+ = 0$'dır. $X^-$ için, $0 < r \le 1$ iken $\det X^-(\frac tr)$'yi ve $r = 0$ için $\det X^-(\infty)$ değerini kullanırız. Demek ki $\operatorname{wind} \det X^- = 0$'dır. Aynı önermenin 1. maddesi gereğince $\det G$'nin indeksi $\kappa_1 + \dots + \kappa_N$'dir.
2. $\det G = 1$'dir, dolayısıyla $\kappa_1 + \kappa_2 = 0$ ve $\kappa_1 = -\kappa_2 \ge 0$'dır. $m = -1$ ile @eq:rhpr-count gereğince $\kappa_1$ sayısı, $\Phi(\infty) = 0$ olan çözümlerin uzayının boyutudur. Sistemin birinci satırı $\Phi_1^+ = t\Phi_1^-$'dir. Demek ki içeride $\Phi_1 = c$ ve dışarıda $\Phi_1(z) = \frac cz$'dir. İkinci satır şudur:
$$ \Phi_2^+ = \frac1t \, \Phi_2^- + \frac{c \, p(t)}{t} , \qquad \Phi_2(\infty) = 0 . $$
Bu katsayının indeksi $-1$'dir ve $X^+ = 1$'dir. @thm:rhpr-nonhomogeneous içindeki madde 4 gereğince ancak ve ancak $c \int_\Gamma \frac{p(\tau)}{\tau} \, d\tau = 2\pi i \, c \, \hat p_0 = 0$ ise bir çözüm vardır ve o zaman bu çözüm tektir. Demek ki $\hat p_0 \ne 0$ için $c = 0$ ve $\Phi = 0$ elde ederiz ve kısmi indeksler 0 ve 0'dır. $\hat p_0 = 0$ için $c$ sabiti serbesttir ve kısmi indeksler 1 ve $-1$'dir. @ex:rhpr-partial-indices içinde $p = \varepsilon$ sabittir.
:::

::: solution exr:rhpr-near-identity
1. $0 \le s \le 1$ için $|s\Delta(t)| < 1$'dir. Demek ki $(I + s\Delta(t))v = 0$ ve $v \ne 0$ olsaydı $|v| = |s\Delta(t)v| < |v|$ olurdu; bu yüzden $I + s\Delta(t)$ tersinirdir. $\det(I + s\Delta(t))$ fonksiyonu $[0, 1] \times \Gamma$ üzerinde süreklidir ve sıfırı yoktur. @prop:rhpr-index içindeki madde 3 gereğince $\operatorname{wind} \det G = \operatorname{wind} 1 = 0$'dır. @thm:rhpr-birkhoff gereğince $G$'nin kısmi indeksleri vardır ve @exr:rhpr-determinant gereğince toplamları 0'dır.

Kısmi indekslerden birinin pozitif olduğunu varsayın. $m = -1$ ile @prop:rhpr-partial-indices gereğince $\Phi^+ = G\Phi^-$'nin $\Phi(\infty) = 0$ olan bir $\Phi \ne 0$ çözümü vardır; bu, çembere kadar sürekli $N$ fonksiyondan oluşan bir sütundur. İçerideki kuvvet serisi nedeniyle $\Phi^+$'nın yalnızca $n \ge 0$ olan Fourier katsayıları bulunur. Dışarıdaki seri nedeniyle, $\Phi(\infty) = 0$ olduğundan, $\Phi^-$'nin yalnızca $n < 0$ olan katsayıları bulunur. Demek ki $\Phi^+$ ve $\Phi^-$, sütunların $L^2$ uzayında ortogonaldir ve
$$ \|\Phi^+\|^2 + \|\Phi^-\|^2 = \|\Phi^+ - \Phi^-\|^2 = \|\Delta\Phi^-\|^2 \le \delta^2 \|\Phi^-\|^2 . $$
$\delta < 1$ olduğundan bu $\Phi^- = 0$'ı, sonra $\Phi^+ = G\Phi^- = 0$'ı verir. Demek ki $\Phi = 0$'dır; bu bir çelişkidir. Bu yüzden bütün kısmi indeksler en çok 0'dır. Toplamları 0'dır, dolayısıyla hepsi 0'dır.

2. Madde 1 gereğince çarpanlara ayırma $G = X^+ X^-$'dir. Şöyle olsun:
$$ \Phi^+ = X^+ \, X^-(\infty) , \qquad \Phi^- = (X^-)^{-1} \, X^-(\infty) . $$
O zaman $G\Phi^- = X^+ X^-(\infty) = \Phi^+$'dır. Elemanlar içeriye ve dışarıya, çembere kadar Hölder sürekli olan holomorf fonksiyonlar olarak genişler, çünkü $\det X^-$'nin sıfırı yoktur. $\infty$'daki değer $I$'dır. Demek ki bu, $L^2$ anlamında bir çözümdür. @thm:rhpr-small-norm içindeki madde 1 gereğince yalnızca bir çözüm vardır.
3. $M = \max_t |G(t)|$ olsun. $|v| = 1$ olan bir $v$ vektörü ve $s > 0$ için
$$ |(I - sG(t))v|^2 = 1 - 2s \operatorname{Re} \langle G(t)v, v \rangle + s^2 |G(t)v|^2 \le 1 - 2sc + s^2 M^2 . $$
$s = \frac{c}{M^2}$ için sağ taraf, bütün $t$'ler için, $1 - \frac{c^2}{M^2} < 1$'dir. Demek ki $\Delta = sG - I$ ve $\sup |\Delta| < 1$ ile $sG = I + \Delta$'dır. Madde 1 gereğince $sG$'nin kısmi indeksleri 0'dır. $sG = X^+X^-$ ise $G = \big( \frac1s X^+ \big) X^-$'dir. Demek ki $G$'nin kısmi indeksleri de 0'dır.
:::

::: solution exr:rhpr-fft
1. $\big( 1 - \frac t2 \big) \big( 1 - \frac{1}{2t} \big) = 1 + \frac14 - \frac12 \big( t + \frac1t \big) = \frac54 - \cos\theta$'dır. Demek ki $\kappa = 1$'dir ve
$$ X(z) = \frac{1}{1 - \frac z2} \quad \text{içeride} , \qquad X(z) = \frac1z \Big( 1 - \frac{1}{2z} \Big) \quad \text{dışarıda} . $$
2. Çemberin 1000 noktasındaki en büyük hatalar, paketin testinden:

| $n$ | $X^+$'nın hatası | $X^-$'nin hatası |
| --- | --- | --- |
| 8 | $3.5 \cdot 10^{-2}$ | $2.4 \cdot 10^{-2}$ |
| 16 | $1.2 \cdot 10^{-3}$ | $7.3 \cdot 10^{-4}$ |
| 32 | $2.4 \cdot 10^{-6}$ | $1.4 \cdot 10^{-6}$ |
| 64 | $1.9 \cdot 10^{-11}$ | $1.1 \cdot 10^{-11}$ |

3. $r = 1.01 - \sqrt{1.01^2 - 1} = 0.86823$ ile $1.01 - \cos\theta = \frac{1}{2r} (1 - rt) \big( 1 - \frac rt \big)$'dir. Demek ki içeride $X(z) = \frac{2r}{1 - rz}$'dir. $X^+$'nın en büyük bağıl hataları şunlardır:

| $n$ | 16 | 32 | 64 | 128 | 256 |
| --- | --- | --- | --- | --- | --- |
| hata | $2.1 \cdot 10^{-1}$ | $3.6 \cdot 10^{-2}$ | $2.0 \cdot 10^{-3}$ | $1.2 \cdot 10^{-5}$ | $7.4 \cdot 10^{-10}$ |

Logaritma $h(t) = \log(2r) - \log(1 - rt) - \log \big( 1 - \frac rt \big)$'dir; 2. maddede $r = \frac12$'dir (orada sabit 0'dır). Fourier katsayıları $k \ne 0$ için $c_k = \frac{r^{|k|}}{|k|}$'dir. $n$ noktayla program, $|k|$'si yaklaşık $\frac n2$'ye kadar olan katsayıları tutar. Demek ki hata yaklaşık $r^{n/2}$ büyüklüğündedir: $n$ iki katına çıkarsa, yavaş değişen çarpanlar farkıyla, yeni hata eskisinin karesidir. $r = \frac12$ için bu $2^{-n/2}$'dir. $r = 0.86823$ için yaklaşık beş kat nokta gerekir, çünkü $\frac{\log 2}{-\log 0.86823} = 4.9$'dur.
:::

::: solution exr:rhpr-lean
Madde 1: $|z| = r$ çemberi üzerinde Cauchy kestirimi gereğince $k$ numaralı Taylor katsayısı mutlak değerce en çok $C(1 + r)^n r^{-k}$'dir. $k > n$ ise bu, $r \to \infty$ için 0'a yakınsar. Demek ki Taylor serisi, derecesi en çok $n$ olan bir polinomdur.

Madde 2: $f(z)$ ve $z^n g(\frac1z)$ fonksiyonları $z \ne 0$ için holomorftur ve çember üzerinde çakışır. Özdeşlik teoremi gereğince bütün $z \ne 0$'lar için çakışırlar. $|z| \ge 1$ için $g(\frac1z)$ fonksiyonu sınırlıdır, dolayısıyla orada $|f(z)| \le N|z|^n$'dir ve madde 1 uygulanır.

Madde 3: $n = 0$ ile madde 2 gereğince $z^n f(z)$ fonksiyonu sabittir. 0'daki değeri 0'dır.

```lean
import Mathlib.Analysis.Complex.Liouville
import Mathlib.Analysis.Complex.TaylorSeries
import Mathlib.Analysis.Complex.CauchyIntegral
import Mathlib.Analysis.Analytic.Uniqueness
import Mathlib.Analysis.Normed.Module.Connected
import Mathlib.Algebra.Polynomial.BigOperators
import Mathlib.LinearAlgebra.Complex.FiniteDimensional

open Complex Polynomial Filter Topology

/-- Part 1. -/
theorem poly_of_growth {f : ℂ → ℂ} (hf : Differentiable ℂ f) {A : ℝ} {n : ℕ}
    (h : ∀ z, ‖f z‖ ≤ A * (1 + ‖z‖) ^ n) :
    ∃ p : ℂ[X], p.natDegree ≤ n ∧ ∀ z, f z = p.eval z := by
  have hd (m : ℕ) : iteratedDeriv (n + (m + 1)) f 0 = 0 := by
    set c : ℝ := ((n + (m + 1)).factorial : ℝ)
    have hb (r : ℝ) (hr : 0 < r) :
        ‖iteratedDeriv (n + (m + 1)) f 0‖ ≤
          c * (A * (1 + r) ^ n) / r ^ (n + (m + 1)) :=
      norm_iteratedDeriv_le_of_forall_mem_sphere_norm_le _ hr hf.diffContOnCl
        fun z hz => by simpa [mem_sphere_zero_iff_norm.1 hz] using h z
    have hr (r : ℝ) (hr : 0 < r) : c * (A * (1 + r) ^ n) / r ^ (n + (m + 1)) =
        c * A * (r⁻¹ + 1) ^ n * r⁻¹ ^ (m + 1) := by
      have : r⁻¹ + 1 = (1 + r) * r⁻¹ := by field_simp
      rw [this, mul_pow, pow_add r, inv_pow, inv_pow, div_eq_mul_inv, mul_inv]
      ring
    have hi := tendsto_inv_atTop_zero (𝕜 := ℝ)
    have hl : Tendsto (fun r : ℝ => c * A * (r⁻¹ + 1) ^ n * r⁻¹ ^ (m + 1))
        atTop (𝓝 0) := by
      simpa using (((hi.add_const 1).pow n).const_mul (c * A)).mul (hi.pow (m + 1))
    refine norm_le_zero_iff.1 (ge_of_tendsto hl ?_)
    filter_upwards [eventually_gt_atTop 0] with r h0
    exact (hb r h0).trans_eq (hr r h0)
  refine ⟨∑ k ∈ Finset.range (n + 1),
    Polynomial.C ((k.factorial : ℂ)⁻¹ * iteratedDeriv k f 0) * X ^ k, ?_, fun z => ?_⟩
  · refine natDegree_sum_le_of_forall_le _ _ fun k hk => ?_
    exact (natDegree_C_mul_X_pow_le _ _).trans (by simpa [Nat.lt_succ_iff] using hk)
  · rw [← taylorSeries_eq_of_entire' (c := 0) z hf, eval_finsetSum,
      tsum_eq_sum (s := Finset.range (n + 1))]
    · exact Finset.sum_congr rfl fun k _ => by simp
    · intro k hk
      obtain ⟨m, rfl⟩ := Nat.exists_eq_add_of_le (not_lt.1 (mt Finset.mem_range.2 hk))
      rw [add_assoc, add_comm 1 m, hd m]
      simp

/-- Two holomorphic functions off 0 that agree on the unit circle are equal. -/
theorem eq_of_circle {F H : ℂ → ℂ} (hF : DifferentiableOn ℂ F {0}ᶜ)
    (hH : DifferentiableOn ℂ H {0}ᶜ) (h : ∀ t : ℂ, ‖t‖ = 1 → F t = H t) :
    ∀ z, z ≠ 0 → F z = H z := by
  have ho : IsOpen ({0}ᶜ : Set ℂ) := isOpen_compl_singleton
  have hc : IsPreconnected ({0}ᶜ : Set ℂ) :=
    (isConnected_compl_singleton_of_one_lt_rank
      (rank_real_complex ▸ Cardinal.one_lt_two) 0).isPreconnected
  have hd : HasDerivAt (fun s : ℝ => cexp (s * I)) I 0 := by
    simpa using ((hasDerivAt_id (0 : ℝ)).ofReal_comp.mul_const I).cexp
  have ht : Tendsto (fun s : ℝ => cexp (s * I)) (𝓝[≠] 0) (𝓝[≠] 1) := by
    simpa using hd.tendsto_nhdsNE I_ne_zero
  have hf : ∃ᶠ t in 𝓝[≠] (1 : ℂ), F t = H t :=
    ht.frequently
      (Eventually.of_forall fun s : ℝ => h _ (norm_exp_ofReal_mul_I s)).frequently
  intro z hz
  exact (hF.analyticOnNhd ho).eqOn_of_preconnected_of_frequently_eq
    (hH.analyticOnNhd ho) hc (by simp) hf hz

theorem differentiableOn_pow_mul_inv {g : ℂ → ℂ} (hg : Differentiable ℂ g)
    (n : ℕ) :
    DifferentiableOn ℂ (fun z => z ^ n * g z⁻¹) {0}ᶜ :=
  (differentiable_id.pow n).differentiableOn.mul
    (hg.comp_differentiableOn (differentiableOn_id.inv fun _ hz => hz))

/-- Part 2. -/
theorem poly_of_circle {f g : ℂ → ℂ} (hf : Differentiable ℂ f)
    (hg : Differentiable ℂ g) {n : ℕ}
    (h : ∀ t : ℂ, ‖t‖ = 1 → f t = t ^ n * g t⁻¹) :
    ∃ p : ℂ[X], p.natDegree ≤ n ∧ ∀ z, f z = p.eval z := by
  have hfg := eq_of_circle hf.differentiableOn (differentiableOn_pow_mul_inv hg n) h
  obtain ⟨M, hM⟩ := (isCompact_closedBall (0 : ℂ) 1).exists_bound_of_continuousOn
    hf.continuous.continuousOn
  obtain ⟨N, hN⟩ := (isCompact_closedBall (0 : ℂ) 1).exists_bound_of_continuousOn
    hg.continuous.continuousOn
  have hM0 : 0 ≤ M := (norm_nonneg _).trans (hM 0 (by simp))
  have hN0 : 0 ≤ N := (norm_nonneg _).trans (hN 0 (by simp))
  refine poly_of_growth hf (A := M + N) fun z => ?_
  have hp : 1 ≤ (1 + ‖z‖) ^ n := one_le_pow₀ (by linarith [norm_nonneg z])
  rcases le_total ‖z‖ 1 with hz | hz
  · calc ‖f z‖ ≤ M := hM z (by simpa using hz)
      _ ≤ (M + N) * 1 := by linarith
      _ ≤ _ := by gcongr
  · have hz0 : z ≠ 0 := norm_pos_iff.1 (by linarith)
    rw [hfg z hz0, norm_mul, norm_pow, mul_comm]
    gcongr
    · exact (hN _ (by simpa using inv_le_one_of_one_le₀ hz)).trans (by linarith)
    · linarith

/-- Part 3. -/
theorem zero_of_circle {f g : ℂ → ℂ} (hf : Differentiable ℂ f)
    (hg : Differentiable ℂ g) {n : ℕ}
    (hn : n ≠ 0) (h : ∀ t : ℂ, ‖t‖ = 1 → t ^ n * f t = g t⁻¹) : ∀ z, f z = 0 := by
  obtain ⟨p, hp, hpe⟩ := poly_of_circle (n := 0) ((differentiable_id.pow n).mul hf) hg
    (by simpa using h)
  obtain ⟨c, rfl⟩ := natDegree_eq_zero.1 (Nat.le_zero.1 hp)
  have hc : c = 0 := by simpa [hn] using (hpe 0).symm
  have h0 (z : ℂ) (hz : z ≠ 0) : f z = 0 := by simpa [hc, hz, hn] using hpe z
  have : f = fun _ => 0 := hf.continuous.ext_on (dense_compl_singleton 0) continuous_const h0
  exact fun z => congrFun this z
```

*Kâğıt üzerinde.* $\Phi$, $G(t) = t^\kappa$ için $\infty$'da sınırlı olan bir çözüm olsun. Burada çemberin içinde $X = 1$, dışında $X = z^{-\kappa}$'dır. İçeride $f = \Phi$ ve dışarıda $f = z^\kappa \Phi$ olsun. $\Phi^+ = t^\kappa \Phi^-$ olduğundan çember üzerindeki limitler eşittir. @lem:plem-glue gereğince $f$ bir tam fonksiyondur. $0 < |w| < 1$ için $g(w) = \Phi(\frac1w)$ ve $|w| > 1$ için $g(w) = w^\kappa \Phi(\frac1w)$ olsun. Çember üzerinde bu limitler de eşittir. $w = 0$ noktası kaldırılabilir bir tekil noktadır, çünkü $\Phi$, $\infty$'da sınırlıdır. Demek ki $g$ bir tam fonksiyondur. Çember üzerinde $f(t) = \Phi^+(t)$ ve $g(\frac1t) = \Phi^-(t)$'dir ve problemin denklemi $f(t) = t^\kappa g(\frac1t)$'dir.

- $\kappa = n \ge 0$ için madde 2, $f$'nin derecesi en çok $n$ olan bir polinom olduğunu söyler. Tersine, böyle her polinom $\Phi = Xf$ çözümünü verir. Demek ki boyut $n + 1 = \kappa + 1$'dir.
- $\kappa = -n < 0$ için denklem $t^n f(t) = g(\frac1t)$'dir. Madde 3, $f = 0$ der ve o zaman $\Phi = 0$'dır. Demek ki boyut 0'dır.

Bu, @thm:rhpr-homogeneous içindeki madde 2'nin sayımıdır.
:::
