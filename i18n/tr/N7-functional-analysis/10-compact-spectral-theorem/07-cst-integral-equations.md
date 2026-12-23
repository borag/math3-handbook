---
title: "İntegral denklemleri ve Weyl yasası"
source: content/N7-functional-analysis/10-compact-spectral-theorem/07-cst-integral-equations.md
source_hash: "d1f61e34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 9, kompakt $T$ için $f - \lambda T f = g$ denklemini, $f$ için bir formül vermeden, Fredholm alternatifiyle çözdü. Öz-eşlenik bir $T$ için formülü özfonksiyonlar verir.

## Hilbert-Schmidt teoremi

::: theorem thm:cst-hilbert-schmidt-solution (Hilbert-Schmidt teoremi) {lean="none: Mathlib has no integral operators with a kernel on L2 and no uniform expansion of their values in eigenfunctions"}
$k$, $[a, b]^2$ üzerinde sürekli ve $k(y, x) = \overline{k(x, y)}$ olsun. $T$, $L^2[a, b]$ üzerindeki $T_k$ operatörü olsun. $\mu_n$ ve $e_n$, $e_n$'ler sürekli olmak üzere, @thm:cst-spectral teoremindeki gibi olsun.

1. Her $f \in L^2[a, b]$ için $T f = \sum_n \mu_n \langle e_n, f \rangle e_n$ serisi $[a, b]$ üzerinde mutlak ve düzgün yakınsar.
2. $\lambda \in \mathbb{C}$, bütün $n$ için $\lambda \mu_n \ne 1$ olan bir sayı olsun. O zaman her $g \in L^2[a, b]$ için $f - \lambda T f = g$ denkleminin tek bir çözümü vardır ve bu çözüm şudur:
$$ f = g + \lambda \sum_n \frac{\mu_n}{1 - \lambda \mu_n} \, \langle e_n, g \rangle \, e_n . $$ {#eq:cst-solution}
3. Bir $n$ için $\lambda \mu_n = 1$ ise denklemin, ancak ve ancak böyle her $n$ için $\langle e_n, g \rangle = 0$ ise bir çözümü vardır. O zaman çözümler, bu $n$'lerin terimlerinin yerine $e_n$'nin keyfî katları konarak @eq:cst-solution ile verilir.
:::

::: proof
Madde 1 için $M = \max |k|$ olsun, $x$'i sabitleyin ve $k_x(y) = \overline{k(x, y)}$ olsun. O zaman $\langle e_n, k_x \rangle = \overline{T e_n(x)} = \mu_n \overline{e_n(x)}$ olur ve Bessel eşitsizliği $\sum_n \mu_n^2 |e_n(x)|^2 \le \lVert k_x \rVert^2 \le M^2 (b - a)$ verir. Cauchy-Schwarz eşitsizliği gereğince
$$ \sum_{n > N} |\mu_n \langle e_n, f \rangle e_n(x)| \le M \sqrt{b - a} \, \Big( \sum_{n > N} |\langle e_n, f \rangle|^2 \Big)^{1/2} , $$
olur ve bu, $x$'e göre düzgün olarak $0$'a yakınsar. Düzgün limit süreklidir ve @eq:cst-expansion gereğince $L^2$ içinde $T f$'ye eşittir. İkisi de süreklidir, dolayısıyla her noktada aynıdır.

Madde 2 ve 3 için, @thm:cst-spectral teoreminin 3. maddesi gereğince, $g_0 \in \ker T$ ile $g = \sum_n \langle e_n, g \rangle e_n + g_0$ yazın ve aynısını $f$ için yapın. $T e_n = \mu_n e_n$ ve $T f_0 = 0$ olduğundan $f - \lambda T f = g$ denklemi, ancak ve ancak $f_0 = g_0$ ise ve aşağıdaki eşitlik sağlanıyorsa geçerlidir:
$$ (1 - \lambda \mu_n) \langle e_n, f \rangle = \langle e_n, g \rangle \quad \text{şu değerlerin her biri için: } n . $$
Hiçbir $1 - \lambda \mu_n$ çarpanı $0$ değilse bu, her $\langle e_n, f \rangle$'yi belirler. $1/(1 - \lambda \mu_n)$ sayıları $1$'e yakınsar, dolayısıyla sınırlıdır ve $f$ serisi yakınsar. O zaman $1/(1 - \lambda \mu_n) = 1 + \lambda \mu_n / (1 - \lambda \mu_n)$ eşitliği @eq:cst-solution formülünü verir. $1 - \lambda \mu_n = 0$ ise bu $n$'nin denklemi $\langle e_n, g \rangle = 0$ olmasını gerektirir ve $\langle e_n, f \rangle$'yi serbest bırakır.
:::

Buna **Hilbert-Schmidt teoremi** (Hilbert-Schmidt theorem) denir. Bu, özdeğerler göz önüne alınarak yazılmış, Bölüm 9'un Fredholm alternatifidir (@thm:fred-alternative). $1/\lambda$ bir özdeğer ise, @prop:fred-solvability önermesindeki gibi, $g$ onun özuzayına ortogonal olmak zorundadır. Madde 1 gereğince $f - g = \lambda T f$ süreklidir.

$K$ ve $g(x) = x$ için çözümün kapalı bir biçimi vardır. $f - \lambda K f = x$ ise $f = x + \lambda K f$ süreklidir, dolayısıyla $f(0) = 0$ ve $f(1) = 1$ ile $-f'' = \lambda f$ olur. Demek ki $\sin\sqrt\lambda \ne 0$ iken $f = \sin(\sqrt\lambda \, x)/\sin\sqrt\lambda$'dır. Öte yandan $\langle e_n, x \rangle = \sqrt2 (-1)^{n+1}/(n \pi)$'dir ve @eq:cst-solution şunu verir:
$$ \frac{\sin(\sqrt\lambda \, x)}{\sin\sqrt\lambda} = x + \sum_{n=1}^{\infty} \frac{2 \lambda (-1)^{n+1} \sin(n \pi x)}{n \pi (n^2 \pi^2 - \lambda)} . $$
$\lambda = n^2 \pi^2$'de $\langle e_n, x \rangle$ katsayısı $0$ değildir, dolayısıyla çözüm yoktur ve gerçekten de orada $\sin\sqrt\lambda = 0$'dır.

## Tel için Weyl yasası

$N(t)$, $-u'' = \lambda u$, $u(0) = u(1) = 0$ probleminin bir $u \ne 0$ çözümünün olduğu $\lambda \le t$'lerin sayısı olsun. @prop:cst-string gereğince $N(t)$, $K$'nin $\mu_n \ge 1/t$ olan $\mu_n$ özdeğerlerinin sayısıdır.

::: proposition prop:cst-weyl-string (Tel için Weyl yasası)
$t \ge 0$ için $N(t) = \lfloor \sqrt{t} / \pi \rfloor$'dir. Özel olarak $t \to \infty$ iken $N(t) / \sqrt{t} \to 1/\pi$ olur.
:::

::: proof
Özdeğerler $n \ge 1$ için $n^2 \pi^2$'dir ve ancak ve ancak $n \le \sqrt{t}/\pi$ ise $n^2 \pi^2 \le t$ olur. O zaman $\sqrt t/\pi - 1 < N(t) \le \sqrt t/\pi$ olur.
:::

::: lean prop:cst-weyl-string
:::

@fig:cst-weyl içindeki resim sayma fonksiyonunu, $\sqrt t/\pi$ çizgisinin altında bir merdiven olarak gösteriyor.

::: figure fig:cst-weyl {fig=n7-cst-weyl width=0.6}
$0 \le t \le 400$ için telin özdeğerlerinin $N(t)$ sayma fonksiyonu (merdiven), her $n^2 \pi^2$'de bir basamakla, $\sqrt{t}/\pi$ eğrisiyle (kesikli) birlikte. Merdiven eğrinin altında, ona $1$'den daha yakın kalır.
:::

Weyl aynı yasayı bir zar için ispatladı. $\Omega$, düzlemde alanı $|\Omega|$ olan sınırlı bir bölge olsun ve $N(t)$, sınırda $u = 0$ ile $-\Delta u = \lambda u$'nun $\lambda \le t$ özdeğerlerini saysın. O zaman şu geçerlidir:
$$ N(t) \sim \frac{|\Omega|}{4 \pi} \, t \quad \text{şu limitte: } t \to \infty . $$ {#eq:cst-weyl}
Bunu ispatsız veriyoruz [@weyl1912]. Weyl, $\Omega$'yı min-max ilkesiyle küçük karelerin birleşimleriyle karşılaştırdı ve @exr:cst-weyl-square yasayı bir kare üzerinde kontrol eder.

::: check chk:cst-integral-equations
1. Hangi $\lambda$ için $f - \lambda K f = \sin(2 \pi x)$'in bir çözümü vardır? Çözümü bulun.
2. Tel için $N(100)$'ü bulun.
3. @eq:cst-solution formülünde, $g(x) = x$ için, $\lambda$, $\pi^2$'ye yakınsarken çözüme ne olur?
:::
