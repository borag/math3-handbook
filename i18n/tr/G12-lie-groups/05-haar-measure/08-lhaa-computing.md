---
title: "Hesaplama"
source: content/G12-lie-groups/05-haar-measure/08-lhaa-computing.md
source_hash: "9967e9cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Rastgele bir dönme

::: algorithm alg:lhaa-random-rotation (Rastgele dönme)
Çıktı: $SO(3)$'ün, dağılımı $\mu_{SO(3)}$ olan rastgele bir elemanı.

1. Dört bağımsız standart normal sayı $x = (x_0, x_1, x_2, x_3)$ alın. $x = 0$ ise bu adımı yineleyin.
2. $q = x/|x|$ koyun; bu bir birim kuaterniyondur.
3. $\rho(q)$'nun, yani $v \mapsto qv\bar q$ dönüşümünün matrisini döndürün.
:::

$q$ noktası $S^3$ üzerinde düzgün dağılır (@ex:lhaa-moments). Demek ki dağılımı $\mu_{SU(2)}$'dir ve $\rho$, $SO(3)$ üzerine bir homomorfizma olduğundan $\rho(q)$'nun dağılımı değişmezdir. Teklik gereğince bu $\mu_{SO(3)}$'tür.

```go file=examples/G12/haar/rotation.go region=rotation
func RandomRotation(r *rand.Rand) Rotation {
    a, b, c, d := r.NormFloat64(), r.NormFloat64(), r.NormFloat64(), r.NormFloat64()
    n := a*a + b*b + c*c + d*d
    if n == 0 {
        return RandomRotation(r)
    }
    s := 2 / n // the matrix of v -> qv/q for q = a + bi + cj + dk
    return Rotation{
        {1 - s*(c*c+d*d), s * (b*c - a*d), s * (b*d + a*c)},
        {s * (b*c + a*d), 1 - s*(b*b+d*d), s * (c*d - a*b)},
        {s * (b*d - a*c), s * (c*d + a*b), 1 - s*(b*b+c*c)},
    }
}
```

## Bir alt grup zinciri

$O(n)$ için matrisi, her boyut için tek bir rastgele vektörle, küçükten büyüğe doğru kurabiliriz. $H \cong O(n - 1)$, $O(n)$'deki $\begin{pmatrix} 1 & 0 \\ 0 & h \end{pmatrix}$ matrislerinin grubu olsun. $v \in S^{n-1}$ için $A(v)$, $w = \mathbf{e}_1 - v$ olmak üzere $I - \frac{2}{|w|^2} \, ww^{\mathsf{T}}$ [[householder-reflection|yansıması]] olsun. Bu, $\mathbf{e}_1$ ile $v$'nin yerlerini değiştirir. $A(\mathbf{e}_1) = I$ olsun.

::: algorithm alg:lhaa-subgroup (Rastgele ortogonal matris)
Girdi: $n \ge 1$. Çıktı: $O(n)$'nin, dağılımı $\mu_{O(n)}$ olan rastgele bir elemanı.

1. $Q$, $1 \times 1$ boyutlu $(\varepsilon)$ matrisi olsun; burada $\varepsilon$, $1$ ya da $-1$'dir ve her birinin olasılığı $\frac12$'dir.
2. $k = 2, \dots, n$ için elemanları bağımsız standart normal olan bir $x \in \mathbb{R}^k$ alın. $x = 0$ ise yeni bir $x$ alın. $v = x/|x|$ olsun ve $Q$ yerine $A(v)\begin{pmatrix} 1 & 0 \\ 0 & Q \end{pmatrix}$ koyun.
3. $Q$'yu döndürün.
:::

*Neden işe yarar.* $n = 1$ için işaretin dağılımı $\mu_{O(1)}$'dir. $n \ge 2$ olsun ve tümevarımla, $Q$'nun dağılımı $\mu_H$ olsun ve $Q$, düzgün dağılmış $v$ noktasından bağımsız olsun. $A(v)\mathbf{e}_1 = v$ olduğundan, $v$ noktasının $O(n)/H = S^{n-1}$'deki yan kümesi $A(v)H$'dir. $A$ dönüşümü $\mathbf{e}_1$ dışında süreklidir. Demek ki @eq:lhaa-weil gereğince, $O(n)$ üzerindeki her $f \ge 0$ Borel fonksiyonu için $f(A(v)Q)$'nun ortalaması $\int_{S^{n-1}}\int_H f(A(v)h) \, d\mu_H(h) \, d\lambda(v) = \int_{O(n)} f \, d\mu_{O(n)}$'dir. Burada $\lambda$, $\sigma$'nın toplam kütlesine bölünmüşüdür.

Rastgele işaret gereklidir. $1$ olasılıkla her $A(v)$ bir yansımadır, dolayısıyla sonucun determinantı $\varepsilon(-1)^{n-1}$'dir. $\varepsilon = 1$ ile $O(n)$'nin yalnızca bir bileşenini elde ederdik. Rastgele bir işaret yerine $\varepsilon = (-1)^{n-1}$ ile, $Q$'nun $\det Q = 1$ koşulu altındaki dağılımını elde ederiz. Bu, $SO(n)$ altında değişmezdir, dolayısıyla $\mu_{SO(n)}$'dir.

```go file=examples/G12/haar/orthogonal.go region=orthogonal
func RandomOrthogonal(r *rand.Rand, n int) [][]float64 {
    q := identity(n)
    if r.Intn(2) == 0 {
        q[n-1][n-1] = -1
    }
    for s := n - 2; s >= 0; s-- { // the size is k = n - s
        w, l := make([]float64, n), 0.0
        for l == 0 { // a zero vector has no direction
            for i := s; i < n; i++ {
                w[i] = r.NormFloat64()
            }
            l = norm(w)
        }
        for i := range w {
            w[i] = -w[i] / l
        }
        w[s]++ // now w = e - v
        reflect(q, w, s)
    }
    return q
}
```

::: example ex:lhaa-tests (Üç test)
Rastgele sayılarla yapılan bir test şansa pay bırakmalıdır. Bağımsız $N$ sonucun ortalamasının standart hatası, $s^2$ bir sonucun varyansı olmak üzere $s/\sqrt N$'dir. Paketin testleri sabit tohumlar kullanır. 100 000 rastgele dönme için açının ortalaması, $0.12^\circ$ standart hatayla, $126.57^\circ$ çıktı. Kesin ortalama $126.48^\circ$'dir. @eq:lhaa-moments momentleri için her $n$'de 20 000 matris alırız:

| $n$ | $g_{11}^2$'nin ortalaması | kesin | $g_{11}^4$'ün ortalaması | kesin |
| --- | --- | --- | --- | --- |
| $3$ | $0.3356$ | $0.3333$ | $0.2020$ | $0.2000$ |
| $4$ | $0.2493$ | $0.2500$ | $0.1240$ | $0.1250$ |
| $5$ | $0.2010$ | $0.2000$ | $0.0858$ | $0.0857$ |

Altısının da kesin sayılardan farkı $2$ standart hatadan azdır. $Q^{\mathsf{T}}Q - I$'nın elemanları mutlak değerce en çok $10^{-12}$'dir ve determinantların yaklaşık yarısı $1$'dir.
:::

::: check chk:lhaa-computing
1. $\varepsilon = 1$ ile @alg:lhaa-subgroup hangi $n$'ler için $1$ olasılıkla determinantı $1$ olan bir matris verir?
2. @alg:lhaa-subgroup kaç normal sayı kullanır, @prop:lhaa-qr kaç normal sayı kullanır?
3. @alg:lhaa-random-rotation algoritmasının 1. adımını değiştirin: $x$'i $[-1, 1]^4$ küpünde düzgün dağılımla seçin. Doğru dağılımı elde etmek için hangi noktaları reddedebiliriz?
:::
