---
title: Hesaplama
source: content/P7-mathematical-statistics/10-contiguity/10-cgla-computing.md
source_hash: "6216cc98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üçüncü lemma aynı zamanda bir yöntemdir. Hipotez altında simüle edilen tek bir örneklemler kümesi, birçok alternatifteki gücü verir.

@eq:cgla-split gereğince, yoğunlukların sıfırları aynıysa, bir $\theta$ parametresindeki güç $\theta_0$ altında bir ortalamadır: $L$ olabilirlik oranı olmak üzere $E_\theta \phi = E_{\theta_0} \phi L$'dir. Bu yüzden her örnekleme $L$ ağırlığını veririz.

::: algorithm alg:cgla-weights (Ağırlıklardan güç)
Girdi: bir $\phi$ testi, içinden çekiliş yapabildiğimiz bir $P_{\theta_0}$ dağılımı, sıfırları $p_{\theta_0}$'ınkilerle aynı olan $p_\theta$ yoğunlukları, $n$ örneklem büyüklüğü, örneklemlerin $N$ sayısı ve bir $h$ vektörü. Çıktı: $\theta = \theta_0 + h/\sqrt n$'deki gücün bir kestirimi ve bunun standart hatasının bir kestirimi.

1. $j = 1, \ldots, N$ için $P_{\theta_0}$'dan $x_1, \ldots, x_n$'yi çekin ve $l_j = \sum_i \ln \frac{p_\theta(x_i)}{p_{\theta_0}(x_i)}$'yi hesaplayın.
2. $w_j = e^{l_j} \phi(x_1, \ldots, x_n)$ olsun.
3. $\bar w$ ortalamasını ve $\big( \frac1N \sum_j w_j^2 - \bar w^2 \big)^{1/2}/\sqrt N$ sayısını döndürün.
:::

```go file=examples/P7/local/local.go region=weights
for range reps {
    l := 0.0 // the logarithm of the likelihood ratio
    for i := range x {
        x[i] = draw(rng)
        l += logRatio(x[i], shift)
    }
    if reject(x) {
        w := math.Exp(l)
        sum += w
        squares += w * w
    }
}
power = sum / float64(reps)
se = math.Sqrt((squares/float64(reps) - power*power) / float64(reps))
```

Kestirim yansızdır, ama varyansı hızla büyür. Gauss öteleme deneyinde olabilirlik oranının varyansı $e^{h^{\mathsf T} I h} - 1$'dir. İşaret testini, $N(h/10, 1)$'den gelen $n = 100$ değer için $N = 20\,000$ örneklemle denedik. Test en az $59$ pozitif değer için reddeder.

| $h$ | kestirim | kestirilen standart hata | kesin güç | limit |
| --- | --- | --- | --- | --- |
| $1$ | $0.180$ | $0.008$ | $0.1825$ | $0.1985$ |
| $2$ | $0.451$ | $0.040$ | $0.4559$ | $0.4804$ |
| $3$ | $0.695$ | $0.137$ | $0.7522$ | $0.7730$ |

$h = 3$'te olabilirlik oranının varyansı $e^9 - 1 \approx 8102$'dir. O zaman gerçek standart hata $0.64$'tür. $0.137$ kestirimi fazla küçüktür, çünkü ağırlıkları en büyük olan nadir örneklemler eksiktir. Bu testin büyüklüğü $0.0443$'tür, dolayısıyla kesin gücü limitin altındadır.

*Örneklem büyüklükleri.* @eq:cgla-sample-size ve bir testin $c$ eğimi gereğince, $\theta$ ötelemesinde $\beta$ gücü için veri sayısı yaklaşık $(z_\alpha + \Phi^{-1}(\beta))^2/(c \theta)^2$'dir. Normal veri, $\alpha = 0.05$, $\beta = 0.8$ ve $\theta = 0.2 \sigma$ için formül t testi için $154.6$, Wilcoxon işaretli rank testi için $161.9$, işaret testi için $242.8$ verir.

::: check chk:cgla-computing
1. $k = 1$ ve $I = 1$ olan Gauss öteleme deneyinde $e^{hX - h^2/2}$ ağırlığının $h = 0$ altındaki ortalamasını ve ikinci momentini hesaplayın.
2. Gerçek standart hatanın beşte birine düşmesi için $N$ kaç katına çıkmalıdır?
3. @alg:cgla-weights, $\theta > \theta_0$ ile $(0, \theta)$ üzerindeki düzgün dağılımlar için gücü $\theta_0$ altındaki örneklemlerden bulabilir mi?
:::
