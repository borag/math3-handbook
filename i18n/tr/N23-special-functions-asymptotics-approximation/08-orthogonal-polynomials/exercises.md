---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/exercises.md
source_hash: "9d0c1bd8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:opol-first-three {level=1}
$[0, 1]$ üzerindeki $dx$ ölçüsü için $p_0$, $p_1$ ve $p_2$'yi hesaplayın.
:::

::: exercise exr:opol-two-nodes {level=1}
$[-1, 1]$ üzerinde $dx$ için iki düğümlü Gauss kuralını bulun. Dört sürekli türevi olan bir $f$ fonksiyonu için hatasını yazın.
:::

::: exercise exr:opol-symmetric {level=1}
$\mu$ simetrik olsun: bütün $S$ Borel kümeleri için $\mu(-S) = \mu(S)$. $p_n(-x) = (-1)^n p_n(x)$ olduğunu ve bütün $b_n$'lerin 0 olduğunu gösterin. Tersine, bütün $b_n$'ler 0 olsun. $p_n(-x) = (-1)^n p_n(x)$ olduğunu gösterin.
:::

::: exercise exr:opol-semicircle {level=1}
$[-1, 1]$ üzerinde $d\mu = \frac2\pi \sqrt{1 - x^2} \, dx$ olsun. $p_n(\cos\theta) = \frac{\sin((n+1)\theta)}{\sin\theta}$ olduğunu gösterin ve $a_n$ ile $b_n$'yi bulun.
:::

::: exercise exr:opol-least-norm {level=2}
1. Baş katsayısı 1 olan $n$. dereceden bütün polinomlar arasında $L^2(\mu)$ içindeki en küçük normun $p_n/\kappa_n$ polinomuna ve yalnızca ona ait olduğunu gösterin. Norm nedir?
2. $\int_{-1}^1 (x^3 + bx^2 + cx + d)^2 \, dx$'in en küçük değeri nedir?
:::

::: exercise exr:opol-quasi {level=2}
$n \ge 1$ ve $c$ gerçek olsun. $p_{n+1} + c \, p_n$'nin $n + 1$ farklı gerçek sıfırı olduğunu ve bunların en çok birinin $\mu$'nün desteğini içeren en küçük aralığın dışında olduğunu gösterin.
:::

::: exercise exr:opol-determinant {level=2}
$D_0 = 1$ olsun ve $D_n$, momentlerin $(s_{i+j})_{0 \le i, j \le n-1}$ matrisinin determinantı olsun. $D_n > 0$ olduğunu ve şunu gösterin:
$$ p_n(x) = \frac{1}{\sqrt{D_n D_{n+1}}} \det \begin{pmatrix} s_0 & s_1 & \cdots & s_n \\ s_1 & s_2 & \cdots & s_{n+1} \\ \vdots & \vdots & & \vdots \\ s_{n-1} & s_n & \cdots & s_{2n-1} \\ 1 & x & \cdots & x^n \end{pmatrix} . $$
$\kappa_n$ ve $a_n^2$'yi $D_n$ sayılarından bulun.
:::

::: exercise exr:opol-chebyshev-weights {level=2}
$(-1, 1)$ üzerindeki $(1 - x^2)^{-1/2} \, dx$ ölçüsü için $n$ düğümlü Gauss kuralının şu olduğunu gösterin:
$$ \int_{-1}^1 \frac{f(x)}{\sqrt{1 - x^2}} \, dx \approx \frac\pi n \sum_{k=1}^n f \Big( \cos \frac{(2k - 1)\pi}{2n} \Big) . $$
Bütün ağırlıklar eşittir.
:::

::: exercise exr:opol-laguerre-derivative {level=2}
$n \ge 1$ ve $\alpha > -1$ için $\frac{d}{dx} L_n^{(\alpha)}(x) = -L_{n-1}^{(\alpha+1)}(x)$ olduğunu gösterin.
:::

::: exercise exr:opol-hermite-laguerre {level=2}
$H_{2n}(x) = (-1)^n \, 2^{2n} \, n! \; L_n^{(-1/2)}(x^2)$ olduğunu gösterin. $H_{2n+1}$ için aynı türden bir formül bulun.
:::

::: exercise exr:opol-radau {level=2}
$\int_{-1}^1 f \, dx$ için, $-1$ düğümü ve $n$ düğümü daha olan ve derecesi en çok $2n$ olan bütün polinomlar için kesin olan bir kural arıyoruz.

1. Böyle bir kuralın var olduğunu, $n$ düğümün $P_n^{(0,1)}$'in sıfırları olduğunu ve bütün ağırlıkların pozitif olduğunu gösterin.
2. $n = 1$ için kuralı bulun.
:::

::: exercise exr:opol-lambda-end {level=2}
1. Legendre ağırlığı için $\lambda_n(1) = \frac{2}{n^2}$ olduğunu gösterin.
2. Derecesi $n$'den küçük olan her $p$ polinomu için $|p(1)|^2 \le \frac{n^2}{2} \int_{-1}^1 |p|^2 \, dx$ olduğunu çıkarın. Eşitlik ne zaman geçerlidir?
:::

::: exercise exr:opol-quarter {level=2}
$(0, \infty)$ üzerindeki $e^{-x^{1/4}}$ ve $e^{-x^{1/4}} (1 - \sin x^{1/4})$ ağırlıklarının $s_n$ momentlerinin bütün $n \ge 0$ için aynı olduğunu gösterin. Polinomlar $L^2((0, \infty), e^{-x^{1/4}} dx)$ içinde yoğun mudur?
:::

::: exercise exr:opol-turan {level=3}
Turán eşitsizliğini ispatlayın: $n \ge 1$ ve $-1 \le x \le 1$ için $P_n(x)^2 \ge P_{n-1}(x) \, P_{n+1}(x)$'tir ve eşitlik yalnızca $x = \pm 1$'dedir.

İpucu: @eq:opol-gen-legendre eşitliğini kullanarak $P_{n-1}$ ve $P_{n+1}$'i $x$, $P_n$ ve $P_n'$ ile yazın. Sonra farkı $1 - x^2$'ye bölün ve türevini inceleyin.
:::

::: exercise exr:opol-bochner {level=3}
$\mu$, @sec:opol-recurrence kısmındaki gibi, ortonormal polinomları $p_n$ olan bir ölçü olsun. $A$, $B$ ve $C$, $\mathbb{R}$ üzerinde, $A$ sıfır fonksiyonu olmamak üzere, gerçek fonksiyonlar ve $D y = A y'' + B y' + C y$ olsun. Her $n \ge 0$ için $D p_n = \nu_n \, p_n$ olan bir $\nu_n$ sayısının var olduğunu varsayalım. $x$'in afin bir değişiminden sonra $p_n$'lerin, sabit çarpanlar farkıyla, Hermite polinomları, bir $\alpha > -1$ ile $L_n^{(\alpha)}$ polinomları ya da bazı $\alpha, \beta > -1$ ile $P_n^{(\alpha,\beta)}$ polinomları olduğunu gösterin.

İpucu: $A$, $B$ ve $C$'nin, dereceleri en çok 2, 1 ve 0 olan polinomlar olduğunu gösterin. Sonra $A$ ve $B$'nin bütün $s_n/s_0$ bölümlerini belirlediğini gösterin.
:::

::: exercise exr:opol-zeros-decrease {level=3}
$\beta > -1$ sabit olsun ve $x_1(\alpha) < \dots < x_n(\alpha)$, $P_n^{(\alpha,\beta)}$'nın sıfırları olsun. Her $x_k(\alpha)$'nın $\alpha \in (-1, \infty)$'un kesin azalan bir fonksiyonu olduğunu gösterin.

İpucu: $P_n^{(\alpha,\beta)}(x)/(x - x_k(\alpha))$ polinomunun derecesi $n - 1$'dir. Ortogonalliği sabit bir $\alpha_0$ sayısının yakınındaki $\alpha$ için yazın ve $\alpha_0$'da türev alın. Sonra Gauss kuralını kullanın.
:::

::: exercise exr:opol-carleman {level=4 source=simon1998}
$b_n \in \mathbb{R}$ ve $\sum_{n=1}^\infty \frac{1}{a_n} = \infty$ ile $a_n > 0$ olsun. @thm:opol-favard içindeki ölçünün tek olduğunu gösterin. Bu, Carleman'ın bir teoremidir.

İpucu: $\mu$ ve $\nu$ böyle iki ölçü ve $z \notin \mathbb{R}$ için $m_\mu(z) = \int \frac{d\mu(x)}{x - z}$ olsun. $m_\mu(z) \ne m_\nu(z)$ ise $\sum |p_n(z)|^2 < \infty$ olduğunu gösterin. Sonra @eq:opol-cd eşitliğini $z$ ve $\overline z$ için kullanın.
:::

::: exercise exr:opol-freud {level=2 compute=true}
$\mathbb{R}$ üzerinde $d\mu = e^{-x^4} \, dx$ olsun.

1. $a_0$ 0 demek olmak üzere, $n \ge 1$ için $4 a_n^2 (a_{n-1}^2 + a_n^2 + a_{n+1}^2) = n$ olduğunu gösterin.
2. $a_1^2$'yi iki gama fonksiyonundan, sonra $a_2^2, \dots, a_4^2$'yi hesaplayın ve 5 düğümlü Gauss kuralının düğümlerini ve ağırlıklarını bulun.
3. Madde 1'deki formülle çift duyarlıkta $n = 30$'a kadar devam edin. Ne olur?
:::

::: exercise exr:opol-lean {level=2 lean=true}
$p_0 = 1$, $p_1 = x - b_0$ ve gerçek $b_n$ ve $c_n$ sayılarıyla $p_{n+2} = (x - b_{n+1}) \, p_{n+1} - c_{n+1} \, p_n$ olsun. $p_n$'nin derecesinin $n$ ve baş katsayısının 1 olduğunu Lean'de ispatlayın. `ℝ[X]` tipini ve `Polynomial.Monic` yüklemini kullanın.
:::

## Konuşalım

- $n$ düğümlü bir Gauss kuralı, ölçünün $2n$ momentini bilir, başka hiçbir şeyi bilmez. Bir ölçü hakkındaki hangi sorular için bu yeter, hangileri için yetmez?
- Bir fonksiyonun eşit aralıklı noktalardaki değerlerinin bir tablosunu alıyorsunuz. Hiç kimse onu yeniden ölçemez. Bu bölümden yine de neyi kullanabilirsiniz?
- $p_n$'nin sıfırları birbirinden kaçınır: hiçbir zaman çift katlı değildirler ve Legendre ağırlığı için açıya göre neredeyse eşit aralıklıdırlar. Onları, birinin rastgele seçtiği $n$ nokta ile karşılaştırın. İki kümeden hangisi bir integral için daha iyidir ve neden?
