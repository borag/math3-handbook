---
title: Proksimal operatör
source: content/C4-optimization/10-proximal-methods/02-prox-operator.md
source_hash: "daa3136d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$t$ adımıyla gradyan inişi $v$ noktasından $v - t \nabla f(v)$ noktasına gider. Bu nokta, $f(v) + \langle \nabla f(v), x - v \rangle + \frac{1}{2t} \lVert x - v \rVert^2$ modelinin minimum noktasıdır. Proksimal operatör ise teğet düzlemin yerine $f$'nin kendisini tutar. Bu kısımda $f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ has, dışbükey ve kapalıdır: tanım kümesi boş değildir ve epigrafı kapalı bir kümedir (@sec:cvxf-conjugate). $+\infty$ değeri, $f$'nin bir kısıtı taşımasını sağlar.

## Tanım

::: definition def:prox-operator (Proksimal operatör)
$f$ has, dışbükey ve kapalı olsun ve $\lambda > 0$ olsun. $\lambda f$'nin **proksimal operatör**ü (proximal operator) şu dönüşümdür:
$$ \operatorname{prox}_{\lambda f}(v) = \operatorname*{argmin}_{x \in \mathbb{R}^n} \Big( f(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2 \Big) , \qquad v \in \mathbb{R}^n . $$ {#eq:prox-operator}
:::

::: lean def:prox-operator
:::

$\operatorname{prox}_{\lambda f}(v)$ noktası iki isteği dengeler: $f$'nin küçük bir değeri ve $v$'den küçük bir uzaklık. $\lambda$ sayısı dengeyi belirler. $\lambda \to 0$ iken nokta $v$'ye yakınsar, $\lambda$ büyüdükçe $f$'nin bir minimum noktasına doğru hareket eder. Bu ad, bu noktaya $v$'nin proksimal noktası diyen J. Moreau'dan [@moreau1965] gelir. Bu dönüşüme proksimal dönüşüm de denir. $\lambda = 1$ için $\operatorname{prox}_f$ yazarız.

::: proposition prop:prox-well-defined (Proksimal operatör iyi tanımlıdır) {lean="none: the existence of the minimizer needs an affine lower bound for a closed convex function, which Mathlib gives only when its domain is closed"}
$f$ has, dışbükey ve kapalı olsun ve $\lambda > 0$ olsun. Her $v \in \mathbb{R}^n$ için $h(x) = f(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2$ fonksiyonunun tek bir minimum noktası vardır.
:::

::: proof
*$f$'nin altında bir afin fonksiyon.* $f$ has olduğundan $f^*$ eşleniği hiçbir zaman $-\infty$ değerini almaz. $f^*$ her yerde $+\infty$ olsaydı $f^{**} = -\infty$ olurdu ve bu $f^{**} = f$ ile çelişirdi (@thm:cvxf-biconjugate). Demek ki $f^*(y) < \infty$ olan bir $y$ vardır ve @eq:cvxf-fenchel-young eşitsizliğinden her $x$ için $f(x) \ge \langle y, x \rangle - f^*(y)$ elde edilir.

*Varlık.* O zaman $h(x) \ge \langle y, x \rangle - f^*(y) + \frac{1}{2\lambda} \lVert x - v \rVert^2$ olur ve sağ taraf $\lVert x \rVert \to \infty$ iken $+\infty$'a ıraksar. $h(x_0) < \infty$ olan bir $x_0$ noktası alın. $S = \{ x : h(x) \le h(x_0) \}$ kümesi boş değildir ve sınırlıdır, dolayısıyla $m = \inf h$ sonludur. $h(x_j) \to m$ olacak şekilde $x_j \in S$ seçin. $S$ üzerinde $f(x_j)$ değerleri afin sınırla $h(x_0)$ arasında kalır, bu yüzden bir alt dizi için $x_j \to \bar x$ ve $f(x_j) \to \varphi$ olur. $(x_j, f(x_j))$ noktaları kapalı $\operatorname{epi} f$ kümesindedir, o hâlde $(\bar x, \varphi)$ da oradadır ve $f(\bar x) \le \varphi$ olur. Buradan $h(\bar x) \le \varphi + \frac{1}{2\lambda} \lVert \bar x - v \rVert^2 = \lim h(x_j) = m$ çıkar.

*Teklik.* Her $p$ ve $q$ noktası için şu eşitlik geçerlidir:
$$ \Big\lVert \frac{p + q}{2} - v \Big\rVert^2 = \frac12 \lVert p - v \rVert^2 + \frac12 \lVert q - v \rVert^2 - \frac14 \lVert p - q \rVert^2 . $$
$p \ne q$ noktalarının ikisi de $h$'yi minimize ediyorsa $f$'nin dışbükeyliğiyle birlikte bu $h(\frac{p + q}{2}) < \frac12 h(p) + \frac12 h(q) = m$ verir ve bu imkânsızdır.
:::

## Alt gradyan koşulu

Bir $p$ noktası, ancak ve ancak kuadratik terimin $p$'deki gradyanı $f$'nin bir alt gradyanıyla dengeleniyorsa $v$'nin proksimal noktasıdır.

::: proposition prop:prox-characterization (Alt gradyan koşulu)
$f$ has, dışbükey ve kapalı olsun ve $\lambda > 0$ olsun. O zaman ancak ve ancak şu koşul sağlanıyorsa $p = \operatorname{prox}_{\lambda f}(v)$ olur:
$$ \frac{v - p}{\lambda} \in \partial f(p) . $$ {#eq:prox-characterization}
:::

::: proof
$g = (v - p)/\lambda$ yazın ve $h$'yi @prop:prox-well-defined içindeki gibi alın. Kareyi $p$ çevresinde açın:
$$ \frac{1}{2\lambda} \lVert x - v \rVert^2 = \frac{1}{2\lambda} \lVert p - v \rVert^2 - \langle g, x - p \rangle + \frac{1}{2\lambda} \lVert x - p \rVert^2 . $$
$g \in \partial f(p)$ ise $f(x) \ge f(p) + \langle g, x - p \rangle$ olur ve toplam $h(x) \ge h(p) + \frac{1}{2\lambda} \lVert x - p \rVert^2 \ge h(p)$ verir.

Tersine, $p$ noktası $h$'yi minimize etsin; o hâlde $p \in \operatorname{dom} f$ olur. $x$'i ve $s \in (0, 1)$ sayısını sabitleyin, $x_s = p + s(x - p)$ alın. Dışbükeylik $f(x_s) \le f(p) + s (f(x) - f(p))$ verir. $h(x_s) \ge h(p)$ eşitsizliği ve açılım ise $f(x_s) - f(p) \ge s \langle g, x - p \rangle - \frac{s^2}{2\lambda} \lVert x - p \rVert^2$ verir. Böylece $f(x) - f(p) \ge \langle g, x - p \rangle - \frac{s}{2\lambda} \lVert x - p \rVert^2$ olur. $s \to 0$ alındığında $g$'nin $p$ noktasında bir alt gradyan olduğu çıkar.
:::

::: lean prop:prox-characterization
:::

::: proposition prop:prox-fixed-points (Sabit noktalar)
$f$ has, dışbükey ve kapalı olsun ve $\lambda > 0$ olsun. Bir $x$ noktası ancak ve ancak $f$'yi minimize ediyorsa $x = \operatorname{prox}_{\lambda f}(x)$ eşitliğini sağlar.
:::

::: proof
$v = p = x$ için @prop:prox-characterization gereğince $x$ noktası ancak ve ancak $0 \in \partial f(x)$ ise sabittir. Alt gradyanın tanımına göre bu, her $y$ için $f(y) \ge f(x)$ demektir.
:::

::: lean prop:prox-fixed-points
:::

Dönüşümü tekrarlamak, B. Martinet'nin [@martinet1970] ve R. Rockafellar'ın [@rockafellar1976] $x_{k+1} = \operatorname{prox}_{\lambda f}(x_k)$ proksimal nokta yöntemini verir. Genel olarak bu yöntemin her adımı problemin kendisi kadar zordur. Bu yüzden @sec:prox-gradient operatörü yalnızca fonksiyonun operatörü kolay olan bir kısmına uygular.

Örnek olarak $\mathbb{R}$ üzerinde $\partial f(0) = [-1, 2]$ olan $f(x) = \max(-x, 2x)$ fonksiyonunu ve $\lambda = \frac12$ değerini alın. $v = 2$ için $p = 1$ adayı $(v - p)/\lambda = 2 = f'(1)$ verir, dolayısıyla $\operatorname{prox}_{\lambda f}(2) = 1$ olur. $v = \frac12$ için $p = 0$ adayı $(v - p)/\lambda = 1 \in [-1, 2]$ verir, dolayısıyla $\operatorname{prox}_{\lambda f}(\frac12) = 0$ olur. Her $v \in [-\frac12, 1]$ noktası $0$ kırılma noktasına gider. @fig:prox-operator içindeki resim iki minimizasyonu gösterir.

::: figure fig:prox-operator {fig=c4-prox-operator width=1}
$\lambda = \frac12$ için $f(x) = \max(-x, 2x)$ fonksiyonunun proksimal operatörü. Her panel $f$'yi (düz çizgi), $(x - v)^2/(2\lambda)$ kuadratik fonksiyonunu (kesikli çizgi) ve bunların toplamını çizer; toplamın $p$ minimum noktası işaretlidir. (a) $v = 2$ için toplamın minimumu $p = 1$ noktasındadır; orada $f$ pürüzsüzdür ve eğimi $2 = (v - p)/\lambda$'dır. (b) $v = \frac12$ için minimum $p = 0$ kırılma noktasındadır ve $(v - p)/\lambda = 1$ değeri $\partial f(0) = [-1, 2]$ içinde yer alır.
:::

## Örnekler

*Bir kümenin gösterge fonksiyonu.* $C$ boş olmayan kapalı dışbükey bir küme ve $\iota_C$ onun gösterge fonksiyonu olsun (@def:cvxf-indicator).

::: proposition prop:prox-indicator-projection (Gösterge fonksiyonunun proksimal operatörü)
Her $\lambda > 0$ için $\operatorname{prox}_{\lambda \iota_C} = P_C$ olur; bu, $C$ üzerine izdüşümdür.
:::

::: proof
$\iota_C(x) + \frac{1}{2\lambda} \lVert x - v \rVert^2$ fonksiyonu $C$ dışında $+\infty$, $C$ üzerinde $\frac{1}{2\lambda} \lVert x - v \rVert^2$ değerini alır. Dolayısıyla minimum noktası $C$'nin $v$'ye en yakın noktasıdır; @thm:cvxs-projection gereğince bu nokta $P_C(v)$'dir.
:::

::: lean prop:prox-indicator-projection
:::

Böylece proksimal operatör, izdüşümü kümelerden fonksiyonlara genişletir. @eq:prox-characterization koşulu $v - p \in \partial \iota_C(p)$ olur. Burada $\partial \iota_C(p)$, $C$'nin $p$ noktasındaki normal konisidir ve koşul @eq:cvxs-obtuse eşitsizliğinin kendisidir.

*Mutlak değer.* $\lambda \lvert x \rvert$ fonksiyonunun proksimal operatörü $v$'yi $0$'a doğru $\lambda$ kadar yaklaştırır ve $0$'da durur.

::: definition def:prox-soft-thresholding (Yumuşak eşikleme)
$\lambda > 0$ olsun. $\lambda$ eşiğinde **yumuşak eşikleme** (soft thresholding), şu şekilde tanımlanan $S_\lambda \colon \mathbb{R} \to \mathbb{R}$ dönüşümüdür:
$$ S_\lambda(v) = \operatorname{sign}(v) \max(\lvert v \rvert - \lambda, 0) = \begin{cases} v - \lambda , & v > \lambda , \\ 0 , & \lvert v \rvert \le \lambda , \\ v + \lambda , & v < -\lambda . \end{cases} $$ {#eq:prox-soft}
Bir vektör için $S_\lambda$ her elemana ayrı ayrı uygulanır.
:::

::: lean def:prox-soft-thresholding
:::

::: proposition prop:prox-soft-thresholding (1-normunun proksimal operatörü)
$\lambda > 0$ için $\mathbb{R}$ üzerinde $\operatorname{prox}_{\lambda \lvert \cdot \rvert} = S_\lambda$ olur ve $\mathbb{R}^n$ üzerinde eleman eleman $\operatorname{prox}_{\lambda \lVert \cdot \rVert_1} = S_\lambda$ olur.
:::

::: proof
$p = S_\lambda(v)$ alın ve @eq:prox-characterization koşulunu test edin; $p \ne 0$ için $\partial \lvert \cdot \rvert (p) = \{ \operatorname{sign} p \}$, $p = 0$ için $[-1, 1]$'dir. $v > \lambda$ ise $p = v - \lambda > 0$ ve $(v - p)/\lambda = 1$ olur. $\lvert v \rvert \le \lambda$ ise $p = 0$ ve $(v - p)/\lambda = v/\lambda \in [-1, 1]$ olur. $v < -\lambda$ ise $(v - p)/\lambda = -1$ olur. 1-normu, her biri tek bir elemanın fonksiyonu olan terimlerin toplamıdır; bu yüzden $\mathbb{R}^n$ için iddia aşağıdaki @prop:prox-separable önermesinden çıkar.
:::

::: lean prop:prox-soft-thresholding
:::

Böylece $\operatorname{prox}_{\lvert \cdot \rvert}(3) = 2$ ve $\operatorname{prox}_{\lvert \cdot \rvert}(0.5) = 0$ olur. $[-\lambda, \lambda]$ aralığı $0$'a gider ve bölümün başındaki örnekteki kesin sıfırların kaynağı budur. @fig:prox-soft içindeki resim $S_1$'i sert eşiklemenin yanında çizer. `examples/C4/proximal/` içindeki `Soft` fonksiyonu şudur:

```go file=examples/C4/proximal/proximal.go region=soft
switch {
case v > lam:
    return v - lam
case v < -lam:
    return v + lam
}
return 0
```

::: figure fig:prox-soft {fig=c4-prox-soft width=1}
(a) $\lvert x \rvert$ fonksiyonunun proksimal operatörü olan $S_1$ yumuşak eşiklemesi. $[-1, 1]$ üzerinde $0$'dır, dışında köşegene (noktalı) paraleldir; $S_1(3) = 2$ ve $S_1(-2) = -1$ olur. Süreklidir ve $\lvert S_1(v) - S_1(w) \rvert \le \lvert v - w \rvert$ sağlar. (b) $\lvert v \rvert > 1$ iken $v$'yi tutan, aksi hâlde $0$ yapan $H_1$ sert eşiklemesi. $v = \pm 1$ noktalarında $1$ kadar sıçrar ve hiçbir dışbükey fonksiyonun proksimal operatörü değildir.
:::

*Kuadratik bir fonksiyon.* $A$ simetrik ve pozitif yarı tanımlı olmak üzere $f(x) = \frac12 x^{\mathsf T} A x + b^{\mathsf T} x$ olsun. O zaman $\partial f(p) = \{ Ap + b \}$ olur ve @eq:prox-characterization koşulu $v - p = \lambda (Ap + b)$ biçimini alır; dolayısıyla şu sonuç çıkar:
$$ \operatorname{prox}_{\lambda f}(v) = (I + \lambda A)^{-1} (v - \lambda b) . $$ {#eq:prox-quadratic}
$f = \frac12 \lVert x \rVert^2$ için bu $v/(1 + \lambda)$ olur: bir çarpanla küçültme, oysa yumuşak eşikleme sabit bir miktar kadar küçültür. $I + \lambda A$ matrisinin bir kez hesaplanan Cholesky ayrışımı, aynı $\lambda$ ile yapılan her adımda kullanılır.

*Ayrılabilir toplamlar.* $x$ vektörünü $x_i \in \mathbb{R}^{n_i}$ bloklarıyla $x = (x_1, \dots, x_m)$ biçiminde yazın.

::: proposition prop:prox-separable (Ayrılabilir toplamlar)
$f(x) = \sum_{i=1}^m f_i(x_i)$ olsun ve her $f_i$, $\mathbb{R}^{n_i}$ üzerinde has, dışbükey ve kapalı olsun. O zaman $\operatorname{prox}_{\lambda f}(v)$ vektörünün blokları $\operatorname{prox}_{\lambda f_i}(v_i)$ olur.
:::

::: proof
Minimize edilecek fonksiyon $\sum_i \big( f_i(x_i) + \frac{1}{2\lambda} \lVert x_i - v_i \rVert^2 \big)$ toplamıdır; her terim yalnızca bir bloğa bağlıdır. Toplam, her terim ayrı ayrı minimize edilerek minimize edilir.
:::

::: lean prop:prox-separable
:::

$\lVert x \rVert_1 + \iota_C(x)$ gibi ayrılabilir olmayan bir toplamın proksimal operatörü, genel olarak iki operatörün bileşkesi değildir. @sec:prox-admm bu tür toplamların nasıl ele alınacağını gösterir.

::: check chk:prox-operator
$f(x) = \max(-x, 2x)$ ve $\lambda = \frac12$ olsun. $\operatorname{prox}_{\lambda f}(-2)$ değerini hesaplayın ve @eq:prox-characterization ile test edin. Sonra $\lambda = 1$ için $f = \lVert x \rVert_1$ olduğunda $(1.5, -0.2, -4)$ vektörünün $\operatorname{prox}_{\lambda f}$ değerini ve aynı vektörün $\lambda = 1$ için $f = \frac12 \lVert x \rVert^2$ olduğundaki değerini hesaplayın.
:::
