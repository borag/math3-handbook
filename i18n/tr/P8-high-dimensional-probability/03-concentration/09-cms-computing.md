---
title: Hesaplama
source: content/P8-high-dimensional-probability/03-concentration/09-cms-computing.md
source_hash: "d087943f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^{1000}$ içindeki kürenin $\langle \xi, u \rangle \ge \frac3{10}$ takkesi ne kadar büyüktür? $\lvert \xi_1 \rvert \le \frac3{10}$ kuşağını hesaplar ve geri kalanın yarısını alırsak, bir kayan noktalı sayı yalnızca bir yuvarlama hatası verir: $1.7 \cdot 10^{-16}$. Aşağıdaki yöntem hiç çıkarma yapmaz.

::: algorithm alg:cms-cap (Bir kuşağın ve bir takkenin ölçüsü)
Girdi: bir $n \ge 2$ boyutu ve bir $0 < \varepsilon \le 1$ sayısı.

1. $n$ çift ise $b = \frac2\pi \arcsin\varepsilon$, $d = \frac1\pi \varepsilon \sqrt{1 - \varepsilon^2}$ ve $m = 4$ olsun. $n$ tek ise $b = \varepsilon$, $d = \frac14 \varepsilon (1 - \varepsilon^2)$ ve $m = 5$ olsun.
2. $m \le n$ olduğu sürece $2d$'yi $b$'ye ekleyin, $d$'yi $(1 - \varepsilon^2) \frac{m-2}{m-1}$ ile çarpın ve $2$'yi $m$'ye ekleyin.
3. Kuşak için $b$'yi döndürün.
4. Takke için $s = 0$ olsun. $d > 10^{-17} \varepsilon^2 s$ olduğu sürece $d$'yi $s$'ye ekleyin, $d$'yi $(1 - \varepsilon^2) \frac{m-2}{m-1}$ ile çarpın ve $2$'yi $m$'ye ekleyin. $s$'yi döndürün.
:::

```go file=examples/P8/concentration/concentration.go region=cap
// Cap returns the measure of the cap x_1 >= eps of the unit sphere of R^n, for
// n >= 2 and 0 < eps <= 1. It returns 0 if the first term is below 1e-300.
func Cap(n int, eps float64) float64 {
    _, d := start(n, eps)
    m := n%2 + 4
    for ; m <= n; m += 2 {
        d *= (1 - eps*eps) * float64(m-2) / float64(m-1)
    }
    s := 0.0
    for d > 1e-300 && d > 1e-17*eps*eps*s { // the rest is at most d/eps^2
        s += d
        d *= (1 - eps*eps) * float64(m-2) / float64(m-1)
        m += 2
    }
    return s
}

// start returns the values b and d of step 1 of the algorithm.
func start(n int, eps float64) (band, d float64) {
    if n%2 == 0 {
        return 2 / math.Pi * math.Asin(eps), eps * math.Sqrt(1-eps*eps) / math.Pi
    }
    return eps, eps * (1 - eps*eps) / 4
}
```

*Neden işe yarar.* $s_n$, $\mathbb{R}^n$ içindeki takkenin ölçüsü olsun ve $J_k(\varphi) = \int_0^\varphi \sin^k t \, dt$ olsun. @eq:rvd-one-coordinate gereğince $\theta_1$'in yoğunluğu $(1 - x^2)^{(n-3)/2}$ fonksiyonunun bir katıdır. $x = \cos t$ değişken değiştirmesi, $\varphi = \arccos\varepsilon$ olmak üzere $s_n = J_{n-2}(\varphi)/J_{n-2}(\pi)$ verir. Kısmi integrasyon şunu verir:
$$ J_k(\varphi) = \frac{k-1}k J_{k-2}(\varphi) - \frac1k \cos\varphi \, \sin^{k-1}\varphi , \qquad J_k(\pi) = \frac{k-1}k J_{k-2}(\pi) \qquad (k \ge 2) . $$
Birinci formülü ikincisine bölün ve $k = m - 2$ koyun:
$$ s_{m-2} - s_m = d_m , \qquad d_m = \frac{\varepsilon (1 - \varepsilon^2)^{(m-3)/2}}{(m-2) \, J_{m-2}(\pi)} \qquad (m \ge 4) . $$ {#eq:cms-cap-step}
$d_{m+2}/d_m$ oranı $(1 - \varepsilon^2) \frac{m-2}{m-1}$ olur; $J_2(\pi) = \frac\pi2$ ve $J_3(\pi) = \frac43$ de ilk değerler olan $d_4$ ve $d_5$'i verir. Kuşağın ölçüsü $1 - 2s_n$'dir, dolayısıyla her adımda $2d_m$ kadar büyür. Takke için $s_m \to 0$ olgusunu (@prop:cms-cap) kullanır ve @eq:cms-cap-step eşitliklerini toplarız:
$$ s_n = d_{n+2} + d_{n+4} + d_{n+6} + \cdots . $$ {#eq:cms-cap-series}
Bütün terimler pozitiftir. Oranlar $1 - \varepsilon^2$'nin altındadır, dolayısıyla $d$'den başlayan terimlerin toplamı en çok $d/\varepsilon^2$'dir. Bu, döngünün bitiş kuralını açıklar. Kod ayrıca $d \le 10^{-300}$ olduğunda da durur. Aynı dosyadaki `Band` fonksiyonu, kuşak için 1 ile 3 arasındaki adımları yapar.

$n = 1000$ ve $\varepsilon = \frac3{10}$ için seri $412$ terim gerektirir ve $1.45 \cdot 10^{-22}$ verir. $e^{-n\varepsilon^2/2}$ sınırı $2.9 \cdot 10^{-20}$'dir. Testler, sonuçları bütün $n \le 50$ değerleri için sayısal bir integralle karşılaştırır.

## Bir rastgele vektörün dört fonksiyonu

`Spread` fonksiyonu $\mathbb{R}^n$ içinde standart Gauss vektörleri çeker ve her birinin dört fonksiyonunu hesaplar: $\lvert x \rvert$ uzunluğu, en büyük koordinat, ölçeklenmiş $\lVert x \rVert_1/\sqrt n$ toplamı ve $[-1, 1]^n$ küpüne uzaklık. Dördü de $1$-Lipschitz'dir. Tablo, her boyutta $2000$ vektör için ortalamayı ve standart sapmayı içerir.

| $n$ | $\lvert g \rvert$ | $\max_i g_i$ | $\lVert g \rVert_1/\sqrt n$ | uzaklık: $[-1, 1]^n$ |
| --- | --- | --- | --- | --- |
| $10$ | $3.09$, $0.708$ | $1.54$, $0.599$ | $2.52$, $0.611$ | $1.07$, $0.618$ |
| $100$ | $9.97$, $0.713$ | $2.51$, $0.441$ | $7.97$, $0.612$ | $3.83$, $0.642$ |
| $1000$ | $31.61$, $0.707$ | $3.23$, $0.353$ | $25.22$, $0.613$ | $12.26$, $0.632$ |
| $10\,000$ | $100.01$, $0.717$ | $3.86$, $0.300$ | $79.80$, $0.605$ | $38.82$, $0.655$ |

Ortalamaların üçü $\sqrt n$ gibi büyür ve bütün standart sapmalar $0.72$'nin altında kalır. @exr:cms-second-moment, her $1$-Lipschitz fonksiyon için $1.12$ sınırını ispatlar. @fig:cms-lipschitz, $n = 1000$ için değerleri gösterir.

::: figure fig:cms-lipschitz {fig=p8-cms-lipschitz width=0.95}
Dört $1$-Lipschitz fonksiyonun, $20\,000$ standart Gauss vektöründen oluşan aynı örneklem üzerindeki değerleri; vektörler $\mathbb{R}^{1000}$ içindedir. Soldan sağa: $\max_i x_i$, $[-1, 1]^n$ küpüne uzaklık, $\lVert x \rVert_1/\sqrt n$ ve $\lvert x \rvert$. Her fonksiyon kısa bir aralıkta kalır.
:::

::: check chk:cms-computing
1. @alg:cms-cap algoritmasını $n = 5$ iken kuşak için elle çalıştırın. $\varepsilon$ cinsinden hangi polinomu elde edersiniz?
2. $\varepsilon$ küçük olduğunda takke için olan döngü neden çok sayıda adım gerektirir ve $\varepsilon = 10^{-3}$ ve $n = 10$ için ne yapardınız?
3. $[-1, 1]^n$ küpüne uzaklık neden $1$-Lipschitz bir fonksiyondur?
:::
