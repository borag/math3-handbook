---
title: Gauss kuadratürü
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/04-opol-quadrature.md
source_hash: "8e0ad2b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kural

$n$ düğümlü bir kural, bir integralin yerine sonlu bir toplam koyar: $\int f \, d\mu \approx \sum_{k=1}^n w_k f(x_k)$. Düğümler ve ağırlıklar olmak üzere $2n$ serbest sayısı vardır. Bu yüzden $1, x, \dots, x^{2n-1}$ kuvvetlerinin, yani $2n$ kuvvetin hepsi için kesin olabileceğini umarız. @sec:opol-opening kısmındaki bölme, bunun olanaklı olduğunu ve düğümlerin $p_n$'nin sıfırları olduğunu gösterir. Ağırlıkları Christoffel fonksiyonu verir.

::: theorem thm:opol-gauss (Gauss kuralı) {lean="none: Mathlib has no Gauss quadrature"}
$n \ge 1$ olsun; $x_1 < \dots < x_n$, $p_n$'nin sıfırları ve $w_k = \lambda_n(x_k) > 0$ olsun.

1. Derecesi en çok $2n - 1$ olan her $f$ polinomu için
$$ \int f \, d\mu = \sum_{k=1}^n w_k \, f(x_k) . $$ {#eq:opol-gauss}
2. $n$ gerçek düğümü ve gerçek ağırlıkları olan hiçbir kural, derecesi en çok $2n$ olan bütün polinomlar için kesin değildir. Burada ağırlıklar negatif olabilir.
3. $n$ farklı gerçek düğümü olan bir kural, derecesi en çok $2n - 1$ olan bütün polinomlar için kesinse, 1. maddedeki kuraldır.
:::

::: proof
*Madde 1.* $\ell_k$, $\ell_k(x_k) = 1$ ve $j \ne k$ için $\ell_k(x_j) = 0$ olan $n - 1$. dereceden polinom olsun. $\omega_k = \int \ell_k \, d\mu$ olsun. $f$'yi $p_n$'ye böleriz. Demek ki dereceleri $n$'den küçük olan $g$ ve $r$ polinomlarıyla $f = p_n \, g + r$'dir. O zaman $\int p_n \, g \, d\mu = 0$ ve $r = \sum_k r(x_k) \, \ell_k$'dir ve
$$ \int f \, d\mu = \int r \, d\mu = \sum_{k=1}^n \omega_k \, r(x_k) = \sum_{k=1}^n \omega_k \, f(x_k) . $$
Geriye $\omega_k$'yi bulmak kalır. $f(t) = K_n(x_k, t) \, \ell_k(t)$ olsun. Derecesi en çok $2n - 2$'dir. @eq:opol-reproducing gereğince integrali $\ell_k(x_k) = 1$'dir. Kurala göre integrali $\omega_k \, K_n(x_k, x_k)$'dir. Demek ki $\omega_k = 1/K_n(x_k, x_k) = \lambda_n(x_k)$'dir.

*Madde 2.* $y_1, \dots, y_n$ düğümler ve $f(x) = (x - y_1)^2 \cdots (x - y_n)^2$ olsun. Kural 0 verir. İntegral pozitiftir, çünkü $f \ge 0$, desteğin yalnızca sonlu sayıda noktasında 0'dır.

*Madde 3.* $y_k$ düğümler, $v_k$ ağırlıklar ve $q(x) = (x - y_1) \cdots (x - y_n)$ olsun. Derecesi $n$'den küçük olan her $g$ polinomu için $\int q \, g \, d\mu = \sum v_k \, q(y_k) \, g(y_k) = 0$'dır. Demek ki $q$, daha düşük dereceli bütün polinomlara ortogonaldir ve @thm:opol-recurrence içindeki tekliğin ispatındaki gibi $q = p_n/\kappa_n$'dir. Demek ki düğümler $p_n$'nin sıfırlarıdır ve $\ell_k$ polinomları $v_k = \omega_k$ verir.
:::

Bu kurala, bir $\mu$ ölçüsü ve $n$ düğüm ile, **ölçü için Gauss kuadratür kuralı** (Gauss rule of a measure) denir. $f = 1$ ile ağırlıkların toplamının $\mu(\mathbb{R})$ olduğunu görürüz. $n$ yerine $n - 1$ ile @eq:opol-cd-diagonal eşitliğinden ağırlıklar için ikinci bir formül elde ederiz:
$$ w_k = \frac{1}{a_n \, p_n'(x_k) \, p_{n-1}(x_k)} . $$ {#eq:opol-weights}

Bütün ağırlıklar pozitiftir. Bu, uygulamada önemlidir. $f(x_k)$ değerlerinin hataları $\delta$ büyüklüğündeyse toplamın hatası en çok $\delta \, \mu(\mathbb{R})$'dir. Legendre ağırlığının Christoffel fonksiyonunun neden sıfırların aralarındaki uzaklığa yakın olduğunu da görürüz. $\int_{-1}^1 f \, dx$ için iyi bir kuralda her düğüm, çevresindeki küçük bir aralığı temsil eder ve ağırlığı yaklaşık bu aralığın uzunluğudur.

::: example ex:opol-five-nodes (Beş düğüm)
Legendre ağırlığı ve $n = 5$ için düğümler ve ağırlıklar şunlardır:

| $k$ | $x_k$ | $w_k$ |
|---|---|---|
| 1, 5 | $\mp 0.906179845939$ | $0.236926885056$ |
| 2, 4 | $\mp 0.538469310106$ | $0.478628670499$ |
| 3 | $0$ | $0.568888888889$ |

Ağırlıkların toplamı 2'dir. $f(x) = e^x$ için kuralın hatası $8.2 \cdot 10^{-10}$'dur. @sec:opol-opening kısmındakinden iki fazla düğüm, hatayı yaklaşık 80 000 kat küçülttü.
:::

Bir Gauss kuralı bir ölçüye aittir ve bunu kullanabiliriz. Bir integrandın pozitif olan zor bir çarpanı varsa bu çarpanı ölçünün içine koyarız.

::: example ex:opol-singular (Tekil bir çarpan)
$I = \int_{-1}^1 \frac{\cos x}{\sqrt{1 - x^2}} \, dx = \pi J_0(1) = 2.40393943$ olsun. İntegrand $\pm 1$ yakınında sınırlı değildir. 20 düğümlü Legendre kuralı $2.3581$ verir; demek ki noktadan sonraki iki basamak bile doğru değildir. Şimdi $\frac{dx}{\sqrt{1 - x^2}}$ ölçüsünü ve $f(x) = \cos x$'i alırız. Düğümler $T_n$'nin $\cos \frac{(2k-1)\pi}{2n}$ sıfırlarıdır ve bütün ağırlıklar $\frac\pi n$'dir (@exr:opol-chebyshev-weights). $n = 3$ için kural şunu verir:
$$ \frac\pi3 \Big( 1 + 2\cos \frac{\sqrt3}{2} \Big) = 2.40407099 . $$
Üç düğüm şimdi $1.3 \cdot 10^{-4}$'lük bir hata verir.
:::

## Hata

Pürüzsüz bir fonksiyon için, bilinmeyen bir nokta içeren kesin bir formül vardır. İspat, $f$'yi düğümlerdeki değerleri ve türevleri onunkilerle aynı olan bir polinomla karşılaştırır.

::: theorem thm:opol-gauss-error (Gauss kuralının hatası) {lean="none: Mathlib has no Gauss quadrature"}
$\mu$'nün desteği sınırlı bir $[a, b]$ aralığının içinde olsun. $f \colon [a, b] \to \mathbb{R}$'nin $2n$ sürekli türevi olsun. O zaman şu eşitliği sağlayan bir $\xi \in [a, b]$ vardır:
$$ \int f \, d\mu - \sum_{k=1}^n w_k \, f(x_k) = \frac{f^{(2n)}(\xi)}{(2n)! \; \kappa_n^2} . $$ {#eq:opol-gauss-error}
:::

::: proof
*İnterpolasyon polinomu.* $k = 1, \dots, n$ için $h(x_k) = f(x_k)$ ve $h'(x_k) = f'(x_k)$ olan, derecesi en çok $2n - 1$ olan bir $h$ polinomu vardır. Çünkü derecesi en çok $2n - 1$ olan bir $h$ polinomunu $2n$ tane $h(x_k)$, $h'(x_k)$ sayısına gönderen doğrusal dönüşümü ele alalım. Bütün bu sayılar 0 ise $h$'nin $n$ çift katlı sıfırı vardır, dolayısıyla $h = 0$'dır. Dönüşüm, boyutları $2n$ olan iki uzay arasında birebirdir, dolayısıyla örtendir.

*Kalan.* $\pi_n = p_n/\kappa_n = (x - x_1) \cdots (x - x_n)$ olsun; $m$ ve $M$, $f^{(2n)}$'nin $[a, b]$ üzerindeki en küçük ve en büyük değeri olsun. Şunu gösteriyoruz:
$$ \frac{m}{(2n)!} \, \pi_n(x)^2 \le f(x) - h(x) \le \frac{M}{(2n)!} \, \pi_n(x)^2 \qquad (a \le x \le b) . $$ {#eq:opol-hermite-remainder}
Bir düğümde bütün terimler 0'dır. $x$ başka bir nokta olsun ve $c$ sayısını, $F = f - h - c \, \pi_n^2$ fonksiyonu $x$'te 0 olacak biçimde seçelim. O zaman $F$'nin $n + 1$ farklı sıfırı vardır. Rolle teoremi (@thm:rolle) gereğince $F'$'nün bunların arasında $n$ sıfırı vardır. Ayrıca $n$ düğümde $F'(x_k) = 0$'dır. Demek ki $F'$'nün $[a, b]$ içinde en az $2n$ farklı sıfırı vardır. Rolle teoremini $2n - 1$ kez daha kullanırız: $F^{(2n)}$'nin bir $\eta \in [a, b]$ sıfırı vardır. Ama $F^{(2n)} = f^{(2n)} - c \, (2n)!$'dir. Demek ki $c = f^{(2n)}(\eta)/(2n)!$'dir ve bu sayı $\frac{m}{(2n)!}$ ile $\frac{M}{(2n)!}$ arasındadır.

*İntegral.* Kural $h$ için kesindir, dolayısıyla $\int h \, d\mu = \sum w_k \, h(x_k) = \sum w_k \, f(x_k)$'dir. Ayrıca $\int \pi_n^2 \, d\mu = \kappa_n^{-2}$'dir. @eq:opol-hermite-remainder eşitsizliğinin integralini alırız. @eq:opol-gauss-error eşitliğinin sol tarafı, $(2n)! \, \kappa_n^2$ ile çarpılınca, $m$ ile $M$ arasındadır. Ara değer teoremi (@thm:intermediate-value) gereğince bu, $f^{(2n)}$'nin bir değeridir.
:::

::: example ex:opol-error-bound (Beş düğüm için sınır)
Legendre ağırlığı için $\kappa_n = \sqrt{n + \frac12} \; \frac{(2n)!}{2^n n!^2}$'dir. $n = 5$ için bu, $\kappa_5^2 = 341.09$ verir. $f(x) = e^x$'in bütün türevleri $[-1, 1]$ üzerinde $e^{-1}$ ile $e$ arasındadır. Demek ki integral eksi kural şu iki sayının arasındadır:
$$ \frac{e^{-1}}{10! \; \kappa_5^2} = 2.97 \cdot 10^{-10} \qquad \text{ve} \qquad \frac{e}{10! \; \kappa_5^2} = 2.20 \cdot 10^{-9} . $$
Gerçek değer $8.25 \cdot 10^{-10}$'dur. $n = 3$ için aynı formül $2.34 \cdot 10^{-5}$ ve $1.73 \cdot 10^{-4}$ sınırlarını verir ve gerçek değer $6.55 \cdot 10^{-5}$'tir.
:::

::: corollary cor:opol-gauss-convergence (Yakınsaklık) {lean="none: rests on thm:opol-gauss"}
$\mu$'nün desteği sınırlı bir $[a, b]$ aralığının içinde ve $f \colon [a, b] \to \mathbb{C}$ sürekli olsun. O zaman $n$ düğümlü Gauss kurallarının değerleri $n \to \infty$ iken $\int f \, d\mu$'ye yakınsar.
:::

::: proof
Gerçek bir $f$ fonksiyonunu ele almak yeter. $\varepsilon > 0$ olsun. Weierstrass teoremi (@thm:weierstrass-approximation) gereğince $[a, b]$ üzerinde $|f - p| \le \varepsilon$ olan bir $p$ polinomu vardır. $2n - 1 \ge \deg p$ olsun. O zaman kural $p$ için kesindir. Bütün düğümler $[a, b]$ içindedir. Ağırlıklar pozitiftir ve toplamları $\mu(\mathbb{R})$'dir, dolayısıyla
$$ \Big| \int f \, d\mu - \sum_{k=1}^n w_k f(x_k) \Big| \le \int |f - p| \, d\mu + \sum_{k=1}^n w_k \, |p(x_k) - f(x_k)| \le 2 \varepsilon \, \mu(\mathbb{R}) . $$
:::

İspat pozitif ağırlıklar gerektirir. Eşit aralıklı $n$ düğümü ve $\int \ell_k \, dx$ ağırlıkları olan kuralların büyük $n$ için negatif ağırlıkları vardır ve bu kurallar bütün sürekli fonksiyonlar için yakınsamaz. Sınırlı aralık da önemlidir. @sec:opol-favard kısmında, $(0, \infty)$ üzerinde Gauss kuralları aynı olan iki farklı ölçü göreceğiz. Demek ki bu kurallar iki integralin ikisine birden yakınsayamaz.

::: check chk:opol-quadrature
1. $n$ düğümlü Gauss kuralı, $j, k \le n - 1$ için $p_j \, p_k$'nin integralini neden kesin olarak verir?
2. $n + 1$ düğümlü bir Gauss kuralı her $f$ fonksiyonu için $n$ düğümlü kuraldan daha iyi midir? Bir neden ya da bir örnek verin.
3. $[a, b]$ üzerinde $f^{(2n)} > 0$ olsun. Kuralın değeri fazla küçük müdür, fazla büyük müdür?
:::
