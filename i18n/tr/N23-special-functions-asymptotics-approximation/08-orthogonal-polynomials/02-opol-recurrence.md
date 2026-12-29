---
title: Bir ölçü ve indirgeme bağıntısı
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/02-opol-recurrence.md
source_hash: "c52333a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ortonormal polinomlar

Bu bölümde $\mu$, $\mathbb{R}$ üzerinde iki özelliği olan pozitif bir Borel ölçüsüdür.

1. Bütün $s_n = \int x^n \, d\mu(x)$, $n \ge 0$, momentleri sonludur. Bu, bütün $n$'ler için $\int |x|^n \, d\mu < \infty$ demektir.
2. $\mu$'nün desteği sonsuz bir kümedir.

*Destek*, her $\delta > 0$ için $\mu((x - \delta, x + \delta)) > 0$ olan $x$ noktalarının kümesidir. Kapalıdır ve tümleyeninin ölçüsü 0'dır, çünkü tümleyen, uç noktaları rasyonel ve ölçüsü 0 olan sayılabilir çoklukta aralığın birleşimidir. $w \ge 0$ ağırlıklı bir $w(x) \, dx$ ölçüsü ana örnektir. Sonsuz sayıda noktadaki nokta kütlelerinin bir toplamına da izin vardır.

$L^2(\mu)$'nün $\langle f, g \rangle = \int \overline{f} \, g \, d\mu$ iç çarpımını kullanırız. Bütün polinomlar bu uzaydadır. 0 dışında hiçbir polinomun normu 0 değildir. Çünkü $\int |p|^2 \, d\mu = 0$ olsun. O zaman hemen her yerde $p = 0$'dır (@prop:lint-zero-ae). Desteğin bir $x$ noktasında $p(x) \ne 0$ ise, $x$ çevresindeki küçük bir aralıkta $p \ne 0$'dır. Bu aralığın ölçüsü pozitiftir ve bu bir çelişkidir. Demek ki $p$ destek üzerinde 0'dır ve sonsuz sayıda sıfırı olan bir polinom 0'dır.

::: definition def:opol-orthonormal (Ortonormal polinomlar) {lean="none: Mathlib has no orthogonal polynomials of a measure"}
Bir $\mu$ ölçüsü için $p_0, p_1, p_2, \dots$ polinomlarında $p_n$'nin derecesi $n$, baş katsayısı $\kappa_n > 0$ olsun ve şu geçerli olsun:
$$ \int p_m \, p_n \, d\mu = \begin{cases} 1 & \text{eğer } m = n , \\ 0 & \text{eğer } m \ne n . \end{cases} $$ {#eq:opol-orthonormal}
Bu polinomlara **ölçüye göre ortonormal polinomlar** (orthonormal polynomials of a measure) denir. Baş katsayı, $x^n$'nin katsayısıdır. $p_{-1} = 0$ koyarız.
:::

Sonraki teorem bunların var olduğunu ve tek biçimde belirli olduğunu söyler. $p_0, \dots, p_{n}$'yi biliyorsak, bunlar derecesi en çok $n$ olan polinomların uzayının bir tabanını oluşturur. Demek ki @eq:opol-orthonormal, $p_n$'nin derecesi $n$'den küçük olan bütün polinomlara ortogonal olduğunu söyler. Bunu sürekli kullanırız.

::: theorem thm:opol-recurrence (İndirgeme bağıntısı) {lean="none: Mathlib has no orthogonal polynomials of a measure"}
$\mu$ ölçüsünün tam olarak bir ortonormal polinomlar dizisi vardır ve bunların katsayıları gerçektir.
$$ a_n = \frac{\kappa_{n-1}}{\kappa_n} > 0 \quad (n \ge 1) , \qquad b_n = \int x \, p_n(x)^2 \, d\mu(x) \in \mathbb{R} \quad (n \ge 0) $$ {#eq:opol-ab}
ile bu polinomlar bütün $n \ge 0$ için şunu sağlar:
$$ x \, p_n(x) = a_{n+1} \, p_{n+1}(x) + b_n \, p_n(x) + a_n \, p_{n-1}(x) . $$ {#eq:opol-recurrence}
$n = 0$ için son terim 0'dır, çünkü $p_{-1} = 0$'dır. $a_0$ sayısı tanımlı değildir.
:::

::: proof
*Varlık.* $p_0 = \mu(\mathbb{R})^{-1/2}$ alırız. $p_0, \dots, p_{n-1}$ gerçek katsayılarla bulunmuş olsun. $x^n$'den izdüşümünü çıkarırız:
$$ \pi_n = x^n - \sum_{j=0}^{n-1} \langle p_j, x^n \rangle \, p_j . $$
$\langle p_j, x^n \rangle$ sayıları gerçektir. $\pi_n$ polinomunun baş katsayısı 1'dir, dolayısıyla normu 0 değildir ve $p_0, \dots, p_{n-1}$'e ortogonaldir. $p_n = \pi_n / \|\pi_n\|$ koyarız. Bu, @thm:gram-schmidt içindeki yöntemdir.

*Teklik.* $r_n$, $n$ derecesi için ikinci bir seçim olsun. $p_n$ de $r_n$ de daha düşük dereceli bütün polinomlara ortogonaldir. Uygun bir $c > 0$ sabiti için $r_n - c \, p_n$ farkının derecesi $n$'den küçüktür. Bu fark kendisine ortogonaldir, dolayısıyla 0'dır. İki norm da 1'dir, dolayısıyla $c = 1$'dir.

*İndirgeme bağıntısı.* $x p_n$ polinomunun derecesi $n + 1$'dir. Demek ki $x p_n = \sum_{j=0}^{n+1} c_j p_j$'dir; burada
$$ c_j = \int x \, p_n \, p_j \, d\mu . $$
$j < n - 1$ için $x p_j$ polinomunun derecesi $n$'den küçüktür, dolayısıyla $c_j = 0$'dır. Sonra, tanım gereği $c_n = b_n$'dir. Baş katsayılar $\kappa_n = c_{n+1} \kappa_{n+1}$ verir, dolayısıyla $c_{n+1} = a_{n+1}$'dir. Bu, bütün $n \ge 0$ için $\int x \, p_n \, p_{n+1} \, d\mu = a_{n+1}$ olduğunu söyler. $n$ yerine $n - 1$ ile bu, $n \ge 1$ için $c_{n-1} = a_n$ verir.
:::

$\pi_n = p_n/\kappa_n$ polinomlarının baş katsayısı 1'dir. Onlar için indirgeme bağıntısının biçimi şudur:
$$ \pi_{n+1}(x) = (x - b_n) \, \pi_n(x) - a_n^2 \, \pi_{n-1}(x) . $$ {#eq:opol-monic}
Burada $n \ge 0$'dır ve $n = 0$ için son terim 0'dır. @eq:opol-ab eşitliğinden $\kappa_n$'yi geri elde ederiz: $\kappa_0 = \mu(\mathbb{R})^{-1/2}$ ile $\kappa_n = \kappa_0/(a_1 a_2 \cdots a_n)$.

::: example ex:opol-legendre-recurrence (Legendre ağırlığı)
$\mu$, $[-1, 1]$ üzerinde $dx$ olsun. $P_n$ Legendre polinomları ortogonaldir ve $\int P_n^2 \, dx = \frac{2}{2n+1}$'dir (@eq:frob-legendre-norm). Demek ki $p_n = \sqrt{n + \frac12} \; P_n$'dir. Rodrigues formülü (@prop:frob-rodrigues) gereğince $P_n$'nin baş katsayısı $\frac{(2n)!}{2^n n!^2}$'dir. $\kappa_{n-1}/\kappa_n$ bölümü şudur:
$$ a_n = \sqrt{\frac{2n-1}{2n+1}} \cdot \frac{n}{2n - 1} = \frac{n}{\sqrt{4n^2 - 1}} , \qquad b_n = 0 . $$ {#eq:opol-legendre-ab}
Burada $b_n = 0$'dır, çünkü $x \, p_n(x)^2$ tek fonksiyondur. İlk sayılar $a_1 = \frac{1}{\sqrt3} = 0.5773502692$ ve $a_2 = \frac{2}{\sqrt{15}} = 0.5163977795$'tir ve $a_n \to \frac12$'dir.
:::

::: example ex:opol-chebyshev (Chebyshev ağırlığı)
$(-1, 1)$ üzerinde $d\mu = \frac{dx}{\pi \sqrt{1 - x^2}}$ olsun, öyle ki $\mu(\mathbb{R}) = 1$'dir. $x = \cos\theta$ koyar ve $\int f \, d\mu = \frac1\pi \int_0^\pi f(\cos\theta) \, d\theta$ elde ederiz. [[chebyshev-polynomial|Chebyshev polinomları]] için $T_n(\cos\theta) = \cos n\theta$'dır. Demek ki $p_0 = 1$ ve $n \ge 1$ için $p_n = \sqrt2 \, T_n$'dir.
$$ \cos\theta \cos n\theta = \tfrac12 \cos((n+1)\theta) + \tfrac12 \cos((n-1)\theta) $$
eşitliğinden indirgeme bağıntısını okuruz: $x p_1 = \frac12 p_2 + \frac{1}{\sqrt2} p_0$ ve $n \ge 2$ için $x p_n = \frac12 p_{n+1} + \frac12 p_{n-1}$. Demek ki $a_1 = \frac{1}{\sqrt2}$, $n \ge 2$ için $a_n = \frac12$ ve bütün $b_n$'ler 0'dır.
:::

## Christoffel-Darboux formülü

İndirgeme bağıntısı, $x$ bir parametre olmak üzere, $n$'ye göre ikinci mertebeden bir fark denklemidir. Farklı parametreler için iki çözüm, terimleri birbirini götüren bir toplam verir.

::: theorem thm:opol-christoffel-darboux (Christoffel-Darboux formülü) {lean="none: Mathlib has no orthogonal polynomials of a measure"}
$n \ge 0$ olsun. Bütün karmaşık $x \ne y$'ler için
$$ \sum_{j=0}^n p_j(x) \, p_j(y) = a_{n+1} \, \frac{p_{n+1}(x) \, p_n(y) - p_n(x) \, p_{n+1}(y)}{x - y} , $$ {#eq:opol-cd}
ve bütün karmaşık $x$'ler için
$$ \sum_{j=0}^n p_j(x)^2 = a_{n+1} \, \big( p_{n+1}'(x) \, p_n(x) - p_n'(x) \, p_{n+1}(x) \big) . $$ {#eq:opol-cd-diagonal}
:::

::: proof
$W_0 = 0$ ve $j \ge 1$ için $W_j = a_j \big( p_j(x) \, p_{j-1}(y) - p_{j-1}(x) \, p_j(y) \big)$ olsun. $p_j(x)$ için @eq:opol-recurrence bağıntısını $p_j(y)$ ile çarparız. Aynı bağıntıyı $p_j(y)$ için $p_j(x)$ ile çarpar ve çıkarırız. $b_j$'li terimler birbirini götürür ve
$$ (x - y) \, p_j(x) \, p_j(y) = W_{j+1} - W_j \qquad (j \ge 0) . $$
$j = 0, \dots, n$ üzerinden toplam $W_{n+1}$'dir. Bu, @eq:opol-cd eşitliğidir. İkinci formül için
$$ p_{n+1}(x) p_n(y) - p_n(x) p_{n+1}(y) = \big( p_{n+1}(x) - p_{n+1}(y) \big) p_n(y) - \big( p_n(x) - p_n(y) \big) p_{n+1}(y) , $$
yazar, $x - y$'ye böler ve $y \to x$ yaparız.
:::

Bu formüle **Christoffel-Darboux formülü** (Christoffel-Darboux formula) denir. Toplamın bir adı ve bir anlamı vardır. $n \ge 1$ için şöyle olsun:
$$ K_n(x, y) = \sum_{j=0}^{n-1} p_j(x) \, p_j(y) . $$ {#eq:opol-kernel}
$p$, derecesi $n$'den küçük olan bir polinomsa $p = \sum_{j<n} \langle p_j, p \rangle \, p_j$'dir. Demek ki
$$ \int K_n(x, y) \, p(y) \, d\mu(y) = p(x) . $$ {#eq:opol-reproducing}
$K_n$ fonksiyonu, $L^2(\mu)$'nün derecesi $n$'den küçük olan polinomların üzerine ortogonal izdüşümünün çekirdeğidir. Formül, $p_{n-1}$, $p_n$ ve $a_n$'nin bütün çekirdeği belirlediğini söyler.

## Christoffel fonksiyonu

Bir $x$ noktasındaki değeri 1 olan bir polinom $L^2(\mu)$ içinde ne kadar küçük olabilir? Cevap, $n$ derecesinin çözünürlüğüyle bakıldığında $\mu$'nün ne kadarının $x$ yakınında olduğunu ölçer.

::: proposition prop:opol-christoffel-function (Christoffel fonksiyonu) {lean="none: Mathlib has no orthogonal polynomials of a measure"}
$x \in \mathbb{R}$ ve $n \ge 1$ olsun. Karmaşık katsayılı, derecesi $n$'den küçük ve $p(x) = 1$ olan $p$ polinomları arasında $\int |p|^2 \, d\mu$'nün en küçük değeri şudur:
$$ \lambda_n(x) = \frac{1}{\sum_{j=0}^{n-1} p_j(x)^2} = \frac{1}{K_n(x, x)} . $$ {#eq:opol-lambda}
Yalnızca $p(t) = \lambda_n(x) \, K_n(x, t)$ polinomu bu değeri alır.
:::

::: proof
$K_n(x, x) \ge p_0^2 > 0$'dır. $\lambda = 1/K_n(x, x)$ ve $p(x) = \sum c_j \, p_j(x) = 1$ ile $p = \sum_{j<n} c_j \, p_j$ olsun. O zaman $\int |p|^2 \, d\mu = \sum |c_j|^2$'dir ve
$$ 0 \le \sum_{j=0}^{n-1} |c_j - \lambda \, p_j(x)|^2 = \sum_{j=0}^{n-1} |c_j|^2 - 2\lambda \operatorname{Re} \sum_{j=0}^{n-1} c_j \, p_j(x) + \lambda^2 K_n(x, x) = \sum_{j=0}^{n-1} |c_j|^2 - \lambda . $$
Demek ki $\int |p|^2 \, d\mu \ge \lambda$'dır ve eşitlik ancak ve ancak bütün $j$'ler için $c_j = \lambda \, p_j(x)$ ise geçerlidir. Bu katsayılar $p(t) = \lambda \, K_n(x, t)$'yi verir ve bu polinom için $p(x) = 1$'dir.
:::

Bu $\lambda_n$ fonksiyonuna $\mu$'nün **Christoffel fonksiyonu** (Christoffel function) denir. İki basit özelliği vardır. $n$ büyürse daha fazla polinoma izin verilir, dolayısıyla $\lambda_{n+1}(x) \le \lambda_n(x)$'tir. Ayrıca $\int |p|^2 \, d\mu \ge \mu(\{x\}) \, |p(x)|^2$'dir, dolayısıyla bütün $n$'ler için $\lambda_n(x) \ge \mu(\{x\})$'tir.

Legendre ağırlığı için @fig:opol-christoffel, $n \, \lambda_n(x)$'i gösteriyor. $x = 0$'da $n = 5$, $10$ ve $20$ için değerler $2.844$, $3.302$ ve $3.221$'dir. Bunlar $\pi$'ye yaklaşır. $(-1, 1)$ içindeki $x$ için limit $\pi \sqrt{1 - x^2}$'dir ve onu @sec:opol-asymptotics kısmında elde ederiz. $x = 1$ ucunda fonksiyon çok daha küçüktür: $\lambda_n(1) = \frac{2}{n^2}$ (@exr:opol-lambda-end). Demek ki $n$. dereceden bir polinomun, aralığın ucunda genişliği $\frac{1}{n^2}$ mertebesinde olan bir tepesi olabilir; ortada ise yalnızca genişliği $\frac1n$ mertebesinde olan bir tepesi olabilir.

::: figure fig:opol-christoffel {fig=n23-opol-christoffel width=0.8}
Legendre ağırlığı ve $n = 5$, $10$ ve $20$ için $n \, \lambda_n(x)$ fonksiyonları ve $\pi \sqrt{1 - x^2}$ yarım elipsi (kesikli).
:::

::: check chk:opol-recurrence
1. $s_0$ ve $s_1$ momentleriyle yazıldığında $p_0$ ve $b_0$ nedir?
2. $s > 0$ ve $t \in \mathbb{R}$ olsun. $\mu$'nün kütlesini $x \mapsto sx + t$ dönüşümüyle taşırız. $p_n$, $a_n$ ve $b_n$ nasıl değişir?
3. $\mu$'nün desteğinin tam olarak $N$ noktası varsa $p_n$'nin tanımında ne bozulur?
:::
