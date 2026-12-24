---
title: Hesaplama
source: content/N20-geometric-measure-theory/02-lipschitz-functions/09-lipf-computing.md
source_hash: "e0f3811c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu sayıda veri noktası için McShane'in formülü zaten bir programdır. Kirszbraun teoremi her yeni nokta için yuvarlar üzerine küçük bir problem verir.

## İki genişleme

::: algorithm alg:lipf-mcshane (En büyük ve en küçük genişleme)
Girdi: $a_1, \dots, a_k$ noktaları, $f_1, \dots, f_k$ gerçek değerleri, en az verinin sabiti kadar büyük bir $L$ sayısı ve bir $x$ noktası. Çıktı: $F^+(x)$ ve $F^-(x)$.

1. $p = \infty$ ve $q = -\infty$ ile başlayın.
2. $i = 1, \dots, k$ için $p$ yerine $p$ ile $f_i + L|x - a_i|$ sayılarının küçük olanını, $q$ yerine de $q$ ile $f_i - L|x - a_i|$ sayılarının büyük olanını koyun.
3. $p$ ve $q$ sayılarını döndürün.
:::

```go file=examples/N20/lipschitz/lipschitz.go region=mcshane
// Constant is the smallest Lipschitz constant of the values f at the points a.
func Constant(a [][]float64, f []float64) float64 {
    c := 0.0
    for i := range a {
        for j := range i {
            c = math.Max(c, math.Abs(f[i]-f[j])/Dist(a[i], a[j]))
        }
    }
    return c
}

// Extend returns the values at x of the largest and of the smallest extension
// with the constant l.
func Extend(a [][]float64, f []float64, l float64, x []float64) (hi, lo float64) {
    hi, lo = math.Inf(1), math.Inf(-1)
    for i := range a {
        d := l * Dist(x, a[i])
        hi = math.Min(hi, f[i]+d)
        lo = math.Max(lo, f[i]-d)
    }
    return hi, lo
}
```

Veri, sabiti $L$ olan bir $F$ fonksiyonundan geliyorsa $F(x)$ bu iki sayının arasındadır. $\frac12 (F^+(x) + F^-(x))$ ortalamasının hatası en çok $\frac12 (F^+(x) - F^-(x))$ olur. Başka hiçbir değerin daha iyi bir sınırı yoktur, çünkü $F$ iki genişlemenin her birine eşit olabilir. @ex:lipf-three-points içindeki veri ve $x = 2$ için program $1$ ve $0$ döndürür, bu yüzden en iyi tahmin $\frac12$'dir.

Verinin sabiti, $F$'nin sabiti için yalnızca bir alt sınırdır. Fazla küçük bir $L$ sayısı kullanırsanız $F$, genişlemelerin arasındaki bölgeden çıkabilir.

## Kirszbraun teoreminin bir adımı

Veri, sabiti $L$ olan $x_i \mapsto y_i$ olsun ve $x$ yeni bir nokta olsun. @lem:lipf-balls için verilen ispat, bir maksimumun en küçük değeri aldığı $y$ noktasını arar.

::: algorithm alg:lipf-ball-step (Yeni bir noktadaki değer)
Girdi: düzlemin $y_1, \dots, y_k$ noktaları ve $r_i = L|x - x_i| > 0$ yarıçapları. Çıktı: $M(p) = \max_i \frac{|p - y_i|}{r_i}$ fonksiyonunun en küçük değeri $\lambda$'yı aldığı $p$ noktası.

1. Sabit tutulan $s$ için $m(s)$, $M(s, t)$'nin $t$ üzerinden minimumu olsun. Onu, her turda bir aralığın üçte birini keserek bulun.
2. $m$'nin $s$ üzerinden minimumunu aynı yolla bulun.
:::

Yöntem doğrudur, çünkü $M$ dışbükey fonksiyonların bir maksimumudur, dolayısıyla $M$ ve $m$ dışbükeydir. Dışbükey bir $g$ fonksiyonu ve $c < d$ için $g(c) \le g(d)$ ise $g$'nin $d$'nin solunda bir minimumu vardır.

```go file=examples/N20/lipschitz/lipschitz.go region=ball
// BallStep finds the point p of the plane with the smallest value lambda of
// the largest quotient |p - y[i]| / r[i], for radii r[i] > 0.
func BallStep(y [][]float64, r []float64) (p []float64, lambda float64) {
    size := 0.0
    for i := range y {
        size = math.Max(size, math.Hypot(y[i][0], y[i][1]))
    }
    value := func(p []float64) float64 {
        m := 0.0
        for i := range y {
            m = math.Max(m, Dist(p, y[i])/r[i])
        }
        return m
    }
    best := func(s float64) float64 {
        return shrink(-size, size, func(t float64) float64 { return value([]float64{s, t}) })
    }
    s := shrink(-size, size, func(s float64) float64 { return value([]float64{s, best(s)}) })
    p = []float64{s, best(s)}
    return p, value(p)
}

// shrink finds a minimum of a convex function g on [a, b]. Each round cuts off
// a third of the interval.
func shrink(a, b float64, g func(float64) float64) float64 {
    for range 90 {
        c, d := a+(b-a)/3, b-(b-a)/3
        if g(c) <= g(d) {
            b = d
        } else {
            a = c
        }
    }
    return (a + b) / 2
}
```

@lem:lipf-balls gereğince sonuç $\lambda \le 1$ koşulunu sağlar. @ex:lipf-triangle için program, yuvarlama hataları farkıyla, $p = (0.75, \, 0.4)$ ve $\lambda = 0.85$ döndürür. Birçok noktayı birbiri ardına ekleyebilirsiniz. Sabit, adımların hataları farkıyla aynı kalır.

@ex:lipf-bowl içinde $\frac{|v|^2 + (p \cdot v)^2}{|v|^2 + (c \cdot v)^2}$ oranının $v \ne 0$ üzerinden uç değerleri, ikinci dereceden bir denklemin, $\det \big( I + p p^{\mathsf T} - s \, (I + c c^{\mathsf T}) \big) = 0$ denkleminin iki köküdür. Program bunları her hücrede, köşeleri içeren bir $p$ noktaları ızgarası için hesaplar. Bu yeterlidir. Sabit tutulan bir $v$ için $(p \cdot v)^2$ en büyük değerini bir köşede alır. En küçük değer bir köşededir ya da $0$'dır ve $p \cdot v = 0$ ise çarpan en çok $\sqrt{1 + |p - c|^2} \le 1.061$ olur.

::: check chk:lipf-computing
1. Tek bir veri noktası için $F^+$ ve $F^-$ nedir?
2. Verinin sabiti $2$ ve siz @alg:lipf-mcshane algoritmasını $L = 1$ ile çalıştırıyorsunuz. Veri noktalarında ne ters gider?
3. @alg:lipf-ball-step algoritması $\lambda > 1$ döndürürse veri hakkında ne öğrenirsiniz?
:::
