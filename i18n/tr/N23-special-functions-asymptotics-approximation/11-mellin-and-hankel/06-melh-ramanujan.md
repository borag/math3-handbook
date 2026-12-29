---
title: Ramanujan ana teoremi
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/06-melh-ramanujan.md
source_hash: "b6a551d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir fonksiyona dönüşen katsayılar

0 yakınında $\Phi(x) = \sum_{k \ge 0} \varphi(k) (-x)^k$ olduğunu varsayalım. @thm:melh-direct gereğince $\Phi$'nin dönüşümünün, varsa, $s = -k$'de rezidüsü $(-1)^k \varphi(k)$ olan bir kutbu vardır. $\frac{\pi}{\sin \pi s}$ fonksiyonunun oradaki rezidüsü $(-1)^k$'dir. Demek ki $\varphi(k)$ katsayıları karmaşık değişkenli bir $\varphi$ fonksiyonunun değerleriyse, $\frac{\pi}{\sin \pi s} \varphi(-s)$ çarpımının kutupları ve rezidüleri doğrudur. Bu çarpım $\Phi$'nin dönüşümü müdür? Ramanujan bu kuralı büyük başarıyla kullandı. Kural, $\varphi$'nin büyümesi üzerine bir koşul altında doğrudur ve o koşul olmadan yanlış olabilir.

::: theorem thm:melh-ramanujan (Ramanujan ana teoremi) {lean="none: Mathlib has no theorem of this kind for mellin"}
$0 < \delta < 1$ olsun ve $\varphi$, $\operatorname{Re} s > -\delta$ için holomorf olsun. Şunu sağlayan $C$, $P$ ve $0 \le A < \pi$ gerçek sayıları var olsun:
$$ |\varphi(u + iv)| \le C \, e^{Pu + A|v|} \qquad (u > -\delta, \; v \in \mathbb{R}) . $$ {#eq:melh-ramanujan-bound}
O zaman $\sum_{k \ge 0} \varphi(k) (-x)^k$ serisi $0 < x < e^{-P}$ için yakınsar. Toplamının $|\operatorname{Arg} x| < \pi - A$ sektöründe holomorf olan tam olarak bir $\Phi$ devamı vardır. $0 < \operatorname{Re} s < \delta$ için $\Phi$'nin Mellin dönüşümü mutlak yakınsar ve
$$ \int_0^\infty x^{s-1} \, \Phi(x) \, dx = \frac{\pi}{\sin \pi s} \, \varphi(-s) . $$ {#eq:melh-ramanujan}
:::

Adı **Ramanujan ana teoremi**dir (Ramanujan's master theorem). İspatın üç adımı vardır. Önce $\Phi$'yi, @eq:melh-ramanujan eşitliğinin sağ tarafının, $0 < c < \delta$ olan bir $\operatorname{Re} s = c$ doğrusu üzerindeki ters Mellin integraliyle tanımlar ve onun sektörde holomorf olduğunu görürüz. Sonra doğruyu $\frac{\pi}{\sin \pi s}$'nin $0, -1, -2, \dots$ kutuplarının üzerinden sola kaydırır ve seriyi elde ederiz, bkz. @fig:melh-ramanujan. Son olarak Fourier ters dönüşüm teoremiyle dönüşüme geri döneriz.

::: figure fig:melh-ramanujan {fig=n23-melh-ramanujan width=0.85}
@thm:melh-ramanujan teoreminin ispatındaki yollar. Boyalı $\operatorname{Re} s < \delta$ yarı düzleminde $\varphi(-s)$ fonksiyonu holomorftur, burada $\delta = 0.6$ içindir. $\operatorname{Re} s = c$ doğrusu $\operatorname{Re} s = -N - \frac12$'ye kayar, burada $N = 3$ içindir, ve $\frac{\pi}{\sin \pi s}$'nin $0, -1, -2, -3$ kutuplarını geçer. $-k$'deki rezidü $\varphi(k) (-x)^k$'dir.
:::

::: proof
$|\varphi(k)| \le C e^{Pk}$ olduğundan seri $0 < x < e^{-P}$ için yakınsar. $F(s) = \frac{\pi}{\sin \pi s} \varphi(-s)$ olsun. $F$, $\operatorname{Re} s < \delta$ için meromorftur ve yalnızca $0, -1, -2, \dots$ noktalarında kutbu olabilir, bunlar basittir. $s = \sigma + it$ için şunu kullanırız:
$$ |\varphi(-s)| \le C \, e^{-P\sigma + A|t|} , \qquad |\sin \pi s|^2 = \sin^2 \pi\sigma + \sinh^2 \pi t . $$ {#eq:melh-sine}

*Adım 1.* $0 < c < \delta$ ve
$$ \Phi_c(x) = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} F(s) \, x^{-s} \, ds = \frac{1}{2\pi} \int_{-\infty}^\infty F(c + it) \, x^{-c - it} \, dt . $$ {#eq:melh-ramanujan-line}
olsun. Doğru üzerinde $|F(c + it)|$ en çok bir sabit çarpı $e^{-(\pi - A)|t|}$'dir. $|\theta| < \pi$ olan $x = \varrho e^{i\theta}$ için $|x^{-c-it}| = \varrho^{-c} e^{\theta t}$'dir. Demek ki $|\theta| \le \pi - A - \varepsilon$ için integrand modülce en çok bir sabit çarpı $\varrho^{-c} e^{-\varepsilon|t|}$'dir. Sektörün kompakt alt kümelerinde bu, $x$'e bağlı olmayan bir sınırdır. $t > 0$'a ve $t < 0$'a uygulanan @lem:gmfn-parameter gereğince $\Phi_c$ sektörde holomorftur. Gerçek $x > 0$ için
$$ |\Phi_c(x)| \le C_c \, x^{-c} . $$ {#eq:melh-ramanujan-size}
Fonksiyon $c$'ye bağlı değildir. $0 < c < c' < \delta$ için iki doğru arasında $F$'nin kutbu yoktur ve @eq:melh-sine gereğince $\pm T$ yüksekliğindeki yatay kenarlar üzerindeki integraller 0'a yakınsar. Bu fonksiyon için $\Phi$ yazarız.

*Adım 2.* $0 < x < e^{-P}$ olsun ve $N \ge 0$ bir tam sayı olsun. Doğruyu $\operatorname{Re} s = -N - \frac12$'ye kaydırırız. Yatay kenarlar üzerindeki integraller önceki gibi 0'a yakınsar. Doğruların arasındaki kutuplar $0, -1, \dots, -N$'dir ve $F(s) x^{-s}$'nin $-k$'deki rezidüsü $(-1)^k \varphi(k) x^k$'dir. Yeni doğru üzerinde @eq:melh-sine gereğince $|\sin \pi s| = \cosh \pi t$'dir, dolayısıyla
$$ \Big| \Phi(x) - \sum_{k=0}^{N} \varphi(k) (-x)^k \Big| \le \big( x e^P \big)^{N + 1/2} \, \frac{C}{2} \int_{-\infty}^\infty \frac{e^{A|t|}}{\cosh \pi t} \, dt . $$
$A < \pi$ olduğundan integral sonludur ve $N$'ye bağlı değildir. $x e^P < 1$ olduğundan sağ taraf 0'a yakınsar. Demek ki $\Phi$, $(0, e^{-P})$ üzerinde serinin toplamıdır. [[identity-theorem]] (@thm:cif-identity) gereğince bu toplamın sektöre başka hiçbir holomorf devamı yoktur.

*Adım 3.* $0 < \operatorname{Re} s < \delta$ olsun ve $0 < c' < \operatorname{Re} s < c'' < \delta$ olsun. @eq:melh-ramanujan-size gereğince $x \to 0+$ iken $\Phi(x) = O(x^{-c'})$ ve $x \to \infty$ iken $\Phi(x) = O(x^{-c''})$'dür. Demek ki @prop:melh-strip gereğince $\Phi^*(s)$ mutlak yakınsar. $c = \operatorname{Re} s$, $k(\xi) = F(c + 2\pi i \xi)$ ve $h(u) = \Phi(e^{-u}) e^{-cu}$ olsun. $t = 2\pi\xi$ ile @eq:melh-ramanujan-line şunu söyler:
$$ h(u) = \int_{-\infty}^\infty k(\xi) \, e^{2\pi i u \xi} \, d\xi = \hat k(-u) . $$
$k$ fonksiyonu sürekli ve integrallenebilirdir, $h$ integrallenebilir olduğundan $\hat k$ da integrallenebilirdir. Demek ki @thm:ftr-inversion teoreminin 2. maddesi gereğince her $\xi$ için
$$ k(\xi) = \int_{-\infty}^\infty \hat k(u) \, e^{2\pi i u\xi} \, du = \int_{-\infty}^\infty h(u) \, e^{-2\pi i u\xi} \, du = \hat h(\xi) . $$
@eq:melh-fourier gereğince $\hat h(\xi) = \Phi^*(c + 2\pi i\xi)$'dir. Bu, @eq:melh-ramanujan eşitliğidir.
:::

@eq:melh-ramanujan formülü daha geniş bir şeritte geçerli olabilir. $\Phi$'nin dönüşümü $0 < \operatorname{Re} s < b$ için yakınsarsa ve $\varphi(-s)$ bu şeride devam ederse, özdeşlik teoremi gereğince iki taraf orada eşittir.

::: example ex:melh-master (İki $\varphi$ fonksiyonu)
$\varphi(s) = 1$ olsun. O zaman $C = 1$, $P = 0$, $A = 0$'dır ve $\delta$, 1'in altındaki herhangi bir sayıdır. Seri $\sum (-x)^k$'dir, dolayısıyla $\Phi(x) = \frac{1}{1 + x}$'tir ve dönüşümü $0 < \operatorname{Re} s < 1$ için $\frac{\pi}{\sin \pi s}$'dir. $s = 0.3$ için bu şunu söyler:
$$ \int_0^\infty \frac{x^{-0.7}}{1 + x} \, dx = \frac{\pi}{\sin(0.3 \, \pi)} = 3.8832220775 . $$

$\varphi(s) = \frac{1}{\Gamma(1 + s)}$ ve $\delta = \frac12$ olsun. @eq:melh-ramanujan-bound sınırına ihtiyacımız vardır. $z = 1 + s = 1 + u + iv$ olsun, dolayısıyla $\operatorname{Re} z > \frac12$'dir. $m = 1$ ile @thm:eums-stirling ve onun $R_1$ için olan, burada en çok $\frac13$ olan sınırı gereğince
$$ \ln \frac{1}{|\Gamma(z)|} \le -\big( u + \tfrac12 \big) \ln |z| + v \operatorname{Arg} z + 1 + u + \tfrac13 . $$
Burada $u + \frac12 > 0$'dır. $|z| \ge 1$ için ilk terim en çok 0, $\frac12 < |z| < 1$ için en çok $\frac12 \ln 2$'dir. $|{\operatorname{Arg} z}| < \frac\pi2$ olduğundan @eq:melh-ramanujan-bound, $P = 1$ ve $A = \frac\pi2$ ile sağlanır. Şimdi $\Phi(x) = \sum \frac{(-x)^k}{k!} = e^{-x}$'tir ve teorem, yansıma formülünü de kullanarak, şunu verir:
$$ \int_0^\infty x^{s-1} e^{-x} \, dx = \frac{\pi}{\sin (\pi s) \, \Gamma(1 - s)} = \Gamma(s) \qquad (0 < \operatorname{Re} s < \tfrac12) , $$
Bu yine Euler integralidir.
:::

::: pitfall pit:melh-ramanujan (Biçimsel kullanım yanlış olabilir)
$\varphi(s) = \sin \pi s$ olsun. Bütün $\varphi(k)$ katsayıları 0'dır, dolayısıyla $\Phi = 0$'dır ve @eq:melh-ramanujan eşitliğinin sol tarafı 0'dır. Sağ taraf $\frac{\pi}{\sin \pi s} \sin(-\pi s) = -\pi$'dir. Fonksiyon sınırı $P = 0$ ve $A = \pi$ ile sağlar, oysa yalnızca $A < \pi$'ye izin vardır. Teorem bu bakımdan keskindir.
:::

$\varphi(k)$ sayıları bir $\varphi$ fonksiyonunu belirlemez, çünkü $\sin \pi s$'nin bir katı eklenebilir. Teorem, bu sayıların onu @eq:melh-ramanujan-bound sınırını sağlayan fonksiyonlar arasında belirlediğini gösterir. Bütün $k \ge 0$ için $\varphi(k) = 0$ ise $\Phi = 0$'dır, dolayısıyla $0 < \operatorname{Re} s < \delta$ için $\varphi(-s) = 0$'dır ve özdeşlik teoremi gereğince $\varphi = 0$'dır. Bu, Carlson'ın bir teoreminin bir biçimidir.

::: check chk:melh-ramanujan
1. $\varphi(s) = \frac{1}{2s + 1}$'i kullanarak $\frac{\arctan \sqrt x}{\sqrt x}$'in Mellin dönüşümünü bulun.
2. $\varphi(s) = 2^s$ fonksiyonu koşulları hangi $P$ ve $A$ ile sağlar? Teoremi onun için doğrudan kontrol edin.
3. Teoremi $\varphi(s) = \Gamma(1 + s)$ ile kullanabilir misiniz? Seride yanlış olan nedir?
:::
