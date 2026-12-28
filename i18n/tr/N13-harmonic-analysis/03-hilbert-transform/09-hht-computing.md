---
title: "Hesaplama"
source: content/N13-harmonic-analysis/03-hilbert-transform/09-hht-computing.md
source_hash: "57a51797"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ızgara üzerinde dönüşüm

Bir program $f$'yi sonlu sayıda noktada bilir. En basit yöntem ayrık Fourier dönüşümünü $-i \operatorname{sgn}$ ile çarpar.

::: algorithm alg:hht-fft (Ayrık Fourier dönüşümüyle Hilbert dönüşümü)
Girdi: bir $L$ periyodu, bir $n$ çift sayısı ve $0 \le j < n$ için $f_j = f(-\frac L2 + j \frac Ln)$ değerleri.

1. Değerlerin $c_k$ ayrık Fourier dönüşümünü hesaplayın.
2. $c_0 = c_{n/2} = 0$ koyun. $c_k$'yi $0 < k < \frac n2$ için $-i$ ile, $\frac n2 < k < n$ için $i$ ile çarpın.
3. Ters dönüşüm $Hf(-\frac L2 + j \frac Ln)$'nin yaklaşık değerlerini verir.
:::

```go file=examples/N13/hilbert/hilbert.go region=fft
FFT(c, false)
c[0], c[n/2] = 0, 0
for k := 1; k < n/2; k++ {
    c[k] *= -1i
    c[n-k] *= 1i
}
FFT(c, true)
```

Program, örneklerin periyodik eşlenik fonksiyonunu hesaplar. Bir $L$ periyodu üzerindeki çekirdeği, $\frac{1}{\pi y}$ yerine $\frac1L \cot \frac{\pi y}{L}$'dir (@exr:hht-cotangent). İki hata vardır. Noktaların $\frac Ln$ aralığı, pürüzsüz bir $f$ için hızla azalan bir hata verir. Periyot ise daha ince bir ızgaranın gidermediği bir hata verir. $\cot z = \frac1z - \frac z3 + \cdots$ olduğundan, $f$, $0$'ın yakınında yoğunlaşmışsa ve $|x|$, $L$'den çok küçükse
$$ \frac1L \cot \frac{\pi y}{L} - \frac{1}{\pi y} \approx - \frac{\pi y}{3 L^2} , \qquad \text{hata} \approx - \frac{\pi}{3 L^2} \int (x - y) f(y) \, dy $$ {#eq:hht-period-error}
$\pm \frac L2$ yakınında periyodik fonksiyon $\frac{1}{\pi x} \int f$ kuyruğundan bunun negatifine geçmek zorundadır. Demek ki orada hata yaklaşık $\frac{2}{\pi L} \int f$'dir. Yalnızca $\frac1L$ gibi azalır, çünkü $Hf$ yalnızca $\frac1x$ gibi azalır.

::: example ex:hht-fft (Tek bir fonksiyon için hata)
$f(x) = \frac{1}{1 + x^2}$ için $\frac{x}{1 + x^2}$ ile karşılaştırırız. Noktaların aralığı bütün satırlarda $\frac{L}{n} = 0.0244$'tür.

| $L$ | $n$ | $\lvert x \rvert \le 10$ için en büyük hata | $\frac{\pi^2}{3 L^2} \cdot 10$ | ızgara üzerindeki en büyük hata | $\frac2L$ |
|---|---|---|---|---|---|
| $100$ | $4096$ | $0.00327$ | $0.00329$ | $0.020$ | $0.020$ |
| $200$ | $8192$ | $0.00082$ | $0.00082$ | $0.010$ | $0.010$ |
| $400$ | $16384$ | $0.00020$ | $0.00021$ | $0.005$ | $0.005$ |

Kestirimler iki hata sütununu da açıklar.
:::

## Düzey kümeleri

@thm:hht-stein-weiss teoreminin ispatı, sonlu bir $E$ aralık birleşimi için $\{ |H 1_E| > \alpha \}$ kümesinin nerede olduğunu gösterir. $H 1_E = \frac1\pi \log |R|$ fonksiyonu komşu iki uç nokta arasında monotondur, çünkü $R$ orada monotondur ve sıfırı yoktur. Her $a_i$'de $-\infty$'a, her $b_i$'de $\infty$'a gider. Demek ki her uç noktanın çevresinde kümenin tek bir aralığı vardır ve ikiye bölme yöntemi onun uçlarını bulur.

::: algorithm alg:hht-level-set (Bir aralık birleşimi için düzey kümesi)
Girdi: $a_1 < b_1 < a_2 < \dots < b_n$ ve $\alpha > 0$. $D = |E| \coth \frac{\pi \alpha}{2}$ olsun.

1. $p_1 < \dots < p_{2n}$ uç noktalar, $p_0 = a_1 - D$ ve $p_{2n+1} = b_n + D$ olsun.
2. Her $j$ için, $p_j$ bir $a_i$ ise $\lambda = -\alpha$, $p_j$ bir $b_i$ ise $\lambda = \alpha$ olsun.
3. $H 1_E = \lambda$'nın $(p_{j-1}, p_j)$'deki ve $(p_j, p_{j+1})$'deki köklerini ikiye bölme yöntemiyle bulun. Bunlar $p_j$ çevresindeki aralığın uçlarıdır.
:::

```go file=examples/N13/hilbert/hilbert.go region=levelset
pts := []float64{}
for _, i := range e {
    pts = append(pts, i.A, i.B)
}
far := e.Length() / math.Tanh(math.Pi*alpha/2)
set := make(Union, len(pts))
for j, p := range pts {
    level := alpha // at a right end point
    if j%2 == 0 {
        level = -alpha // at a left end point
    }
    left, right := pts[0]-far, pts[len(pts)-1]+far
    if j > 0 {
        left = pts[j-1]
    }
    if j < len(pts)-1 {
        right = pts[j+1]
    }
    set[j] = Interval{e.root(p, left, level), e.root(p, right, level)}
}
```

Dış sınırlar doğrudur: $x \ge b_n + D$ için her $x - b_i$ farkı en az $D$'dir. $1 + t \le e^t$ eşitsizliği gereğince $R(x) \le \exp \big( \sum \frac{b_i - a_i}{x - b_i} \big) \le \exp \big( \tanh \frac{\pi \alpha}{2} \big) \le e^{\pi \alpha / 2} < e^{\pi \alpha}$'dır. Solda ayna görüntüsü aynısını verir.

::: example ex:hht-level-set (Üç aralık)
Ölçüsü $1$ olan $E = [0, 0.25] \cup [0.5, 0.75] \cup [2, 2.5]$ ve $\alpha = \frac12$ için program şu aralıkları bulur:
$$ \begin{aligned} &(-0.1387, 0.0734), \ (0.2306, 0.2709), \ (0.4636, 0.5322), \\ &(0.7028, 0.8167), \ (1.9126, 2.0666), \ (2.3945, 2.6749) . \end{aligned} $$
Toplam uzunlukları, tek bir aralıktaki gibi, $0.86907$'dir. En çok yedi aralığın yirmi rastgele birleşimi ve $\alpha = 0.1, 0.5, 1, 2$ için ölçü, en çok $10^{-9}$ hatayla @eq:hht-stein-weiss ile uyuşur. $E$'nin içindeki ve dışındaki parçalar @ex:hht-law ile uyuşur.
:::

::: check chk:hht-computing
1. $f$ fonksiyonunun integrali $0$'dır ve fonksiyon $0$'ın yakınında yoğunlaşmıştır. Periyodun ucundaki hata nasıl değişir?
2. @alg:hht-level-set algoritmasında ikiye bölme, aralığın uzunluğu yuvarlama hatası kadar olunca durur. Büyük $\alpha$ için $E$'nin hangi uç noktaları tehlikelidir?
:::
