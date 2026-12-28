---
title: Hesaplama
source: content/P7-mathematical-statistics/08-minimax-bounds/10-mnlb-computing.md
source_hash: "6bba20bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teoremler en iyi bant genişliğinin mertebesini verir, ama bir programa bir sayı gerekir. Çapraz doğrulama onu, bir yoğunluk için de, veriden alır.

::: algorithm alg:mnlb-cross-validation (Bir yoğunluk için çapraz doğrulama)
Girdi: $x_1, \ldots, x_n$ verisi, bir çekirdek ve $h_1, \ldots, h_k$ bant genişlikleri. Çıktı: bant genişliklerinden biri.

1. Her $h$ için $\int \hat f_h^2 \, dx$'i hesaplayın. Normal çekirdek için bu, $N(0, a)$'nın $\varphi_a$ yoğunluğuyla, $\frac{1}{n^2} \sum_{i, j} \varphi_{2h^2}(x_i - x_j)$'dir.
2. $\hat f_{h, -i}$, $x_i$ olmadan yapılan kestirim olsun. Şunu hesaplayın:
$$ \mathrm{CV}(h) = \int \hat f_h^2 \, dx - \frac2n \sum_{i=1}^n \hat f_{h, -i}(x_i) . $$
3. $\mathrm{CV}(h)$'si en küçük olan bant genişliğini döndürün.
:::

İntegralli hata karesi $\int \hat f_h^2 - 2 \int \hat f_h f + \int f^2$'dir. Son terim $h$'ye bağlı değildir. Öteki veriler verildiğinde $\hat f_{h, -i}(X_i)$'nin ortalaması $\int \hat f_{h, -i} f$'dir. $\hat f_h(x)$'in ortalaması $n$'ye bağlı değildir, dolayısıyla $E \int \hat f_{h, -i} f = E \int \hat f_h f$'dir. Demek ki karesi integrallenebilir $f$ ve $K$ için şu sağlanır:
$$ E \, \mathrm{CV}(h) = E \int (\hat f_h - f)^2 \, dx - \int f^2 \, dx . $$ {#eq:mnlb-cv-mean}
Karenin integrali, çiftler üzerinden bir toplamdır:

```go file=examples/P7/rates/rates.go region=cv
n := float64(len(x))
square, out := 0.0, 0.0 // sums over the pairs i < j
for i := range x {
    for j := i + 1; j < len(x); j++ {
        u := (x[i] - x[j]) / h
        square += Density(u/math.Sqrt2) / math.Sqrt2
        out += Density(u)
    }
}
integral := (n*Density(0)/math.Sqrt2 + 2*square) / (n * n * h)
return integral - 4*out/(n*(n-1)*h)
```

Bu, her $h$ için $\frac{n(n-1)}{2}$ adım ister. Büyük $n$ için önce ince bir ızgaranın hücrelerindeki veri sayılır.

## Çapraz doğrulamanın hatası

Seçilen bant genişliği veriye bağlıdır, dolayısıyla @eq:mnlb-cv-mean onun kendi hatası hakkında bir şey söylemez. Onu, $n = 100$ olan $400$ normal örneklem ve $0.1$ ile $1.2$ arasında $15$ bant genişliği için simüle ediyoruz.

| Bant genişliği | İntegralli hata kareler ortalaması | Standart hata |
| --- | --- | --- |
| çapraz doğrulama | $0.0085$ | $0.0004$ |
| $1.06 \, S \, n^{-1/5}$, örneklemin $S$ standart sapmasıyla | $0.0057$ | $0.0002$ |
| en iyi sabit değer $0.445$ | $0.0053$ | $0.0002$ |

Son satır için kesin değer $0.00541$'dir. Seçilen bant genişliklerinin ortalaması $0.42$, standart sapması $0.13$'tür. Demek ki normal veri için $1.06$'lı kural daha iyidir. Ama bu kuralın içinde normal dağılımın biçimi vardır ve iki tepeli bir yoğunluk için fazla büyük bir bant genişliği alır.

## Eğim

Logaritmik eksenlerde bir $c \, n^{-r}$ hatası, eğimi $-r$ olan bir doğrudur. En iyi bant genişliklerindeki kesin @eq:mnlb-normal-mise hatalarının eğimleri $n = 10^2$, $10^3$, $10^4$, $10^5$ ve $10^6$ arasında $-0.721$, $-0.756$, $-0.774$ ve $-0.785$'tir. $-0.8$'e yavaşça yaklaşırlar.

::: check chk:mnlb-computing
1. Adım 2 neden $x_i$'yi dışarıda bırakır? $h \to 0$ için $\frac1n \sum_i \hat f_h(x_i)$'ye ne olur?
2. $\mathrm{CV}(h)$ negatif olabilir mi?
3. $\beta = 1$ ile @thm:mnlb-kernel-upper teoreminin hatası için hangi eğimi beklersiniz?
:::
