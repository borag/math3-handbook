---
title: Yansımaların bilgisayarla hesabı
source: content/G2-classical-geometry/12-erlangen/07-erl-compute.md
source_hash: "194feef7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

examples/G2/erlangen paketi bu bölümün ispatlarını programlara dönüştürür. Bölüm 10'daki hyper paketinin vektörlerini ve matrislerini kullanır. Bir köşegen form bir sayı listesi, bir yansıma bir matris, üç düzlemin her birinin bir izometrisi de bir $3 \times 3$ matristir.

## Köşegen bir formun yansımaları

Bir $B = \operatorname{diag}(d_1, \ldots, d_n)$ köşegen formu için @alg:erl-form-reflection algoritmasının Adım 3'teki matrisinin elemanları $\delta_{ij} - 2 v_i d_j v_j / q$'dur. Decompose fonksiyonu @sec:erl-beyond kısmındaki daha kısa ispatı izler: $i = n, \ldots, 1$ için $e_i$'nin görüntüsünü yansıtarak $e_i$'ye geri götürür. İmzası $(n, 0)$ ya da $(n - 1, 1)$ olan, negatif elemanı en sonda olan bir form gerektirir; böylece yansıma için kullandığı her $v$ vektörü anizotrop olur.

```go file=examples/G2/erlangen/erlangen.go region=form
// A Form is the diagonal form B(x, y) = d1 x1 y1 + ... + dn xn yn.
type Form []float64

// Apply returns B(x, y).
func (b Form) Apply(x, y []float64) float64 {
    s := 0.0
    for i, d := range b {
        s += d * x[i] * y[i]
    }
    return s
}

// Reflection returns the matrix of r_v(x) = x - 2 B(x, v)/B(v, v) v, the
// reflection of B in a vector v with B(v, v) != 0.
func (b Form) Reflection(v []float64) [][]float64 {
    n, q := len(b), b.Apply(v, v)
    r := make([][]float64, n)
    for i := range n {
        r[i] = make([]float64, n)
        for j := range n {
            r[i][j] = -2 * v[i] * b[j] * v[j] / q
        }
        r[i][i]++
    }
    return r
}
```

```go file=examples/G2/erlangen/erlangen.go region=cartan
// Decompose returns vectors v1, ..., vk with k <= n and A = r_v1 ... r_vk,
// for A in O(B). At most one entry of B may be negative, and it must be the
// last. Step i makes the product fix e_i, for i = n, ..., 1.
func (b Form) Decompose(a [][]float64, tol float64) [][]float64 {
    n := len(b)
    var vs [][]float64
    for i := n - 1; i >= 0; i-- {
        v := make([]float64, n) // v = A e_i - e_i
        for k := range n {
            v[k] = a[k][i]
        }
        v[i]--
        if norm(v) <= tol {
            continue // A fixes e_i already
        }
        vs = append(vs, v)
        a = mul(b.Reflection(v), a) // r_v maps A e_i to e_i
    }
    return vs
}
```

$A$'nın $e_i$'yi sabit tuttuğunu denetleyen test, $v$'yi bir toleransla karşılaştırır. $B$ belirsiz olduğunda $\mathrm{O}(B)$ grubu kompakt değildir ve elemanları $1000$ dolayında olan bir grup elemanı yuvarlama yüzünden altı basamak kaybeder. Testler elemanları en çok $30$ olan grup elemanları kullanır.

## Üç düzlem için tek algoritma

::: algorithm alg:erl-three-reflections (Bir düzlemin izometrisini yansımalara ayırma)
1. $\{1, 0, -1\}$ içinde bir $\varepsilon$ ve $S^2$, $\mathrm{E}^2$ ya da $\mathbf{H}^2$'nin bir izometrisinin $A$ matrisi verilince $w = A e_3$'ü hesaplayın
2. $w \ne e_3$ ise $m = (w_1, w_2, \varepsilon (w_3 - 1))$ olsun; $w_3 > 0$ ise $m_3$'ün yerine $-(w_1^2 + w_2^2)/(1 + w_3)$ koyun; $m$'yi listeye ekleyin ve $A$'nın yerine $e_3$'ü sabit tutan $r_m A$'yı koyun
3. $A$'nın sol üst köşesindeki $2 \times 2$ boyutlu $Q$ bloğunu okuyun
4. $\det Q < 0$ ise, $2t$, $Q$'nun ilk sütununun açısı olmak üzere $(-\sin t, \cos t, 0)$ kovektörünü ekleyin
5. aksi hâlde $Q$ bir $t$ açısı kadar dönmedir; $t \ne 0$ ise $(-\sin(t/2), \cos(t/2), 0)$ ve $(0, 1, 0)$ kovektörlerini ekleyin
:::

Bu, Adım 2'de @sec:erl-three-reflections kısmındaki $(\ast)$ formülünü kullanan @thm:erl-three-reflections ispatıdır. $w$, $e_3$'e yakınken $w_3 - 1$ farkı basamak kaybeder, $(\ast)$ ise kaybetmez. $\varepsilon = 1$ ve $w = -e_3$ için $(\ast)$ formülü sıfıra böler ve Adım 2 $m = (0, 0, -2)$'yi korur. Üç düzlemin sabitleyeni aynı olduğundan Adım 3-5, @alg:hyb-decompose algoritmasının adımlarıdır.

```go file=examples/G2/erlangen/erlangen.go region=chart
// Reflect returns the matrix I - 2 (J m) m^T / (m^T J m), J = diag(1, 1, e).
// For e = 1 or e = -1 it is the reflection of the form diag(1, 1, e) in the
// vector J m. For e = 0 it is the reflection of the chart x3 = 1 in the line
// m1 u1 + m2 u2 + m3 = 0. In each case it fixes the plane m . x = 0.
func Reflect(e float64, m Vec) Mat {
    jm := Vec{m[0], m[1], e * m[2]}
    q := m[0]*jm[0] + m[1]*jm[1] + m[2]*jm[2]
    var r Mat
    for i := range 3 {
        for j := range 3 {
            r[i][j] = -2 * jm[i] * m[j] / q
        }
        r[i][i]++
    }
    return r
}

// Decompose returns at most three covectors m1, ..., mk with
// A = Reflect(e, m1) ... Reflect(e, mk). A is in O(3) for e = 1, in
// O+(2,1) for e = -1, and the matrix [[Q, t], [0, 1]] of the motion
// u -> Q u + t of the plane for e = 0.
func Decompose(e float64, a Mat, tol float64) []Vec {
    var ms []Vec
    w := a.Apply(hyper.Origin) // the image of the base point e3
    if math.Hypot(w[0], w[1]) > tol || w[2] < 0 {
        m := Vec{w[0], w[1], e * (w[2] - 1)} // J(w - e3)
        // For w3 > 0 the same value, without cancellation:
        if w[2] > 0 {
            m[2] = -(w[0]*w[0] + w[1]*w[1]) / (1 + w[2])
        }
        ms = append(ms, m)
        a = hyper.Mul(Reflect(e, m), a) // now a fixes e3
    }
    // a is diag(Q, 1) with Q in O(2): one or two lines through e3.
    q00, q01, q10 := a[0][0], a[0][1], a[1][0]
    if q00*a[1][1]-q01*q10 < 0 { // Q is the reflection in the line at angle t
        t := math.Atan2(q10, q00) / 2
        return append(ms, Vec{-math.Sin(t), math.Cos(t), 0})
    }
    if t := math.Atan2(q10, q00); math.Abs(t) > tol { // Q is a rotation by t
        ms = append(ms, Vec{-math.Sin(t / 2), math.Cos(t / 2), 0}, Vec{0, 1, 0})
    }
    return ms
}
```

## Klein uzaklığı

KleinDist, @def:erl-cayley-klein-distance tanımını izler. $p$ ve $q$'dan geçen doğru $p + s (q - p)$ biçimindedir, bu yüzden $P$ ve $Q$ için $s = 0, 1$'dir ve kirişin $A$, $B$ uçları ikinci dereceden bir denklemin $a < 0 < 1 < b$ kökleridir. Program, sadeleşmeden kaçınmak için mutlak değerce büyük olan kökü olağan formülle, ötekini köklerin $a b$ çarpımından hesaplar. @lem:pmap-cross-ratio-coordinates gereğince çapraz oran, parametre farklarının bir oranıdır.

```go file=examples/G2/erlangen/erlangen.go region=klein
// KleinDist returns the distance of the points p and q of the open unit
// disc in the Klein model: half of |log (A, B; P, Q)|, where A and B are the
// ends of the chord through p and q.
func KleinDist(p, q [2]float64) float64 {
    d := [2]float64{q[0] - p[0], q[1] - p[1]}
    dd := d[0]*d[0] + d[1]*d[1]
    if dd == 0 {
        return 0
    }
    // p + s d lies on the unit circle when dd s^2 + 2 pd s + pp - 1 = 0.
    pd, pp := p[0]*d[0]+p[1]*d[1], p[0]*p[0]+p[1]*p[1]
    root := math.Sqrt(pd*pd - dd*(pp-1))
    var a, b float64 // the roots, a < 0 < 1 < b, with a b = (pp - 1)/dd
    if pd >= 0 {
        a = (-pd - root) / dd
        b = (pp - 1) / (dd * a)
    } else {
        b = (-pd + root) / dd
        a = (pp - 1) / (dd * b)
    }
    // The cross ratio (A, B; P, Q) in the coordinate s, where P is 0, Q is 1.
    cr := (0 - a) * (1 - b) / ((0 - b) * (1 - a))
    return math.Abs(math.Log(cr)) / 2
}
```

Testler bölümün her iddiasını $10^{-9}$ duyarlılıkla kontrol eder. $\operatorname{diag}(1, 1, 1)$, $\operatorname{diag}(1, 1, -1)$ formları ve $4$ ve $5$ boyutlu üç form için her yansımanın $\mathrm{O}(B)$ içinde olduğunu, karesinin $I$ olduğunu, $v$'yi $-v$'ye götürdüğünü ve $v^{\perp}$'yi sabit tuttuğunu, @lem:erl-reflection-moves-vector lemmasının da geçerli olduğunu kontrol ederler. Her grubun en az $300$ rastgele elemanı için Decompose, yansımalarının çarpımı yine elemanı veren en çok $n$ vektör verir ve $-I$ tam $n$ vektör gerektirir. Her düzlemin $1000$ rastgele izometrisi için ikinci Decompose en çok üç kovektör verir ve antipodal dönüşüm üç kovektör gerektirir. KleinDist, noktaların yükseltmeleri üzerinde hyper paketinin uzaklığıyla uyuşur ve $d_K(0, \tfrac12) = \tfrac12 \log 3$ olur.

::: check chk:erl-compute
1. $\varepsilon = 0$ ve $(0, 2)$ ötelemesi için @alg:erl-three-reflections ne verir?
2. Bir Form'un Decompose fonksiyonu için formun negatif elemanı neden en sonda olmalıdır?
3. $p = (0, 0)$ ve $q = (\tfrac12, 0)$ için KleinDist'in hesapladığı $a$ ve $b$ köklerini bulun.
:::
