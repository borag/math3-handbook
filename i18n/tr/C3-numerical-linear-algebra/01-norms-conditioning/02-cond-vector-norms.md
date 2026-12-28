---
title: Vektör normları
source: content/C3-numerical-linear-algebra/01-norms-conditioning/02-cond-vector-norms.md
source_hash: "495649a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F = \mathbb{R}$ ya da $\mathbb{C}$ olmak üzere $F^n$ üzerinde bir [[norm|norm]], $x \ne 0$ için pozitif olan, $\lVert cx \rVert = |c| \, \lVert x \rVert$ koşulunu sağlayan ve üçgen eşitsizliğini sağlayan bir $x \mapsto \lVert x \rVert$ fonksiyonudur (@def:rn-norm). A2'deki 1, 2 ve maksimum normları (@eq:man-p-norms) aynı ailenin üç üyesidir. $F^n$'nin vektörleri sütundur ve $y^* = \bar y^{\mathsf T}$ eşlenik devriktir, böylece $y^* x = \sum_i \bar y_i x_i$ olur.

## p-normlar

::: definition def:cond-p-norm (p-norm)
$1 \le p < \infty$ olsun. $x \in F^n$ vektörünün **p-norm**u
$$ \lVert x \rVert_p = \Big( \sum_{i=1}^n |x_i|^p \Big)^{1/p} , $$ {#eq:cond-p-norm}
ve $\lVert x \rVert_\infty = \max_i |x_i|$ olarak tanımlanır.
:::

::: lean def:cond-p-norm
:::

Örnek: $x = (3, -4, 12)$ için $\lVert x \rVert_1 = 19$, $\lVert x \rVert_2 = \sqrt{169} = 13$ ve $\lVert x \rVert_\infty = 12$. `norms` paketindeki `TestPNorms` testi bu değerleri `PNorm` fonksiyonuyla kontrol eder.

$\lVert x \rVert_\infty$ adı yerindedir, çünkü $p \to \infty$ iken $\lVert x \rVert_p \to \lVert x \rVert_\infty$ olur. Gerçekten, $m = \lVert x \rVert_\infty$ ise $m \le \lVert x \rVert_p \le n^{1/p} m$ ve $n^{1/p} \to 1$. $p < 1$ için @eq:cond-p-norm formülü bir norm vermez: $p = \frac12$ için $e_1$ ve $e_2$ vektörlerinin normu 1'dir ama $e_1 + e_2$ vektörünün normu $(1 + 1)^2 = 4$ olur.

@fig:cond-unit-balls, düzlemdeki $\{x : \lVert x \rVert_p \le 1\}$ birim yuvarlarını gösteriyor. Bunlar $p$ ile birlikte büyür: $p \le q$ ise $\lVert x \rVert_q \le \lVert x \rVert_p$ olur. Bunu görmek için $x$'i $\lVert x \rVert_p = 1$ olacak şekilde ölçekleyin. O zaman her $|x_i| \le 1$ olur, dolayısıyla $|x_i|^q \le |x_i|^p$ ve $|x_i|^q$ terimlerinin toplamı en çok 1'dir.

::: figure fig:cond-unit-balls {fig=c3-cond-unit-balls width=0.6}
$\mathbb{R}^2$ içinde $p = 1, 1.5, 2, 4$ ve $\infty$ için $p$-normların birim yuvarları, içten dışa doğru. Hepsi eksenlere orijinden 1 uzaklıkta değer. Köşegen üzerinde sınır noktası $2^{-1/p} (1, 1)$ olur. 1-normun yuvarı eşkenar dörtgendir, onun duali olan $\infty$-normun yuvarı ise karedir.
:::

## Hölder eşitsizliği

$p$-normların üçgen eşitsizliği, $p \ne 1, 2, \infty$ için açık değildir. Bu eşitsizlik, çarpımlar için bir eşitsizlikten çıkar. $1 \le p \le \infty$ için eşlenik üs $q$, $1/p + 1/q = 1$ ile tanımlanır; $p = 1$ için $q = \infty$, $p = \infty$ için $q = 1$ alınır.

::: theorem thm:cond-holder (Hölder eşitsizliği)
$1 \le p \le \infty$ olsun ve $q$ eşlenik üs olsun. Her $x, y \in F^n$ için
$$ |y^* x| \le \sum_{i=1}^n |x_i| \, |y_i| \le \lVert x \rVert_p \, \lVert y \rVert_q . $$ {#eq:cond-holder}
Her $x$ için, iki eşitsizliğin de eşitlik olduğu bir $y \ne 0$ vardır.
:::

::: proof
İlk eşitsizlik, modül için üçgen eşitsizliğidir. $p = 1$ için ikincisi geçerlidir, çünkü $|y_i| \le \lVert y \rVert_\infty$; $p = \infty$ ise $x$ ile $y$'nin yer değiştirdiği aynı durumdur. O hâlde $1 < p < \infty$ olsun. Önce Young eşitsizliğini ispatlayalım:
$$ ab \le \frac{a^p}{p} + \frac{b^q}{q} \qquad (a, b \ge 0) . $$ {#eq:cond-young}
$a = 0$ ya da $b = 0$ ise açıktır. Aksi hâlde logaritma içbükeydir ve $1/p + 1/q = 1$ olduğundan
$$ \log\Big( \frac{a^p}{p} + \frac{b^q}{q} \Big) \ge \frac1p \log a^p + \frac1q \log b^q = \log ab . $$
Şimdi $x, y \ne 0$ olsun; öbür durumlar açıktır. $a_i = |x_i| / \lVert x \rVert_p$ ve $b_i = |y_i| / \lVert y \rVert_q$ alalım. O zaman $\sum_i a_i^p = \sum_i b_i^q = 1$ olur ve @eq:cond-young şunu verir:
$$ \sum_i a_i b_i \le \frac1p \sum_i a_i^p + \frac1q \sum_i b_i^q = \frac1p + \frac1q = 1 . $$
Her iki yanı $\lVert x \rVert_p \, \lVert y \rVert_q$ ile çarpın.

Eşitlik için $x \ne 0$ ve $1 < p < \infty$ olsun; $y_i = x_i |x_i|^{p-2}$ alalım, $x_i = 0$ ise $y_i = 0$ olsun. O zaman $\bar y_i x_i = |x_i|^p$ olur, dolayısıyla $y^* x = \lVert x \rVert_p^p$. $(p - 1) q = p$ olduğundan $\lVert y \rVert_q = (\sum_i |x_i|^p)^{1/q} = \lVert x \rVert_p^{p/q}$ ve $\lVert x \rVert_p \, \lVert y \rVert_q = \lVert x \rVert_p^{1 + p/q} = \lVert x \rVert_p^p$ bulunur. $p = 1$ için $y_i = x_i / |x_i|$ alın, $x_i = 0$ ise $y_i = 0$ olsun. $p = \infty$ için $y = e_k$ alın; burada $|x_k|$ en büyük modüldür.
:::

::: lean thm:cond-holder
:::

$p = 2$ için bu, Cauchy-Schwarz eşitsizliğidir. Eşitlik durumu, $p$-norm için bir maksimum formülü verir:
$$ \lVert x \rVert_p = \max_{\lVert y \rVert_q = 1} |y^* x| . $$ {#eq:cond-p-norm-max}
Her $y$ için $x \mapsto |y^* x|$ fonksiyonu üçgen eşitsizliğini sağlar ve bu tür fonksiyonların maksimumu da sağlar. Böylece $\lVert x + z \rVert_p \le \lVert x \rVert_p + \lVert z \rVert_p$ olur. Bu, Minkowski eşitsizliğidir ve $p$-norm her $p \ge 1$ için bir normdur.

## Dual norm

@eq:cond-p-norm-max formülü, $p$-normu $q$-normla eşleştirir. Her normun böyle bir eşi vardır.

::: definition def:cond-dual-norm (Dual norm)
$\lVert \cdot \rVert$, $F^n$ üzerinde bir norm olsun. Bu normun **dual norm**u
$$ \lVert y \rVert_D = \max_{x \ne 0} \frac{|y^* x|}{\lVert x \rVert} = \max_{\lVert x \rVert = 1} |y^* x| . $$ {#eq:cond-dual-norm}
$x \ne 0$ vektörünün bir **dual vektör**ü (dual vector), $\lVert y \rVert_D = 1$ ve $y^* x = \lVert x \rVert$ koşullarını sağlayan bir $y$ vektörüdür.
:::

::: lean def:cond-dual-norm
:::

Maksimum vardır, çünkü normun birim küresi kapalı ve sınırlıdır; operatör normunda da böyledir (@def:man-operator-norm). Dual norm bir normdur: $y \ne 0$ için $|y^* y| > 0$ olduğundan pozitiftir ve $y \mapsto |y^* x|$ fonksiyonlarının maksimumu olarak üçgen eşitsizliğini sağlar. Tanım, Hölder eşitsizliğinin genel biçimini verir:
$$ |y^* x| \le \lVert y \rVert_D \, \lVert x \rVert . $$ {#eq:cond-dual-holder}
@thm:cond-holder gereğince $p$-normun duali $q$-normdur. Yani 1-norm ile $\infty$-norm birbirinin dualidir ve 2-norm kendi dualidir. `TestDualVector` testi, `DualVector` fonksiyonunun $p = 1, 2, 3$ ve $\infty$ için verdiği dual vektörleri kontrol eder.

::: proposition prop:cond-dual-dual (Dualin duali)
Dual normun duali asıl normdur: her $x \in F^n$ için $\lVert x \rVert_{DD} = \lVert x \rVert$. Denk olarak, her $x \ne 0$ vektörünün bir dual vektörü vardır.
:::

::: proof
@eq:cond-dual-holder gereğince $|y^* x| \le \lVert y \rVert_D \, \lVert x \rVert$, dolayısıyla $\lVert x \rVert_{DD} \le \lVert x \rVert$. Öbür eşitsizlik için $x \ne 0$ ve $x_0 = x / \lVert x \rVert$ olsun. Normun birim yuvarı $B$ kapalı ve dışbükeydir, $0$ bir iç noktasıdır ve $x_0$ sınırı üzerindedir. İç noktası olan kapalı dışbükey bir kümenin sınırının her noktasında bir destek hiperdüzlemi vardır [@hornjohnson2013, Kısım 5.5]. Yani $F^n$ üzerinde sıfırdan farklı öyle bir gerçek doğrusal $\ell$ fonksiyonu vardır ki her $z \in B$ için $\ell(z) \le \ell(x_0)$ olur. $F^n$ üzerindeki her gerçek doğrusal fonksiyon $\ell(z) = \operatorname{Re}(y^* z)$ biçimindedir ve $\ell(0) = 0 < \ell(x_0)$ olduğundan $y$'yi $\ell(x_0) = 1$ olacak biçimde ölçekleyebiliriz. $z \in B$ için $e^{i\theta} y^* z = |y^* z|$ olacak şekilde $\theta$ seçin. O zaman $e^{i\theta} z \in B$ ve $|y^* z| = \ell(e^{i\theta} z) \le 1$ olur. Yani $\lVert y \rVert_D \le 1$. Ayrıca $|y^* x_0| \le 1$ ve $\operatorname{Re}(y^* x_0) = 1$ olduğundan $y^* x_0 = 1$, $\lVert y \rVert_D = 1$ ve $y^* x = \lVert x \rVert$ olur. Bu $y$, $x$'in bir dual vektörüdür ve $\lVert x \rVert_{DD} \ge \lVert x \rVert$ olduğunu gösterir.
:::

::: lean prop:cond-dual-dual
:::

Örnek: $x = (3, -4, 12)$ vektörünün dual vektörleri 1-norm için $y = (1, -1, 1)$, 2-norm için $y = x/13$ ve $\infty$-norm için $y = (0, 0, 1)$'dir. Dual vektör tek olmak zorunda değildir. $\infty$-norm ve $x = (1, 1)$ için, $0 \le t \le 1$ olan her $y = (t, 1 - t)$ bir dual vektördür.

## Mutlak ve monoton normlar

$p$-normlar yalnızca elemanların modüllerini görür. Her norm böyle olmak zorunda değildir: $M$ tersinir olmak üzere $\lVert x \rVert = \lVert Mx \rVert_2$ bir normdur ve satırları $(1, 1)$ ile $(0, 1)$ olan $M$ için $(1, 1)$ ve $(1, -1)$ noktalarında farklı değerler verir. $|x_i|$ modüllerinden oluşan vektörü $|x|$ ile yazarız ve her $i$ için $|x_i| \le |y_i|$ ise $|x| \le |y|$ yazarız.

::: definition def:cond-absolute-norm (Mutlak ve monoton normlar)
$F^n$ üzerinde bir norm, her $x$ için $\lVert\, |x| \,\rVert = \lVert x \rVert$ ise **mutlak**tır (absolute). $|x| \le |y|$ olduğunda $\lVert x \rVert \le \lVert y \rVert$ oluyorsa norm **monoton**dur (monotone).
:::

::: lean def:cond-absolute-norm
:::

$p$-normlar hem mutlak hem monotondur ve Bauer, Stoer ve Witzgall bu iki özelliğin aynı olduğunu ispatlamıştır [@bauerstoerwitzgall1961]. Özelliğin köşegen matrislerle ilgili üçüncü biçimi, sonraki bölümlerin kullandığı biçimdir.

::: proposition prop:cond-absolute-monotone (Mutlak normlar monotondur) {lean="none: the step from absolute to monotone needs a convexity argument in each coordinate, and Mathlib has no absolute or monotone norms on F^n"}
$F^n$ üzerinde bir norm için aşağıdakiler denktir.

1. Norm monotondur.
2. Norm mutlaktır.
3. Her $D = \operatorname{diag}(d_1, \dots, d_n)$ köşegen matrisi için operatör normu $\lVert D \rVert = \max_i |d_i|$ olur.
:::

::: proof
(1) ⇒ (2): $x$ ve $|x|$ vektörlerinin modülleri aynıdır, dolayısıyla $|x| \le \big|\, |x| \,\big|$ ve $\big|\, |x| \,\big| \le |x|$ olur; monotonluk, $\lVert x \rVert$ ile $\lVert\, |x| \,\rVert$ arasındaki iki eşitsizliği de verir.

(2) ⇒ (1): norm mutlak olsun ve $|x| \le |y|$ olsun. $x$ ve $y$ yerine $|x|$ ve $|y|$ alalım; bu, normlarını değiştirmez. $|x|$'ten $|y|$'ye, her seferinde bir elemanı artırarak gidebiliriz, bu yüzden bir elemanı artırmanın normu azaltmadığını göstermek yeter. $k$ numaralı eleman dışındaki bütün elemanları sabitleyin ve gerçek $t$ için, $k$ numaralı elemanı $t$ olan vektörün normuna $f(t)$ deyin. $f$ fonksiyonu üçgen eşitsizliği nedeniyle dışbükeydir ve norm mutlak olduğundan çift fonksiyondur. $t > 0$ olmak üzere $0 \le s \le t$ için $s = \lambda t + (1 - \lambda)(-t)$ yazın; burada $\lambda = (t + s)/(2t)$. O zaman $f(s) \le \lambda f(t) + (1 - \lambda) f(-t) = f(t)$ olur.

(1) ⇒ (3): eleman eleman $|Dx| \le \max_i |d_i| \cdot |x|$ olduğundan $\lVert Dx \rVert \le \max_i |d_i| \, \lVert x \rVert$ olur. $|d_k|$ en büyükse $\lVert D e_k \rVert = |d_k| \, \lVert e_k \rVert$ olur, dolayısıyla sınıra ulaşılır.

(3) ⇒ (1): $|x| \le |y|$ olsun. $y_i \ne 0$ ise $d_i = x_i / y_i$, aksi hâlde $d_i = 0$ alın; bu durumda $x_i = 0$ da olur. O zaman $x = Dy$ ve $|d_i| \le 1$ olduğundan $\lVert x \rVert \le \lVert D \rVert \, \lVert y \rVert \le \lVert y \rVert$ bulunur.
:::

Karşı örnek: yukarıdaki $\lVert x \rVert = \lVert Mx \rVert_2$ normu mutlak değildir, çünkü $(1, 1)$ vektörünün normu $\sqrt5$, $(1, -1)$ vektörünün normu 1'dir. Monoton da değildir: $x = (1, 0)$ vektörünün normu 1'dir; $y = (1, -\frac12)$ için $My = (\frac12, -\frac12)$ ve norm $1/\sqrt2$ olur, oysa $|x| \le |y|$.

::: check chk:cond-vector-norms
1. $x = (1, -2, 2)$ için $\lVert x \rVert_1$, $\lVert x \rVert_2$, $\lVert x \rVert_4$ ve $\lVert x \rVert_\infty$ değerlerini bulun.
2. $x = (1, -2, 2)$ vektörünün 1-norm için ve $\infty$-norm için bir dual vektörünü bulun.
3. $\lVert x \rVert = 2|x_1| + |x_2|$ ifadesinin $\mathbb{R}^2$ üzerinde bir mutlak norm olduğunu gösterin ve dual normunu bulun.
:::
