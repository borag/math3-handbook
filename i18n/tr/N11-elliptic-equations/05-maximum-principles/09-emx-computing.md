---
title: "Ayrık bir ilkeyle hesap"
source: content/N11-elliptic-equations/05-maximum-principles/09-emx-computing.md
source_hash: "bc48f12c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir matristeki işaretler

Bir bilgisayarda operatör bir matris olur. Her satır, bir noktadaki değeri komşularındaki değerlerle karşılaştırır. Demek ki bir maksimum ilkesi satırdaki işaretlere bağlıdır.

$I$, iç ızgara noktalarının sonlu kümesi ve $J$, sınır noktalarının sonlu kümesi olsun. Bir $W \colon I \cup J \to \mathbb{R}$ ızgara fonksiyonu için $i \in I$ iken $(L_h W)_i = \sum_{j \in I \cup J} m_{ij} W_j$ olsun. $i \in I$'den $J$'ye bir *zincir*, $i_0, \dots, i_{r-1} \in I$, $i_r \in J$ ve her adımda $m_{i_s i_{s+1}} \ne 0$ olan bir $i = i_0, i_1, \dots, i_r$ dizisidir.

::: proposition prop:emx-discrete (Ayrık maksimum ilkesi)
$j \ne i$ için $m_{ij} \le 0$ olduğunu, her $i \in I$ için $\sum_j m_{ij} \ge 0$ olduğunu ve her $i \in I$'den $J$'ye bir zincir bulunduğunu varsayın.

1. $I$ üzerinde $L_h W \le 0$ ise $\max_{I} W \le \max_J W_+$'dır.
2. Bütün $f \colon I \to \mathbb{R}$ ve $g \colon J \to \mathbb{R}$ fonksiyonları için $I$ üzerinde $L_h W = f$ ve $J$ üzerinde $W = g$ olan tek bir $W$ vardır. $f \ge 0$ ve $g \ge 0$ ise $W \ge 0$'dır.
:::

::: proof
*Madde 1.* $M$, $W$'nin $I \cup J$ üzerindeki maksimumu olsun. $M \le 0$ ise ya da $J$'nin bir noktasında $W = M$ ise iş bitmiştir. Değilse bir $i \in I$ için $W_i = M > 0$'dır. $\sigma_i = \sum_j m_{ij} \ge 0$ ile şunu elde ederiz:
$$ 0 \ge (L_h W)_i = \sigma_i M + \sum_{j \ne i} |m_{ij}| \, (M - W_j) \ge 0 . $$ {#eq:emx-discrete-contact}
Demek ki her terim $0$'dır ve $m_{ij} \ne 0$ olan her $j$ için $W_j = M$'dir. Demek ki $i$'den başlayan bir zincirin bütün noktalarında, $J$'de olan sonuncusunda da, $W = M$'dir.

*Madde 2.* $f = 0$ ve $g = 0$ ise $W$ ve $-W$ için 1. madde $W = 0$ verir. Demek ki $I$ üzerindeki değerler için kare doğrusal sistemin bütün veriler için tek bir çözümü vardır. $f \ge 0$ ve $g \ge 0$ ise 1. maddeyi $-W$ için kullanın.
:::

@prop:plp-five-point önermesindeki gibi, ızgara üzerinde bir karşılaştırma fonksiyonu o zaman her noktada $h^2$ mertebesinde bir hata sınırı verir.

## Güçlü bir sürüklenme

$c \ge 0$ ile $-u'' + bu' + cu$ için, $u'$ yerine $\frac{1}{2h} ( W_{i+1} - W_{i-1} )$ merkezi farkını alın. Köşegenin yanındaki katsayılar şunlardır:
$$ m_{i, i-1} = -\frac{1}{h^2} \Big( 1 + \frac{b h}{2} \Big) , \qquad m_{i, i+1} = -\frac{1}{h^2} \Big( 1 - \frac{b h}{2} \Big) . $$ {#eq:emx-scheme}
İkisi de ancak ve ancak $|b| h \le 2$ ise en çok $0$'dır. $|b| h < 2$ için ikisi de negatiftir, dolayısıyla her noktadan bir zincir vardır. Daha büyük bir adım için ikisinden biri pozitiftir ve @prop:emx-discrete uygulanmaz. Tek yanlı bir fark bunu onarır. $b > 0$ için $\frac1h ( W_i - W_{i-1} )$ farkını, $b < 0$ için $\frac1h ( W_{i+1} - W_i )$ farkını alın. Bu, *rüzgâr yönlü* farktır: sürüklenmenin geldiği yana bakar. O zaman katsayılar $-\frac{1}{h^2} (1 + b_+ h)$ ve $-\frac{1}{h^2} (1 + b_- h)$'dir ve işaretleri her $h$ için doğrudur. Bedeli, $h^2$ yerine $h$ mertebesinde bir hatadır.

::: algorithm alg:emx-scheme (İşaretleri doğru olan bir şema)
Girdi: aralıkların $n$ sayısı, $b$ ve $c$ fonksiyonları ve bir seçim. Çıktı: $h = \frac1n$ ile $(0, 1)$ üzerinde $-u'' + bu' + cu$ için matrisin üç köşegeni. $u'$ için fark, $|b| h \le 2$ olan yerde merkezîdir ve başka yerlerde, bu isteniyorsa, rüzgâr yönlüdür.
:::

```go file=examples/N11/maximum/maximum.go region=scheme
// Tri is a tridiagonal matrix. Row i holds the coefficients of W[i-1], W[i]
// and W[i+1] for the grid points i = 1, ..., n-1. W[0] and W[n] are boundary
// values.
type Tri struct{ Lo, Di, Up []float64 }

// Scheme discretizes -u_xx + b u' + c u on (0, 1) with the step h = 1/n. The
// difference for u' is centered where |b|h <= 2 or upwind is false. Elsewhere
// it is one-sided, against the drift.
func Scheme(n int, b, c func(x float64) float64, upwind bool) Tri {
    h := 1 / float64(n)
    m := Tri{make([]float64, n), make([]float64, n), make([]float64, n)}
    for i := 1; i < n; i++ {
        x := float64(i) * h
        p := b(x) * h
        lo, up := 1+p/2, 1-p/2
        if upwind && math.Abs(p) > 2 {
            lo, up = 1+math.Max(p, 0), 1+math.Max(-p, 0)
        }
        m.Lo[i], m.Up[i] = -lo/(h*h), -up/(h*h)
        m.Di[i] = (lo+up)/(h*h) + c(x)
    }
    return m
}
```

::: example ex:emx-drift (Belirleyici olan adımdır)
$u(0) = 0$ ve $u(1) = 1$ ile $(0, 1)$ üzerinde $-u'' + 40 u' = 0$ olsun. $u = \frac{e^{40x} - 1}{e^{40} - 1}$ çözümü, sağ uçtaki $\frac{1}{40}$ genişliğinde bir katman dışında, $0$'a yakındır. Merkezi farklar ve $b h \ne 2$ için ızgara fonksiyonu $r = \frac{1 + bh/2}{1 - bh/2}$ ile $W_i = \frac{r^i - 1}{r^n - 1}$'dir. $h = \frac1{10}$ için $bh = 4$ ve $r = -3$'tür. Değerler $0$'ın bir yanından öteki yanına sıçrar: $W_8 = 0.1111$ ve $W_9 = -0.3334$'tür (@fig:emx-discrete) ve bu, maksimum ilkesini bozar. $h = \frac{1}{40}$ için $bh = 1$ ve $r = 3$'tür. Şimdi $W$ artar ve ucun yanındaki değeri $0.3333$'tür; orada $u = e^{-1} = 0.3679$'dur. $h = \frac1{10}$ ile rüzgâr yönlü fark $W_i = \frac{5^i - 1}{5^{10} - 1}$ verir; $W_9 = 0.2000$ ve $u = 0.0183$'tür. Artar, ama katman fazla geniştir.
:::

::: figure fig:emx-discrete {fig=n11-emx-discrete width=0.95}
$x \ge 0.4$ için, $u(0) = 0$ ve $u(1) = 1$ ile $-u'' + 40u' = 0$'ın pürüzsüz gri bir eğri olarak çözümü ve doğru parçalarıyla birleştirilmiş noktalar olarak merkezi farkların ızgara fonksiyonu. (a) $h = \frac1{10}$, dolayısıyla $|b| h = 4 > 2$: işaretler noktadan noktaya değişir. (b) $h = \frac1{40}$, dolayısıyla $|b| h = 1 < 2$: değerler artar.
:::

## Bir ızgarada yineleme

@thm:emx-iteration teoreminin ispatı, yineleme terimlerini sıralamak için yalnızca $-\Delta + K$ için karşılaştırmayı kullandı. Demek ki aynı ispat bir ızgarada işler. $\underline W \le \bar W$, $L_h$'nin $-u''$ için şema olduğu $L_h W = f(W)$ için bir alt çözümün ve bir üst çözümün eşitsizliklerini sağlayan ızgara fonksiyonları olsun. O zaman $\underline W$'den başlayan yineleme terimleri artar, $\bar W$'den başlayanlar azalır ve ikisi de fark denkleminin çözümlerine yakınsar.

::: algorithm alg:emx-monotone (Monoton yineleme)
Girdi: $f$ fonksiyonu, en küçük ile en büyük değer arasında $f(s) + Ks$'nin artmasını sağlayan bir $K$ sayısı, bir alt çözüm ya da bir üst çözüm olan bir $u_0$ başlangıcı ve adım sayısı. Çıktı: $0$ sınır değerleriyle $-u_{k+1}'' + K u_{k+1} = f(u_k) + K u_k$'nin yineleme terimleri.
:::

```go file=examples/N11/maximum/maximum.go region=monotone
// Monotone returns the iterates of -u_xx + K u = f(u_old) + K u_old on the grid
// i/n in (0, 1) with the boundary values 0. It starts from u and does the
// given number of steps.
func Monotone(f func(s float64) float64, K float64, u []float64, steps int) [][]float64 {
    n := len(u) - 1
    zero := func(float64) float64 { return 0 }
    m := Scheme(n, zero, func(float64) float64 { return K }, true)
    out := [][]float64{u}
    for range steps {
        g := make([]float64, n)
        for i := 1; i < n; i++ {
            g[i] = f(u[i]) + K*u[i]
        }
        u = m.Solve(g, 0, 0)
        out = append(out, u)
    }
    return out
}
```

::: example ex:emx-grid (200 aralıkta balıklar)
$-u'' = 20 u (1 - u)$, $K = 20$ ve $h = \frac{1}{200}$ için program ortada şu değerleri verir.

| $k$ | 0 | 1 | 2 | 4 | 8 |
| --- | --- | --- | --- | --- | --- |
| $0.1 \sin \pi x$'ten | 0.1000 | 0.1279 | 0.1618 | 0.2464 | 0.4369 |
| $1$'den | 1.0000 | 0.7886 | 0.7096 | 0.6367 | 0.5975 |

Limit her sütunun iki değeri arasındadır. Demek ki $k$ adımdan sonra fark denkleminin çözümünü içeren bir aralık biliriz. Yukarıdan gelirken her adım hatayı yaklaşık $0.67$ ile çarpar ve $10^{-6}$'lık bir hata $31$ adım gerektirir. Daha büyük bir $K$'ye izin vardır, ama her adımı küçültür: $K = 80$ ile bu sayı $107$'dir.
:::

$(0, 1)$ üzerinde $-u'' - \mu u$ için, $-u''$ şemasının en küçük özdeğeri, $\sin (\pi i h)$ özvektörüyle birlikte, $\frac{4}{h^2} \sin^2 \frac{\pi h}{2}$'dir. Şema pozitif verileri ancak ve ancak $\mu$ bu sayıdan küçükse pozitif ızgara fonksiyonlarına dönüştürür. $h = \frac{1}{200}$ için bu sayı $9.8694$'tür; @ex:emx-threshold örneğinde $\pi^2 = 9.8696$ idi.

::: check chk:emx-computing
1. $h = \frac14$ ile $(0, 1)$ üzerinde $-u''$ için şemayı üç satırlı ve beş sütunlu bir matris olarak yazın. @prop:emx-discrete önermesinin varsayımlarını kontrol edin.
2. $b = 100$ olsun. Merkezi şemanın doğru işaretler için kaç aralığa ihtiyacı vardır? O zaman çözüm katmanın yakınında doğru mudur?
3. Düzlemde beş noktalı şemanın değeri köşegende $\frac{4}{h^2}$, her komşu için $-\frac{1}{h^2}$'dir. Bir kare için $J$'den hangi noktalar çıkarılabilir?
:::
