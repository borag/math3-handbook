---
title: Dizilerin ve fonksiyonların uzayları
source: content/N3-real-analysis/01-metric-spaces/03-ms-function-spaces.md
source_hash: "a72b06f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ uzayının bir noktası, $n$ sayıdan oluşan bir listedir. Bir gerçek dizi $x = (x_1, x_2, x_3, \dots)$ hiç bitmeyen bir listedir. Bir aralık üzerindeki bir fonksiyon ise aralığın her noktası için bir bileşeni olan bir listedir. @sec:ms-distances içindeki üç uzaklığın, bu daha uzun listeler için benzerleri vardır: toplamların yerine seriler ya da integraller, maksimumların yerine supremumlar gelir. Tek yeni sorun, bir serinin ıraksayabilmesi ve bir supremumun sonsuz olabilmesidir. Bu yüzden aşağıdaki her uzay, yalnızca uzaklığın sonlu olduğu dizileri ya da fonksiyonları içerir.

## Üç dizi uzayı

::: definition def:ms-sequence-spaces ($\ell^1$, $\ell^2$ ve $\ell^\infty$ uzayları)
$x = (x_k)$ ve $y = (y_k)$, $k = 1, 2, 3, \dots$ ile indekslenen gerçek diziler olsun.

1. $\ell^1$, $\sum_{k=1}^\infty |x_k|$ toplamı sonlu olan dizilerin kümesidir. Metriği $d_1(x, y) = \sum_{k=1}^\infty |x_k - y_k|$ ile verilir.
2. $\ell^2$, $\sum_{k=1}^\infty x_k^2$ toplamı sonlu olan dizilerin kümesidir. Metriği $d_2(x, y) = \big( \sum_{k=1}^\infty (x_k - y_k)^2 \big)^{1/2}$ ile verilir.
3. $\ell^\infty$, sınırlı dizilerin kümesidir. Metriği $d_\infty(x, y) = \sup_k |x_k - y_k|$ ile verilir.

Bu bölümde bu uzayların her birine bir **dizi uzayı** (sequence space) denir. $\lVert x \rVert_1 = d_1(x, 0)$, $\lVert x \rVert_2 = d_2(x, 0)$ ve $\lVert x \rVert_\infty = d_\infty(x, 0)$ yazarız.
:::

Her uzaklık sonlu bir sayıdır. $\ell^1$ için $|x_k - y_k| \le |x_k| + |y_k|$ terimlerinin toplamı yakınsaktır, bu yüzden karşılaştırma testi (@thm:comparison-test) sonlu bir $d_1(x, y)$ verir. $\ell^2$ için $(s - t)^2 \le 2s^2 + 2t^2$ eşitsizliği aynı işi görür. Bu eşitsizlik, başka bir yazımla $(s + t)^2 \ge 0$ demektir. $\ell^\infty$ için, her $k$ için $|x_k| \le M$ ve $|y_k| \le M'$ ise $|x_k - y_k| \le M + M'$ olur. $\ell^p$ adı, her $p \ge 1$ için bir uzay içeren bir aileye aittir. Bu aile @exr:ms-lp-spaces alıştırmasında ele alınır.

::: example ex:ms-sequence-spaces (Üyeler ve üye olmayanlar)
1. $x_k = 1/k$ dizisi $\ell^2$ içindedir, çünkü $\sum 1/k^2$ yakınsar. $\ell^1$ içinde değildir, çünkü harmonik seri ıraksar.
2. $x_k = 2^{-k}$ dizisi üç uzayın hepsinin içindedir. Bu dizi için $\lVert x \rVert_1 = 1$, $\lVert x \rVert_2 = (1/3)^{1/2}$ ve $\lVert x \rVert_\infty = 1/2$ olur.
3. $x_k = 1$ sabit dizisi $\ell^\infty$ içindedir, diğer ikisinin hiçbirinde değildir.
4. $e^{(n)}$, $n$'inci yerinde 1, diğer yerlerde 0 olan dizi olsun. $m \ne n$ için $d_1(e^{(m)}, e^{(n)}) = 2$, $d_2(e^{(m)}, e^{(n)}) = \sqrt{2}$ ve $d_\infty(e^{(m)}, e^{(n)}) = 1$ olur. Yani üç uzayın her biri, birbirine sabit bir uzaklıkta bulunan sonsuz sayıda nokta içerir. Bolzano-Weierstrass teoremi gereğince $\mathbb{R}^n$ içinde bu durum sınırlı bir kümenin içinde olamaz; Bölüm 4 bu farka geri döner.
:::

Örnekler $\ell^1 \subseteq \ell^2 \subseteq \ell^\infty$ kapsamalarını düşündürür ve bunlar doğrudur. $\ell^2$ içindeki bir dizide $x_k^2 \to 0$ olur, dolayısıyla dizi sınırlıdır. $\ell^1$ içindeki bir dizide yeterince büyük her $k$ için $|x_k| \le 1$ olur. O zaman $x_k^2 \le |x_k|$ olur ve karşılaştırma testi diziyi $\ell^2$ içine koyar.

$\ell^1$ ve $\ell^\infty$ için üçgen eşitsizliği, düzlemdeki gibi gerçek doğrudan gelir. $\ell^1$ için $|x_k - z_k| \le |x_k - y_k| + |y_k - z_k|$ eşitsizliklerini $k$ üzerinden toplayın. $\ell^\infty$ için sağ taraf her $k$ için en çok $d_\infty(x, y) + d_\infty(y, z)$ olur. Bu yüzden sol tarafların supremumu da bu toplamdan büyük olamaz. $\ell^2$ için serilere ilişkin Cauchy-Schwarz eşitsizliğine ihtiyacımız var.

::: theorem thm:ms-cauchy-schwarz-sequences (Diziler için Cauchy-Schwarz eşitsizliği)
$x$ ve $y$, $\ell^2$ içinde olsun. O zaman $\sum_{k=1}^\infty x_k y_k$ serisi mutlak yakınsaktır ve
$$ \Big| \sum_{k=1}^\infty x_k y_k \Big| \le \lVert x \rVert_2 \, \lVert y \rVert_2 . $$
Ayrıca $d_2$ üçgen eşitsizliğini sağlar, dolayısıyla $d_2$ ile birlikte $\ell^2$ bir metrik uzaydır.
:::

::: proof
Her $n$ için @lem:ms-cauchy-schwarz-sums, $|x_1|, \dots, |x_n|$ ve $|y_1|, \dots, |y_n|$ sayılarına uygulanırsa şu elde edilir:
$$ \sum_{k=1}^n |x_k y_k| \le \Big( \sum_{k=1}^n x_k^2 \Big)^{1/2} \Big( \sum_{k=1}^n y_k^2 \Big)^{1/2} \le \lVert x \rVert_2 \, \lVert y \rVert_2 . $$
$\sum |x_k y_k|$ serisinin kısmi toplamları artan ve sınırlıdır, bu yüzden seri yakınsar ve toplamı en çok $\lVert x \rVert_2 \lVert y \rVert_2$ olur. Böylece $\sum x_k y_k$ mutlak yakınsaktır (@def:absolute-convergence) ve $|\sum x_k y_k| \le \sum |x_k y_k|$ eşitsizliği istenen sonucu verir.

Üçgen eşitsizliği için $\ell^2$ içinde $x$, $y$ ve $z$ alın. Her $n$ için $\mathbb{R}^n$ içindeki @prop:ms-euclidean-triangle şunu verir:
$$ \Big( \sum_{k=1}^n (x_k - z_k)^2 \Big)^{1/2} \le \Big( \sum_{k=1}^n (x_k - y_k)^2 \Big)^{1/2} + \Big( \sum_{k=1}^n (y_k - z_k)^2 \Big)^{1/2} \le d_2(x, y) + d_2(y, z) . $$
$n \to \infty$ olsun. Karekök sürekli olduğu için sol taraf $d_2(x, z)$ değerine yakınsar ve sağdaki sınır $n$'ye bağlı değildir. Böylece $d_2(x, z) \le d_2(x, y) + d_2(y, z)$ olur. Pozitiflik ve simetri formülden açıktır.
:::

İspatta, analizde sık görülen bir örüntü var. Sonlu toplamlar için bir eşitsizlik ispatlayın, sınırın terim sayısına bağlı olmadığına dikkat edin ve limite geçin. $\le$ biçimindeki eşitsizlikler limitte korunur, kesin eşitsizlikler korunmayabilir.

## Sınırlı fonksiyonlar ve düzgün uzaklık

$X$ herhangi bir küme olsun ve $B(X)$, $f \colon X \to \mathbb{R}$ biçimindeki sınırlı fonksiyonların kümesi olsun. N1, sınırlı bir fonksiyonun $\lVert f \rVert_X = \sup_{x \in X} |f(x)|$ düzgün normunu tanımladı (@def:uniform-norm) ve onu düzgün yakınsaklığı ölçmek için kullandı. Burada diziler için olduğu gibi bu norm için $\lVert f \rVert_\infty$ yazıyoruz. İki sınırlı fonksiyon arasındaki düzgün uzaklık şudur:
$$ d_\infty(f, g) = \lVert f - g \rVert_\infty = \sup_{x \in X} |f(x) - g(x)| , $$
yani iki grafik arasındaki dikey açıklıkların supremumu (@fig:ms-uniform-distance).

::: figure fig:ms-uniform-distance {fig=n3-ms-uniform-distance width=0.6}
$[0, 2]$ üzerinde $f(x) = \tfrac32 - (x - 1)^2$ ve $g(x) = \tfrac{x}{2}$ fonksiyonları. Grafikler arasındaki en büyük dikey açıklık $x = \tfrac34$ noktasındadır ve orada $f - g = \tfrac{17}{16}$ olur. Yani $d_\infty(f, g) = \tfrac{17}{16}$.
:::

::: theorem thm:ms-uniform-distance (Sınırlı fonksiyonlar uzayı)
Her $X$ kümesi için düzgün uzaklık $d_\infty$, $B(X)$ üzerinde bir metriktir.
:::

::: proof
İki sınırlı fonksiyonun farkı sınırlıdır, bu yüzden $d_\infty(f, g)$ sonlu bir sayıdır ve en az 0'dır. $d_\infty(f, g) = 0$ ise her $x$ için $|f(x) - g(x)| \le 0$ olur, dolayısıyla $f = g$ olur. $|f(x) - g(x)| = |g(x) - f(x)|$ olduğu için simetri sağlanır. Üçgen eşitsizliği için @prop:fs-norm-rules içindeki $\lVert u + v \rVert_\infty \le \lVert u \rVert_\infty + \lVert v \rVert_\infty$ kuralını, toplamı $f - h$ olan $u = f - g$ ve $v = g - h$ için uygulayın.
:::

$X = \{1, 2, 3, \dots\}$ için $X$ üzerindeki bir fonksiyon bir dizidir ve $B(X)$, $\ell^\infty$ olur. $X = \{1, \dots, n\}$ için $B(X)$, $d_\infty$ ile birlikte $\mathbb{R}^n$ olur. Yani $B(X)$, maksimum uzaklıklı önceki örnekleri içerir. Bu bölümdeki en büyük uzaydır ve @exr:ms-kuratowski, her metrik uzayın bu türden bir uzayın içinde yer aldığını gösterir.

$B(X)$ dilinde, @prop:fs-uniform-norm gereğince, sınırlı $f_n$ fonksiyonlarından oluşan bir dizi $X$ üzerinde $f$ fonksiyonuna ancak ve ancak $d_\infty(f_n, f) \to 0$ ise düzgün yakınsar. Yani N1'in ayrı bir kavram olarak ele aldığı düzgün yakınsaklık, tek bir metrik uzaydaki noktalar dizisinin yakınsamasıdır. Bölüm 2 her metrik uzayda yakınsamayı tanımlar ve Bölüm 7 bu metrikle sürekli fonksiyonlar uzayını inceler.

## $L^1$ uzaklığı

Düzgün uzaklık, iki grafik arasındaki en büyük açıklığa bakar. Başka bir uzaklık ise bütün açıklıklara birlikte, integralleriyle bakar. $C[a, b]$, $f \colon [a, b] \to \mathbb{R}$ biçimindeki sürekli fonksiyonların kümesi olsun ve şunu tanımlayın:
$$ d_1(f, g) = \int_a^b |f(x) - g(x)| \, dx . $$
Bu, iki grafik arasındaki alandır (@fig:ms-l1-distance). $|f - g|$ fonksiyonu süreklidir, bu yüzden integral vardır (@thm:continuous-integrable).

::: figure fig:ms-l1-distance {fig=n3-ms-l1-distance width=0.6}
@fig:ms-uniform-distance içindeki iki fonksiyonun aynısı. Grafikler arasındaki taralı alan $d_1(f, g)$'ye eşittir. Grafikler birbirini $x = (3 + \sqrt{17})/4$ noktasında keser, bu yüzden alanın iki parçası vardır ve değeri yaklaşık $1.44$ olur.
:::

::: proposition prop:ms-l1-distance ($L^1$ uzaklığı)
$d_1$ fonksiyonu $C[a, b]$ üzerinde bir metriktir.
:::

::: proof
Negatif olmayan bir fonksiyonun integrali negatif değildir, bu yüzden $d_1(f, g) \ge 0$ olur ve simetri açıktır. Üçgen eşitsizliği için $|f - h| \le |f - g| + |g - h|$ eşitsizliğinin $[a, b]$ üzerinden integralini alın ve integralin doğrusallığını ve monotonluğunu kullanın (@thm:integral-properties). Pozitiflik için $f \ne g$ olsun. O zaman $|f - g|$ süreklidir, negatif değildir ve bir noktada pozitiftir. Bu yüzden integrali @prop:ri-positive-integral gereğince pozitiftir ve $d_1(f, g) > 0$ olur.
:::

Pozitifliğin ispatında süreklilik kullanıldı. İntegrallenebilir fonksiyonların daha büyük kümesinde, $a$ noktasında 1 ve başka her yerde 0 olan fonksiyon sıfır fonksiyonundan farklıdır, ama aralarındaki alan 0'dır. Bu yüzden orada $d_1$ bir metrik değildir. Bu eksikliğin giderilmesi Lebesgue'ün $L^1$ uzayına götürür; bu uzay Bölüm 13'te karşımıza çıkar.

$C[a, b]$ üzerindeki iki metrik, bir yönde karşılaştırılabilir. $|f - g|$ açıklığı her noktada en çok $d_\infty(f, g)$ olduğu için
$$ d_1(f, g) \le (b - a)\, d_\infty(f, g) . $$ {#eq:ms-l1-uniform}
Diğer yönde hiçbir eşitsizlik geçerli değildir. $[0, 1]$ üzerinde $f_n(x) = x^n$ fonksiyonları için $d_1(f_n, 0) = 1/(n + 1)$ olur ve bu 0'a yakınsar. Oysa her $n$ için $d_\infty(f_n, 0) = 1$ olur. Yani $f_n$ dizisi $d_1$ metriğinde 0'a yakınsar, $d_\infty$ metriğinde yakınsamaz. $\mathbb{R}^n$ üzerindeki üç uzaklıktan farklı olarak, bir fonksiyon uzayı üzerindeki iki doğal metrik, hangi dizilerin yakınsadığı konusunda anlaşmayabilir.

::: check chk:ms-function-spaces
1. $x_k = 1/k$ ve $y_k = 1/(k + 1)$ olsun. $\ell^\infty$ içinde $d_\infty(x, y)$ değerini ve $\sum_k |x_k - y_k|$ toplamını teleskopik olarak hesaplayın. Bu toplam neden $\ell^1$ uzayının bir uzaklığı değildir?
2. $[0, 1]$ üzerinde $f(x) = x$ ve $g(x) = x^2$ için $d_\infty(f, g)$ ve $d_1(f, g)$ değerlerini hesaplayın.
3. $x_k = 1/\sqrt{k}$ dizisi $\ell^2$ içinde midir? $\ell^\infty$ içinde midir?
:::
