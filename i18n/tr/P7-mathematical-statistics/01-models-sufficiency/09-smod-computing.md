---
title: Hesaplama
source: content/P7-mathematical-statistics/01-models-sufficiency/09-smod-computing.md
source_hash: "d1c298c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Maksimum var mı?

$x_1, \ldots, x_n$, $\Xi_0 = \Xi$ açık olmak üzere tam ranklı bir üstel aileden bir örneklem olsun. Log-olabilirlik, $\eta$ içermeyen bir terim farkıyla $n \ell(\eta)$'dır; burada $\ell(\eta) = \langle \eta, \bar t \rangle - A(\eta)$ ve $\bar t = \frac1n \sum_i T(x_i)$'dir. $\Xi$'nin, $\ell$'nin en büyük olduğu bir noktası bir [[maximum-likelihood-estimator|en çok olabilirlik kestirimi]]dir. $K$ *dışbükey destek* olsun: $P_\eta(T \in K) = 1$ koşulunu sağlayan en küçük kapalı dışbükey küme. Bu küme bütün $\eta$'lar için aynıdır. Tam rank gereğince $K$ hiçbir afin hiperdüzlemde kalmaz, dolayısıyla $K^\circ$ içi boş değildir.

::: proposition prop:smod-mle (En çok olabilirlik kestiriminin varlığı) {lean="none: Mathlib has no exponential families"}
$\ell$ fonksiyonunun $\Xi$ üzerinde ancak ve ancak $\bar t \in K^\circ$ ise bir maksimumu vardır. Bu durumda maksimuma tam olarak bir $\hat\eta$ noktasında ulaşılır ve $\hat\eta$, şu denklemin tek çözümüdür:
$$ \nabla A(\eta) = \bar t . $$ {#eq:smod-likelihood}
:::

::: proof
$\eta \in \Xi$, bir $a$ vektörü ve $\eta + sa \in \Xi$ olan bir $s \ge 0$ için şu geçerlidir:
$$ \ell(\eta + sa) - \ell(\eta) = -\ln E_\eta \, e^{s \langle a, T - \bar t \rangle} . $$ {#eq:smod-ray}

*İç nokta olmadığında.* $\bar t \notin K^\circ$ olsun. @thm:hahn-separation-open gereğince, bütün $t \in K^\circ$ için, dolayısıyla bütün $t \in K$ için $\langle a, t \rangle \le \langle a, \bar t \rangle$ olacak şekilde bir $a \ne 0$ vardır. Demek ki hemen hemen kesin olarak $\langle a, T - \bar t \rangle \le 0$'dır ve tam rank gereğince bu ifadenin hemen hemen kesin olarak $0$ olduğu doğru değildir. Her $\eta \in \Xi$ ve $s > 0$ için @eq:smod-ray içindeki ortalama $1$'den küçüktür. Dolayısıyla $\eta + sa \in \Xi$ ve $\ell(\eta + sa) > \ell(\eta)$ olur. Hiçbir nokta maksimum değildir.

*İç nokta olduğunda.* $\bar t \in K^\circ$ olsun ve $\eta_0 \in \Xi$ noktasını sabitleyin. Her $a$ birim vektörü için $P_{\eta_0}(\langle a, T - \bar t \rangle > \varepsilon) \ge \delta$ olacak şekilde $\varepsilon, \delta > 0$ sayılarının bulunduğunu iddia ediyoruz. Aksi hâlde $P_{\eta_0}(\langle a_j, T - \bar t \rangle > \frac1j) < \frac1j$ olan $a_j$ birim vektörleri vardır ve $a_j \to a$ varsayabiliriz. $\langle a, T - \bar t \rangle > 0$ olan yerde, bütün büyük $j$'ler için $\langle a_j, T - \bar t \rangle > \frac1j$ olur. Bu yüzden Fatou lemması gereğince $P_{\eta_0}(\langle a, T - \bar t \rangle > 0) = 0$ olur. O zaman $K$, $\langle a, t - \bar t \rangle \le 0$ yarı uzayında kalır ve $\bar t$, $K$'nin bir iç noktası değildir; bu bir çelişkidir.

İddia ve @eq:smod-ray gereğince her $a$ birim vektörü ve $s > 0$ için $\ell(\eta_0 + sa) \le \ell(\eta_0) - s\varepsilon - \ln \delta$ olur. Özel olarak $\sup \ell \le \ell(\eta_0) - \ln \delta < \infty$'dur. Ayrıca $\eta_0$ çevresindeki bir yuvarın dışında $\ell < \ell(\eta_0)$ olur. $\eta_j$, yuvarın $\ell(\eta_j) \to \sup \ell$ ve $\eta_j \to \eta^*$ koşullarını sağlayan noktaları olsun. Fatou lemması gereğince $e^{A(\eta^*)} \le \liminf_j e^{A(\eta_j)}$ olur ve sağ taraf sonludur, çünkü $A(\eta_j) = \langle \eta_j, \bar t \rangle - \ell(\eta_j)$ sınırlıdır. Demek ki $\eta^* \in \Xi$ ve $\ell(\eta^*) \ge \sup \ell$'dir.

@thm:smod-cumulants gereğince $\ell$ kesin içbükeydir, dolayısıyla en çok bir maksimumu vardır. $\Xi$ açık olduğundan orada $\nabla \ell = \bar t - \nabla A = 0$ olur. Tersine, içbükey bir fonksiyonun gradyanının bir sıfırı bir maksimumdur.
:::

Deneme sayısı $r$ olan binom dağılımı için $K = [0, r]$'dir ve yalnızca $0$ değerini içeren bir örneklemin $\mathbb{R}$'de kestirimi yoktur. $0$ değeri olmayan Poisson dağılımı için $K = [1, \infty)$'dur. Örneklemdeki her sayım $1$ ise olabilirlik $\lambda \to 0$ iken büyür ve hiçbir $\lambda > 0$ en iyi değildir.

## Newton yöntemi

@eq:smod-likelihood denklemi $\bar t - A'(\eta)$'nın bir sıfırını ister. Bir boyutta Newton adımı $d = (\bar t - A'(\eta))/A''(\eta)$'dır. Bu adımın işareti $\ell$'nin eğiminin işaretidir, dolayısıyla bu yönde kısa bir adım $\ell$'yi büyütür.

::: algorithm alg:smod-newton (Olabilirlik denklemi için Newton yöntemi)
```go file=examples/P7/expfamily/expfamily.go region=newton
// MLE solves A'(eta) = t by Newton's method from a start eta in the parameter
// space. It halves a step that does not raise the likelihood enough. The slack
// allows for the rounding of l near the solution.
func (f Family) MLE(t, eta, tol float64) (path []float64, ok bool) {
    l := func(e float64) float64 { return e*t - f.A(e) }
    for range 100 {
        path = append(path, eta)
        g := t - f.DA(eta)
        if math.Abs(g) <= tol {
            return path, true
        }
        d := g / f.D2A(eta)
        slack := 1e-15 * (1 + math.Abs(eta*t) + math.Abs(f.A(eta)))
        for l(eta+d) < l(eta)+g*d/4-slack {
            d /= 2
        }
        eta += d
    }
    return path, false
}
```
:::

Yeterli demek, en az $gd/4$ demektir: $g$ eğiminin vaat ettiği $gd$ kazancının dörtte biri.

::: example ex:smod-newton ($0$ içermeyen sayımlar)
@ex:smod-truncated örneğini $\bar t = 2.5$ ve $\lambda = e^\eta = 2.5$ başlangıcıyla alın. $\lambda$'nın değerleri $2.5$, $2.24919$, $2.23170$, $2.231612$'dir ve sonraki adımlar yazdırılan hiçbir basamağı değiştirmez. Demek ki $\hat\eta = \ln 2.231612 = 0.8027$'dir. $T$'nin bu noktadaki varyansı $A''(\hat\eta) = 1.829$'dur. Aynı denklem için bilinmeyeni $\lambda$ olan Newton yöntemi başka bir yoldan, $2.5$, $2.2357$, $2.23161$ değerleriyle, aynı limite gider.
:::

## Yeni örneklemler ve bir uyum testi

Sıradaki program, Eren'in @sec:smod-opening kısmındaki makinesidir ve modelin bir testini de içerir. $D$, model yanlış olduğunda büyük olan bir istatistik olsun, örneğin on sayımın varyansı.

::: algorithm alg:smod-resample (Toplamı aynı olan yeni sayımlar ve bir uyum testi)
```go file=examples/P7/expfamily/expfamily.go region=resample
// Resample throws s particles into m boxes and returns the counts.
func Resample(s, m int, rng *rand.Rand) []int {
    x := make([]int, m)
    for range s {
        x[rng.IntN(m)]++
    }
    return x
}

// FitP returns the p-value of a test of fit that rejects for large d. It
// compares the counts x with b new sets of counts that have the same sum.
func FitP(x []int, d func([]int) float64, b int, rng *rand.Rand) float64 {
    s, hits := 0, 1
    for _, v := range x {
        s += v
    }
    for range b {
        if d(Resample(s, len(x), rng)) >= d(x) {
            hits++
        }
    }
    return float64(hits) / float64(b+1)
}
```
:::

Model doğruysa toplam verildiğinde $B + 1$ sayım kümesi, yani gözlenen küme ile $B$ yeni küme, hız ne olursa olsun bağımsızdır ve aynı dağılıma sahiptir. Programın $p$-değeri, $D$ değeri en az gözlenen kadar olan kümelerin payıdır. Kümelerin en çok $\alpha (B + 1)$ tanesinin payı en çok $\alpha$ olabilir. Demek ki $p$-değerinin en çok $\alpha$ olma olasılığı, her hız ve her $B$ için en çok $\alpha$'dır. @exr:smod-fit-compute bunu on sayım için yapar.

::: check chk:smod-computing
1. $\Xi = (-\infty, 0)$ olan üstel dağılımın hangi örneklemler için bir en çok olabilirlik kestirimi vardır?
2. $\bar t = 2$ olan Poisson dağılımı için $\eta = 0$'dan başlayarak Newton yönteminin bir adımını yapın. Adım fazla uzun mudur?
3. Program en az $\frac{1}{B + 1}$ döndürür. $0$ neden yanlış olurdu?
:::
