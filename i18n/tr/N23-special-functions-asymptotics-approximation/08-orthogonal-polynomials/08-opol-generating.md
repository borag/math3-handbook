---
title: Üreteç fonksiyonları
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/08-opol-generating.md
source_hash: "ad367962"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç üreteç fonksiyonu

Merkezden 1 uzaklıktaki bir noktasal yükün, merkezden $r$ uzaklıktaki potansiyeli $\frac{1}{\sqrt{1 - 2xr + r^2}}$'dir; burada $x$, iki yön arasındaki açının kosinüsüdür. Bunu $r$'nin kuvvetlerine açın. Katsayılar, $x$'in Legendre polinomlarıdır. Öteki ailelerin de üreteç fonksiyonları vardır.

Bu kısımda $\lambda$, Gegenbauer polinomlarının indisidir. Christoffel fonksiyonu geçmez.

::: theorem thm:opol-generating (Üreteç fonksiyonları) {lean="none: Mathlib has no generating functions of these families"}
1. $\lambda > -\frac12$, $\lambda \ne 0$, $-1 \le x \le 1$ olsun ve $r$, $|r| < 1$ olan bir karmaşık sayı olsun. O zaman
$$ \sum_{n=0}^\infty C_n^{(\lambda)}(x) \, r^n = (1 - 2xr + r^2)^{-\lambda} . $$ {#eq:opol-gen-gegenbauer}
$x = \cos\theta$ ile sağ taraf, esas kuvvetlerle $(1 - r e^{i\theta})^{-\lambda} (1 - r e^{-i\theta})^{-\lambda}$ demektir. Gerçek $r$ için bu, pozitif bir sayının alışılmış kuvvetidir.
2. $\alpha > -1$, $x \in \mathbb{C}$ olsun ve $r$, $|r| < 1$ olan bir karmaşık sayı olsun. O zaman, esas kuvvetle,
$$ \sum_{n=0}^\infty L_n^{(\alpha)}(x) \, r^n = (1 - r)^{-\alpha-1} \, e^{-xr/(1-r)} . $$ {#eq:opol-gen-laguerre}
3. Bütün karmaşık $x$ ve $r$'ler için
$$ \sum_{n=0}^\infty H_n(x) \, \frac{r^n}{n!} = e^{2xr - r^2} . $$ {#eq:opol-gen-hermite}
:::

::: proof
*Madde 1.* $g(r)$ iki kuvvetin çarpımı olsun. $|r| < 1$ için $1 - r e^{\pm i\theta}$ sayılarının gerçek kısmı pozitiftir, dolayısıyla $g$ birim diskte holomorftur. Gerçek $r$ için iki çarpan birbirinin karmaşık eşleniğidir, dolayısıyla $g(r) = |1 - r e^{i\theta}|^{-2\lambda} = (1 - 2xr + r^2)^{-\lambda}$'dır. $g(r) = \sum c_n r^n$ olsun. Logaritmik türev şunu verir:
$$ (1 - 2xr + r^2) \, g'(r) = 2\lambda \, (x - r) \, g(r) , $$
ve $r^n$'nin katsayıları, $c_0 = 1$ ve $c_{-1} = 0$ ile, şunu verir:
$$ (n + 1) \, c_{n+1} = 2(n + \lambda) \, x \, c_n - (n + 2\lambda - 1) \, c_{n-1} . $$ {#eq:opol-gegenbauer-recurrence}
Demek ki $c_n$, $x$'in, baş katsayısı $k_n = 2^n \frac{(\lambda)_n}{n!} \ne 0$ olan $n$. dereceden bir polinomudur. $k_{n+1}$'e böleriz. $\pi_n = c_n/k_n$ için şunu elde ederiz:
$$ \pi_{n+1} = x \, \pi_n - \frac{(n + 2\lambda - 1) \, k_{n-1}}{(n + 1) \, k_{n+1}} \, \pi_{n-1} = x \, \pi_n - \frac{n (n + 2\lambda - 1)}{4 (n + \lambda)(n + \lambda - 1)} \, \pi_{n-1} \qquad (n \ge 1) . $$
Bu, @sec:opol-classical kısmındaki tablonun sayılarıyla, $(1 - x^2)^{\lambda - 1/2}$ ağırlığı için @eq:opol-monic bağıntısıdır ve $\pi_0 = 1$, $\pi_1 = x$'tir. Demek ki $c_n$, $C_n^{(\lambda)}$'nın bir katıdır. $x = 1$ için $g(r) = (1 - r)^{-2\lambda}$'dır, dolayısıyla $c_n(1) = \frac{(2\lambda)_n}{n!}$'dir (@prop:cps-binomial). Bu, $C_n^{(\lambda)}(1)$'dir ve 0 değildir. Demek ki $c_n = C_n^{(\lambda)}$'dır.

*Madde 2.* @eq:opol-laguerre-sum eşitliğini kullanır ve önce $m = n - k$ üzerinden toplarız:
$$ \sum_{n=0}^\infty r^n \sum_{k=0}^n \frac{(-x)^k}{k!} \cdot \frac{(\alpha + k + 1)_{n-k}}{(n - k)!} = \sum_{k=0}^\infty \frac{(-xr)^k}{k!} \sum_{m=0}^\infty \frac{(\alpha + k + 1)_m}{m!} \, r^m . $$
İçteki toplam $(1 - r)^{-\alpha - k - 1}$'dir (@prop:cps-binomial) ve $k$ üzerinden toplam o zaman @eq:opol-gen-laguerre eşitliğinin sağ tarafıdır. $(\alpha + k + 1)_m$ sayıları pozitiftir. Demek ki $-x$ ve $r$ yerine $|x|$ ve $|r|$ ile aynı hesap, çift serinin mutlak yakınsadığını gösterir. Bu, sıranın değiştirilmesine izin verir (@cor:mct-series-signed).

*Madde 3.* $r \mapsto e^{-(x - r)^2}$ fonksiyonu tamdır. @eq:opol-rodrigues gereğince $r = 0$'daki $n$. mertebeden türevi $(-1)^n \frac{d^n}{dx^n} e^{-x^2} = e^{-x^2} H_n(x)$'tir ve bu, karmaşık $x$ için de geçerlidir. Demek ki kuvvet serisi $e^{-(x-r)^2} = e^{-x^2} \sum H_n(x) \frac{r^n}{n!}$'dir. $e^{x^2}$ ile çarparız.
:::

$\lambda = \frac12$ için 1. madde, potansiyelin açılımıdır:
$$ \frac{1}{\sqrt{1 - 2xr + r^2}} = \sum_{n=0}^\infty P_n(x) \, r^n . $$ {#eq:opol-gen-legendre}

Madde 1'deki çarpım bir sınır da verir. İki çarpanın binom serileri gereğince
$$ C_n^{(\lambda)}(\cos\theta) = \sum_{j+k=n} \frac{(\lambda)_j \, (\lambda)_k}{j! \, k!} \, e^{i(j-k)\theta} . $$ {#eq:opol-gegenbauer-cosines}
$\lambda > 0$ için bütün katsayılar pozitiftir, dolayısıyla mutlak değer en büyük değerini $\theta = 0$'da alır. Demek ki $[-1, 1]$ üzerinde $|C_n^{(\lambda)}(x)| \le C_n^{(\lambda)}(1)$'dir ve özel olarak $|P_n(x)| \le 1$'dir.

::: example ex:opol-potential (Bir dipol ve bir kuadrupol)
Bir eksen üzerinde $h$ yüksekliğine bir $+1$ yükü, $-h$ yüksekliğine bir $-1$ yükü koyun. Başlangıç noktasından uzaklığı $R > h$ olan ve eksenle $\theta$ açısı yapan bir noktada potansiyel şudur:
$$ \frac1R \sum_{n=0}^\infty \big( P_n(\cos\theta) - P_n(-\cos\theta) \big) \Big( \frac hR \Big)^n = \frac{2h \cos\theta}{R^2} + \frac{2h^3 P_3(\cos\theta)}{R^4} + \cdots . $$
İlk terim bir dipolün potansiyelidir. Çift terimler birbirini götürür. $\pm h$'deki iki $+1$ yükü ile 0'daki bir $-2$ yükü, en büyük terim olarak $\frac{2h^2 P_2(\cos\theta)}{R^3}$ terimini bırakır ve bu bir kuadrupoldür. $h = 1$, $R = 5$ ve $\theta = 60°$ için dipolün iki terimi $0.04 - 0.0014 = 0.0386$ verir ve kesin potansiyel $0.03861$'dir.
:::

## Mehler formülü

Şimdi iki Hermite polinomunun çarpımını alıyoruz. Cevap, iki değişkenli bir Gauss fonksiyonudur. $H_n$ için bir integral gerekir.

::: lemma lem:opol-hermite-integral (Hermite polinomları için bir integral) {lean="none: Mathlib has the Hermite polynomials but not this integral"}
Bütün karmaşık $x$'ler ve bütün $n \ge 0$ için
$$ H_n(x) = \frac{2^n}{\sqrt\pi} \int_{-\infty}^\infty (x + it)^n \, e^{-t^2} \, dt . $$ {#eq:opol-hermite-integral}
$s \ge 0$ için $\sum_{n=0}^\infty |H_n(x)| \, \frac{s^n}{n!} \le e^{2|x|s + s^2}$'dir.
:::

::: proof
Sağ tarafı $\frac{r^n}{n!}$ ile çarpar ve toplarız. Mutlak değerlerin toplamı en çok $\frac{1}{\sqrt\pi} \int e^{2|r|(|x| + |t|)} e^{-t^2} \, dt < \infty$'dur. Demek ki toplam ile integralin yerini değiştirebilir (@cor:mct-series-signed) ve şunu elde ederiz:
$$ \frac{1}{\sqrt\pi} \int_{-\infty}^\infty e^{2r(x + it) - t^2} \, dt = e^{2rx} \cdot \frac{1}{\sqrt\pi} \int_{-\infty}^\infty e^{2irt - t^2} \, dt = e^{2rx - r^2} , $$
Burada aşağıdaki @eq:opol-gauss-shift eşitliğini $A = 1$ ve $B = r$ ile kullanırız. @eq:opol-gen-hermite gereğince $\frac{r^n}{n!}$'nin katsayıları $H_n(x)$'tir. Sınır için $e^{2xr} e^{-r^2}$'yi $r$'nin kuvvetlerine açarız. $\frac{r^n}{n!}$'nin katsayıları toplamlardır ve $x$ yerine $|x|$, $e^{-r^2}$ yerine $e^{r^2}$ ile bu toplamların bütün terimleri mutlak değerlerine dönüşür.
:::

Esas kökle şu Gauss integralini kullandık:
$$ \int_{-\infty}^\infty e^{-A t^2 + 2iBt} \, dt = \sqrt{\frac\pi A} \; e^{-B^2/A} \qquad (\operatorname{Re} A > 0, \; B \in \mathbb{C}) $$ {#eq:opol-gauss-shift}
$A > 0$ ve gerçek $B$ için bu, @thm:ftr-gaussian teoremidir. Sağ taraf $A$'ya ve $B$'ye göre holomorftur; iki yarı doğruda kullanılan @lem:gmfn-parameter gereğince sol taraf da öyledir. Demek ki [[identity-theorem|özdeşlik teoremi]] gereğince formül genel olarak geçerlidir.

::: theorem thm:opol-mehler (Mehler formülü) {lean="none: Mathlib has no Mehler kernel"}
$r$, $|r| < 1$ olan bir karmaşık sayı olsun. Bütün karmaşık $x$ ve $y$'ler için
$$ \sum_{n=0}^\infty \frac{H_n(x) \, H_n(y)}{2^n \, n!} \, r^n = \frac{1}{\sqrt{1 - r^2}} \, \exp \Big( \frac{2xyr - (x^2 + y^2) r^2}{1 - r^2} \Big) . $$ {#eq:opol-mehler}
Seri mutlak yakınsar ve kök, esas köktür.
:::

::: proof
Seride $H_n(x)$ yerine @eq:opol-hermite-integral koyarız. $n$ indisli terim şu olur:
$$ \frac{1}{\sqrt\pi} \int_{-\infty}^\infty H_n(y) \, \frac{(r(x + it))^n}{n!} \, e^{-t^2} \, dt . $$
$s = |r| (|x| + |t|)$ ile @lem:opol-hermite-integral içindeki sınır gereğince integrandların mutlak değerlerinin toplamı en çok şudur:
$$ \exp \big( 2|y||r| (|x| + |t|) + |r|^2 (|x| + |t|)^2 - t^2 \big) . $$
$t$'nin bu fonksiyonu integrallenebilirdir, çünkü $|r|^2 < 1$'dir. Demek ki seri mutlak yakınsar ve toplam ile integralin yerini değiştirebiliriz (@cor:mct-series-signed). @eq:opol-gen-hermite gereğince toplam şudur:
$$ \frac{1}{\sqrt\pi} \int_{-\infty}^\infty e^{2yr(x + it) - r^2 (x + it)^2 - t^2} \, dt . $$
Üs $2xyr - r^2 x^2 + 2i r (y - rx) t - (1 - r^2) t^2$'dir. @eq:opol-gauss-shift eşitliğini $A = 1 - r^2$ ve $B = r(y - rx)$ ile kullanırız. İntegral, $(1 - r^2)^{-1/2}$ çarpı şu üssün üstel fonksiyonudur:
$$ 2xyr - r^2 x^2 - \frac{r^2 (y - rx)^2}{1 - r^2} = \frac{2xyr - r^2 x^2 - r^2 y^2}{1 - r^2} . $$
Son adım için $1 - r^2$ ile çarparız. $r^3$'lü ve $r^4$'lü terimler birbirini götürür.
:::

$x = y = 0$'da formül $\sum \binom{2k}{k} \frac{r^{2k}}{4^k} = (1 - r^2)^{-1/2}$ der, çünkü $H_{2k}(0) = (-1)^k \frac{(2k)!}{k!}$'dir. Bu bir binom serisidir ve iyi bir kontroldür.

Formül bir operatörle ilgilidir. $\varphi_n(x) = (2^n n! \sqrt\pi)^{-1/2} H_n(x) \, e^{-x^2/2}$ olsun. Bu fonksiyonlar @prop:opol-norms gereğince $L^2(\mathbb{R})$ içinde ortonormal, @thm:opol-complete gereğince tamdır. $-1 < r < 1$ için $\varphi_n$'nin katsayısını $r^n$ ile çarpan operatörün çekirdeği şudur:
$$ \sum_{n=0}^\infty r^n \, \varphi_n(x) \, \varphi_n(y) = \frac{1}{\sqrt{\pi (1 - r^2)}} \, \exp \Big( {-\frac{1 - r}{1 + r}} \cdot \frac{(x + y)^2}{4} - \frac{1 + r}{1 - r} \cdot \frac{(x - y)^2}{4} \Big) . $$ {#eq:opol-mehler-kernel}
@eq:opol-mehler eşitliğini $e^{-(x^2 + y^2)/2}$ ile çarpınca ve $x^2 + y^2$ ile $2xy$'yi $x + y$ ve $x - y$ ile yazınca bunu elde ederiz. $r \ne 0$ için düzey eğrileri, eksenleri $y = x$ ve $y = -x$ olan elipslerdir. @fig:opol-mehler onları iki $r$ değeri için gösteriyor. $r \to 1$ iken çekirdek $y = x$ doğrusunun yakınında yoğunlaşır, çünkü operatör birim operatöre yaklaşır.

::: figure fig:opol-mehler {fig=n23-opol-mehler width=0.9}
$r = 0.3$ (solda) ve $r = 0.8$ (sağda) için @eq:opol-mehler-kernel Mehler çekirdeğinin düzey eğrileri. Eğriler, en büyük değerin $0.8$, $0.6$, $0.4$, $0.2$ ve $0.05$ katı olan düzeyleri gösterir.
:::

::: check chk:opol-generating
1. $C_2^{(\lambda)}(x)$'i @eq:opol-gegenbauer-recurrence bağıntısından bulun.
2. Üreteç fonksiyonlarına göre $H_n(-x)$ ve $L_n^{(\alpha)}(0)$ nedir?
3. @eq:opol-mehler, gerçek $x$ ve $0 < r < 1$ ile $\sum_{n} \frac{H_n(x)^2}{2^n n!} r^n$ için hangi değeri verir? $r \to 1$ için ne olur?
:::
