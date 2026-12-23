---
title: "Kullanımlar ve hesaplama"
source: content/G8-riemannian-geometry/11-symmetric-spaces/09-rsym-uses.md
source_hash: "588b5a2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{P}_n^1$ uzayı, üzerinde $\mathrm{SL}(n, \mathbb{R})$'nin etki ettiği bir Hadamard manifoldudur. Demek ki Hadamard manifoldları üzerine olgular matrisler üzerine olgular verir.

## Maksimal kompakt alt gruplar

::: corollary cor:rsym-maximal-compact (Kompakt matris grupları)
$n \ge 2$ olsun ve $C \subseteq \mathrm{SL}(n, \mathbb{R})$ kompakt bir alt grup olsun. $h^{-1}Ch \subseteq \mathrm{SO}(n)$ olan bir $h \in \mathrm{SL}(n, \mathbb{R})$ vardır. $\mathrm{SL}(n, \mathbb{R})$'nin hiçbir kompakt alt grubu $\mathrm{SO}(n)$'yi has alt grup olarak içermez.
:::

::: proof
$C$ grubu $\mathcal{P}_n^1$ üzerinde $A \mapsto gAg^{\mathsf{T}}$ izometrileriyle etki eder. @thm:chad-cartan-fixed-point gereğince öyle bir $P \in \mathcal{P}_n^1$ vardır ki bütün $g \in C$ için $gPg^{\mathsf{T}} = P$'dir. $h = P^{1/2}$ olsun, dolayısıyla $\det h = 1$'dir. $k = h^{-1}gh$ için $kk^{\mathsf{T}} = h^{-1}gPg^{\mathsf{T}}h^{-1} = 1$ elde ederiz.

Şimdi $\mathrm{SO}(n) \subseteq C$ olsun. O zaman bütün $k \in \mathrm{SO}(n)$ için $kPk^{-1} = P$'dir. Demek ki $P$'nin her özuzayını bütün dönmeler korur ve $P$, $1$'in bir katıdır. $\det P = 1$ olduğundan $P = 1$'dir. Demek ki bütün $g \in C$ için $gg^{\mathsf{T}} = 1$'dir.
:::

Birinci iddia, bir iç çarpımın $C$ üzerinden ortalamasından da çıkar. Geometrik ispat, kompakt olmayan tipten her simetrik uzayda işler.

## Kütle merkezi

Sayıların ortalaması, uzaklıkların karelerinin toplamının en küçük olduğu noktadır. Bu, her metrik uzayda anlamlıdır.

::: definition def:rsym-mean (Kütle merkezi)
$H$ bir Hadamard manifoldu, $a_1, \dots, a_m \in H$ olsun ve $\sum w_i = 1$ ile $w_i > 0$ olsun. $f(x) = \frac{1}{2} \sum_i w_i \, d(x, a_i)^2$ fonksiyonunun en küçük değerini aldığı noktaya, $a_i$ noktalarının $w_i$ ağırlıklarıyla **Riemann kütle merkezi** (Riemannian centre of mass) denir.
:::

::: proposition prop:rsym-mean (Varlık ve hata)
1. $f$ fonksiyonu en küçük değerini tam olarak bir $c$ noktasında alır. $c$, $\operatorname{grad} f(x) = -\sum_i w_i \exp_x^{-1}(a_i)$'nin biricik sıfırıdır.
2. Bütün $x \in H$ için $d(x, c) \le |\operatorname{grad} f(x)|$'tir.
3. $H$'nin her $\varphi$ izometrisi için $\varphi(a_i)$ noktalarının kütle merkezi $\varphi(c)$'dir.
:::

::: proof
@prop:chad-convex gereğince $f$ pürüzsüzdür ve $\operatorname{Hess} f \ge g$'dir. Gradyanın formülü, @thm:rgeo-first-variation birinci varyasyonudur. $d(x, a_1) \to \infty$ için $f(x) \to \infty$ olduğundan ve kapalı yuvarlar kompakt olduğundan $f$'nin en küçük değerini aldığı bir $c$ noktası vardır ve $\operatorname{grad} f(c) = 0$'dır. $c$, gradyanın herhangi bir sıfırı ve $x \ne c$ olsun. $\gamma \colon [0, 1] \to H$, $c$'den $x$'e, uzunluğu $L$ olan jeodezik olsun. O zaman $h = f \circ \gamma$ için $h'' \ge L^2$ ve $h'(0) = 0$'dır, dolayısıyla
$$ L^2 \le h'(1) = \langle \operatorname{grad} f(x), \gamma'(1) \rangle \le |\operatorname{grad} f(x)| \, L . $$
Bu, madde 2'dir ve ikinci bir sıfır olmadığını gösterir. Madde 3 geçerlidir, çünkü $\varphi$, $d$'yi korur.
:::

Bu nokta genel olarak Kısım 8.5'teki en küçük yuvarın merkezi değildir: $\mathbb{R}$'deki $0, \frac{1}{4}, 1$ için noktalar $\frac{5}{12}$ ve $\frac{1}{2}$'dir.

$\mathcal{P}_n$'de $X$'teki bir $V$ teğet vektörünü $S = X^{-1/2}VX^{-1/2}$ olarak yazın. O zaman $|V|_X^2 = \operatorname{tr} S^2$'dir ve @thm:rsym-spd gereğince $\exp_X^{-1}(A)$, $\log(X^{-1/2}AX^{-1/2})$ olur. Demek ki $A_1, \dots, A_m$'nin $X$ kütle merkezi şu denklemin çözümüdür:
$$ \sum_{i=1}^m w_i \log \big( X^{-1/2} A_i X^{-1/2} \big) = 0 . $$ {#eq:rsym-karcher}
İz, $\log\det X = \sum w_i \log\det A_i$ verir. Aritmetik ortalama için determinant çok daha büyük olabilir.

::: example ex:rsym-means (Bir formülü olan ortalamalar)
Ağırlıkları eşit iki matris için kütle merkezi, jeodeziğin $\gamma(\frac{1}{2})$ orta noktasıdır. $1$ ve $\operatorname{diag}(4, 9)$ için $\operatorname{diag}(2, 3)$'tür, aritmetik ortalama ise $\operatorname{diag}(2.5, 5)$'tir. Bütün $A_i$'ler birbiriyle değişmeliyse $X = \exp(\sum w_i \log A_i)$, @eq:rsym-karcher denklemini çözer. Bu, özvektörlerden oluşan ortak bir tabandaki özdeğerlerin geometrik ortalamasıdır.
:::

## Hesaplama

::: algorithm alg:rsym-spd (Uzaklık ve jeodezik)
Girdi: $A, B \in \mathcal{P}_n$ ve $t \in \mathbb{R}$.

1. $A^{\pm 1/2}$'yi, $A$'nın özdeğerlerini ve özvektörlerinden oluşan ortogonal bir tabanı kullanarak hesaplayın.
2. Aynı biçimde $S = \log(A^{-1/2}BA^{-1/2})$'yi hesaplayın.
3. $d(A, B) = (\operatorname{tr} S^2)^{1/2}$ ve $\gamma(t) = A^{1/2}e^{tS}A^{1/2}$ değerlerini döndürün.
:::

```go file=examples/G8/symmetric/symmetric.go region=spd
// Fn returns f(A) for a symmetric matrix A: it applies f to the eigenvalues.
func Fn(A Mat, f func(float64) float64) Mat {
    x, U := Eigen(A)
    for i := range x {
        x[i] = f(x[i])
    }
    return Mul(U, Diag(x...), U.T())
}

func invRoot(x float64) float64 { return 1 / math.Sqrt(x) }

// Log returns S = log(A^(-1/2) B A^(-1/2)), the velocity at A of the geodesic [0, 1] from A to B.
func Log(A, B Mat) Mat {
    r := Fn(A, invRoot)
    return Fn(Mul(r, B, r), math.Log)
}

// Exp returns the end A^(1/2) exp(S) A^(1/2) of the geodesic [0, 1] from A with the velocity S.
func Exp(A, S Mat) Mat {
    r := Fn(A, math.Sqrt)
    return Mul(r, Fn(S, math.Exp), r)
}

// Dist returns the distance from A to B.
func Dist(A, B Mat) float64 { return Norm(Log(A, B)) }

// Geodesic returns the point at the time t of the geodesic from A at the time 0 to B at the time 1.
func Geodesic(A, B Mat, t float64) Mat {
    return Exp(A, Fn(Log(A, B), func(x float64) float64 { return t * x }))
}
```

::: algorithm alg:rsym-mean (Kütle merkezi)
Girdi: $A_1, \dots, A_m \in \mathcal{P}_n$, $w_i$ ağırlıkları, bir $X$ başlangıcı, bir $\varepsilon > 0$ hatası ve en büyük adım sayısı.

1. $S = \sum w_i \log(X^{-1/2}A_iX^{-1/2})$ ve $r = (\operatorname{tr} S^2)^{1/2}$ değerlerini hesaplayın.
2. $r \le \varepsilon$ ise ya da adım sayısına ulaşıldıysa $X$ ve $r$'yi döndürün.
3. $X$ yerine $X^{1/2}e^SX^{1/2}$ koyun ve 1'e gidin.
:::

```go file=examples/G8/symmetric/symmetric.go region=mean
// Pull returns the sum of w_i Log(X, A_i). This is minus the gradient at X of the function whose least point is the mean.
func Pull(X Mat, A []Mat, w []float64) Mat {
    S := Zero(len(X))
    for i := range A {
        S = Add(S, w[i], Log(X, A[i]))
    }
    return S
}

// Mean goes from X in the direction Pull, until this vector has length at most eps, or for at most limit steps. It returns
// the last point, the length there, which bounds the distance to the mean, and the number of steps.
func Mean(X Mat, A []Mat, w []float64, eps float64, limit int) (Mat, float64, int) {
    for n := 0; ; n++ {
        S := Pull(X, A, w)
        if r := Norm(S); r <= eps || n == limit {
            return X, r, n
        }
        X = Exp(X, S)
    }
}
```

@prop:rsym-mean gereğince döndürülen $r$, adımlar ne yapmış olursa olsun, kütle merkezine uzaklık için ispatlanmış bir sınırdır. $r$'nin $0$'a yakınsadığını ispatlamıyoruz. @fig:rsym-mean içindeki matrisler için program, $\varepsilon = 10^{-10}$ ile, $A_1$'den başlayarak $13$ adım atar. @exr:rsym-newton, $f$'nin Hesse formunu kullanır ve daha az adım gerektirir.

::: figure fig:rsym-mean {fig=g8-rsym-mean width=0.95}
Aynı merkezli elipsler olarak beş pozitif tanımlı matris (açık renkli) ve eşit ağırlıklarla ortalamaları. (a) Kütle merkezi. Elipsinin alanı $0.884\pi$, yani beş alanın geometrik ortalamasıdır. (b) Alanı $1.327\pi$ olan aritmetik ortalama.
:::

::: check chk:rsym-uses
1. $\mathrm{O}(n)$, $\mathrm{GL}(n, \mathbb{R})$'nin maksimal kompakt bir alt grubu mudur?
2. @prop:rsym-mean önermesinin 1\. maddesi $S^1$ üzerinde, karşılıklı iki nokta için geçerli midir?
3. $1$, $1$ ve $\operatorname{diag}(8, 27)$'nin eşit ağırlıklarla kütle merkezini bulun.
:::
