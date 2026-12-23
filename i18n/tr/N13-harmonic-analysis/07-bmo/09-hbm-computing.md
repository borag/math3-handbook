---
title: "Hesaplama"
source: content/N13-harmonic-analysis/07-bmo/09-hbm-computing.md
source_hash: "9630c22f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir tablonun yarı normu

Bu kısımda boyut $1$'dir ve $n$ hücrelerin sayısıdır. Bir program $[0, 1)$ üzerindeki bir fonksiyonu $n = 2^m$ eşit hücre üzerindeki ortalamalarından tanır. Demek ki bu değerleri alan $f_m$ basamak fonksiyonunu görür.

::: algorithm alg:hbm-seminorm (Bir tablonun dyadik yarı normu)
Girdi: $f$'nin $[0, 1)$'in $n = 2^m$ eşit hücresi üzerindeki $f_0, \dots, f_{n-1}$ ortalamaları.

1. $s = 2, 4, \dots, n$ boyutu için hücreleri, $s$ komşudan oluşan $\frac ns$ bloğa bölün.
2. Bir blok üzerindeki ortalama, iki yarısı üzerindeki ortalamaların toplamının yarısıdır. Bunlar $\frac s2$ boyutundan bilinir.
3. $|f_i - \text{ortalama}|$'yı blok üzerinden toplayın ve $s$'ye bölün. Sonuç bu sayıların en büyüğüdür.
:::

```go file=examples/N13/bmo/bmo.go region=seminorm
best := 0.0
mean := append([]float64(nil), f...)
for size := 2; size <= n; size *= 2 {
    for i := 0; i < n/size; i++ {
        mean[i] = (mean[2*i] + mean[2*i+1]) / 2
        sum := 0.0
        for _, v := range f[i*size : (i+1)*size] {
            sum += math.Abs(v - mean[i])
        }
        best = math.Max(best, sum/float64(size))
    }
}
return best
```

Maliyet $O(n \log n)$'dir. Sonuç, yuvarlama farkıyla, $f_m$'nin $\mathcal{D}([0, 1))$ üzerindeki kesin $A_m$ yarı normudur. $f_m$'nin her değeri $f_{m+1}$'in değerlerinin bir ortalamasıdır ve böyle ortalamalar bir blok üzerindeki ortalama salınımı büyütmez. Demek ki $A_m \le A_{m+1}$'dir. $L^1(0, 1)$'de $f_m \to f$ olduğundan limit $f$'nin $A$ sayısıdır. $f = \log x$ ve $n = 4096$ için program $\frac2e$'yi $10^{-8}$'in altında bir hatayla bulur.

Hiçbir sonlu tablo $f$'nin BMO'da olduğunu göstermez ve program yalnızca dyadik aralıkları görür. Doğru üzerindeki $\log |x|$ için Kısım 7.2'nin $0.9306$ değerini kaçırır.

@thm:hbm-john-nirenberg teoreminin testi Haar fonksiyonlarının rastgele toplamlarını kullanır. $12$ adımın her birinde bir aralığın iki yarısı, rastgele bir $c \in [-1, 1]$ ile, $c$ ve $-c$ kadar kayar. Böyle $50$ tablo için program $A_m$'yi ve $\alpha = 0.1, 0.2, \dots$ için, $40 A_m$'ye kadar, $|f_m - f_Q| > \alpha$ olan hücrelerin payını hesaplar. Bütün paylar @eq:hbm-john-nirenberg sınırının altındadır.

## Bir çarpımın üç parçası

Periyodu $1$ olan fonksiyonlar için @alg:hlp-pieces algoritmasının parçalarını kullanırız. $m$ tane $\Delta_0 f, \dots, \Delta_{m-1} f$ parçası ve $Q = [0, 1)$ olmak üzere $f_Q$ ortalaması vardır. Ortalama, $j < 0$ olan bütün parçaların yerini alır, dolayısıyla $\Delta_{<j-2} f = f_Q + \sum_{k \le j-3} \Delta_k f$'dir.

::: algorithm alg:hbm-paraproduct (Bir çarpımın üç parçası)
Girdi: $b$ ve $f$'nin eşit aralıklı $n = 2^m$ noktadaki değerleri.

1. $b$ ve $f$'nin ortalamalarını ve parçalarını @alg:hlp-pieces ile hesaplayın.
2. Her noktada $j = 0, \dots, m - 1$ boyunca ilerleyin ve $\Delta_{<j-2} b$ ve $\Delta_{<j-2} f$ toplamlarını saklayın.
3. $\Delta_j b \cdot \Delta_{<j-2} f$'yi $\Pi_b f$'ye, $\Delta_j f \cdot \Delta_{<j-2} b$'yi $\Pi_f b$'ye ekleyin.
4. $|j - k| \le 2$ için $\Delta_j b \cdot \Delta_k f$'yi $R(b, f)$'ye ekleyin. Ortalamaların çarpımını da $R(b, f)$'ye ekleyin.
:::

$b$'nin bir ortalaması ya da parçası ile $f$'ninkinin her çarpımı üç parçanın yalnız birinde bulunur. Demek ki üç parçanın toplamı $bf$'dir ve test $n = 4096$ için en çok $10^{-12}$'lik bir hata bulur.

::: example ex:hbm-three-parts (Hangi parça büyüktür?)
$b(x) = -\log |2 \sin \pi x|$ olsun; bu, $0$'ın yakınında $\log \frac{1}{|x|}$ gibi davranır. Tam sayılara uzaklığı $h$'nin altında olan noktalarda $f = (2h)^{-1/2}$, başka yerde $f = 0$ olsun, böylece $\lVert f \rVert_2 = 1$'dir. $n = 2^{14}$ nokta için $L^2(0, 1)$'deki normlar şunlardır:

| $h$ | $\lVert bf \rVert_2$ | $\lVert \Pi_b f \rVert_2$ | $\lVert R(b, f) \rVert_2$ | $\lVert \Pi_f b \rVert_2$ |
|---|---|---|---|---|
| $2^{-2}$ | $1.14$ | $0.75$ | $0.60$ | $0.07$ |
| $2^{-4}$ | $2.18$ | $0.63$ | $1.79$ | $0.36$ |
| $2^{-6}$ | $3.46$ | $0.59$ | $2.42$ | $1.26$ |
| $2^{-8}$ | $4.80$ | $0.56$ | $2.61$ | $2.46$ |

$bf$'nin normu $\log \frac1h$ gibi büyür, çünkü $b$, $f$'nin yaşadığı yerde bu büyüklüktedir. $\Pi_b f$'nin normu büyümez, $R(b, f)$'ninki ise bir düzeyde kalır. Büyüme, sınırlı bir $b$ gerektiren tek parça olan $\Pi_f b = \sum_k \Delta_k f \cdot \Delta_{<k-2} b$'dedir.
:::

::: check chk:hbm-computing
1. $0, 0, 0, 1$ tablosu için @alg:hbm-seminorm sonucunu elle hesaplayın.
2. $(0, 1)$ üzerinde $f(x) = x^{-1/2}$ olsun. $m \to \infty$ iken $A_m$ nasıl davranır?
3. $b$'nin ortalaması @alg:hbm-paraproduct algoritmasının üç parçasından hangilerinde görünür?
:::
