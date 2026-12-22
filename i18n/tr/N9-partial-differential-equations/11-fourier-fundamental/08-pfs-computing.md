---
title: "Hızlı dönüşümle hesaplama"
source: content/N9-partial-differential-equations/11-fourier-fundamental/08-pfs-computing.md
source_hash: "6d47089e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Zaman adımı olmayan bir çözücü

$g$ ve $h$'nin doğru üzerinde periyodu $\ell$ olsun. O zaman dönüşüm, $k = \frac{2\pi j}{\ell}$ dalga sayıları için bir katsayılar listesidir. Denklemlerimizin her biri katsayıyı bilinen çarpanlarla çarpar: ısı için $e^{-k^2 t}$, dalgalar için $\cos kt$ ve $\frac{\sin kt}{k}$, Klein-Gordon için $\omega = \sqrt{k^2 + \mu^2}$ ile $\cos \omega t$ ve $\frac{\sin \omega t}{\omega}$.

::: algorithm alg:pfs-spectral (Periyodik çözücü)
Girdi: $g$ ve $h$'nin, bir $\ell$ periyodunun eşit aralıklı $N$ noktasındaki değerleri, $N$, $2$'nin bir kuvveti olmak üzere, bir $t$ zamanı ve denklemin iki çarpanı $\alpha(k, t)$ ve $\beta(k, t)$. Çıktı: $u(\cdot, t)$'nin noktalardaki değerleri.

1. $c \leftarrow$ $g$'nin hızlı dönüşümü ve $d \leftarrow$ $h$'nin hızlı dönüşümü.
2. $k$ dalga sayısıyla birlikte her indis için: $c_k \leftarrow \alpha(k, t) \, c_k + \beta(k, t) \, d_k$.
3. $c$'nin hızlı ters dönüşümünü döndürün.
:::

```go file=examples/N9/fourier/fourier.go region=spectral
// Solve returns the samples of u at the time t for the samples g and h
// of the data over one period.
func Solve(g, h []complex128, period, t float64, f Factors) []complex128 {
    c, d := pde.Forward(g), pde.Forward(h)
    for j := range c {
        k := 2 * math.Pi * pde.Freq(j, len(c), period)
        a, b := f(k, t)
        c[j] = complex(a, 0)*c[j] + complex(b, 0)*d[j]
    }
    return pde.Backward(c)
}

// KleinGordon returns the factors of u_tt = u_xx - mu^2 u, mu > 0.
func KleinGordon(mu float64) Factors {
    return func(k, t float64) (float64, float64) {
        w := math.Hypot(k, mu)
        return math.Cos(w * t), math.Sin(w*t) / w
    }
}
```

Program hızlı dönüşümü N8'in paketinden alır (@alg:fpde-heat).

*Zamanda kesin.* $g$ ve $h$, $|j| < \frac N2$ olan trigonometrik polinomlar olsun. $N$ dalga ızgara üzerinde ortogonal olduğundan ayrık dönüşüm onların katsayılarını hatasız bulur. Demek ki sonuç, her $t$ için, yuvarlama dışında, ızgara noktalarındaki kesin çözümdür. @sec:pwv-leapfrog kısmındaki gibi bir zaman adımı ve bir Courant sayısı yoktur. $N = 64$ ve $t = 7.3$ ile yaptığımız testte en büyük hata, üç denklemin hepsi için $10^{-12}$'nin altındadır. $N = 256$ ile ikinci bir testte Klein-Gordon'un enerjisini, $t$'ye göre bir fark bölümüyle, çıktıdan hesaplarız. Kesin değerle $10^{-6}$ hatayla uyuşur.

*Örneklemeden gelen hata.* $|j| \ge \frac N2$ olan bir katsayı başka bir indiste sayılır. Pürüzsüz veriler için $\frac1N$'nin her kuvvetinden küçüktür, dolayısıyla orta büyüklükte bir $N$ yeter.

*Periyottan gelen hata.* Bütün doğru üzerindeki veriler için $\ell$'yi, $g$ ve $h$, $[-\frac\ell2, \frac\ell2]$'nin dışında küçük olacak kadar büyük seçeriz. O zaman hesaplanan fonksiyon yaklaşık olarak periyodik $\sum_j g(x + j\ell)$ verileri için çözümdür. Doğrusallık gereğince bu, $\sum_j u(x + j\ell, t)$'dir, yani $u$'nun ve ötelenmiş kopyalarının toplamıdır. $g = e^{-x^2}$ ile ısı için @eq:pht-gaussian-solution gereğince $u = (1 + 4t)^{-1/2} e^{-x^2/(1 + 4t)}$ olduğunu biliyoruz. Hata, en yakın kopyanın $u$'nun kendisi kadar büyük olduğu $x = \pm\frac\ell2$ uçlarında en büyüktür:
$$ \text{hata} \approx \frac{1}{\sqrt{1 + 4t}} \, e^{-\ell^2/(4(1 + 4t))} . $$ {#eq:pfs-period-error}
$t = 1$ ve $\ell = 16$ için bu $1.2 \cdot 10^{-6}$'dır. Dalgalar için kopyalar sonlu bir süre sonra varır. Veriler $|x| > a$ için $0$ ise, $|t| \le \ell - a - b$ olduğu sürece $|x| \le b$'deki hata $0$'dır.

::: check chk:pfs-computing
1. $u_t + cu_x = 0$ için $\alpha$ ve $\beta$ çarpanlarını verin. Bunlar için program neden değiştirilmelidir?
2. Veriler $|x| > 1$ için sıfırdır ve $t = 20$'ye kadar $|x| \le 3$'teki dalgaya ihtiyacımız var. Hangi periyot yeter?
3. @alg:pfs-spectral neden $\tau \le \delta$ gibi bir koşula ihtiyaç duymaz?
:::
