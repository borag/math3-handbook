---
title: "Zamanla değişen hızlar"
source: content/P4-stochastic-processes/05-poisson-processes/06-ppp-nonhomogeneous.md
source_hash: "3ddb7ba6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Britanya kömür madeni felaketleri dosyasında, $1851$ ile $1962$ arasında on ya da daha çok kişiyi öldüren $191$ patlamanın tarihleri vardır [@jarrett1979; @canty2025]. Bunların $125$'i ilk $40$ yılda, $66$'sı son $72$ yılda oldu. Sabit bir hız bunu betimlemez. Zamana bağlı bir $\lambda(t)$ hızına ihtiyacımız var.

$\lambda \colon [0, \infty) \to [0, \infty)$ ölçülebilir ve her $t$ için $m(t) = \int_0^t \lambda(s) \, ds < \infty$ olsun. $[0, \infty)$ üzerinde yoğunluğu $\lambda(t) \, dt$ olan bir Poisson nokta sürecine, hız fonksiyonu $\lambda$ olan bir **homojen olmayan Poisson süreci** (nonhomogeneous Poisson process) denir. $(s, t]$'deki noktaların sayısının dağılımı $\operatorname{Poisson}(m(t) - m(s))$'dir. Yoğunluğun atomu olmadığından noktaların anları birbirinden farklıdır.

## Zaman değişimi

::: proposition prop:ppp-time-change (Zaman değişimi) {lean="none: the proof needs the part of the mapping theorem that says the image points are distinct, which is not in Lean yet"}
$m(\infty) = \lim_{t \to \infty} m(t) \in [0, \infty]$ olsun.

1. $(M_t)_{t \ge 0}$, hızı $1$ olan bir Poisson süreci olsun. O zaman $N_t = M_{m(t)}$, hemen hemen kesin olarak bütün $t$'ler için, hız fonksiyonu $\lambda$ olan homojen olmayan bir Poisson sürecinin $t$'ye kadarki noktalarını sayar.
2. $T_1 < T_2 < \cdots$, hız fonksiyonu $\lambda$ olan homojen olmayan bir Poisson sürecinin noktaları olsun. O zaman $m(T_1), m(T_2), \ldots$, $[0, m(\infty))$ üzerinde hızı $1$ olan homojen bir Poisson sürecinin noktalarıdır.
:::

::: proof
1\. maddeyi @exr:ppp-time-change ispatlar. 2. madde için $m$'nin sürekli ve artan olduğuna ve $m(0) = 0$ olduğuna dikkat edin. $0 \le y < m(\infty)$ için $t$, $m(t) = y$ olan en büyük sayı olsun. O zaman $\{s : m(s) \le y\} = [0, t]$'dir ve kütlesi $m(t) = y$'dir. $[0, y]$ kümeleri bir π-sistemi oluşturur, dolayısıyla $\lambda(s) \, ds$'nin $m$ altındaki görüntüsü @prop:salg-sigma-finite-uniqueness gereğince $[0, m(\infty))$ üzerinde Lebesgue ölçüsüdür. $m(\infty) < \infty$ ise $m(s) = m(\infty)$ olan kümenin kütlesi $0$'dır, dolayısıyla hemen hemen kesin olarak hiç nokta içermez ve onu dışarıda bırakırız. Şimdi @thm:ppp-mapping iddiayı verir. $m$ fonksiyonu noktaların sırasını korur ve görüntüler hemen hemen kesin olarak birbirinden farklıdır.
:::

1\. madde, @alg:ppp-thin algoritmasının yanında ikinci bir örnekleyici verir. 2. madde bir modelin bir kontrolünü verir: doğru bir $m$ ile, $m(\infty) = \infty$ olduğunda, $m(T_i)$ değerleri arasındaki boşluklar bağımsızdır ve dağılımları $\operatorname{Exp}(1)$'dir.

## Olabilirlik

Süreç bir $[a, b)$ penceresinde, $x_1 < \cdots < x_n$ noktalarıyla gözlensin ve $m = \int_a^b \lambda(s) \, ds$ olsun. @prop:ppp-conditional gereğince, $n$ sayısı verildiğinde noktalar, $\lambda / m$ yoğunluk fonksiyonundan $n$ bağımsız çekilişin artan sıradaki hâlidir. Demek ki sıralı noktaların yoğunluk fonksiyonu şudur:
$$ e^{-m} \frac{m^n}{n!} \cdot n! \prod_{i=1}^{n} \frac{\lambda(x_i)}{m} = e^{-m} \prod_{i=1}^{n} \lambda(x_i) , $$ {#eq:ppp-likelihood}
$\mathbb{P}(N = n)$ çarpanı buna dâhildir. Bir uydurma, bir aileden, gözlenen noktalar için @eq:ppp-likelihood ifadesini en büyük yapan hız fonksiyonunu seçer. Bu, en çok olabilirlik yöntemidir.

Sabit $r$ hızı için logaritma $n \ln r - r (b - a)$'dır ve en büyük değerini $r = n/(b - a)$'da alır. Bir $c$ anından önce $r_1$, $c$'den itibaren $r_2$ değerini alan bir hız için $n_1$ ve $n_2$, $c$'den önceki ve sonraki noktaların sayıları olsun. Sabit tutulan bir $c$ için en iyi hızlar $r_1 = n_1/(c - a)$ ve $r_2 = n_2/(b - c)$'dir ve o zaman logaritma şudur:
$$ \ell(c) = n_1 \ln \frac{n_1}{c - a} + n_2 \ln \frac{n_2}{b - c} - n . $$ {#eq:ppp-profile}
Komşu iki nokta arasında $n_1$ ve $n_2$ değişmez ve $\ell$, $-\ln$ konveks olduğundan, $c$'ye göre konvekstir. Demek ki en büyük değeri boşluğun bir ucundadır ve yalnızca $x_i$ noktalarını, bir kez $x_i$ değişimden önce, bir kez de sonra sayılarak, denememiz gerekir.

::: algorithm alg:ppp-changepoint (Tek değişimli bir hızı uydurmak) {lean="none: this library has not stated the loop over the change times yet"}
```go file=examples/P4/pointproc/pointproc.go region=changepoint
// TwoLevel is a fitted rate with the value R1 on [a, C) and R2 on [C, b].
type TwoLevel struct {
    C, R1, R2 float64
    N1, N2    int     // the numbers of points before C and from C on
    Gain      float64 // log-likelihood minus that of a constant rate
}

// level returns n ln(n/s), the largest value of n ln(r) - r s + n over r.
func level(n int, s float64) float64 {
    if n == 0 {
        return 0
    }
    return float64(n) * math.Log(float64(n)/s)
}

// FitTwoLevel maximizes the likelihood of a two-level rate on [a, b] for
// sorted points x inside (a, b). It tries each x[i] as the change time, with
// x[i] counted after the change or before it.
func FitTwoLevel(x []float64, a, b float64) TwoLevel {
    n := len(x)
    best := TwoLevel{Gain: math.Inf(-1)}
    for i, c := range x {
        for k := i; k <= i+1; k++ {
            gain := level(k, c-a) + level(n-k, b-c) - level(n, b-a)
            if gain > best.Gain {
                best = TwoLevel{c, float64(k) / (c - a), float64(n-k) / (b - c), k, n - k, gain}
            }
        }
    }
    return best
}
```
:::

::: example ex:ppp-coal (Kömür madenleri ne zaman daha güvenli oldu?)
Pencere olarak $1851$'in başından $1962$'nin sonuna kadar olan $112$ yılı alın. En iyi uyan sabit hız yılda $191/112 = 1.705$ felakettir. İki düzeyli uydurmada değişim, $10$ Mart $1890$ felaketinin hemen ardındandır. Hızları önce yılda $125/39.19 = 3.190$, sonra yılda $66/72.81 = 0.906$'dır. Demek ki hız yaklaşık $3.5$'te birine iner (@fig:ppp-coal).

İki düzeyli aile sabit hızları içerir, dolayısıyla en iyi olabilirliği hiçbir zaman daha küçük değildir. Logaritmadaki kazanç $36.56$'dır. Bu, rastlantının verdiğinden fazla mıdır? Go testi, aynı pencerede sabit $1.705$ hızlı $10^4$ süreci, $6$ tohumuyla simüle eder ve her birine bir değişim uydurur. Bu çalıştırmalardaki en büyük kazanç $13.69$'dur. Demek ki sabit bir hız veriyi açıklamaz. Uydurulan iki düzeyli hızdan simüle edilen $2000$ süreçte, uydurulan değişim anının standart sapması $2.0$ yıldır.
:::

::: figure fig:ppp-coal {fig=p4-ppp-coal width=1.0}
$1851$'den $1962$'ye her tarihe kadarki kömür madeni felaketlerinin sayısı ve uydurulan iki düzeyli hızın, eğimleri yılda $3.190$ ve $0.906$ olan $m(t)$ ortalaması. Kesikli çizgi sabit $1.705$ hızıdır.
:::

Gerçek hız birkaç yıl içinde değişmiş olabilir ve veri ne madencilerin ne de madenlerin sayısını gösterir.

::: check chk:ppp-nonhomogeneous
1. Müşteriler ilk saat boyunca saatte $\lambda(t) = 6t$ hızıyla geliyor. İlk yarım saatte kimsenin gelmemesi olasılığını ve bu saatte yalnız bir müşteri geldiği verildiğinde onun varış zamanının dağılımını bulun.
2. 1\. sorunun varış zamanlarından üstel boşluklarla nasıl örnek alabilirsiniz?
3. @eq:ppp-profile içinde felaketlerin veri kümesi, neden $c \to a$'nın, sonsuza ıraksayan bir $n_1/(c - a)$ hızıyla kazanmasına izin vermez?
:::
