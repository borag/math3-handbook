---
title: Bilgisayarla hiperbolik geometri
source: content/G2-classical-geometry/10-hyperboloid/07-hyb-compute.md
source_hash: "fabf8e73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hiperboloit modelinde bir nokta üç sayıdan oluşan bir vektördür, bir doğru birim normaliyle verilir ve bir izometri $3 \times 3$ bir matristir. examples/G2/hyper paketi bunlarla kayan noktalı sayılarla hesap yapar; Bölüm 11 ve 12 bu paketi yeniden kullanır.

## Tam doğrulukla uzaklık

$d = \operatorname{arcosh}(-\langle x, y \rangle)$ formülü, birbirine yakın noktalar için basamakların yarısını kaybeder: $1$ yakınında $\operatorname{arcosh} t \approx \sqrt{2(t - 1)}$ olduğundan, $t$ içindeki $10^{-16}$ büyüklüğünde bir yuvarlama hatası $d$ içinde $10^{-8}$ büyüklüğünde bir hata verir. Program, @lem:hyb-swap ispatındaki özdeşliği kullanır:
$$\langle x - y, x - y \rangle = 2 (\cosh d - 1) = 4 \sinh^2 \frac{d}{2}, \qquad d = 2 \operatorname{arsinh} \frac{\sqrt{\langle x - y, x - y \rangle}}{2}.$$
$x - y$ farkı tam bağıl doğruluğunu korur, $d$ de öyle. Listede ayrıca @def:hyb-reflection içindeki yansıma ve @lem:hyb-swap içindeki normal de yer alır.

```go file=examples/G2/hyper/hyper.go region=reflection
// Form returns the Lorentz form <x, y> = x1 y1 + x2 y2 - x3 y3.
func Form(x, y Vec) float64 {
    return x[0]*y[0] + x[1]*y[1] - x[2]*y[2]
}

// Dist returns the distance of two points of the hyperboloid. It is
// arcosh(-<x, y>), computed as 2 arsinh(|x - y|/2) with |v|^2 = <v, v>,
// which keeps full accuracy when x and y are close.
func Dist(x, y Vec) float64 {
    d := Add(x, Scale(-1, y))
    return 2 * math.Asinh(math.Sqrt(math.Max(0, Form(d, d)))/2)
}

// Reflection returns the matrix of x -> x - 2 <x, n> n, the reflection in
// the line with the spacelike unit normal n.
func Reflection(n Vec) Mat {
    var r Mat
    jn := Vec{n[0], n[1], -n[2]} // <x, n> = jn . x
    for i := range 3 {
        for j := range 3 {
            r[i][j] = -2 * n[i] * jn[j]
        }
        r[i][i]++
    }
    return r
}

// Bisector returns the unit normal of the reflection that swaps the
// distinct points x and y: the vector x - y scaled to <n, n> = 1.
func Bisector(x, y Vec) Vec {
    d := Add(x, Scale(-1, y))
    return Scale(1/math.Sqrt(Form(d, d)), d)
}
```

## Üç yansıma

@thm:hyb-three-reflections teoreminin ispatı aşağıdaki adımlara dönüşür.

::: algorithm alg:hyb-decompose (Bir izometriyi yansımalara ayırmak)
1. $\mathrm{O}^+(2,1)$ içinde bir $A$ verilince $p = A e_3$ vektörünü hesaplayın
2. $p \ne e_3$ ise $n_1 = (p - e_3) / \sqrt{\langle p - e_3, p - e_3 \rangle}$ alın ve $A$ yerine $e_3$'ü sabit tutan $r_{n_1} A$ koyun
3. $A$'nın sol üst köşesindeki $2 \times 2$ boyutlu $Q$ bloğunu okuyun
4. $\det Q < 0$ ise $Q$, $t$ açısındaki doğruya göre yansımadır; burada $2t$, $Q$'nun ilk sütununun açısıdır; $(-\sin t, \cos t, 0)$ normalini ekleyin
5. değilse $Q$, bir $t$ açısı kadar dönmedir; $t \ne 0$ ise $(-\sin(t/2), \cos(t/2), 0)$ ve $(0, 1, 0)$ normallerini ekleyin
:::

Adım 5'teki normaller, $t / 2$ ve $0$ açılarındaki doğrulara aittir; bu doğrulara göre yansımaların bileşkesi $t$ kadar bir dönmedir (@prop:hyb-two-reflections).

```go file=examples/G2/hyper/hyper.go region=decompose
// Decompose returns at most three unit normals n1, ..., nk such that
// A = R(n1) ... R(nk), for A in O+(2,1) and R = Reflection.
func Decompose(a Mat, tol float64) []Vec {
    var ns []Vec
    p := a.Apply(Origin)
    if Dist(p, Origin) > tol {
        n := Bisector(p, Origin) // R(n) swaps p and the origin
        ns = append(ns, n)
        a = Mul(Reflection(n), a) // now a fixes the origin
    }
    // a acts on the plane x3 = 0 by the 2 by 2 block q.
    q00, q01, q10 := a[0][0], a[0][1], a[1][0]
    if q00*a[1][1]-q01*q10 < 0 { // one reflection
        t := math.Atan2(q10, q00) / 2 // the mirror is at the angle t
        return append(ns, Vec{-math.Sin(t), math.Cos(t), 0})
    }
    t := math.Atan2(q10, q00) // a rotation by t
    if math.Abs(t) > tol {
        ns = append(ns, Vec{-math.Sin(t / 2), math.Cos(t / 2), 0}, Vec{0, 1, 0})
    }
    return ns
}
```

## Sınıflandırmak ve çözmek

::: algorithm alg:hyb-classify (Bir izometrinin türü)
1. $\mathrm{O}^+(2,1)$ içinde bir $A$ ve bir $\varepsilon$ toleransı verilince $\det A$ ve $\operatorname{tr} A$ değerlerini hesaplayın
2. $\det A < 0$ ise $A$'nın yönü ters çevirdiğini bildirin
3. $\operatorname{tr} A < 3 - \varepsilon$ ise eliptik olduğunu bildirin; $\operatorname{tr} A > 3 + \varepsilon$ ise bir öteleme olduğunu bildirin
4. değilse, $A$ ile $I$ arasındaki fark $\varepsilon$ içindeyse birim dönüşüm olduğunu, değilse parabolik olduğunu bildirin
:::

Bu, @thm:hyb-classification teoremidir. Yuvarlama, parabolik bir matrisin izini $3$'ten uzaklaştırır, bu yüzden testin bir toleransa ihtiyacı vardır.

::: algorithm alg:hyb-solve (Kenarlarından bir üçgeni çözmek)
1. bir üçgenin $a$, $b$, $c$ kenarları verilince $\cos \alpha = (\cosh b \cosh c - \cosh a) / (\sinh b \sinh c)$ değerini hesaplayın
2. değeri $[-1, 1]$ aralığına sıkıştırın ve $\arccos$ alın
3. aynısını kenarların yerlerini değiştirerek $\beta$ ve $\gamma$ için yapın
:::

Solve fonksiyonu @thm:hyb-law-cosines teoremini izler. $1$, $1.5$ ve $2$ kenarları için $0.3295$, $0.6264$ ve $1.6237$ açılarını verir; eksiklik $0.5620$'dir.

Testler fonksiyonları $10^{-12}$ doğrulukla kontrol eder. Her yansımanın grupta olduğunu, determinantının $-1$ olduğunu ve kurulduğu iki noktanın yerlerini değiştirdiğini kontrol ederler. $1000$ rastgele izometri için Decompose fonksiyonunun yansımalarını çarparlar ve sonucu matrisle karşılaştırırlar. Rastgele üçgenler için köşeleri yerleştirirler, açıları ölçerler ve sonucu Solve, sinüs teoremi ve @thm:hyb-angle-sum ile karşılaştırırlar.

::: check chk:hyb-compute
1. $A = B_2$ için @alg:hyb-decompose algoritmasının 2. adımının verdiği normali bulun.
2. @alg:hyb-classify algoritması, $J$ çarpı $-1$ matrisi, yani $\operatorname{diag}(-1, -1, 1)$ için ne bildirir?
3. Program uzaklığı neden $\operatorname{arcosh}(-\langle x, y \rangle)$ olarak hesaplamaz?
:::
