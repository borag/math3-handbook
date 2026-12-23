---
title: "Eşlenik noktaları hesaplamak"
source: content/G8-riemannian-geometry/05-jacobi-fields/09-jac-computing.md
source_hash: "bc5847a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hesaplanmış bir jeodezik boyunca Jacobi denklemi

Bir haritada jeodeziklerin denklemi, $E_1, \dots, E_{n-1}$ paralel alanları ve @eq:jac-matrix içindeki $A$ matrisi, birinci mertebeden tek bir sistem oluşturur. Bunu, @alg:rgeo-flow içindeki gibi, $4$\. mertebeden adımlarla çözeriz.

::: algorithm alg:jac-integrate (Paralel bir çatıda Jacobi alanları)
Girdi: bir $g$ metriği, bir $x$ noktası, bir $v$ birim vektörü, bir $t$ zamanı ve adımların $N$ sayısı.

1. $x$'te, $v^\perp$'in ortonormal bir tabanını oluşturan $E_1, \dots, E_{n-1}$ vektörlerini seçin. $A = 0$ ve $B = 1$ koyun.
2. O andaki noktada $R$ tensörünü @alg:rcur-riemann ile ve simetrik $r_{ab} = R(E_b, v, v, E_a)$ matrisini hesaplayın.
3. Runge-Kutta kuralını şu sisteme uygulayın:
$$ \dot{x}^k = v^k , \quad \dot{v}^k = -\Gamma^k_{ij} v^i v^j , \quad \dot{E}_a^k = -\Gamma^k_{ij} v^i E_a^j , \quad \dot{A} = B , \quad \dot{B} = -rA . $$ {#eq:jac-program}
4. $t$ zamanındaki $x, v, E_a, A, B$'yi döndürün.
:::

```go file=examples/G8/jacobi/jacobi.go region=integrate

// State is a geodesic at one time: the point X, the velocity V, parallel fields E[a] that form an orthonormal basis
// of the complement of V, and n - 1 fields J_c = sum_a A[a][c] E[a] with the derivatives sum_a B[a][c] E[a].
type State struct {
    X, V    []float64
    E, A, B [][]float64
}

// rate returns the time derivative of s: x' = v, the equations of a parallel field for v and the E[a], A' = B, and
// B' = -R_v A with the matrix R_v = (<R(E_a, v)v, E_b>).
func rate(g Metric, s State) State {
    _, inv, R := curvature.Riemann(g, s.X)
    G := christoffel(g, s.X, inv)
    d := State{X: s.V, V: turn(G, s.V, s.V), A: s.B, B: zero(len(s.A), len(s.A[0]))}
    for a := range s.E {
        d.E = append(d.E, turn(G, s.V, s.E[a]))
        for b := range s.E {
            r := value(R, s.E[a], s.V, s.V, s.E[b])
            for c := range s.B[a] {
                d.B[a][c] -= r * s.A[b][c]
            }
        }
    }
    return d
}

// Integrate follows the state s for the time t, by n steps of order 4.
func Integrate(g Metric, s State, t float64, n int) State {
    h := t / float64(n)
    for range n {
        k1 := rate(g, s)
        k2 := rate(g, s.plus(h/2, k1))
        k3 := rate(g, s.plus(h/2, k2))
        k4 := rate(g, s.plus(h, k3))
        s = s.plus(h/6, k1).plus(h/3, k2).plus(h/3, k3).plus(h/6, k4)
    }
    return s
}
```

$B$ matrisi $A'$'dür. @eq:jac-lagrange içindeki $B^{\mathsf{T}} A = A^{\mathsf{T}} B$ özdeşliği bir sonucun kontrolüdür, çünkü program onu kullanmaz.

::: algorithm alg:jac-conjugate (İlk eşlenik nokta)
Girdi: önceki gibi $g$, $x$, $v$, bir $b$ zamanı ve adımların bir $N$ sayısı.

1. $h = b/N$ olsun ve $A(h)$'yi hesaplayın. $h$ küçükse orada $\det A > 0$'dır.
2. $i = 1, 2, \dots$ için, $\det A$ işaret değiştirene kadar, $ih$'den $(i+1)h$'ye tek bir adım atın.
3. Bu adımın içinde ikiye bölme yapın. Her $m \in [0, h]$ deneme zamanı için $ih$'deki durumdan $m$ uzunluğunda tek bir adım atın. Aralık $10^{-12}$'den kısa olduğunda durun.
4. Zamanı döndürün. $b$'ye kadar işaret değişimi yoksa bunu bildirin.
:::

```go file=examples/G8/jacobi/jacobi.go region=conjugate

// Conjugate looks for the first t in (0, end] at which det A changes its sign, along the geodesic with the point x
// and the unit velocity v. It takes n steps, and halves the step with the change until its length is below 1e-12.
func Conjugate(g Metric, x, v []float64, end float64, n int) (float64, bool) {
    h := end / float64(n)
    s := Integrate(g, Start(g, x, v), h, 4)
    for i := 1; i < n; i++ {
        next := Integrate(g, s, h, 1)
        if det(next.A)*det(s.A) <= 0 {
            a, b := 0.0, h
            for b-a > 1e-12 {
                m := (a + b) / 2
                if det(Integrate(g, s, m, 1).A)*det(s.A) > 0 {
                    a = m
                } else {
                    b = m
                }
            }
            return float64(i)*h + b, true
        }
        s = next
    }
    return 0, false
}
```

::: pitfall pit:jac-even (Çift katlılık)
@eq:jac-order gereğince determinant $t_0$'da yalnızca katlılık tek sayı ise işaret değiştirir. $S^3$ üzerinde $\det A = \sin^2 t$'dir. Program $|\det A(\pi)| < 10^{-18}$ bulduğu hâlde, algoritma $\pi$'deki eşlenik noktayı geçer ve hiçbir şey bildirmez. Demek ki “işaret değişimi yok”, eşlenik nokta olmadığının bir ispatı değildir. $2$ boyutta katlılık her zaman $1$'dir ve adımlar kısaysa test güvenlidir.
:::

## Testler

Sabit eğrilikte $A$ matrisi, $2$ ve $3$ boyutta, $t = 2$'ye kadar $6 \cdot 10^{-10}$'dan küçük bir hatayla $\mathrm{sn}_k(t) \cdot 1$ ile uyuşur. $c = 2$ olan @ex:jac-spheroid içindeki sferoit için ekvator üzerindeki ilk eşlenik nokta $6.28318531$'de bulunur; bu $2\pi$'dir. $\mathbb{C}P^2$'de determinant, en çok $4 \cdot 10^{-9}$ hatayla $\sin^3 t \cos t$ (@eq:jac-cpn) ile uyuşur ve ilk eşlenik nokta $1.570796$'dadır. @lem:jac-wronskian içindeki sabitler, bir sferoit üzerinde, bir Berger küresi üzerinde ve $\mathbb{C}P^2$ üzerinde, $t = 2$'ye kadar $10^{-9}$'dan az değişir.

## Bir elipsoidin bir noktasının eşlenik noktalar kümesi

$\varphi, \theta$ koordinatları kutuplarda işe yaramaz. Dolayısıyla $\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1$ elipsoidi için program $\gamma = (x, y, z)$ jeodeziğini $\mathbb{R}^3$'te izler. İvme, $m = (\frac{x}{a^2}, \frac{y}{b^2}, \frac{z}{c^2})$'nin, eğriyi yüzey üzerinde tutan katıdır:
$$ \gamma'' = -\frac{\frac{x'^2}{a^2} + \frac{y'^2}{b^2} + \frac{z'^2}{c^2}}{|m|^2} \, m , \qquad K = \frac{1}{a^2 b^2 c^2 |m|^4} , \qquad f'' + Kf = 0 . $$ {#eq:jac-ellipsoid}
Elipsoit kompakttır, dolayısıyla her jeodezik bütün zamanlar için tanımlıdır (@thm:rgeo-geodesic-flow). $K$'nin pozitif bir minimumu olduğundan $f$'nin jeodezik üzerinde bir sıfırı vardır (bkz. @exr:jac-hundred). $\alpha$ yönündeki $\rho(\alpha)$ ilk sıfırı, eşlenik noktalar kümesinin $c(\alpha)$ noktasını verir. @eq:jac-envelope gereğince sivri noktalar $\rho'$'nün işaret değişimleridir.

```go file=examples/G8/jacobi/ellipsoid.go region=locus

// Lengths returns the lengths to the first conjugate points of x in n directions with equal angles between them.
func (e Ellipsoid) Lengths(x [3]float64, n int, h float64) []float64 {
    var rho []float64
    for i := range n {
        t, _ := e.First(x, e.Direction(x, 2*math.Pi*float64(i)/float64(n)), h)
        rho = append(rho, t)
    }
    return rho
}

// Cusps counts the cusps of the conjugate locus: the changes of sign of the differences of the lengths.
func Cusps(rho []float64) int {
    n, last, count := len(rho), 0.0, 0
    for i := range 2 * n { // the first round only finds the last difference that is not 0
        if d := rho[(i+1)%n] - rho[i%n]; d != 0 {
            if i >= n && d*last < 0 {
                count++
            }
            last = d
        }
    }
    return count
}
```

$1, 1.2, 1.5$ yarı eksenleri ve $(0.7821, 0.5127, 0.6804)$ noktası için uzunluklar $2.92683$'ten $4.69344$'e kadar gider ve program dört sivri nokta sayar (@fig:jac-conjugate). $2, 1.5, 1$ ve $1, 1.1, 3$ yarı eksenleri için de, göbek noktası olmayan noktalarda, dört bulur. $(0.59330, 0, 1.20748)$ göbek noktası için bütün uzunluklar yuvarlama dışında $3.96635990$ ile uyuşur ve hesaplanmış bütün jeodezikler, en çok $10^{-9}$ hatayla, karşıt noktada buluşur. Orada eşlenik noktalar kümesi, bir küre üzerindeki gibi, tek bir noktadır.

::: check chk:jac-computing
1. @alg:jac-conjugate hangi $n$ için $S^n$ üzerindeki ilk eşlenik noktayı bulur?
2. $\mathbb{C}P^n$'deki ilk eşlenik noktanın katlılığı $1$'dir. $\det A$, $\pi$'de de işaret değiştirir mi?
3. Bir hiperyüzeyin odak noktalarını bulmak için algoritmayı nasıl değiştirirdiniz?
:::
