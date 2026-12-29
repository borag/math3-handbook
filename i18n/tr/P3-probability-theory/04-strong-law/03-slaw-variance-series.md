---
title: Toplanabilir varyanslı seriler
source: content/P3-probability-theory/04-strong-law/03-slaw-variance-series.md
source_hash: "9a121c37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Maksimal eşitsizlik, $m$ yerinden sonraki bütün kısmi toplamları aynı anda denetler. $m$'den sonraki varyansların toplamı küçükse, bütün bu kısmi toplamlar $1$'e yakın bir olasılıkla $S_m$'ye yakın kalır. Bu, serinin Cauchy ölçütüdür ve büyük olasılıklı bir olay üzerinde geçerlidir.

## Khinchin ve Kolmogorov teoremi

::: theorem thm:slaw-variance-series (Toplanabilir varyanslı seriler)
$X_1, X_2, \ldots$ bağımsız olsun, ortalamaları $0$ olsun ve $\sum_n \operatorname{Var}(X_n) < \infty$ olsun. O zaman $\sum_n X_n$ hemen hemen kesin yakınsar. Toplamı $S$'nin ortalaması $0$, varyansı $\sum_n \operatorname{Var}(X_n)$'dir ve $L^2$'de $S_n \to S$ olur.
:::

::: proof
$m$'yi ve $\varepsilon > 0$'ı sabitleyin ve $M_m = \sup_{k > m} |S_k - S_m|$ olsun. @thm:slaw-maximal teoremini $X_{m+1}, \ldots, X_n$ değişkenlerine uygulayınca şunu buluruz:
$$ \mathbb{P}\Big( \max_{m < k \le n} |S_k - S_m| > \varepsilon \Big) \le \frac{1}{\varepsilon^2} \sum_{m < k \le n} \operatorname{Var}(X_k) \le \frac{1}{\varepsilon^2} \sum_{k > m} \operatorname{Var}(X_k) . $$
Soldaki olaylar $n$ ile büyür ve birleşimleri $\{M_m > \varepsilon\}$'dir. Aşağıdan süreklilikle, $\mathbb{P}(M_m > \varepsilon) \le \varepsilon^{-2} \sum_{k > m} \operatorname{Var}(X_k)$ olur.

$W_m = \sup_{j, k > m} |S_j - S_k|$ olsun. O zaman $W_m \le 2 M_m$ olur ve $W_m$, $m$ arttıkça azalarak bir $W$ limitine yakınsar. Her $m$ için şu geçerlidir:
$$ \mathbb{P}(W > 2 \varepsilon) \le \mathbb{P}(W_m > 2 \varepsilon) \le \mathbb{P}(M_m > \varepsilon) \le \frac{1}{\varepsilon^2} \sum_{k > m} \operatorname{Var}(X_k) , $$
ve varyanslar serisi yakınsadığı için sağ taraf $m \to \infty$ iken $0$'a yakınsar. Yani her $\varepsilon$ için $\mathbb{P}(W > 2\varepsilon) = 0$ olur. $\varepsilon = 1/j$ üzerinden alınan sayılabilir bir birleşimin gösterdiği gibi, hemen hemen kesin olarak $W = 0$ olur. $\{W = 0\}$ üzerinde $(S_n)$ dizisi gerçek sayıların bir Cauchy dizisidir, dolayısıyla yakınsar.

İkinci kısım için, $m < n$ olduğunda $\mathbb{E}[(S_n - S_m)^2] = \sum_{m < k \le n} \operatorname{Var}(X_k)$ olur. Yani $(S_n)$, $L^2$'de bir Cauchy dizisidir ve $L^2$'de bir limiti vardır. Chebyshev eşitsizliğine göre $L^2$'de yakınsaklık, olasılıkta yakınsaklık verir. Bu yüzden bir alt dizi bu limite hemen hemen kesin yakınsar (@prop:pexp-subsequence) ve limit $S$'dir. O zaman $\mathbb{E}[S] = \lim \mathbb{E}[S_n] = 0$ ve $\operatorname{Var}(S) = \lim \operatorname{Var}(S_n) = \sum_n \operatorname{Var}(X_n)$ olur.
:::

::: lean thm:slaw-variance-series
:::

Teorem, bölümün ilk sorusunu cevaplar: $\sum_k 1/k^2 < \infty$ olduğundan, işaretli harmonik seri hemen hemen kesin yakınsar. Toplamının varyansı, @ex:slaw-harmonic-law örneğinde olduğu gibi $\pi^2/6$'dır. Terimlerin ortalaması $0$ değilse, teorem $X_n - \mathbb{E}[X_n]$ için uygulanır. Böylece $\sum_n \mathbb{E}[X_n]$ yakınsıyorsa ve $\sum_n \operatorname{Var}(X_n) < \infty$ ise, $\sum_n X_n$ hemen hemen kesin yakınsar.

::: example ex:slaw-uniform-terms (Düzgün terimler)
$X_n$, $[-1/n, 1/n]$ üzerinde düzgün olsun ve bunlar bağımsız olsun. O zaman $\mathbb{E}[X_n] = 0$ ve $\operatorname{Var}(X_n) = 1/(3n^2)$ olur, toplamları $\pi^2/18 = 0.548$'dir. Yani $\sum_n X_n$ hemen hemen kesin yakınsar ve toplamının standart sapması $0.740$'tır. $X_n$, $[-n^{-0.51}, n^{-0.51}]$ üzerinde düzgün olduğunda da, terimler çok daha büyük olduğu hâlde, aynısı geçerlidir. Bu durumda varyanslar $n^{-1.02}/3$'tür.
:::

## İşaretli seriler

$\varepsilon_n a_n$ terimleri için varyans koşulu aynı zamanda gereklidir. İspat, @lem:slaw-lower-maximal içindeki alt sınırı kullanır.

::: proposition prop:slaw-rademacher (Rastgele işaretli seriler)
$\varepsilon_1, \varepsilon_2, \ldots$ bağımsız hilesiz işaretler olsun ve $a_1, a_2, \ldots$ gerçek sayılar olsun. $\sum_n a_n^2 < \infty$ ise $\sum_n \varepsilon_n a_n$ hemen hemen kesin yakınsar. $\sum_n a_n^2 = \infty$ ise hemen hemen kesin ıraksar.
:::

::: proof
İlk kısım @thm:slaw-variance-series teoremidir, çünkü $\operatorname{Var}(\varepsilon_n a_n) = a_n^2$'dir.

İkinci kısım için, serinin yakınsadığı $C$ olayı bir kuyruk olayıdır, dolayısıyla @thm:indep-kolmogorov-01 gereğince $\mathbb{P}(C)$, $0$ ya da $1$'dir. $\mathbb{P}(C) = 1$ olsun. Yakınsak bir serinin terimleri $0$'a yakınsar ve $|\varepsilon_n a_n| = |a_n|$ olduğundan $a_n \to 0$ olur. Bu yüzden öyle bir $c$ vardır ki her $n$ için $|a_n| \le c$ olur. Yakınsak bir serinin kısmi toplamları sınırlıdır, dolayısıyla hemen hemen kesin olarak $\sup_n |S_n| < \infty$ olur. $\mathbb{P}(\sup_n |S_n| \le \lambda) \ge \frac12$ olacak biçimde bir $\lambda$ seçin. Her $n$ için @lem:slaw-lower-maximal şunu verir:
$$ \frac12 \le \mathbb{P}\Big( \max_{k \le n} |S_k| \le \lambda \Big) \le \frac{(\lambda + c)^2}{\sum_{k \le n} a_k^2} . $$
$\sum_k a_k^2 = \infty$ olduğunda sağ taraf $0$'a yakınsar. Bu bir çelişkidir, dolayısıyla $\mathbb{P}(C) = 0$ olur.
:::

::: lean prop:slaw-rademacher
:::

::: example ex:slaw-power-signs ($\pm n^{-a}$ terimlerinin serisi)
@prop:slaw-rademacher gereğince $\sum_n \varepsilon_n n^{-a}$, $a > \frac12$ için hemen hemen kesin yakınsar, $a \le \frac12$ için hemen hemen kesin ıraksar. Program, $N = 10^6$'ya kadar $\sum_{n \le N} n^{-2a}$ varyans toplamını hesaplar: $a = 0.4$ için $74.8071$, $a = 0.6$ için $5.2761$, $a = 1$ için $1.6449$ bulunur. $a = 0.4$ için toplam $N^{0.2}/0.2$ gibi büyür. $a = 0.6$ için $\zeta(1.2) = 5.5916$'ya yakınsar, ama yavaş: $N$'den sonraki kalan yaklaşık $N^{-0.2}/0.2 = 0.32$'dir.

$a = \frac12$ olduğunda varyans $\log N$ gibi büyür ve @fig:slaw-opening içindeki resimde yolların yayılımı $\sqrt{\log N}$ gibi büyür. $10^6$ terime kadar yapılan bir simülasyon $a = 0.5$ ile $a = 0.6$'yı kesin olarak ayıramaz, ama teorem ayırabilir.
:::

::: algorithm alg:slaw-random-series (Rastgele bir serinin yolları ve kuyrukları) {lean="none: checked by the Go tests"}
İlk kısım, $\sum_k \varepsilon_k a_k$ serisinin tek bir yolunu izler ve kısmi toplamları verilen yerlerde kaydeder. İkinci kısım, birçok yol üzerinden $\mathbb{P}(\max_{m < k \le n} |S_k - S_m| \ge \lambda)$ olasılığını kestirir ve onu @thm:slaw-maximal teoremindeki $\sum_{m < k \le n} a_k^2 / \lambda^2$ sınırıyla birlikte döndürür. @ex:slaw-tail-harmonic örneğindeki tablo bu kısımdan gelir.

```go file=examples/P3/series/series.go region=paths
out := make([]float64, 0, len(ns))
s, k := 0.0, 0
for _, n := range ns {
    for k < n {
        k++
        s += Sign(rng) * a(k) // the next term eps_k a_k
    }
    out = append(out, s)
}
return out
```

```go file=examples/P3/series/series.go region=tail
hits := 0
for range paths {
    s := 0.0
    for k := m + 1; k <= n; k++ {
        s += Sign(rng) * a(k)
        if math.Abs(s) >= lambda { // the path leaves the band
            hits++
            break
        }
    }
}
v := 0.0
for k := m + 1; k <= n; k++ {
    v += a(k) * a(k)
}
return float64(hits) / float64(paths), v / (lambda * lambda)
```
:::

::: check chk:slaw-variance-series
1. $\sum_n \varepsilon_n / (\sqrt{n} \log n)$ hemen hemen kesin yakınsar mı? $\sum_n \varepsilon_n / \sqrt{n \log n}$ yakınsar mı?
2. @thm:slaw-variance-series teoreminin ispatında, $m, n \to \infty$ iken $\mathbb{P}(|S_n - S_m| > \varepsilon) \to 0$ olduğunu göstermek neden yetmez?
3. $X_n$ bağımsız olsun ve $\mathbb{E}[X_n] = 1/n$, $\operatorname{Var}(X_n) = 1/n^2$ olsun. $\sum_n X_n$ hemen hemen kesin yakınsar mı?
:::
