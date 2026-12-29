---
title: Klasik aileler
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/07-opol-classical.md
source_hash: "374ce074"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanımlar

Üç ağırlık tekrar tekrar ortaya çıkar: sınırlı bir aralıkta kuvvetlerin bir çarpımı, bir yarı doğru üzerinde bir kuvvet çarpı $e^{-x}$ ve doğru üzerinde $e^{-x^2}$. Bunların polinomlarının açık formülleri vardır. Gelenek gereği bu polinomların normu 1 yapılmaz. Sabit çarpanı bir değer ya da bir katsayı belirler.

Bu kısımda $\alpha, \beta > -1$ gerçektir, öyle ki ağırlıklar integrallenebilir. $(a)_n = a(a+1) \cdots (a+n-1)$ [[pochhammer-symbol|Pochhammer sembolü]], @eq:gmfn-pochhammer içindekidir.

::: definition def:opol-classical (Klasik aileler) {lean="none: Mathlib has the Hermite polynomials for another weight, the shifted Legendre polynomials and the Chebyshev polynomials, but not these families"}
$n \ge 0$ için tablodaki polinomların derecesi $n$'dir. Her biri, kendi ağırlığına göre, derecesi $n$'den küçük olan bütün polinomlara ortogonaldir. Son sütun sabit çarpanı belirler.

| Ad | Sembol | Ağırlık | Normlama |
|---|---|---|---|
| Jacobi | $P_n^{(\alpha,\beta)}$ | $(-1, 1)$ üzerinde $(1 - x)^\alpha (1 + x)^\beta$ | $P_n^{(\alpha,\beta)}(1) = \frac{(\alpha + 1)_n}{n!}$ |
| Gegenbauer | $C_n^{(\lambda)}$, $\lambda > -\frac12$, $\lambda \ne 0$ | $(-1, 1)$ üzerinde $(1 - x^2)^{\lambda - 1/2}$ | $C_n^{(\lambda)}(1) = \frac{(2\lambda)_n}{n!}$ |
| Laguerre | $L_n^{(\alpha)}$ | $(0, \infty)$ üzerinde $x^\alpha e^{-x}$ | $L_n^{(\alpha)}(0) = \frac{(\alpha + 1)_n}{n!}$ |
| Hermite | $H_n$ | $\mathbb{R}$ üzerinde $e^{-x^2}$ | $x^n$'nin katsayısı $2^n$'dir |

Birinci satırdakine **Jacobi polinomu** (Jacobi polynomial), ikincidekine **Gegenbauer polinomu** (Gegenbauer polynomial), üçüncüdekine **Laguerre polinomu** (Laguerre polynomial) denir.
:::

Tanım anlamlıdır. @thm:opol-recurrence gereğince polinom $p_n$'nin bir katıdır. @thm:opol-zeros gereğince $p_n$'nin aralığın bir ucunda sıfırı yoktur, dolayısıyla verilen değeri tam olarak bir kat alır. Verilen değerler 0 değildir. Hermite polinomları N8'dekilerle aynıdır, çünkü N8'in @eq:plch-rodrigues formülünün baş katsayısı aynıdır.

@fig:opol-families her aileden bir polinomu ağırlığıyla birlikte gösteriyor. Sıfırlar, ağırlığın yaşadığı yerdedir.

::: figure fig:opol-families {fig=n23-opol-families width=1}
(a) $[-1, 1]$ üzerinde 1 ağırlığıyla $P_5$. (b) $e^{-x}$ ağırlığıyla $L_5 = L_5^{(0)}$. Eğrinin 4'ün üstündeki ve $-4$'ün altındaki parçaları kesilmiştir. (c) 100'e bölünmüş $H_5$, $e^{-x^2}$ ağırlığıyla. Ağırlıklar kesiklidir. Noktalar sıfırlardır.
:::

Bu aileler birçok eski dostu içerir.

- $\alpha = \beta = 0$ için ağırlık 1, 1'deki değer 1'dir. Demek ki @thm:frob-legendre-orthogonal gereğince $P_n^{(0,0)} = P_n$, N4'ün [[legendre-polynomial-ode|Legendre polinomudur]].
- Gegenbauer polinomları, $\alpha = \beta = \lambda - \frac12$ olan ve çarpanı farklı olan Jacobi polinomlarıdır:
$$ C_n^{(\lambda)} = \frac{(2\lambda)_n}{(\lambda + \frac12)_n} \, P_n^{(\lambda - 1/2, \, \lambda - 1/2)} . $$ {#eq:opol-gegenbauer-jacobi}
- $C_n^{(1/2)} = P_n$'dir ve $C_n^{(1)} = U_n$, ağırlığı $\sqrt{1 - x^2}$ ve 1'deki değeri $n + 1$ olan ikinci tür Chebyshev polinomudur.
- $\alpha = \beta = -\frac12$ için ağırlık $(1 - x^2)^{-1/2}$'dir, dolayısıyla @ex:opol-chebyshev gereğince $P_n^{(-1/2,-1/2)} = \frac{(1/2)_n}{n!} \, T_n$'dir.

::: pitfall pit:opol-normalization (Aynı ad, başka çarpan)
Bir tablodaki bir formülü kullanmadan önce normlamaya bakın. Birçok kitap ve Mathlib, Hermite polinomları için $e^{-x^2/2}$ ağırlığını ve 1 baş katsayısını alır. Bu polinomlar $2^{-n/2} H_n(x/\sqrt2)$'dir. Bazı kitaplar $L_n^{(\alpha)}$'yı $n!$ ile çarpar. $\lambda = 0$ için bizim normlamamız $n \ge 1$ için $C_n^{(0)} = 0$ verirdi, bu yüzden bu durumu dışarıda bırakıyoruz. Onun yerini $\lim_{\lambda \to 0} \frac1\lambda C_n^{(\lambda)} = \frac2n T_n$ limiti alır.
:::

## Rodrigues formülleri

::: theorem thm:opol-rodrigues (Rodrigues formülleri) {lean="none: Mathlib has the Hermite case as Polynomial.hermite_eq_deriv_gaussian for another weight; the tie comes with the Lean file of the volume"}
$n \ge 0$ için ve ağırlığın açık aralığındaki $x$ için
$$ P_n^{(\alpha,\beta)}(x) = \frac{(-1)^n}{2^n \, n!} \, (1 - x)^{-\alpha} (1 + x)^{-\beta} \, \frac{d^n}{dx^n} \Big( (1 - x)^{\alpha + n} (1 + x)^{\beta + n} \Big) , $$ {#eq:opol-rodrigues-jacobi}
$$ L_n^{(\alpha)}(x) = \frac{x^{-\alpha} e^x}{n!} \, \frac{d^n}{dx^n} \Big( x^{n + \alpha} e^{-x} \Big) , \qquad H_n(x) = (-1)^n \, e^{x^2} \, \frac{d^n}{dx^n} e^{-x^2} . $$ {#eq:opol-rodrigues}
:::

::: proof
$w$ ağırlık olsun ve üç durumda $\varphi(x) = 1 - x^2$, $x$ ve $1$ olsun. O zaman
$$ \frac{w'}{w} = \frac{\psi}{\varphi} \qquad \text{ve burada} \quad \psi(x) = \beta - \alpha - (\alpha + \beta) x , \quad \alpha - x , \quad -2x . $$ {#eq:opol-pearson}
$R_n = \frac1w \, (w \varphi^n)^{(n)}$ fonksiyonunu inceliyoruz.

*Bir polinomdur.* $r$, derecesi en çok $k$ olan bir polinom ve $m \ge 1$ olsun. O zaman
$$ (w \varphi^m r)' = w \varphi^{m-1} \big( \psi \, r + m \, \varphi' \, r + \varphi \, r' \big) , $$ {#eq:opol-rodrigues-step}
ve parantezin içi, derecesi en çok $k + 1$ olan bir polinomdur. $w \varphi^n$ ile başlar ve bunu $j$ kez kullanırız. Demek ki $j \le n$ için, derecesi en çok $j$ olan bir $r_j$ polinomuyla $(w \varphi^n)^{(j)} = w \varphi^{n-j} r_j$'dir. Özel olarak $R_n = r_n$'nin derecesi en çok $n$'dir.

*Ortogonaldir.* $q$, derecesi $n$'den küçük olan bir polinom olsun. $\int q \, R_n \, w \, dx = \int q \, (w \varphi^n)^{(n)} \, dx$'e $n$ kez kısmi integrasyon uygularız. Sınır terimleri, $j \le n - 1$ ile $(w \varphi^n)^{(j)} = w \varphi^{n-j} r_j$ içerir. $w \varphi$ çarpı bir polinom, $\alpha + 1 > 0$ ve $\beta + 1 > 0$ olduğundan ya da üstel fonksiyon nedeniyle, aralığın iki ucunda 0'a yakınsar. Demek ki sınır terimleri 0'dır ve integral $(-1)^n \int q^{(n)} w \varphi^n \, dx = 0$'dır. Demek ki $R_n$, $p_n$'nin bir katıdır.

*Çarpan.* Jacobi ağırlığı için çarpım kuralı şunu verir:
$$ R_n(x) = (1 - x)^{-\alpha} (1 + x)^{-\beta} \sum_{k=0}^n \binom nk \, \Big( (1 - x)^{\alpha + n} \Big)^{(k)} \Big( (1 + x)^{\beta + n} \Big)^{(n-k)} . $$
$k$ indisli terim $(1 - x)^{n-k}$ çarpanını içerir. Demek ki $x = 1$'de yalnızca $k = n$ kalır ve $R_n(1) = (-1)^n (\alpha + 1)_n \, 2^n$'dir. $\frac{(-1)^n}{2^n n!}$ çarpanıyla bu, tanımdaki değerdir. Laguerre ağırlığı için aynı yolla $x = 0$'da yalnızca bütün türevlerin $x^{n+\alpha}$ üzerinde olduğu terim kalır ve $R_n(0) = (\alpha + 1)_n$'dir. Hermite ağırlığı için @eq:opol-rodrigues-step, $r_0 = 1$ ile $r_{j+1} = -2x \, r_j + r_j'$ verir. Demek ki $r_n$'nin baş katsayısı $(-2)^n$'dir.
:::

@eq:opol-rodrigues-jacobi eşitliğinde $x$ yerine $-x$ koyar ve şu simetriyi elde ederiz:
$$ P_n^{(\alpha,\beta)}(-x) = (-1)^n \, P_n^{(\beta,\alpha)}(x) , \qquad \text{dolayısıyla} \quad P_n^{(\alpha,\beta)}(-1) = (-1)^n \, \frac{(\beta + 1)_n}{n!} . $$ {#eq:opol-jacobi-symmetry}
Laguerre polinomları için çarpım kuralı bütün katsayıları bir kerede verir:
$$ L_n^{(\alpha)}(x) = \sum_{k=0}^n \frac{(-x)^k}{k!} \cdot \frac{(\alpha + k + 1)_{n-k}}{(n - k)!} . $$ {#eq:opol-laguerre-sum}
Örneğin $L_1^{(\alpha)}(x) = \alpha + 1 - x$ ve $L_2^{(0)}(x) = 1 - 2x + \frac{x^2}2$'dir.

## Diferansiyel denklemler

::: proposition prop:opol-classical-ode (İkinci mertebeden denklemler) {lean="none: Mathlib has no differential equations for these families"}
1. $y = P_n^{(\alpha,\beta)}$, $y = L_n^{(\alpha)}$ ve $y = H_n$ polinomları, bu sırayla, şunları sağlar:
$$ (1 - x^2) \, y'' + \big( \beta - \alpha - (\alpha + \beta + 2) x \big) \, y' + n (n + \alpha + \beta + 1) \, y = 0 , $$ {#eq:opol-ode-jacobi}
$$ x \, y'' + (\alpha + 1 - x) \, y' + n \, y = 0 , \qquad y'' - 2x \, y' + 2n \, y = 0 . $$ {#eq:opol-ode}
2. @def:hygf-gauss içindeki $F$ [[hypergeometric-function|hipergeometrik fonksiyonu]] ile
$$ P_n^{(\alpha,\beta)}(x) = \frac{(\alpha + 1)_n}{n!} \, F \Big( -n, \; n + \alpha + \beta + 1; \; \alpha + 1; \; \frac{1 - x}{2} \Big) . $$ {#eq:opol-hypergeometric}
:::

::: proof
*Madde 1.* $Dy = \frac1w (w \varphi \, y')'$ olsun. $m = 1$ ile @eq:opol-rodrigues-step gereğince $Dy = \varphi \, y'' + (\psi + \varphi') \, y'$'dür. Üç durumda $\psi + \varphi'$, sırasıyla $\beta - \alpha - (\alpha + \beta + 2) x$, $\alpha + 1 - x$ ve $-2x$'tir. Demek ki $D$ bir polinomu, derecesi aynı ya da daha düşük olan bir polinoma gönderir. $y$ ve $q$ polinomları için kısmi integrasyon yaparız ve sınır terimleri önceki gibi 0'dır:
$$ \int (Dy) \, q \, w \, dx = -\int w \varphi \, y' q' \, dx = \int y \, (Dq) \, w \, dx . $$
$y$, ailenin $n$. dereceden polinomu olsun ve $q$'nun derecesi $n$'den küçük olsun. O zaman $Dq$'nun derecesi $n$'den küçüktür, dolayısıyla sağ taraf 0'dır. Demek ki $Dy$, derecesi $n$'den küçük olan bütün polinomlara ortogonaldir ve derecesi en çok $n$'dir. Demek ki bir $\nu$ sayısıyla $Dy = \nu \, y$'dir. $x^n$'nin katsayıları $\nu = -n(n - 1) - n(\alpha + \beta + 2)$, $-n$ ve $-2n$ verir.

*Madde 2.* $x = 1 - 2t$ ve $y = P_n^{(\alpha,\beta)}$ ile $u(t) = y(x)$ olsun. O zaman $u' = -2y'$, $u'' = 4y''$ ve $1 - x^2 = 4t(1 - t)$'dir. @eq:opol-ode-jacobi denklemi şu olur:
$$ t (1 - t) \, u'' + \big( \alpha + 1 - (\alpha + \beta + 2) t \big) \, u' + n (n + \alpha + \beta + 1) \, u = 0 . $$
Bu, $a = -n$, $b = n + \alpha + \beta + 1$ ve $c = \alpha + 1 > 0$ olan hipergeometrik denklemdir. @prop:hygf-ode gereğince 0 yakınında holomorf olan bir çözüm $F(a, b; c; t)$'nin bir katıdır. $t = 0$'daki değer $y(1) = \frac{(\alpha + 1)_n}{n!}$'dir.
:::

$-1$'deki değer için iki formül birbirini kontrol eder. @eq:opol-hypergeometric içinde Vandermonde toplamı (@cor:hygf-vandermonde) $F(-n, n + \alpha + \beta + 1; \alpha + 1; 1) = \frac{(-n - \beta)_n}{(\alpha + 1)_n} = (-1)^n \frac{(\beta + 1)_n}{(\alpha + 1)_n}$ verir ve bu, @eq:opol-jacobi-symmetry ile uyuşur.

## Normlar ve indirgeme bağıntıları

::: proposition prop:opol-norms (Normlar) {lean="none: Mathlib has the Chebyshev case as Polynomial.Chebyshev.integral_eval_T_real_mul_eval_T_real_measureT_of_ne; the tie comes with the Lean file of the volume"}
$n \ge 1$ için
$$ \int_{-1}^1 P_n^{(\alpha,\beta)}(x)^2 \, (1 - x)^\alpha (1 + x)^\beta \, dx = \frac{2^{\alpha+\beta+1}}{2n + \alpha + \beta + 1} \cdot \frac{\Gamma(n + \alpha + 1) \, \Gamma(n + \beta + 1)}{n! \; \Gamma(n + \alpha + \beta + 1)} . $$ {#eq:opol-norm-jacobi}
$n = 0$ için integral $2^{\alpha+\beta+1} \frac{\Gamma(\alpha + 1) \, \Gamma(\beta + 1)}{\Gamma(\alpha + \beta + 2)}$'dir. $n \ge 0$ için
$$ \int_0^\infty L_n^{(\alpha)}(x)^2 \, x^\alpha e^{-x} \, dx = \frac{\Gamma(n + \alpha + 1)}{n!} , \qquad \int_{-\infty}^\infty H_n(x)^2 \, e^{-x^2} \, dx = 2^n \, n! \, \sqrt\pi . $$ {#eq:opol-norm}
:::

::: proof
$y = \frac{c}{w} (w \varphi^n)^{(n)}$ Rodrigues formülü ve $k_n$, $y$'de $x^n$'nin katsayısı olsun. @thm:opol-rodrigues ispatındaki gibi $n$ kez kısmi integrasyon yaparız:
$$ \int y^2 \, w \, dx = c \int y \, (w \varphi^n)^{(n)} \, dx = (-1)^n \, c \; n! \, k_n \int w \, \varphi^n \, dx . $$ {#eq:opol-norm-general}

*Jacobi.* Burada $c = \frac{(-1)^n}{2^n n!}$'dir. $(-n)_n = (-1)^n n!$ ile @eq:opol-hypergeometric eşitliğinden
$$ k_n = \frac{(\alpha + 1)_n}{n!} \cdot \frac{(-n)_n \, (n + \alpha + \beta + 1)_n}{(\alpha + 1)_n \, n!} \Big( -\frac12 \Big)^n = \frac{(n + \alpha + \beta + 1)_n}{2^n \, n!} . $$ {#eq:opol-jacobi-leading}
$x = 1 - 2t$ ile son integral bir Beta integralidir (@prop:gz-beta-gamma):
$$ \int_{-1}^1 (1 - x)^{\alpha+n} (1 + x)^{\beta+n} \, dx = 2^{2n+\alpha+\beta+1} \, \frac{\Gamma(n + \alpha + 1) \, \Gamma(n + \beta + 1)}{\Gamma(2n + \alpha + \beta + 2)} . $$
$n = 0$ için bu, iddiadır. $n \ge 1$ için $n + \alpha + \beta + 1$ sayısı pozitiftir, dolayısıyla $(n + \alpha + \beta + 1)_n = \frac{\Gamma(2n + \alpha + \beta + 1)}{\Gamma(n + \alpha + \beta + 1)}$'dir. $\Gamma(2n + \alpha + \beta + 2) = (2n + \alpha + \beta + 1) \, \Gamma(2n + \alpha + \beta + 1)$ ile çarpım @eq:opol-norm-jacobi eşitliğidir.

*Laguerre.* Burada $c = \frac{1}{n!}$, @eq:opol-laguerre-sum gereğince $k_n = \frac{(-1)^n}{n!}$ ve $\int_0^\infty x^{n+\alpha} e^{-x} \, dx = \Gamma(n + \alpha + 1)$'dir.

*Hermite.* Burada $c = (-1)^n$, $k_n = 2^n$ ve $\int e^{-x^2} \, dx = \sqrt\pi$'dir.
:::

Normlar ve baş katsayılar, indirgeme bağıntısının sayılarını verir.

| Ağırlık | $n \ge 1$ için $a_n$ | $n \ge 0$ için $b_n$ |
|---|---|---|
| $(-1, 1)$ üzerinde $1$ | $\frac{n}{\sqrt{4n^2 - 1}}$ | $0$ |
| $(1 - x^2)^{\lambda - 1/2}$ | $\frac12 \sqrt{\frac{n (n + 2\lambda - 1)}{(n + \lambda)(n + \lambda - 1)}}$ | $0$ |
| $(0, \infty)$ üzerinde $x^\alpha e^{-x}$ | $\sqrt{n (n + \alpha)}$ | $2n + \alpha + 1$ |
| $\mathbb{R}$ üzerinde $e^{-x^2}$ | $\sqrt{n/2}$ | $0$ |

$s = \alpha + \beta$ ile genel Jacobi ağırlığı için
$$ a_n^2 = \frac{4n (n + \alpha)(n + \beta)(n + s)}{(2n + s)^2 (2n + s + 1)(2n + s - 1)} , \qquad b_n = \frac{\beta^2 - \alpha^2}{(2n + s)(2n + s + 2)} . $$ {#eq:opol-jacobi-ab}
Bir çarpan hem payda hem paydada görünüyorsa, sayıları yerine koymadan önce onu sadeleştiririz. Bu, $s = -1$ ile $a_1$ için ve $s = 0$ ile $b_0$ için önemlidir. Tabloda ise $\lambda = 0$ ile $a_1$ için önemlidir.

Bunu görmek için $h_n = \int y^2 \, w \, dx$ olsun. O zaman $\kappa_n = |k_n| / \sqrt{h_n}$ ve $a_n = \kappa_{n-1}/\kappa_n$'dir. Laguerre ağırlığı için $\kappa_n^2 = \frac{1}{n! \, \Gamma(n + \alpha + 1)}$'dir, dolayısıyla $a_n^2 = n(n + \alpha)$'dır. Öteki bölümler aynı yolla hesaplanır ve $(1 - x^2)^{\lambda - 1/2}$ satırı $\alpha = \beta = \lambda - \frac12$ durumudur. $b_n$ için $x^n + d_n x^{n-1} + \cdots$, $\pi_n = p_n/\kappa_n$ polinomu olsun. @eq:opol-monic eşitliğinde $x^n$'nin katsayıları $b_n = d_n - d_{n+1}$ verir. @eq:opol-laguerre-sum gereğince Laguerre ağırlığı için $d_n = -n(n + \alpha)$'dır. @eq:opol-hypergeometric gereğince Jacobi ağırlığı için
$$ d_n = \frac{n (\alpha - \beta)}{2n + \alpha + \beta} $$ {#eq:opol-jacobi-second}
eşitliği geçerlidir ve $b_n = d_n - d_{n+1}$ yukarıdaki formüldür.

::: check chk:opol-classical
1. $U_n = C_n^{(1)}$'e hangi ölçü ve hangi $a_n$ sayıları aittir?
2. $P_1^{(\alpha,\beta)}$'yı @eq:opol-hypergeometric eşitliğinden hesaplayın ve sıfırını bulun. Onu $b_0$ ile karşılaştırın.
3. @thm:opol-rodrigues ispatı $\alpha = -1$ için neden geçerli değildir?
:::
