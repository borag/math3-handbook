---
title: "Hesaplama"
source: content/G12-lie-groups/03-closed-subgroups/09-gsub-computing.md
source_hash: "40fdaec2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bir yörüngenin boyutunu ve kutupsal ayrışımın iki çarpanını hesaplar.

## Bir yörüngenin boyutu

$G$, $\mathbb{R}^n$ üzerinde doğrusal olarak etki etsin ve $\mathfrak{g}$'nin bir tabanının elemanları $X_1, \dots, X_d$ $n \times n$ matrisleriyle etki etsin. @prop:gsub-orbit önermesinin 1. maddesi gereğince $v$'nin yörüngesinin boyutu, $X_1v, \dots, X_dv$'nin gerdiği uzayın boyutudur. Demek ki bu, bir matrisin rankıdır.

::: algorithm alg:gsub-orbit-dimension (Bir yörüngenin boyutu)
Girdi: $\mathfrak{g}$'nin bir tabanının etkisini veren $X_1, \dots, X_d$ rasyonel $n \times n$ matrisleri ve $v \in \mathbb{Q}^n$. Çıktı: $\dim Gv$.

1. $X_1v, \dots, X_dv$ vektörlerini hesaplayın.
2. Bunları bir $d \times n$ matrisin satırları olarak yazın ve $\mathbb{Q}$ üzerinde satır indirgemeyle bu matrisin rankını bulun.
3. Rankı döndürün.
:::

Bölüm 1'in paketinde satır indirgeme vardır. Rank, $n$'den sıfır uzayının boyutunun çıkarılmasıyla bulunur.

```go file=examples/G12/subgroups/orbit.go region=orbit
func OrbitDimension(xs []Matrix, v []*big.Rat) int {
    rows := liealgebra.New(len(xs), len(v))
    for i, x := range xs {
        for r := range v {
            for c := range v {
                p := new(big.Rat).Mul(x[r][c], v[c])
                rows[i][r].Add(rows[i][r], p)
            }
        }
    }
    return len(v) - len(liealgebra.NullSpace(rows, len(v)))
}
```

::: example ex:gsub-binary-cubics (İki değişkenli kübik formlar)
$SL(2, \mathbb{R})$, boyutu $4$ olan $ax^3 + bx^2y + cxy^2 + dy^3$ formlarının uzayı üzerinde, değişkenlerin doğrusal dönüşümleriyle etki eder. İşaret farkıyla Lie cebiri $y\partial_x$, $x\partial_y$ ve $x\partial_x - y\partial_y$ ile etki eder. $f = x^3$ için bu $3x^2y$, $0$ ve $3x^3$ verir, dolayısıyla yörüngenin boyutu $2$'dir. $x^2y$ için $2xy^2$, $x^3$ ve $x^2y$ elde ederiz ve boyut $3$'tür. $x^3 + y^3$ için de $3$'tür. $\dim SL(2, \mathbb{R}) = 3$ olduğundan hiçbir yörüngenin boyutu $4$ değildir.
:::

## Kutupsal çarpan

A2, tersinir bir $A$ matrisinin üniter çarpanını Newton yinelemesiyle hesaplar:
$$ X_0 = A , \qquad X_{k+1} = \tfrac12\big( X_k + (X_k^*)^{-1} \big) , $$ {#eq:gsub-newton}
ve neden yakınsadığını taslak olarak anlatır (@alg:spec-polar-newton). Burada kesin hatayı ve ne zaman durulacağına ilişkin bir test buluyoruz. $s_1, \dots, s_n > 0$, $A$'nın [[singular-value|tekil değerleri]] olsun. Bir $M$ matrisi için $\lVert M \rVert$ operatör normu olsun.

::: proposition prop:gsub-newton (Newton yinelemesinin hatası) {lean="none: the statement uses the polar decomposition of a matrix, which Mathlib does not have"}
$A$, $U$ üniter ve $P$ pozitif tanımlı olmak üzere $A = UP$ olan tersinir bir karmaşık $n \times n$ matris olsun. O zaman @eq:gsub-newton ile verilen bütün $X_k$'ler tersinirdir ve $X_k \to U$ olur. $\tau = \max_i |s_i - 1|/(s_i + 1) < 1$ olmak üzere
$$ \lVert X_k - U \rVert = \frac{2\tau^{2^k}}{1 - \tau^{2^k}} \quad (k \ge 1) , \qquad \lVert X_{k+1} - U \rVert \le \lVert X_{k+1} - X_k \rVert^2 \quad (k \ge 0) . $$ {#eq:gsub-newton-error}
:::

::: proof
$V$ üniter olmak üzere $P = V\operatorname{diag}(s_1, \dots, s_n)V^{-1}$ yazın. $s_i^{(k)} > 0$ olmak üzere $X_k = UV\operatorname{diag}(s_i^{(k)})V^{-1}$ ise $(X_k^*)^{-1} = UV\operatorname{diag}(1/s_i^{(k)})V^{-1}$'dir. Demek ki $X_{k+1}$ de aynı biçimdedir ve
$$ s_i^{(k+1)} = \frac12\Big( s_i^{(k)} + \frac{1}{s_i^{(k)}} \Big) > 0 . $$
Dolayısıyla bütün $X_k$'ler tersinirdir. $t_i^{(k)} = (s_i^{(k)} - 1)/(s_i^{(k)} + 1)$ alın. O zaman $|t_i^{(k)}| < 1$'dir ve $s_i^{(k+1)}$ için formül $t_i^{(k+1)} = (t_i^{(k)})^2$ verir. Demek ki $t_i^{(k)} = (t_i^{(0)})^{2^k} \to 0$ olur. $U$ ve $V$ üniter olduğundan $\lVert X_k - U \rVert = \max_i |s_i^{(k)} - 1|$'dir ve $s - 1 = 2t/(1 - t)$'dir. $k \ge 1$ için bütün $t_i^{(k)}$'ler en az $0$'dır. $2t/(1 - t)$ fonksiyonu $[0, 1)$ üzerinde artandır ve bu, birinci formülü verir.

İkincisi için $s > 0$, $s_i^{(k)}$'lerden biri olsun ve $s' = \frac12(s + 1/s)$ olsun. O zaman $s' - 1 = (s - 1)^2/(2s)$ ve $s - s' = (s - 1)(s + 1)/(2s)$'dir. Demek ki
$$ s' - 1 = (s - s')^2 \, \frac{2s}{(s + 1)^2} \le \tfrac12(s - s')^2 , $$
çünkü $4s \le (s + 1)^2$'dir. $i$ üzerinden maksimum alın.
:::

$\tau^{2^k}$ küçük olduğunda, doğru basamakların sayısı her adımda iki katına çıkar. Bir adım matrisi $10^{-8}$ kadar değiştirirse, kesin aritmetikte yeni hata $10^{-16}$'dan küçüktür. $A$ tersinir değilse $X_1$ yoktur. Program bir $0$ pivotuyla karşılaşırsa hata döndürür, ama yuvarlama tekil bir matrisi gizleyebilir.

::: algorithm alg:gsub-polar (Bir grupta kutupsal ayrışım)
Girdi: @thm:gsub-polar teoremindeki gibi bir $G$ grubunun bir $A$ elemanı ve bir $\delta > 0$ toleransı. Çıktı: $A = ke^X$ olmak üzere $k \in K$ ve $P = e^X$ için yaklaşık değerler.

1. $Y = A$ alın.
2. $Y' = \frac12(Y + (Y^*)^{-1})$'i hesaplayın ve $c$, $Y' - Y$'nin Frobenius normu olsun. $Y = Y'$ alın.
3. $c > \delta$ ise 2. adımı yineleyin.
4. $k = Y$ ve $P = k^*A$'yı döndürün.
:::

Frobenius normu en az operatör normu kadardır, dolayısıyla test güvenli taraftadır. $X$ matrisi $P$'nin logaritmasıdır ve $P$'nin özdeğerlerinden bulunur. @thm:gsub-polar gereğince $k$ limiti $K$ içindedir. $X_1, X_2, \dots$ yinelemeleri $G$ içinde olmayabilir.

```go file=examples/G12/subgroups/polar.go region=polar
func Polar(a Mat, tol float64) (Mat, int, error) {
    x := a
    for k := 1; k <= 100; k++ {
        y, err := step(x)
        if err != nil {
            return nil, k, err
        }
        if y.Dist(x) <= tol {
            return y, k, nil
        }
        x = y
    }
    return nil, 100, ErrSlow
}

func step(x Mat) (Mat, error) {
    inv, err := x.Inverse()
    if err != nil {
        return nil, err
    }
    y := inv.Star()
    for i := range y {
        for j := range y {
            y[i][j] = (x[i][j] + y[i][j]) / 2
        }
    }
    return y, nil
}
```

::: example ex:gsub-polar-shear (Beş adım)
$A = \begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix}$ olsun. $\begin{pmatrix} 3 & 1 \\ -1 & 3 \end{pmatrix}/\sqrt{10}$ matrisi bir $k$ dönmesidir ve $P = k^{\mathsf{T}}A = \begin{pmatrix} 6 & 2 \\ 2 & 4 \end{pmatrix}/\sqrt{10}$ pozitif tanımlıdır. Demek ki bunlar iki çarpandır ve
$$ k \approx \begin{pmatrix} 0.9487 & 0.3162 \\ -0.3162 & 0.9487 \end{pmatrix} . $$
Tekil değerler $(\sqrt{10} \pm \sqrt 2)/2$'dir, yani $2.2882$ ve $0.8740$'tır. Demek ki $\tau = 0.39177$'dir ve @eq:gsub-newton-error şu hataları verir:

| $k$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- |
| $\lVert X_k - U \rVert$ | $0.3626$ | $0.0483$ | $1.11 \cdot 10^{-3}$ | $6.16 \cdot 10^{-7}$ | $1.90 \cdot 10^{-13}$ |

Beş adım çarpanı $10^{-12}$'den küçük bir hatayla verir.
:::

Testler, programı, büyüklükleri $1$ ile $6$ arasında ve $s_{\max} \le 100 \, s_{\min}$ olan 1000 rastgele gerçek ve karmaşık matris için tekil değer ayrışımıyla karşılaştırır. İki üniter çarpan $10^{-12}$ duyarlıkla uyuşur.

::: check chk:gsub-computing
1. $\mathbb{R}^3$ üzerinde etki eden $G = SO(3)$ ve $v \ne 0$ için $\dim Gv$'yi $X_iv$ vektörlerinden bulun.
2. $A$ üniter ise yineleme ne yapar?
3. $a > 0$ olmak üzere $A = aI$ olsun. $X_1$'i bulun ve @eq:gsub-newton-error içindeki birinci formülü $k = 1$ için kontrol edin.
:::
