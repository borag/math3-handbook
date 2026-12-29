---
title: Yarı doğru üzerinde evrişim
source: content/N24-integral-equations/01-volterra-equations/07-volt-convolution.md
source_hash: "63cc2ecc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılış örneğinde $f(t - s)$ çekirdeği yalnızca geçen süreye bağlıdır. Şimdi bütün $t \ge 0$ için $a(t - s)$ çekirdeklerini inceleriz. Sürekliliği de bırakırız, çünkü birçok yoğunluk sıçrar.

$L^1_{\mathrm{loc}}$, $(0, \infty)$ üzerindeki, her $T > 0$ için $(0, T)$ üzerinde integrallenebilir olan ölçülebilir fonksiyonların kümesi olsun. Hemen her yerde eşit olan fonksiyonlar aynı sayılır. $a, b \in L^1_{\mathrm{loc}}$ için şöyle olsun:
$$ (a * b)(t) = \int_0^t a(t - s) \, b(s) \, ds . $$ {#eq:volt-convolution}
$a$ ve $b$'yi $t < 0$ için 0 ile genişletirsek bu, N6'nın evrişimidir. $t < T$ için yalnızca $(0, T)$ üzerindeki değerlere ihtiyaç duyar. Demek ki @prop:fub-convolution-l1, integralin hemen her $t$ için var olduğunu ve $a * b \in L^1_{\mathrm{loc}}$ olduğunu gösterir. Çarpım değişmeli ve birleşmelidir.

::: definition def:volt-laplace (Laplace dönüşümü) {lean="none: Mathlib has no Laplace transform on a half-line as a function of a complex number"}
$c \in \mathbb{R}$ olsun ve $e^{-ct} a(t)$, $(0, \infty)$ üzerinde integrallenebilir olsun. $a$'nın *Laplace dönüşümü* şudur:
$$ \hat a(z) = \int_0^\infty e^{-zt} \, a(t) \, dt , \qquad \operatorname{Re} z \ge c . $$ {#eq:volt-laplace}
:::

Bize iki kural yeter. $e^{-ct} a$ ve $e^{-ct} b$ integrallenebilirse $e^{-ct}(a * b) = (e^{-ct} a) * (e^{-ct} b)$ olduğundan $e^{-ct} (a * b)$ de integrallenebilirdir ve Fubini teoremi gereğince
$$ \widehat{a * b}(z) = \hat a(z) \, \hat b(z) \qquad (\operatorname{Re} z \ge c) $$ {#eq:volt-laplace-product}
geçerlidir. $\operatorname{Re} z = c$ doğrusu üzerinde $\hat a = \hat b$ ise $a = b$'dir. Bu, @cor:ftr-injective sonucudur, çünkü $\hat a(c + 2\pi i \xi)$, $e^{-ct} a(t)$'nin $\xi$'deki Fourier dönüşümüdür.

::: proposition prop:volt-convolution-resolvent (Bir evrişim çekirdeğinin rezolventi) {lean="none: Mathlib has no Volterra equations"}
$a \in L^1_{\mathrm{loc}}$ olsun.

1. $r = a + a * r$ olan tam olarak bir $r \in L^1_{\mathrm{loc}}$ vardır. Buna $a$'nın *rezolventi* denir.
2. Her $g \in L^1_{\mathrm{loc}}$ için $u = g + a * u$ denkleminin $L^1_{\mathrm{loc}}$'de tam olarak bir çözümü vardır ve o, $u = g + r * g$'dir. $g$, $[0, \infty)$ üzerinde sürekliyse $u$ da süreklidir.
3. $\int_0^\infty e^{-ct} |a(t)| \, dt < 1$ olan bir $c \in \mathbb{R}$ alın. O zaman $e^{-ct} r$, $(0, \infty)$ üzerinde integrallenebilirdir ve
$$ \hat r(z) = \frac{\hat a(z)}{1 - \hat a(z)} \qquad (\operatorname{Re} z \ge c) . $$ {#eq:volt-resolvent-transform}
:::

::: proof
$0 < T \le \infty$ ve $c \in \mathbb{R}$ olsun ve $q = \int_0^T e^{-ct} |a(t)| \, dt < 1$ olsun. $X$, $(0, T)$ üzerindeki, $\lVert u \rVert = \int_0^T e^{-ct} |u(t)| \, dt$ normu sonlu olan fonksiyonların uzayı olsun. $u \mapsto e^{-ct} u$ dönüşümü $X$'i $L^1(0, T)$'nin üzerine götürür ve normu korur, dolayısıyla $X$ bir Banach uzayıdır. $e^{-ct} a$ ve $e^{-ct} u$ fonksiyonlarına uygulanan @prop:fub-convolution-l1 gereğince $Au = a * u$ dönüşümü $\lVert Au \rVert \le q \lVert u \rVert$ eşitsizliğini sağlar. Demek ki $\sum \lVert A^n \rVert$ serisi sonludur ve @prop:cmap-neumann gereğince $I - A$, $X$'in birebir örten bir dönüşümüdür.

*Madde 1 ve 2.* $T < \infty$ için $X$ uzayı, denk bir normla $L^1(0, T)$'dir. $c \to \infty$ iken baskın yakınsaklık gereğince $q \to 0$'dır, dolayısıyla $q < 1$ olacak biçimde bir $c$ seçebiliriz. Demek ki her $T < \infty$ ve her $g \in L^1_{\mathrm{loc}}$ için $u = g + a * u$ denkleminin $L^1(0, T)$'de tam olarak bir çözümü vardır. $T' > T$ için olan çözümün $(0, T)$'ye kısıtlanması, $T$ için olan çözümdür. Demek ki bu çözümler birbirine uyar ve $L^1_{\mathrm{loc}}$'de tam olarak bir çözüm oluşturur. $g = a$ seçimi $r$'yi verir. $u = g + r * g$ için $a * u = a * g + (a * r) * g = a * g + (r - a) * g = r * g = u - g$'dir.

$g$ sürekli olsun. $t' \to t$ iken $(r * g)(t') = \int_0^\infty r(s) \, g(t' - s) \mathbf{1}_{\{s < t'\}} \, ds$ integrali baskın yakınsaklık gereğince $(r * g)(t)$'ye yakınsar. Demek ki $u$ süreklidir.

*Madde 3.* Şimdi $T = \infty$ alın. $r = a + a * r$ denkleminin $X$'te bir çözümü vardır ve 1. madde gereğince bu, rezolventtir. Demek ki $e^{-ct} r$ integrallenebilirdir. @eq:volt-laplace-product kuralı $\operatorname{Re} z \ge c$ için $\hat r = \hat a + \hat a \hat r$ verir. Orada $|\hat a(z)| \le q < 1$'dir, dolayısıyla $1 - \hat a(z)$'ye bölebiliriz.
:::

$a$, $[0, \infty)$ üzerinde sürekliyse $r(t - s)$, @thm:volt-resolvent anlamında $a(t - s)$'nin rezolvent çekirdeğidir. Yinelenmiş çekirdekler $k_n(t, s) = a^{*n}(t - s)$'dir; burada $a^{*n} = a * a * \cdots * a$'nın $n$ çarpanı vardır.

::: example ex:volt-lamps-transform (Yeniden lambalar)
$f(t) = t e^{-t}$ olsun. O zaman $\operatorname{Re} z > -1$ için $\hat f(z) = \frac{1}{(1 + z)^2}$'dir. @eq:volt-lamps gereğince $h$ fonksiyonu $f$'nin rezolventidir. $c > 0$ için 3. maddenin hipotezi geçerlidir, çünkü $\int_0^\infty e^{-ct} f = (1 + c)^{-2} < 1$'dir. Demek ki $\operatorname{Re} z > 0$ için
$$ \hat h(z) = \frac{\hat f(z)}{1 - \hat f(z)} = \frac{1}{(1 + z)^2 - 1} = \frac{1}{z (z + 2)} = \frac12 \Big( \frac1z - \frac{1}{z + 2} \Big) . $$ {#eq:volt-lamps-transform}
Bu, $\frac12 (1 - e^{-2t})$'nin dönüşümüdür ve dönüşüm fonksiyonu belirler. Demek ki $h(t) = \frac12 (1 - e^{-2t})$'dir. $\frac12$ limiti $z = 0$'daki kutuptan gelir.
:::

::: example ex:volt-exponential-kernel (Bir üstel fonksiyon)
$\lambda \in \mathbb{C}$ ile $a(t) = \lambda e^{-t}$ olsun. O zaman $\hat a(z) = \frac{\lambda}{1 + z}$ ve $\hat r(z) = \frac{\lambda}{1 + z - \lambda}$'dır, dolayısıyla $r(t) = \lambda e^{(\lambda - 1) t}$'dir. $\lambda = 2$ için rezolvent $2 e^t$'dir ve büyür. $\lambda = -2$ için $-2 e^{-3t}$'dir; oysa her iki durumda da $\int_0^\infty |a| = 2$'dir. Demek ki $r$'nin integrallenebilir olup olmadığına $a$'nın büyüklüğü karar vermez. $1 - \hat a$'nın $z = \lambda - 1$'deki sıfırı karar verir. Burada $\hat a$, integralin yakınsamadığı yerlerde de $\frac{\lambda}{1 + z}$ formülünü gösterir.
:::

::: check chk:volt-convolution
1. $(0, \infty)$ üzerinde $1 * 1$ ve $1 * 1 * 1$'i hesaplayın ve $a = 1$'in rezolventini Laplace dönüşümüyle bulun.
2. $a(t) = e^{t^2}$ olsun. Hiçbir $c$'nin 3. maddenin hipotezini sağlamadığını gösterin. $a$'nın bir rezolventi var mıdır?
3. $a \in L^1_{\mathrm{loc}}$ gerçek ve $a \ge 0$ olsun. $r \ge a$ olduğunu gösterin.
:::
