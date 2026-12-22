---
title: Üstel eğme
source: content/P3-probability-theory/08-large-deviations/04-ldev-tilting.md
source_hash: "d3cf0c21"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dağılım altında seyrek olan bir olay, başka bir dağılım altında tipik bir olay olabilir. Bu kısımda her terimin dağılımını öyle değiştiriyoruz ki seyrek ortalama beklenen ortalama olsun, bunun bedelini de bir yoğunlukla izliyoruz. Bu, @eq:pexp-tilt eşitliğindeki eğmenin bir toplamın her terimine uygulanmasıdır.

## Seyrek olayı tipik yapan bir para

Hilesiz bir madenî para için $1000$ atışta $600$ tura gelmesi seyrektir. Tura olasılığı $0.6$ olan bir para için ise tipiktir: Go programı bu para için $\mathbb{P}(S_{100} \ge 60) = 0.54329$ ve $\mathbb{P}(S_{1000} \ge 600) = 0.51373$ verir. İki parayı, sonucu $h \in \{0, 1\}$ olan tek bir atışta karşılaştıralım:
$$ \frac{0.6^h \, 0.4^{1 - h}}{0.5} = \frac{e^{\theta h}}{M(\theta)} , \qquad \theta = \log 1.5 = 0.405465 , \quad M(\theta) = \frac{1 + e^\theta}{2} = 1.25 . $$
Gerçekten de $e^\theta / M(\theta) = 1.2$ ve $1/M(\theta) = 0.8$. Demek ki hileli para, $e^{\theta h - \Lambda(\theta)}$ yoğunluklu hilesiz madenî paradır; burada $\Lambda(\theta) = \log 1.25$. $n$ bağımsız atış için yoğunluklar çarpılır ve hileli paranın $n$ uzunluklu dizilerdeki yoğunluğu $e^{\theta S_n - n\Lambda(\theta)}$ olur.

Hileli para için $\mathbb{P}_\theta$, ters yoğunluk için $W = e^{-\theta S_n + n\Lambda(\theta)}$ yazalım. O zaman
$$ \mathbb{P}(S_n \ge 0.6 n) = \mathbb{E}_\theta\big[ W \, \mathbf{1}\{S_n \ge 0.6n\} \big] . $$ {#eq:ldev-coin-tilt}
Olay üzerinde $S_n \ge 0.6n$ ve $\theta > 0$ olduğundan $W \le e^{-n(0.6\theta - \Lambda(\theta))} = e^{-n I(0.6)}$ olur; çünkü $\theta = \log 1.5$, @ex:lln-chernoff-coin örneğindeki en büyükleme noktasıdır. Bu, Chernoff sınırını yeniden verir. @sec:ldev-cramer kısmındaki alt sınır da aynı formülden gelir: $\mathbb{P}_\theta$ altında olayın olasılığı $\frac12$ civarındadır ve olayın bir bölümünde $W$, $e^{-nI(0.6)}$'dan çok küçük değildir.

## Eğilmiş dağılımlar

::: definition def:ldev-tilted (Eğilmiş dağılım)
$X$ rastgele değişkeninin dağılımı $\mu$, kümülant üreten fonksiyonu $\Lambda$ olsun ve $\theta \in D_\Lambda$ olsun. $\mu$ dağılımının $\theta$ parametreli **eğilmiş dağılım**ı (tilted law) şudur:
$$ \mu_\theta(dy) = e^{\theta y - \Lambda(\theta)} \, \mu(dy) . $$
$\mu$'den $\mu_\theta$'ya geçişe **üstel eğme** (exponential tilting) denir.
:::

$e^{\theta y - \Lambda(\theta)}$ yoğunluğu pozitiftir ve integrali $\mathbb{E}[e^{\theta X}] e^{-\Lambda(\theta)} = 1$ olur, dolayısıyla $\mu_\theta$ bir olasılıktır. @prop:pexp-change-law önermesinin 3. maddesi gereğince bu, @eq:pexp-tilt eşitliğindeki $Z_\theta = e^{\theta X}/M(\theta)$ yoğunluklu olasılık değişimi altında $X$'in dağılımıdır. $\theta > 0$ için kütleyi sağa, $\theta < 0$ için sola kaydırır.

::: proposition prop:ldev-tilted-mean (Eğilmiş dağılım ve ortalaması)
$\theta$, $D_\Lambda$ kümesinin bir iç noktası olsun.

1. $\mu_\theta$ dağılımının kümülant üreten fonksiyonu $t \mapsto \Lambda(\theta + t) - \Lambda(\theta)$, ortalaması $\Lambda'(\theta)$ ve varyansı $\Lambda''(\theta)$ olur.
2. $X_1, \ldots, X_n$, $\mathbb{P}$ altında $\mu$ dağılımlı bağımsız ve aynı dağılımlı değişkenler olsun ve $\mathbb{P}_\theta$, $\mathbb{P}$'ye göre $e^{\theta S_n - n\Lambda(\theta)}$ yoğunluklu olsun. $\mathbb{P}_\theta$ altında $X_1, \ldots, X_n$, $\mu_\theta$ dağılımlı bağımsız ve aynı dağılımlı değişkenlerdir.
3. Yalnızca $X_1, \ldots, X_n$'e bağlı her $A$ olayı için $\mathbb{P}(A) = \mathbb{E}_\theta\big[ e^{-\theta S_n + n\Lambda(\theta)} \mathbf{1}_A \big]$ olur.
4. $X$ hemen hemen kesin olarak sabit değilse $D_\Lambda$'nın içinde $\Lambda'' > 0$ olur ve orada $\Lambda'$ kesin artandır.
:::

::: proof
1. $\int e^{ty} e^{\theta y - \Lambda(\theta)} \, \mu(dy) = e^{\Lambda(\theta + t) - \Lambda(\theta)}$ ifadesi $0$'a yakın $t$ için sonludur. @prop:ldev-convex önermesinin 3. maddesi $\mu_\theta$'ya uygulanınca ortalama ve varyans, $t = 0$'daki ilk iki türevdir, yani $\Lambda'(\theta)$ ve $\Lambda''(\theta)$.
2. Yoğunluk bir çarpımdır: $e^{\theta S_n - n\Lambda(\theta)} = \prod_{i=1}^n e^{\theta X_i - \Lambda(\theta)}$. $B_1, \ldots, B_n$ Borel kümeleri için $\mathbb{P}$ altındaki bağımsızlık (@thm:expectation-product-independent) şunu verir:
$$ \mathbb{P}_\theta(X_1 \in B_1, \ldots, X_n \in B_n) = \prod_{i=1}^n \mathbb{E}\big[ e^{\theta X_i - \Lambda(\theta)} \mathbf{1}_{B_i}(X_i) \big] = \prod_{i=1}^n \mu_\theta(B_i) . $$
Borel kümelerinin çarpımları ortak dağılımı belirler, dolayısıyla $\mathbb{P}_\theta$ altında ortak dağılım, $\mu_\theta$'nın $n$ kopyasının çarpımıdır.
3. Yoğunluk pozitiftir, bu yüzden @prop:pexp-change-law önermesinin 2. maddesi gereğince $\mathbb{P}$, $\mathbb{P}_\theta$'ya göre $e^{-\theta S_n + n\Lambda(\theta)}$ yoğunluklu olur.
4. Yoğunluk pozitif olduğundan $\mu_\theta$ ile $\mu$ dağılımlarının sıfır ölçülü kümeleri aynıdır. Bu yüzden $\mu_\theta$ bir nokta kütlesiyse $\mu$ da bir nokta kütlesidir; değilse varyansı $\Lambda''(\theta)$ pozitiftir.
:::

Yani $\Lambda'(\theta) = x$ olan eğme, $x$'i ortalama yapar ve $\mathbb{P}_\theta$ altında örneklem ortalaması büyük sayılar yasası gereğince $x$ çevresinde toplanır. 4. madde gereğince böyle bir $\theta$ en çok bir tanedir. @prop:ldev-rate-table önermesindeki dört dağılımın eğilmiş dağılımları yine aynı ailelerdedir:

| dağılım $\mu$ | eğilmiş dağılım $\mu_\theta$ | ortalama $\Lambda'(\theta)$ |
| --- | --- | --- |
| Bernoulli, $p$ | Bernoulli, $pe^\theta / (1 - p + pe^\theta)$ | $pe^\theta / (1 - p + pe^\theta)$ |
| Poisson, $\lambda$ | Poisson, $\lambda e^\theta$ | $\lambda e^\theta$ |
| normal, $(m, \sigma^2)$ | normal, $(m + \sigma^2\theta, \sigma^2)$ | $m + \sigma^2\theta$ |
| üstel, $\lambda$ | üstel, $\lambda - \theta$, $\theta < \lambda$ için | $1/(\lambda - \theta)$ |

Normal dağılım için $e^{\theta y - m\theta - \sigma^2\theta^2/2} e^{-(y - m)^2/(2\sigma^2)} = e^{-(y - m - \sigma^2\theta)^2/(2\sigma^2)}$ olur ve bu, ortalamanın kaydığını gösterir. Diğerleri benzerdir; Poisson durumu @exr:ldev-poisson-tilt alıştırmasında istenir.

Zarın böyle bir ailesi yoktur. Eğilmiş dağılımının kütleleri $e^{\theta k}/\sum_{j=1}^6 e^{\theta j}$ olur ve $4$ ortalaması için Go fonksiyonu `Gibbs`'e göre $\theta = 0.174629$ gerekir. Kütleler o zaman $0.1031$, $0.1227$, $0.1461$, $0.1740$, $0.2072$ ve $0.2468$ olur; bunlar @fig:ldev-tilting içindeki (a) panelindedir.

::: figure fig:ldev-tilting {fig=p3-ldev-tilting width=1.0 panels=2}
Üstel eğme. (a) Hilesiz zar (içi boş sütunlar) ve $4$ ortalamalı eğilmiş dağılımı (gölgeli sütunlar). Kütleler $\theta = 0.1746$ için $e^{\theta k}/\sum_j e^{\theta j}$'dir. (b) Hilesiz madenî para için (noktalar) ve tura olasılığı $0.6$ olan eğmesi için (daireler) tura sayısı $S_{100}$'ün dağılımı. Kesikli çizgide ve sağında kalan $S_{100} \ge 60$ olayının olasılığı birinci dağılım altında $0.028$, ikinci dağılım altında $0.543$'tür.
:::

## Eğilmiş bir simülasyon

@eq:ldev-coin-tilt formülü, seyrek bir olayı simüle etmenin bir yolunu verir. Hileli parayı $n$ kez atın ve $W \mathbf{1}\{S_n \ge 0.6n\}$ değerini kaydedin. Bu kayıtların çok sayıda çalıştırmadaki ortalaması, hilesiz madenî para altında $\mathbb{P}(S_n \ge 0.6n)$ olasılığını kestirir, çünkü her kaydın beklenen değeri bu olasılıktır. Sade yöntem hilesiz madenî parayı atar ve $S_n \ge 0.6n$ olan çalıştırmaları sayar.

::: algorithm alg:ldev-tilted (Eğilmiş dağılımla seyrek bir kuyruk)
```go file=examples/P3/largedev/largedev.go region=tilted
// TiltedCoinTail estimates P(S_n >= x n) for a coin with success probability
// p < x by importance sampling. It tosses a coin with success probability x,
// the tilted law with theta = log(x(1-p)/(p(1-x))), and weights each hit by
// the likelihood ratio exp(-theta S + n cgf(theta)). It returns the estimate
// and its relative standard error.
func TiltedCoinTail(rng *rand.Rand, n int, x, p float64, samples int) (float64, float64) {
    k := Threshold(n, x)
    theta := math.Log(x * (1 - p) / (p * (1 - x)))
    lam := math.Log(1 - p + p*math.Exp(theta))
    sum, sum2 := 0.0, 0.0
    for s := 0; s < samples; s++ {
        h := heads(rng, n, x)
        if h >= k {
            w := math.Exp(-theta*float64(h) + float64(n)*lam)
            sum += w
            sum2 += w * w
        }
    }
    m := sum / float64(samples)
    v := sum2/float64(samples) - m*m
    return m, math.Sqrt(v/float64(samples)) / m
}

```
:::

Her yöntem için $10^4$ çalıştırma ve $n$ tohumuyla Go programı şunları verir:

| $n$ | kesin | sade | göreli hata | eğilmiş | göreli hata |
| --- | --- | --- | --- | --- | --- |
| $100$ | $0.028444$ | $0.0275$ | $0.060$ | $0.0281$ | $0.015$ |
| $500$ | $4.4700 \times 10^{-6}$ | $0$ | (isabet yok) | $4.5779 \times 10^{-6}$ | $0.022$ |
| $1000$ | $1.3642 \times 10^{-10}$ | $0$ | (isabet yok) | $1.3758 \times 10^{-10}$ | $0.026$ |

Göreli hata, ortalamanın kestirilen standart sapmasının ortalamaya bölünmesidir. Sade yöntem bir isabet için yaklaşık $1/p$ çalıştırma ister; bu, $n = 1000$ için $7 \times 10^9$ çalıştırmadır. Eğilmiş yöntem her $n$ için $10^4$ çalıştırmayla yüzde birkaçlık bir hata verir. $n$ büyürken hatanın neden küçük kaldığını @sec:ldev-uses kısmı açıklar.

::: check chk:ldev-tilting
1. Hızı $1$ olan üstel dağılımın, ortalaması $2$ olan eğilmiş dağılımını ve ilgili $\theta$ değerini bulun.
2. $\mu_\theta$ dağılımının $t$ parametreli eğilmiş dağılımının $\mu_{\theta + t}$ olduğunu gösterin.
3. @eq:ldev-coin-tilt eşitliğinde $S_n = 0.6n$ tam eşitken $W$ kaçtır? $n = 100$ için hesaplayın.
:::
