---
title: Hesaplama
source: content/P7-mathematical-statistics/11-bernstein-von-mises/09-brvm-computing.md
source_hash: "8d1c9a9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bir parametre için normal dağılımı elimizdeki veriyle kontrol edebiliriz.

::: algorithm alg:brvm-distance (Bir sonsal dağılımın normal bir dağılıma uzaklığı)
Girdi: bir sabit farkıyla $f = \ell_n + \ln \pi$ fonksiyonu, sonsal kütlenin neredeyse hepsini içeren bir $[a, b]$ aralığı, yoğunluğu $q$ olan bir normal dağılım ve hücrelerin sayısı $m$. Çıktı: $d_{TV}$ uzaklığının bir yaklaşık değeri.

1. Uzunluğu $s$ olan $m$ eşit hücrenin $x_1, \ldots, x_m$ orta noktalarında $f_i = f(x_i)$'yi hesaplayın ve $f^*$ en büyük $f_i$ olsun.
2. $w_i = e^{f_i - f^*}$ ve $W = \sum_i w_i$ olsun.
3. $\frac12 ( \sum_i \lvert \frac{w_i}{W} - s \, q(x_i) \rvert + \text{normal kütle, şunun dışında: } [a, b] )$'yi döndürün.
:::

Kısım 11.1'in tablosu, $m = 200\,000$ ile bu yöntemden gelir. Adım 2 $f^*$'ı çıkarır, çünkü $n = 10\,000$ atış için olabilirlik $10^{-2600}$'ün altındadır ve makine onu $0$ sayar.

## Rastgele bir yürüyüş

Çok boyutta bir ızgara fazla büyüktür. Metropolis yöntemi [@metropolis1953], yalnızca $f$'nin farklarına ihtiyaç duyan rastgele bir yürüyüş yapar. $x$ noktasından, $Z \sim N(0, \Sigma)$ ile $y = x + c Z$'yi önerir. $\min(1, e^{f(y) - f(x)})$ olasılıkla $y$'ye gider, değilse $x$'te kalır. Sonsal dağılım bu yürüyüş için durağandır: $x$'in dağılımı buysa sonraki noktanın dağılımı da budur. @eq:brvm-main gereğince $\Sigma = (n \hat I_n)^{-1}$ matrisi adımlar için doğru biçimdedir.

```go file=examples/P7/posterior/posterior.go region=metropolis
next := logDensity(y)
if math.Log(rng.Float64()) < next-now {
    x, now = y, next
    moves++
}
points = append(points, x) // a refused step repeats the old point
```

::: example ex:brvm-two-coins (İki para)
Bir para $20$ atışta $12$ tura, ikinci bir para $20$ atışta $5$ tura gösteriyor. $a$, ikinci para için $\ln \frac{\theta}{1 - \theta}$ olsun ve $a + b$, birincisi için bu sayı olsun. $a$ ve $b$'nin önselleri bağımsız $N(0, 4)$ dağılımlarıdır. $b$'nin en çok olabilirlik kestirimi $1.504$, standart hatası $0.689$'dur. İnce bir ızgara $1.350$ sonsal ortalamasını ve $0.645$ standart sapmasını verir. Kullanmadığımız ilk $1000$ adımdan sonra $100\,000$ adım atarız.

| $c$ | kabul edilen adımların oranı | $b$'nin ortalaması | standart hata |
| --- | --- | --- | --- |
| $0.1$ | $0.947$ | $1.393$ | $0.042$ |
| $1.7$ | $0.337$ | $1.341$ | $0.006$ |
| $10$ | $0.019$ | $1.332$ | $0.018$ |

Yürüyüşün noktaları birbirine bağlıdır, bu yüzden standart hata $50$ uzun bloğun ortalamalarından gelir. $c = 1.7$ için bağımsız değerlerin formülü $0.002$ verirdi. $b > 0$'ın sonsal olasılığı ızgarada $0.984$, bu yürüyüşle $0.982$'dir. Önselsiz normal dağılım $0.985$ verir.
:::

## Küçük örneklemler için kapsama

Bir para için bir aralığın kapsaması, tura sayısı üzerinden sonlu bir toplamdır. Tablo bunu, Ayşe'nin ve Carl'ın $0.025$ ve $0.975$ sonsal kantilleri arasındaki aralık için ve Bob'un aralığı için verir.

| $\theta_0$ | Ayşe, $n = 20$ | Bob, $n = 20$ | Ayşe, $n = 100$ | Bob, $n = 100$ | Carl, $n = 100$ | Carl, $n = 1000$ |
| --- | --- | --- | --- | --- | --- | --- |
| $0.05$ | $0.925$ | $0.639$ | $0.966$ | $0.877$ | $0.000$ | $0.261$ |
| $0.1$ | $0.957$ | $0.876$ | $0.936$ | $0.932$ | $0.000$ | $0.609$ |
| $0.3$ | $0.975$ | $0.947$ | $0.950$ | $0.950$ | $0.296$ | $0.870$ |
| $0.5$ | $0.959$ | $0.959$ | $0.943$ | $0.943$ | $0.758$ | $0.924$ |

$n \to \infty$ iken bütün bu sayılar $0.95$'e gider. $0$ yakınında Bob'un aralığı kötüdür, çünkü hiç tura yoksa uzunluğu $0$'dır.

::: check chk:brvm-computing
1. Yürüyüşün programının neden $\int L_n \, d\pi$ marjinal olabilirliğine ihtiyacı yoktur?
2. $\theta_0 = 0.05$ ve $n = 20$ için, hiç tura gelmemesi olasılığı Bob'un kapsamasını nasıl sınırlar?
:::
