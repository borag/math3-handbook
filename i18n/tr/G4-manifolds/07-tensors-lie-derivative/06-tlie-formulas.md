---
title: Lie türevi için formüller
source: content/G4-manifolds/07-tensors-lie-derivative/06-tlie-formulas.md
source_hash: "38a8dab9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lie türevinin tanımı akışa ihtiyaç duyar ve akışları hesaplamak zordur. Bu kısım, $\mathcal{L}_X$ türevini yalnızca $X$ alanından, türevler ve parantezler yoluyla hesaplayan kurallar verir. Kısım, Lie türevini yararlı kılan özellikle biter: bir tensör alanı, ancak ve ancak Lie türevi $0$ ise akış boyunca değişmez.

## Çarpım kuralı

::: proposition prop:tlie-product-rule (Çarpım kuralı) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
$X$, $M$ üzerinde pürüzsüz bir vektör alanı olsun, $f$ pürüzsüz bir fonksiyon olsun ve $A$ ile $B$ pürüzsüz kovaryant tensör alanları olsun; $A$'nın mertebesi $k$ olsun.

1. $\mathcal{L}_X(fA) = (Xf) \, A + f \, \mathcal{L}_X A$.
2. $\mathcal{L}_X(A \otimes B) = (\mathcal{L}_X A) \otimes B + A \otimes (\mathcal{L}_X B)$.
3. $Y_1, \dots, Y_k$ pürüzsüz vektör alanları için şu eşitlik geçerlidir:
$$ X\big( A(Y_1, \dots, Y_k) \big) = (\mathcal{L}_X A)(Y_1, \dots, Y_k) + \sum_{i=1}^k A(Y_1, \dots, [X, Y_i], \dots, Y_k) . $$ {#eq:tlie-lie-formula}
:::

::: proof
$p$'yi sabitleyin. Aşağıdaki bütün geri çekmeler $p$ noktasında, küçük $t$ için alınır ve $t$'ye göre pürüzsüzdür. Çift doğrusal ya da çok doğrusal bir çarpımın türevi, her sonlu boyutlu uzayda analizin çarpım kuralını izler.

1. $(\theta_t^*(fA))_p = f(\theta_t(p)) \, (\theta_t^*A)_p$. $t = 0$'daki türev, @eq:tlie-lie-function gereğince $(Xf)(p) A_p + f(p) (\mathcal{L}_X A)_p$ olur.
2. @eq:tlie-pullback-tensor gereğince $(\theta_t^*(A \otimes B))_p = (\theta_t^*A)_p \otimes (\theta_t^*B)_p$ ve $\otimes$ çift doğrusaldır.
3. $q = \theta_t(p)$ olsun. $\theta_t^*Y_i$ tanımı gereğince $d(\theta_t)_p \, (\theta_t^*Y_i)_p = Y_{i, q}$ olur. Böylece şu eşitlik geçerlidir:
$$ A(Y_1, \dots, Y_k)(\theta_t(p)) = A_q\big( d(\theta_t)_p (\theta_t^*Y_1)_p, \dots \big) = (\theta_t^*A)_p\big( (\theta_t^*Y_1)_p, \dots, (\theta_t^*Y_k)_p \big) . $$
Sol tarafın $t = 0$'daki türevi $X_p(A(Y_1, \dots, Y_k))$ olur. Sağ taraf, $t$'ye bağlı $k + 1$ argümanda çok doğrusaldır. Türevi $(\mathcal{L}_X A)_p(Y_1, \dots, Y_k) + \sum_i A_p(\dots, (\mathcal{L}_X Y_i)_p, \dots)$ olur. @thm:tlie-lie-bracket gereğince $\mathcal{L}_X Y_i = [X, Y_i]$.
:::

@eq:tlie-lie-formula eşitliği sağdan sola okunursa, $\mathcal{L}_X A$ yalnızca parantezlerle hesaplanır:
$$ (\mathcal{L}_X A)(Y_1, \dots, Y_k) = X\big( A(Y_1, \dots, Y_k) \big) - \sum_{i=1}^k A(Y_1, \dots, [X, Y_i], \dots, Y_k) . $$
$p$ noktasındaki her vektör, @sec:tlie-tensor-bundles kısmındaki gibi bir tümsek fonksiyonu yoluyla pürüzsüz bir vektör alanının değeridir. Bu yüzden bu formül $(\mathcal{L}_X A)_p$ değerini belirler ve pek çok kitap onu tanım olarak alır. Bir kovektör alanı için formül $(\mathcal{L}_X \omega)(Y) = X(\omega(Y)) - \omega([X, Y])$ olur.

::: proposition prop:tlie-lie-d (Lie türevi d ile değişmelidir) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Pürüzsüz bir $f$ fonksiyonu ve pürüzsüz bir $X$ vektör alanı için $\mathcal{L}_X(df) = d(\mathcal{L}_X f) = d(Xf)$. Özel olarak, bir haritada $\mathcal{L}_X(dx^i) = dX^i$.
:::

::: proof
Her pürüzsüz $Y$ alanı için @eq:tlie-lie-formula şunu verir:
$$ (\mathcal{L}_X df)(Y) = X(df(Y)) - df([X, Y]) = X(Yf) - \big( X(Yf) - Y(Xf) \big) = Y(Xf) = d(Xf)(Y) . $$
Böylece $\mathcal{L}_X df$ ile $d(Xf)$ her alan üzerinde, dolayısıyla her vektör üzerinde aynı değeri alır. Haritada $f = x^i$ için $Xx^i = X^i$.
:::

İkinci bir ispat daha vardır. @eq:tlie-pullback-rules gereğince $\theta_t^*(df) = d(f \circ \theta_t)$ ve $t$'ye göre $0$'daki türev ile haritadaki türevlerin sırası değiştirilebilir.

Çarpım kuralı ve @prop:tlie-lie-d, @eq:tlie-lie-2-tensor formülünü bu kez akışı açmadan yeniden verir. $A = \sum_{i, j} A_{ij} \, dx^i \otimes dx^j$ yazın. 1. ve 2. maddeler şunu verir:
$$ \mathcal{L}_X A = \sum_{i, j} \Big( (XA_{ij}) \, dx^i \otimes dx^j + A_{ij} \, dX^i \otimes dx^j + A_{ij} \, dx^i \otimes dX^j \Big) . $$
$dX^i = \sum_k (\partial X^i/\partial x^k) \, dx^k$ yazın ve $dx^k \otimes dx^l$'nin katsayısını toplayın. Sonuç $XA_{kl} + \sum_i A_{il} \, \partial_k X^i + \sum_j A_{kj} \, \partial_l X^j$ olur; bu da @eq:tlie-lie-2-tensor formülüdür.

## Bir metriğin Lie türevini hesaplamak

Formül ve akış, $\mathcal{L}_X g$ için iki hesap yolu verir ve bir program bunları karşılaştırabilir.

::: algorithm alg:tlie-lie-derivative (Bir metriğin Lie türevi)
Girdi: bir metriğin $g_{ij}$ bileşenleri ve bir haritada $X$ alanı, $\mathbf{x}$'in fonksiyonları olarak. Ayrıca bir $\mathbf{x}$ noktası, farklar için bir $h$ adımı ve akış için bir $t$ zamanı ile $m$ adım sayısı.

1. Formül. $\partial_k g_{ij}(\mathbf{x})$ ve $\partial_i X^k(\mathbf{x})$ değerlerini $h$ adımlı merkezî farklarla hesaplayın ve @eq:tlie-lie-2-tensor içine koyun.
2. Akış. $s = t$ ve $s = -t$ için: $\theta_s(\mathbf{x})$ ve $\theta_s(\mathbf{x} \pm h\mathbf{e}_i)$ değerlerini $m$ adımla @alg:vff-flow ile hesaplayın; sütunları $(\theta_s(\mathbf{x} + h\mathbf{e}_i) - \theta_s(\mathbf{x} - h\mathbf{e}_i))/(2h)$ olan $J$ matrisini kurun; $P_s = J^{\mathsf T} G(\theta_s(\mathbf{x})) J$ olsun. $(P_t - P_{-t})/(2t)$ değerini döndürün.

Çıktı: $(\mathcal{L}_X g)(\mathbf{x})$ matrisinin iki yaklaşık değeri. Birincisinin hatası $O(h^2)$'dir; ikincisinin hatası, akışın hatasıyla birlikte $O(t^2 + h^2/t)$'dir.
:::

```go file=examples/G4/metric/metric.go region=lie
// partial returns the derivative of the function f along the i-th coordinate at x, by a central difference with the
// step h.
func partial(f func(x []float64) float64, x []float64, i int, h float64) float64 {
    xp := append([]float64(nil), x...)
    xm := append([]float64(nil), x...)
    xp[i] += h
    xm[i] -= h
    return (f(xp) - f(xm)) / (2 * h)
}

// LieFormula returns the matrix of L_X g at x from the formula
// (L_X g)_ij = X^k d_k g_ij + g_kj d_i X^k + g_ik d_j X^k,
// with the derivatives of g and X by central differences with the step h.
func LieFormula(g Metric, X flow.Field, x []float64, h float64) [][]float64 {
    n := len(x)
    G, V := g(x), X(x)
    dX := make([][]float64, n) // dX[k][i] = d_i X^k
    for k := 0; k < n; k++ {
        dX[k] = make([]float64, n)
        for i := 0; i < n; i++ {
            dX[k][i] = partial(func(y []float64) float64 { return X(y)[k] }, x, i, h)
        }
    }
    L := make([][]float64, n)
    for i := 0; i < n; i++ {
        L[i] = make([]float64, n)
        for j := 0; j < n; j++ {
            s := 0.0
            for k := 0; k < n; k++ {
                s += V[k] * partial(func(y []float64) float64 { return g(y)[i][j] }, x, k, h)
                s += G[k][j]*dX[k][i] + G[i][k]*dX[k][j]
            }
            L[i][j] = s
        }
    }
    return L
}

// Pullback returns the matrix of (theta_t^* g)_x = J^T g(theta_t(x)) J, where theta_t is the flow of X computed by
// flow.Flow with m steps and J is its Jacobian matrix at x by central differences with the step h.
func Pullback(g Metric, X flow.Field, x []float64, t, h float64, m int) [][]float64 {
    n := len(x)
    J := make([][]float64, n) // J[k][i] = d_i theta^k
    for k := range J {
        J[k] = make([]float64, n)
    }
    for i := 0; i < n; i++ {
        xp := append([]float64(nil), x...)
        xm := append([]float64(nil), x...)
        xp[i] += h
        xm[i] -= h
        p, q := flow.Flow(X, xp, t, m), flow.Flow(X, xm, t, m)
        for k := 0; k < n; k++ {
            J[k][i] = (p[k] - q[k]) / (2 * h)
        }
    }
    G := g(flow.Flow(X, x, t, m))
    P := make([][]float64, n)
    for i := 0; i < n; i++ {
        P[i] = make([]float64, n)
        for j := 0; j < n; j++ {
            s := 0.0
            for k := 0; k < n; k++ {
                for l := 0; l < n; l++ {
                    s += J[k][i] * G[k][l] * J[l][j]
                }
            }
            P[i][j] = s
        }
    }
    return P
}

// LieFlow returns the matrix of L_X g at x from the flow: the central difference
// (theta_t^* g - theta_{-t}^* g) / (2t), which differs from L_X g by O(t^2).
func LieFlow(g Metric, X flow.Field, x []float64, t, h float64, m int) [][]float64 {
    P, Q := Pullback(g, X, x, t, h, m), Pullback(g, X, x, -t, h, m)
    L := make([][]float64, len(x))
    for i := range L {
        L[i] = make([]float64, len(x))
        for j := range L {
            L[i][j] = (P[i][j] - Q[i][j]) / (2 * t)
        }
    }
    return L
}
```

Bölüm 5'teki `examples/G4/flow` paketi akışı sağlar. Testler, $S^2$ üzerinde stereografik haritadaki $L_x$, $L_y$ ve $L_z$ dönme alanlarını kontrol eder; bunlar $uv \, \partial_u + \frac{1}{2}(1 - u^2 + v^2) \, \partial_v$, $\frac{1}{2}(v^2 - u^2 - 1) \, \partial_u - uv \, \partial_v$ ve $-v \, \partial_u + u \, \partial_v$ alanlarıdır. $[-2, 2]^2$ ızgarasında, $X = L_x$ için $\mathcal{L}_X g$ değerinin en büyük elemanı formülle yaklaşık $3 \times 10^{-10}$, akışla yaklaşık $2 \times 10^{-8}$ olur. Ölçekleme alanı için ikisi de, bu hatalar farkıyla, @sec:tlie-lie-derivative kısmındaki $8(1 - u^2 - v^2)/D^3$ değerini verir. Dönel simit üzerinde $\partial_u$ için $0$ çıkar ve $\partial_v$ için $\mathcal{L}_{\partial_v} g = -2b\sin v \, (a + b\cos v) \, du^2$ olur. Bir test akış yönteminin mertebesini de gösterir: $t = 0.1$, $0.05$ ve $0.025$ için hatalar yaklaşık $0.13$, $0.034$ ve $0.0085$'tir, yani her adımda dörtte birine inerler.

## Değişmez tensör alanları

Lie türevi, $\theta_t^*A$ ifadesinin $t = 0$'daki türevidir. Akışın grup yasası, her andaki türevi verir.

::: lemma lem:tlie-flow-derivative (Akış boyunca türev) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
$A$ pürüzsüz bir kovaryant tensör alanı ve $X$, akışı $\theta \colon \mathcal{D} \to M$ olan pürüzsüz bir vektör alanı olsun. $(t, p) \in \mathcal{D}$ için şu eşitlik geçerlidir:
$$ \frac{d}{dt} (\theta_t^* A)_p = \big( \theta_t^* (\mathcal{L}_X A) \big)_p . $$ {#eq:tlie-flow-derivative}
:::

::: proof
$q = \theta_t(p)$ olsun. Küçük $s$ için grup yasası gereğince $p$ yakınında $\theta_{t + s} = \theta_s \circ \theta_t$, dolayısıyla $\theta_{t + s}^* = \theta_t^* \theta_s^*$ olur ve şu eşitlik geçerlidir:
$$ (\theta_{t + s}^* A)_p(v_1, \dots, v_k) = (\theta_s^* A)_q\big( d(\theta_t)_p v_1, \dots, d(\theta_t)_p v_k \big) . $$
$T^k(T_q^*M)$'den $T^k(T_p^*M)$'ye giden $B \mapsto B(d(\theta_t)_p \, \cdot, \dots)$ dönüşümü doğrusaldır ve $s$'ye bağlı değildir. Böylece $s$'ye göre $0$'daki türev $(\mathcal{L}_X A)_q(d(\theta_t)_p v_1, \dots) = (\theta_t^*(\mathcal{L}_X A))_p(v_1, \dots, v_k)$ olur.
:::

Bir $A$ tensör alanı, bütün $t$ için $\theta_t$'nin tanım kümesinde $\theta_t^* A = A$ ise $X$'in akışı altında değişmezdir.

::: theorem thm:tlie-invariance (Değişmez tensör alanları) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
$X$, $M$ üzerinde pürüzsüz bir vektör alanı ve $A$ pürüzsüz bir kovaryant tensör alanı olsun. Bu durumda $A$, ancak ve ancak $\mathcal{L}_X A = 0$ ise $X$'in akışı altında değişmezdir.
:::

::: proof
Bütün $t$ için $\theta_t^*A = A$ ise $t = 0$'daki türev $0$'dır. Tersine, $\mathcal{L}_X A = 0$ olsun ve $p$'yi sabitleyin. $(t, p) \in \mathcal{D}$ olan $t$ zamanları, $0$'ı içeren açık bir $J$ aralığı oluşturur. @eq:tlie-flow-derivative gereğince, $T^k(T_p^*M)$ vektör uzayındaki $t \mapsto (\theta_t^* A)_p$ eğrisinin $J$ üzerinde türevi $0$'dır. Dolayısıyla eğri sabittir ve $(\theta_t^* A)_p = (\theta_0^* A)_p = A_p$.
:::

Aynı ispat, $\mathcal{L}_X Y = [X, Y]$ ile vektör alanları için de işler. Bir $Y$ alanı, ancak ve ancak $[X, Y] = 0$ ise $X$'in akışı altında değişmezdir; bu, @thm:vff-commuting-flows teoreminin başka bir biçimidir. Bir fonksiyon için teorem, $f$'nin ancak ve ancak $Xf = 0$ ise $X$'in integral eğrileri boyunca sabit olduğunu söyler. Bir $g$ metriği için teorem, akışın ancak ve ancak $\mathcal{L}_X g = 0$ ise izometrilerden oluştuğunu söyler. Bu alanlar bir sonraki kısmın konusudur.

::: check chk:tlie-formulas
1. $\mathbb{R}^2$ üzerindeki $X = -y \, \partial_x + x \, \partial_y$ dönme alanı için çarpım kuralıyla $\mathcal{L}_X(x \, dy)$ ifadesini hesaplayın.
2. $Xf = 0$ olsun. $\mathcal{L}_X(df) = 0$ olduğunu gösterin. Karşıtı doğru mudur?
3. $\mathbb{R}^2$ üzerinde $X = x \, \partial_x$ için @eq:tlie-lie-2-tensor ile $\mathcal{L}_X(dx^2 + dy^2)$ ifadesini hesaplayın. $X$'in akışı izometrilerden oluşuyor mu?
:::
