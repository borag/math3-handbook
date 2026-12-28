---
title: "Alıştırmalar"
source: content/N7-functional-analysis/11-banach-algebras/exercises.md
source_hash: "b6efa437"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gelf-inverse-l1 {level=1}
1. $e_0 - \frac12 e_1$'in $\ell^1(\mathbb{N})$ içinde tersinir olduğunu gösterin ve tersini bulun.
2. $e_1 - \frac12 e_0$'ın $\ell^1(\mathbb{Z})$ içinde tersinir olduğunu, $\ell^1(\mathbb{N})$ içinde ise olmadığını gösterin. $\ell^1(\mathbb{Z})$ içindeki tersini bulun.
:::

::: exercise exr:gelf-c2 {level=1}
1. $\mathbb{C}^2$'ye $(a_1, a_2)(b_1, b_2) = (a_1 b_1, a_2 b_2)$ çarpımını ve $\max(|a_1|, |a_2|)$ normunu verin. Bütün karakterlerini bulun ve $(a_1, a_2)$'nin spektrumunu bulun.
2. Karmaşık $2 \times 2$ matrislerin cebiri üzerinde sıfırdan farklı çarpımsal bir doğrusal fonksiyonel olmadığını gösterin.
:::

::: exercise exr:gelf-c-star-ck {level=1}
1. $f^* = \overline{f}$ ile $C(K)$'nin @eq:gelf-c-star eşitliğini sağladığını gösterin.
2. $\ell^1(\mathbb{Z})$ üzerinde $(x^*)_n = \overline{x_{-n}}$ diyelim. Bunun $\lVert x^* \rVert_1 = \lVert x \rVert_1$ olan bir involüsyon olduğunu gösterin ve $x = e_0 + e_1 - e_2$ için $\lVert x^* x \rVert_1$ ve $\lVert x \rVert_1^2$'yi hesaplayın.
:::

::: exercise exr:gelf-weighted {level=2}
$\ell^1_\omega(\mathbb{Z})$, $\mathbb{Z}$ üzerinde $\lVert x \rVert_\omega = \sum_n |x_n| \, 2^{|n|} < \infty$ olan $x$ dizilerinin, @eq:gelf-convolution çarpımıyla alınan uzayı olsun.

1. $\ell^1_\omega(\mathbb{Z})$'nin birimli değişmeli bir Banach cebiri olduğunu gösterin.
2. Karakterlerinin, $\frac12 \le |w| \le 2$ olmak üzere, $x \mapsto \sum_n x_n w^n$ dönüşümleri olduğunu gösterin. $\sigma(e_1)$'i bulun.
3. $2 e_0 - e_1$, $\ell^1_\omega(\mathbb{Z})$ içinde tersinir midir? $\ell^1(\mathbb{Z})$ içinde tersinir midir?
:::

::: exercise exr:gelf-bidisc {level=2}
$\ell^1(\mathbb{N}^2)$, $\sum_{j, k} |x_{j k}| < \infty$ olan $(x_{j k})_{j, k \ge 0}$ ailelerinin, $(x * y)_{j k} = \sum_{p \le j, \, q \le k} x_{p q} \, y_{j - p, \, k - q}$ çarpımıyla alınan uzayı olsun.

1. Bunun birimli değişmeli bir Banach cebiri olduğunu gösterin.
2. Karakterlerinin, $|w_1| \le 1$ ve $|w_2| \le 1$ olmak üzere, $x \mapsto \sum_{j, k} x_{j k} w_1^j w_2^k$ dönüşümleri olduğunu ve $\Delta(\ell^1(\mathbb{N}^2))$'nin kapalı bidiske homeomorf olduğunu gösterin.
3. $e_{j k}$, $(j, k)$'de $1$, öteki yerlerde $0$ olan aile olsun. $e_{0 0} - \frac12 e_{1 0} - \frac12 e_{0 1}$ tersinir midir?
:::

::: exercise exr:gelf-cos-squared {level=2}
$f(t) = (2 + \cos t)^{-2}$ ve $r = 2 - \sqrt3$ olsun.

1. $f \in W$ olduğunu iki yoldan gösterin: @thm:gelf-wiener ile ve @eq:gelf-product ile birlikte @eq:gelf-two-plus-cos ile.
2. $f$'nin katsayılarının $c_n = (-r)^{|n|} \big( \frac{2}{3 \sqrt3} + \frac{|n|}{3} \big)$ olduğunu gösterin.
3. $\lVert f \rVert_W$'yi bulun.
:::

::: exercise exr:gelf-not-dense {level=2}
$\Delta(\ell^1(\mathbb{N}))$'yi @prop:gelf-disc ile $\overline{\mathbb{D}}$'yle özdeşleştirin. $g(w) = |w|^2$ olsun.

1. $x \in \ell^1(\mathbb{N})$ olmak üzere her $p = \hat{x}$ dönüşümü için $p(0) = \frac{1}{2 \pi} \int_0^{2 \pi} p(e^{i t}) \, dt$ olduğunu gösterin.
2. Her $x \in \ell^1(\mathbb{N})$ için $\lVert \hat{x} - g \rVert_\infty \ge \frac12$ olduğunu gösterin. Buradan, Gelfand dönüşümünün görüntü kümesinin $C(\overline{\mathbb{D}})$ içinde yoğun olmadığını çıkarın.
:::

::: exercise exr:gelf-c1 {level=2}
$A = C^1[0, 1]$, türevi sürekli olan fonksiyonların, $\lVert f \rVert = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$ normuyla alınan uzayı olsun.

1. $A$'nın birimli değişmeli bir Banach cebiri olduğunu gösterin.
2. $A$'nın karakterlerinin, $s \in [0, 1]$ olmak üzere, $\delta_s$ değerlendirmeleri olduğunu gösterin.
3. $u(x) = x$ olsun. $r(u)$ ve $\lVert u \rVert$'yu bulun ve $A$'nın Gelfand dönüşümünün normu korumadığını gösterin.
:::

::: exercise exr:gelf-exponential {level=2}
$A$, birimli değişmeli bir Banach cebiri olsun ve $a \in A$ için $e^a = \sum_{n \ge 0} a^n / n!$ olsun.

1. Serinin yakınsadığını, $e^{a + b} = e^a e^b$ olduğunu ve $e^a$'nın tersinir olduğunu gösterin.
2. $\sigma(e^a) = \{ e^z : z \in \sigma(a) \}$ olduğunu gösterin.
3. $h$, bir C*-cebirinin öz-eşlenik bir elemanı olsun. $e^{i h}$'nin üniter olduğunu gösterin.
:::

::: exercise exr:gelf-polar {level=2}
1. Satırları $(0, 1)$ ve $(0, 0)$ olan $T$ matrisi için @prop:gelf-square-root önermesindeki $|T|$ ve $U$'yu bulun.
2. Aynısını, $g \in C[0, 1]$ olmak üzere, $L^2[0, 1]$ üzerindeki $M_g$ için yapın.
3. $T \in B(H)$ tersinir olsun. $T$'nin, ancak ve ancak $U |T| = |T| U$ ise normal olduğunu gösterin.
:::

::: exercise exr:gelf-real-mazur {level=3}
$A$, @def:gelf-banach-algebra tanımındaki gibi, ama gerçek skalerlerle tanımlanan, her $a \ne 0$ elemanı tersinir olan, birimli değişmeli gerçek bir Banach cebiri olsun. Bu alıştırma, $A$'nın $\mathbb{R}$'ye ya da $\mathbb{C}$'ye izomorf olduğunu gösterir.

1. $B$, $x + i y$ diye yazılan $(x, y) \in A \times A$ çiftlerinin, $(x + i y)(u + i v) = (x u - y v) + i (x v + y u)$ çarpımıyla alınan kümesi olsun. $\lVert x + i y \rVert_1 = \sup_\theta \big( \lVert x \cos \theta - y \sin \theta \rVert + \lVert x \sin \theta + y \cos \theta \rVert \big)$ diyelim. $B$'nin karmaşık bir cebir olduğunu ve $\lVert \cdot \rVert_1$'in $\lVert z w \rVert_1 \le \lVert z \rVert_1 \lVert w \rVert_1$ olan tam bir norm olduğunu gösterin. $B$ üzerinde, onu bir Banach cebiri yapan denk bir norm bulun.
2. $a \in A$ ve $\alpha, \beta$ gerçek olmak üzere $\alpha + i \beta \in \sigma_B(a)$ olsun. $a^2 - 2 \alpha a + \alpha^2 + \beta^2 = 0$ olduğunu gösterin.
3. Buradan, $A = \mathbb{R} 1$ olduğunu ya da $j^2 = -1$ olmak üzere $A = \mathbb{R} 1 + \mathbb{R} j$ olduğunu çıkarın.
:::

::: exercise exr:gelf-isometric-transform {level=3}
$A$, birimli değişmeli bir Banach cebiri olsun.

1. Her $a \in A$ için $\lVert \hat{a} \rVert_\infty = \lVert a \rVert$ olmasının, ancak ve ancak her $a \in A$ için $\lVert a^2 \rVert = \lVert a \rVert^2$ ise geçerli olduğunu gösterin.
2. @exr:gelf-c1 alıştırmasındaki cebirin ikinci koşulu sağlamadığını kontrol edin.
:::

::: exercise exr:gelf-wiener-two {level=3}
$\sum_{m, n} |c_{m n}| < \infty$ olmak üzere $f(s, t) = \sum_{m, n \in \mathbb{Z}} c_{m n} e^{i (m s + n t)}$ olsun ve $f$'nin $\mathbb{R}^2$ üzerinde sıfırı olmadığını varsayalım. $1 / f$'nin aynı biçimde olduğunu gösterin. Kullandığınız cebiri ve karakterlerini betimleyin.
:::

::: exercise exr:gelf-c-star-norm {level=3}
$A$ ve $B$ birimli C\*-cebirleri olsun ve $\pi \colon A \to B$ doğrusal ve çarpımsal, $\pi(1) = 1$ ve $\pi(a^*) = \pi(a)^*$ olsun. $\pi$'nin sürekli olduğunu varsaymayın.

1. Her $a \in A$ için $\sigma(\pi(a)) \subseteq \sigma(a)$ olduğunu gösterin.
2. $\lVert \pi(a) \rVert \le \lVert a \rVert$ olduğunu gösterin.
3. Buradan, involüsyonu olan bir cebir üzerinde, onu bir C*-cebiri yapan en çok bir norm bulunduğunu çıkarın.
:::

::: exercise exr:gelf-gelfand1941 {level=4 source=gelfand1941}
Gelfand'ın makalesi değişmeli normlu bir halkanın radikalini tanımladı. $A$, birimli değişmeli bir Banach cebiri olsun. Radikali, maksimal ideallerinin kesişimidir.

1. Radikalin, Gelfand dönüşümünün çekirdeği olduğunu ve $\lVert a^n \rVert^{1/n} \to 0$ olan $a$'ların kümesi olduğunu gösterin.
2. $L^1[0, 1]$ üzerinde $(f * g)(x) = \int_0^x f(x - y) \, g(y) \, dy$ diyelim. $f * g = g * f$ olduğunu ve $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$ olduğunu gösterin.
3. $f$ sınırlı olsun ve $f^{* n}$, $n$ tane $f$ çarpanının çarpımı olsun. $\lVert f^{* n} \rVert_1 \le \lVert f \rVert_\infty^n / n!$ olduğunu gösterin.
4. $(f, \lambda)(g, \mu) = (f * g + \lambda g + \mu f, \lambda \mu)$ ve $\lVert (f, \lambda) \rVert = \lVert f \rVert_1 + |\lambda|$ ile $A_1 = L^1[0, 1] \times \mathbb{C}$ olsun. $A_1$'in birimli değişmeli bir Banach cebiri olduğunu, $(f, \lambda) \mapsto \lambda$'nın onun tek karakteri olduğunu ve radikalinin $L^1[0, 1] \times \{0\}$ olduğunu gösterin.
:::

::: exercise exr:gelf-gelfandnaimark1943 {level=4 source=gelfandnaimark1943}
Gelfand ve Naimark, aşağıda varsayılan gibi ek varsayımlar altında, bir C\*-cebirinin, bir $B(H)$'nin eşlenik operatör alma altında kapalı olan kapalı bir alt cebiri olduğunu gösterdi. $A$, birimli bir C\*-cebiri olsun ve her $a \in A$ için $\sigma(a^* a) \subseteq [0, \infty)$ olduğunu varsayın. Bu, her C\*-cebirinde geçerlidir, ama ispatı daha uzundur. $A$'nın bir durumu, $\omega(1) = 1 = \lVert \omega \rVert$ olan doğrusal bir $\omega \colon A \to \mathbb{C}$ dönüşümüdür.

1. $\omega$ bir durum olsun. $h = h^*$ için $\omega(h)$'nin gerçek olduğunu ve $\omega(a^* a) \ge 0$ olduğunu gösterin. İkinci iddia için $\lVert p \rVert \le 1$ olan $p = a^* a$'yı alın ve $\lVert 1 - p \rVert$'yi bulun.
2. $\langle a, b \rangle = \omega(a^* b)$'nin $A$ üzerinde pozitif yarı tanımlı bir form olduğunu ve $N = \{ a : \omega(a^* a) = 0 \}$'ın, $a \in N$ ve $b \in A$ için $b a \in N$ olan bir alt uzay olduğunu gösterin.
3. $\omega(b^* a^* a b) \le \lVert a \rVert^2 \omega(b^* b)$ olduğunu gösterin. $1$ ve $a^* a$ ile üretilen değişmeli C*-cebirinde $\lVert a \rVert^2 - a^* a$'nın $c$ karekökünü kullanın.
4. $H_\omega$, bu iç çarpımla $A / N$'nin tamlaması olsun. $\pi_\omega(a) [b] = [a b]$'nin, $B(H_\omega)$ içinde $\lVert \pi_\omega(a) \rVert \le \lVert a \rVert$ olan bir operatöre genişlediğini, $\pi_\omega(a^*) = \pi_\omega(a)^*$ olduğunu ve $\langle [1], \pi_\omega(a) [1] \rangle = \omega(a)$ olduğunu gösterin.
5. $a \in A$ için $\omega(a^* a) = \lVert a \rVert^2$ olan bir durum bulun. Buradan, $\pi_\omega$'ların bütün durumlar üzerinden alınan direkt toplamının normu koruduğunu çıkarın.
:::

::: exercise exr:gelf-fft-aliasing {level=2 compute=true}
$a > 1$ olmak üzere $f = a + \cos t$ için @alg:gelf-inverse algoritmasını kullanın.

1. Kısım 11.1'deki gibi $1/f$'nin katsayılarını bulun.
2. $a = 2$ için, $N = 4$, $8$, $16$ ve $32$ iken $d_0$'daki hatayı bir tabloda gösterin ve onu Kısım 11.4'ün hata formülüyle karşılaştırın.
3. $a = 1.01$ için, $d_0$'daki hatanın $10^{-12}$'nin altında olduğu, 2'nin kuvveti olan en küçük $N$'yi bulun ve bunun neden $a = 2$ için olandan bu kadar büyük olduğunu açıklayın.
:::

::: exercise exr:gelf-lean {level=2 lean=true}
Mathlib ile Lean'de `A` karmaşık bir Banach cebiri ve `a : A` olsun. @prop:gelf-radius önermesindeki Gelfand formülünü, `(‖a ^ n‖₊ : ℝ≥0∞) ^ (1 / n : ℝ)` ifadesinin `spectralRadius ℂ a`'ya yakınsadığı biçimde ispatlayın. `spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius` teoremini kullanın. Sonra, `‖1‖ = 1` iken `spectralRadius ℂ a`'nın en çok `‖a ^ (n + 1)‖₊ ^ (1 / (n + 1))` olduğunu ispatlayın.
:::

::: lean exr:gelf-lean
:::
