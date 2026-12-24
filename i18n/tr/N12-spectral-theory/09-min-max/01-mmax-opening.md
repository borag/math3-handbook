---
title: "Temel durumu tahmin etmek"
source: content/N12-spectral-theory/09-min-max/01-mmax-opening.md
source_hash: "d21235da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A = -\frac{d^2}{dx^2} + x^4$, $L^2(\mathbb{R})$ üzerinde, @thm:essp-confining teoreminin $V = x^4$ için operatörü olsun. Formu, $Q(A) = \{ u \in H^1(\mathbb{R}) : x^2 u \in L^2 \}$ üzerinde $q(u) = \lVert u' \rVert^2 + \lVert x^2 u \rVert^2$'dir ve spektrumu bir özdeğerler dizisidir. @thm:qfrm-representation teoreminin 1. maddesi gereğince bunların en küçüğü şudur:
$$ \mu_1 = \inf \Big\{ \frac{q(u)}{\lVert u \rVert^2} : u \in Q(A) , \ u \ne 0 \Big\} . $$
Demek ki $Q(A)$'daki her $u \ne 0$ deneme fonksiyonu $\mu_1 \le q(u) / \lVert u \rVert^2$ üst sınırını verir; bu, $u$'nun Rayleigh bölümüdür.

::: example ex:mmax-gaussian (Gauss deneme fonksiyonları)
*Kuartik salınıcı.* $a > 0$ olmak üzere $u_a(x) = e^{-a x^2/2}$ olsun. Kısmi integrasyon $\int x^{2j + 2} e^{-a x^2} \, dx = \frac{2j + 1}{2a} \int x^{2j} e^{-a x^2} \, dx$ verir, dolayısıyla $\lVert x u_a \rVert^2 = \frac{1}{2a} \lVert u_a \rVert^2$ ve $\lVert x^2 u_a \rVert^2 = \frac{3}{4a^2} \lVert u_a \rVert^2$'dir. $u_a' = -a x u_a$ olduğundan
$$ E(a) = \frac{q(u_a)}{\lVert u_a \rVert^2} = \frac{a}{2} + \frac{3}{4a^2} . $$
$E'(a) = \frac12 - \frac{3}{2a^3}$ türevi $a = 3^{1/3}$'te sıfırdır ve orada $E = \frac34 \cdot 3^{1/3} \approx 1.0817$'dir. @sec:krel-computing kısmındaki $\mu_1 = 1.0603620905$ gerçek değeri $\%2$ daha küçüktür.

*Hidrojen.* $H = -\Delta - 1/|x|$, $H^2(\mathbb{R}^3)$ üzerinde olsun (@ex:essp-hydrogen) ve $u_a(x) = e^{-a |x|^2/2}$ olsun. Kutupsal koordinatlarla (@thm:cvar-polar) $\lVert u_a \rVert^2 = (\pi/a)^{3/2}$, $\lVert \nabla u_a \rVert^2 = a^2 \lVert |x| u_a \rVert^2 = \frac{3a}{2} \lVert u_a \rVert^2$ ve $\int |u_a|^2 / |x| \, dx = 4\pi \int_0^\infty r e^{-a r^2} \, dr = 2\pi / a$'dır. Demek ki
$$ \frac{\langle u_a, H u_a \rangle}{\lVert u_a \rVert^2} = \frac{3a}{2} - 2 \sqrt{\frac{a}{\pi}} , $$
ve bu, en küçük değerini $a = \frac{4}{9\pi}$'de alır; bu değer $-\frac{2}{3\pi} \approx -0.2122$'dir. @eq:qfrm-bottom gereğince $\inf \sigma(H) \le -0.2122$'dir. $\sigma_{ess}(H) = [0, \infty)$ olduğundan spektrumun alt ucu bir özdeğerdir. Bu özdeğer $-\frac14$'tür, özfonksiyonu $e^{-|x|/2}$'dir (Bölüm 10) ve $0$'da ve sonsuzda biçimi yanlış olan Gauss fonksiyonu onu $\%15$ farkla kaçırır (@fig:mmax-opening).
:::

Geriye üç soru kalır. Daha yüksek özdeğerler için, onların altındaki özfonksiyonlar bilinmediğinde, benzer bir kural var mıdır? Alt sınırları nasıl elde ederiz? Ve esas spektrum, hidrojendeki gibi, $0$'da başladığında, onun altında kaç özdeğer vardır? Birincisini min-maks ilkesi, ikincisini Temple eşitsizliği cevaplar ve Glazman lemması üçüncüsünü bir deneme fonksiyonu arayışına dönüştürür.

::: check chk:mmax-opening
1. Tek fonksiyon olan $x e^{-ax^2/2}$ deneme fonksiyonunun, $-\frac{d^2}{dx^2} + x^4$ için Rayleigh bölümünün $\frac{3a}{2} + \frac{15}{4a^2}$ olduğunu gösterin ve bunun en küçük değerini bulun.
2. Bir tane deneme fonksiyonu yalnızca $\mu_1$'i sınırlar. Boyutu $2$ olan hangi alt uzay $\mu_2 \le 3.85$ vermelidir ve neden?
:::
