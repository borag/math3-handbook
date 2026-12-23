---
title: "Ortalaması ve varyansı bilinmeyen normal model"
source: content/P2-statistics/07-bayesian-inference/08-conj-normal-gamma.md
source_hash: "7946efa5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uygulamada normal verilerin varyansı nadiren bilinir. İki bilinmeyen parametre olduğunda önsel dağılım, $\{(\mu, \sigma^2)\}$ yarı düzlemi üzerinde bir dağılımdır. Cebir, $\tau = \frac{1}{\sigma^2}$ kesinliği cinsinden daha basittir.

## Normal-gama önseli

$\kappa_0, a_0, b_0 > 0$ olmak üzere, $\tau \sim \operatorname{Gamma}(a_0, b_0)$ ise ve $\tau$ verildiğinde $\mu \sim \operatorname{N}(\mu_0, \frac{1}{\kappa_0 \tau})$ ise $(\mu, \tau)$ çiftinin $\operatorname{NG}(\mu_0, \kappa_0, a_0, b_0)$ normal-gama dağılımına sahip olduğunu söyleriz. Böylece $\mu$'nün önsel varyansı, verinin varyansının bir katıdır: $\kappa_0$, $\mu_0$'ın arkasındaki önceki gözlem sayısı gibi davranır. Ortak yoğunluk şudur:
$$ \pi(\mu, \tau) \propto \tau^{a_0 - 1} e^{-b_0 \tau} \cdot \tau^{1/2} \exp\Big( -\frac{\kappa_0 \tau (\mu - \mu_0)^2}{2} \Big) . $$

::: theorem thm:conj-normal-gamma (Normal-gama sonsal dağılımı) {lean="none: needs a posterior law in two variables and the Student law as a mixture of normal laws; the proof is long"}
$(\mu, \tau) \sim \operatorname{NG}(\mu_0, \kappa_0, a_0, b_0)$ olsun ve $X_1, \dots, X_n$, $(\mu, \tau)$ verildiğinde bağımsız ve $\operatorname{N}(\mu, \frac1\tau)$ dağılımlı olsun. $q = \sum_i (x_i - \bar x)^2$ yazalım. O zaman:

1. Veri verildiğinde $(\mu, \tau) \sim \operatorname{NG}(\mu_n, \kappa_n, a_n, b_n)$ olur; burada
$$ \kappa_n = \kappa_0 + n , \quad \mu_n = \frac{\kappa_0 \mu_0 + n \bar x}{\kappa_n} , \quad a_n = a_0 + \frac n2 , \quad b_n = b_0 + \frac q2 + \frac{\kappa_0 n (\bar x - \mu_0)^2}{2 \kappa_n} . $$
2. $\mu$'nün marjinal sonsal dağılımı, kaydırılmış ve ölçeklenmiş bir $t$ dağılımıdır: veri verildiğinde $\frac{\mu - \mu_n}{\sqrt{b_n / (a_n \kappa_n)}} \sim t(2a_n)$.
:::

Birinci maddenin ispatı @exr:conj-normal-gamma-proof alıştırmasındadır. Önseli $\tau^{n/2}\exp\big(-\frac\tau2 (q + n(\bar x - \mu)^2)\big)$ olabilirlik fonksiyonuyla çarpar ve @thm:conj-normal-normal ispatındaki gibi $\mu$ için tam kareye tamamlar.

::: proof
Madde 2. Veri verildiğinde $(\mu, \tau)$ sonsal dağılıma sahip olsun. O zaman $Z = \sqrt{\kappa_n \tau}(\mu - \mu_n)$, $\tau$ verildiğinde $\operatorname{N}(0, 1)$ dağılımlıdır. Koşullu dağılımı $\tau$'ya bağlı değildir, bu yüzden $Z$, $\operatorname{N}(0, 1)$ dağılımlıdır ve $\tau$'dan bağımsızdır. $\tau \sim \operatorname{Gamma}(a_n, b_n)$ olduğundan, gama dağılımlarının ölçekleme kuralından $V = 2b_n\tau$ değişkeni $\operatorname{Gamma}(a_n, \frac12)$ dağılımına sahiptir. Bu dağılım her $a_n > 0$ için $\chi^2(2a_n)$'dir. @def:sdist-t gereğince
$$ \frac{Z}{\sqrt{V / (2a_n)}} = \frac{\sqrt{\kappa_n \tau}(\mu - \mu_n)}{\sqrt{b_n \tau / a_n}} = \frac{\mu - \mu_n}{\sqrt{b_n/(a_n\kappa_n)}} $$
değişkeni $t(2a_n)$ dağılımına sahiptir. Burada $2a_n$ herhangi bir pozitif gerçek sayı olabilir ve @def:sdist-t, $\chi^2(k) = \operatorname{Gamma}(\frac k2, \frac12)$ alınarak buna genişletilir.
:::

Güncelleme daha önceki örüntüyle aynıdır. Kesinlik ağırlığı $\kappa$ gözlemleri sayar, sonsal ortalama $\mu_n$, $\mu_0$ ile $\bar x$'in ağırlıklı ortalamasıdır ve $b_n$, örneklem içindeki kare sapmaları ve $\bar x$ ile $\mu_0$ arasındaki farkı bir araya getirir. $\sigma$ belirsiz olduğu için $t$ dağılımının kuyrukları normal dağılımınkinden ağırdır.

`examples/P2/bayes` paketi güncellemeyi birkaç satırda yapar. `Update`, teoremin 1. maddesini izler. `CredibleMu` ise 2. maddeyi ve `examples/P2/dist` paketindeki $t$ kantilini kullanır.

```go file=examples/P2/bayes/bayes.go region=normal-gamma
// Update returns the posterior after the data xs (thm:conj-normal-gamma).
func (d NormalGamma) Update(xs []float64) NormalGamma {
    n := float64(len(xs))
    xbar := mean(xs)
    q := 0.0
    for _, x := range xs {
        q += (x - xbar) * (x - xbar)
    }
    k := d.Kappa + n
    return NormalGamma{
        Mu:    (d.Kappa*d.Mu + n*xbar) / k,
        Kappa: k,
        A:     d.A + n/2,
        B:     d.B + q/2 + d.Kappa*n*(xbar-d.Mu)*(xbar-d.Mu)/(2*k),
    }
}

// MarginalMu returns the location, the scale and the degrees of freedom of
// the t law of mu: (mu - loc)/scale ~ t(df).
func (d NormalGamma) MarginalMu() (loc, scale, df float64) {
    return d.Mu, math.Sqrt(d.B / (d.A * d.Kappa)), 2 * d.A
}

// CredibleMu returns the equal-tailed credible interval for mu.
func (d NormalGamma) CredibleMu(level float64) (lo, hi float64) {
    loc, scale, df := d.MarginalMu()
    t := dist.UpperT((1-level)/2, df)
    return loc - t*scale, loc + t*scale
}
```

## Düz önsel ve $t$ aralığı

$\pi(\mu, \sigma^2) \propto \frac{1}{\sigma^2}$ uygun olmayan önselini alın. Bu önsel $\mu$'de ve $\ln \sigma$'da düzdür. $\tau$ cinsinden $\pi(\mu, \tau) \propto \frac1\tau$ olur, çünkü mutlak değerce $d\sigma^2 = \tau^{-2} d\tau$'dur.

::: corollary cor:conj-flat-t (İnanılır aralık $t$ aralığıdır) {lean="none: rests on thm:conj-normal-gamma"}
$\pi(\mu, \tau) \propto \frac1\tau$ önseliyle ve $n \ge 2$ için, veri verildiğinde
$$ \frac{\mu - \bar x}{s / \sqrt n} \sim t(n - 1) , \qquad s^2 = \frac{q}{n - 1} . $$
Böylece $\mu$ için $1 - \alpha$ düzeyindeki eşit kuyruklu inanılır aralık $\bar x \pm t_{n-1, \alpha/2} \frac{s}{\sqrt n}$ olur. Bu, @thm:cint-t-interval teoremindeki $t$ aralığıdır.
:::

::: proof
Sonsal dağılım, $\tau^{-1} \cdot \tau^{n/2} \exp\big(-\frac\tau2(q + n(\mu - \bar x)^2)\big)$ ile orantılıdır. Bu, $\kappa_n = n$, $\mu_n = \bar x$, $a_n = \frac{n-1}{2}$ ve $b_n = \frac q2$ olan normal-gama biçimidir, çünkü $\tau^{n/2 - 1} = \tau^{a_n - 1} \cdot \tau^{1/2}$. Bu dağılım $a_n > 0$ ve $b_n > 0$ iken, yani $n \ge 2$ ise ve verilerin en az ikisi birbirinden farklıysa uygundur. O zaman $2a_n = n - 1$ ve $\frac{b_n}{a_n \kappa_n} = \frac{q}{(n-1) n} = \frac{s^2}{n}$ olur ve @thm:conj-normal-gamma teoreminin 2. maddesi iddiayı verir.
:::

::: example ex:conj-sleep (Student'in uyku verisi)
Uyku verisinin on farkı için (@ex:desc-sleep-pairs) $\bar x = 1.58$ saat ve $s = 1.230$ olduğundan $\frac{s}{\sqrt{10}} = 0.389$ olur. $t_{9, 0.025} = 2.262$ ile $\%95$'lik inanılır aralık $[0.70, 2.46]$ saattir. Bu sayılar, Bölüm 5'teki [[t-interval|$t$ aralığı]] ile aynıdır. Burada Bayesçi bir istatistikçi, $\mu$'nün 0.95 olasılıkla $[0.70, 2.46]$ içinde olduğunu söyleyebilir. İkinci ilacın yardımcı olduğunun sonsal olasılığı $P(\mu > 0 \mid x) = P(T_9 > -\frac{1.58}{0.389}) = P(T_9 < 4.06) = 0.9986$'dır.
:::

İki yöntem aynı aralığa farklı mantıkla ulaşır. Güven aralığı $\mu$'yü sabit, aralığı rastgele sayar. İnanılır aralık aralığı sabit, $\mu$'yü rastgele sayar. Bu tek önsel için iki okuma da aynı anda doğrudur. Bu özelliği taşıyan önsele olasılık eşleyen önsel denir.

::: check chk:conj-normal-gamma
1. @thm:conj-normal-gamma teoreminde $\kappa_0 \to 0$ iken $\mu_n$ ve $\kappa_n$'ye ne olur?
2. $\mu$'nün marjinal sonsal dağılımı neden normal değil de bir $t$ dağılımıdır?
:::
