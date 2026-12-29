---
title: Mellin dönüşümü
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/02-melh-transform.md
source_hash: "ed153cc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım ve şerit

Bir $f \colon (0, \infty) \to \mathbb{C}$ fonksiyonu ölçülebilirse ve $0 < \alpha < \beta < \infty$ olan her $[\alpha, \beta]$ aralığında integrallenebilirse *yerel integrallenebilir*dir. 0 yakınında ya da $\infty$ yakınında hiçbir şey istenmez.

::: definition def:melh-transform (Mellin dönüşümü) {lean="none: Mathlib has the transform as mellin and its convergence as MellinConvergent; the tie comes with the Lean file of the volume"}
$f$, $(0, \infty)$ üzerinde yerel integrallenebilir olsun. Onun **Mellin dönüşümü** (Mellin transform) şudur:
$$ f^*(s) = \int_0^\infty f(x) \, x^{s-1} \, dx $$ {#eq:melh-transform}
Bu, integralin mutlak yakınsadığı her $s \in \mathbb{C}$ için tanımlıdır. Bir $a < \operatorname{Re} s < b$ açık şeridinin bütün noktaları bu türdense ve burada $-\infty \le a < b \le \infty$ ise, böyle en büyük şeride $f$ için **temel şerit** (fundamental strip) denir.
:::

Buradaki yıldız, dönüşümün adının bir parçasıdır. Bir eşlenik değildir, bir eşlenik operatör de değildir. $|x^{s-1}| = x^{\operatorname{Re} s - 1}$ olduğundan mutlak yakınsaklık yalnızca $\sigma = \operatorname{Re} s$'ye bağlıdır. $\sigma_1 \le \sigma \le \sigma_2$ için
$$ x^{\sigma - 1} \le x^{\sigma_1 - 1} + x^{\sigma_2 - 1} , $$ {#eq:melh-convex}
geçerlidir, çünkü $x \le 1$ için sağdaki birinci terim, $x \ge 1$ için ikinci terim en az sol taraf kadardır. Demek ki iyi $\sigma$'ların kümesi bir aralıktır ve “en büyük şerit” sözünün bir anlamı vardır. Aralığın uç noktaları iyi olabilir ya da olmayabilir; şeride ait değildirler.

::: proposition prop:melh-strip (Yakınsaklık ve holomorfluk) {lean="none: Mathlib has the holomorphy as mellin_differentiableAt_of_isBigO_rpow; the tie comes with the Lean file of the volume"}
$f$, $(0, \infty)$ üzerinde yerel integrallenebilir olsun.

1. $a < b$ gerçek sayılar olsun ve $x \to 0+$ iken $f(x) = O(x^{-a})$, $x \to \infty$ iken $f(x) = O(x^{-b})$ olsun. O zaman @eq:melh-transform integrali $a < \operatorname{Re} s < b$ için mutlak yakınsar.
2. Temel şeritte $f^*$ holomorftur ve $(f^*)'(s) = \int_0^\infty f(x) \ln x \; x^{s-1} \, dx$'tir. Temel şeridin içindeki her kapalı $\sigma_1 \le \operatorname{Re} s \le \sigma_2$ şeridinde $f^*$ sınırlıdır.
:::

::: proof
*Madde 1.* $\sigma = \operatorname{Re} s$ olsun. $x \le \alpha$ için $|f(x)| \le C x^{-a}$ ve $x \ge \beta$ için $|f(x)| \le C x^{-b}$ olan $0 < \alpha < \beta$ ve $C$ vardır. $\sigma > a$ ve $\sigma < b$ olduğundan $x^{\sigma - a - 1}$'in $(0, \alpha)$ üzerindeki ve $x^{\sigma - b - 1}$'in $(\beta, \infty)$ üzerindeki integralleri sonludur. $[\alpha, \beta]$ üzerinde $f$ fonksiyonu integrallenebilirdir ve $x^{\sigma - 1}$ sınırlıdır.

*Madde 2.* $\sigma_1 \le \operatorname{Re} s \le \sigma_2$ için integrand, @eq:melh-convex gereğince, mutlak değerce en çok $|f(x)| (x^{\sigma_1 - 1} + x^{\sigma_2 - 1})$'dir. Bu fonksiyon integrallenebilirdir ve $s$'ye bağlı değildir. $f^*$'ı sınırlar ve @lem:gmfn-parameter gereğince $f^*$ holomorftur ve integral altında türevi alınabilir.
:::

Demek ki 0'daki davranış şeridin sol ucunu, $\infty$'daki davranış ise sağ ucunu belirler. $\infty$'da küçük olan bir fonksiyonun şeridi sağa doğru uzağa gider. @fig:melh-strips altı şerit gösteriyor.

::: figure fig:melh-strips {fig=n23-melh-strips width=0.85}
Altı fonksiyonun temel şeritleri, $\operatorname{Re} s$ için aralıklar olarak. İçi boş bir çember, şeride ait olmayan bir uçtur ve bir ok, şeridin bu yanda bir ucunun olmadığı anlamına gelir. Sol ucu $x$'in 0'daki kuvveti, sağ ucu ise $\infty$'daki kuvveti verir.
:::

Bir $x^\lambda$ kuvvetinin Mellin dönüşümü yoktur: integral 0 yakınında $\operatorname{Re} s > -\lambda$, $\infty$ yakınında ise $\operatorname{Re} s < -\lambda$ gerektirir.

## Kurallar ve bir tablo

$f$'nin ve $g$'nin dönüşümleri $f^*$ ve $g^*$ olsun. Tablodaki kurallar bir değişken değiştirmesinden ya da bir kısmi integrasyondan çıkar.

| Fonksiyon | Dönüşüm | Koşul |
| --- | --- | --- |
| $f(\lambda x)$ | $\lambda^{-s} f^*(s)$ | $\lambda > 0$ |
| $x^c f(x)$ | $f^*(s + c)$ | $c \in \mathbb{C}$ |
| $f(x^p)$ | $\frac{1}{\lvert p \rvert} f^*\big( \frac sp \big)$ | $p$ gerçek, $p \ne 0$ |
| $f(x) \ln x$ | $(f^*)'(s)$ | $s$ temel şeritte |
| $x f'(x)$ | $-s f^*(s)$ | aşağıya bakın |
| $\int_0^\infty f(y) \, g\big( \frac xy \big) \, \frac{dy}{y}$ | $f^*(s) \, g^*(s)$ | $s$, $f$ için ve $g$ için iyi |

Her satır, sağ tarafındaki dönüşümün mutlak yakınsadığı $s$ noktalarında geçerlidir. Birinci ve üçüncü satır için @exr:melh-rules alıştırmasına bakın. $p = -1$ ile üçüncü satır, $f(\frac1x)$'in dönüşümünün $f^*(-s)$ olduğunu söyler. Demek ki $0$ ve $\infty$ yer değiştirir ve bir uç hakkındaki her ifade öteki uç hakkında bir ifade verir.

*Türev kuralı,* $x f'(x)$. $f$ sürekli türevlenebilir olsun ve $f$'nin ve $x f'(x)$'in dönüşümleri $s$'de mutlak yakınsasın. $f(x) x^s$'nin türevi $(x f'(x) + s f(x)) x^{s-1}$'dir ve bu integrallenebilirdir. Demek ki $f(x) x^s$'nin $x \to 0+$ iken ve $x \to \infty$ iken limitleri vardır. İki limit de 0'dır, çünkü yoksa $|f(x) x^{s-1}|$ bu ucun yakınında en az $\frac{\varepsilon}{x}$ olurdu ve integrali sonsuz olurdu. Dolayısıyla $\int_0^\infty (x f' + s f) x^{s-1} \, dx = 0$'dır.

*Çarpım kuralı.* $\sigma = \operatorname{Re} s$ olsun. İçteki integralde $x = yz$ ile @thm:fub-tonelli şunu verir:
$$ \int_0^\infty \int_0^\infty |f(y)| \, \Big| g \Big( \frac xy \Big) \Big| \, x^{\sigma - 1} \, dx \, \frac{dy}{y} = \int_0^\infty |f(y)| \, y^{\sigma - 1} \, dy \int_0^\infty |g(z)| \, z^{\sigma - 1} \, dz < \infty . $$
Demek ki $y$ üzerindeki integral hemen her $x$ için mutlak yakınsar. @thm:fub-fubini gereğince modülsüz aynı hesap $f^*(s) g^*(s)$'yi verir.

Bilinmesi gereken ilk dönüşümler şunlardır.

| $f(x)$ | $f^*(s)$ | Temel şerit |
| --- | --- | --- |
| $e^{-x}$ | $\Gamma(s)$ | $\operatorname{Re} s > 0$ |
| $\frac{1}{1 + x}$ | $\frac{\pi}{\sin \pi s}$ | $0 < \operatorname{Re} s < 1$ |
| $\frac{1}{1 + x^2}$ | $\frac{\pi}{2 \sin (\pi s/2)}$ | $0 < \operatorname{Re} s < 2$ |
| $\frac{1}{e^x - 1}$ | $\Gamma(s) \zeta(s)$ | $\operatorname{Re} s > 1$ |

İlk ikisi @exr:melh-two alıştırmasıdır. Üçüncüsü ikincisinden $p = 2$ ile çıkar. Sonuncusu için $\frac{1}{e^x - 1} = \sum_{n \ge 1} e^{-nx}$ yazar ve @sec:melh-opening kısmındaki gibi terim terim integral alırız.

::: pitfall pit:melh-strip (Bir dönüşüm, bir şeritle birlikte bir fonksiyondur)
$f(x) = \frac{1}{1 + x}$ ve $g(x) = -\frac{x}{1 + x}$ olsun. $c = 1$ ile $x^c f(x)$ kuralı $g^*(s) = -f^*(s + 1) = -\frac{\pi}{\sin \pi(s + 1)} = \frac{\pi}{\sin \pi s}$ verir. Demek ki $f$'nin ve $g$'nin formülü aynıdır, ama bu formül $f$ için $0 < \operatorname{Re} s < 1$'de, $g$ için ise $-1 < \operatorname{Re} s < 0$'da geçerlidir. İkisinin ortak hiçbir şeridi yoktur. Şeridi verilmeyen formülden fonksiyon bulunamaz.
:::

Burada $g = f - 1$'dir. $1$ sabitinin “dönüşümünün 0 olduğu” söylenebilir, çünkü $(0, 1)$ ve $(1, \infty)$ üzerindeki integralleri farklı yarı düzlemlerde $\frac1s$ ve $-\frac1s$'dir. Bu söyleyişi kullanmayız.

## Logaritmaya göre bir Fourier dönüşümü

$x = e^{-u}$, $dx = -x \, du$ ile, $x$'in bir sayıyla çarpılması $u$'nun bir ötelemesi olur. $s = c + it$ için şunu elde ederiz:
$$ f^*(c + it) = \int_{-\infty}^\infty f(e^{-u}) \, e^{-cu} \, e^{-itu} \, du = \hat h_c \Big( \frac{t}{2\pi} \Big) , \qquad h_c(u) = f(e^{-u}) \, e^{-cu} . $$ {#eq:melh-fourier}
Demek ki her düşey doğru üzerinde Mellin dönüşümü bir [[fourier-transform|Fourier dönüşümüdür]]. $e^{-cu}$ çarpanı, iki uçta da küçük olmayan bir fonksiyonun bedelidir ve şerit, iki kenarı bir yana, $h_c$'nin integrallenebilir olduğu $c$'leri içerir. $u$ değişkenine göre dönüşüm $\int_{-\infty}^\infty e^{-su} f(e^{-u}) \, du$'dur; bu, $[0, \infty)$ yerine bütün doğru üzerindeki Laplace integralidir.

Riemann-Lebesgue lemması (@thm:ftr-riemann-lebesgue) gereğince, şeritteki her $c$ için $|t| \to \infty$ iken $f^*(c + it) \to 0$'dır.

::: check chk:melh-transform
1. $\frac{x^2}{1 + x^5}$'in ve $e^{-1/x}$'in temel şeritlerini bulun.
2. $e^{-1/x}$'in Mellin dönüşümü nedir?
3. $x e^{-x}$'in dönüşümünü iki yolla hesaplayın: $x^c f(x)$ kuralıyla ve $x f'(x)$ kuralıyla.
:::
