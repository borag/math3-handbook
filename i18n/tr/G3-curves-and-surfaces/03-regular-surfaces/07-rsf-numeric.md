---
title: Bilgisayarla yüzeyler
source: content/G3-curves-and-surfaces/03-regular-surfaces/07-rsf-numeric.md
source_hash: "94a688b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir program bir yüzeyi bir harita aracılığıyla görür: $\mathbf{x}(u, v)$ noktasını veren bir fonksiyon. Program böyle bir fonksiyondan kısmi türevleri, birim normali ve alan elemanını bulabilir, haritanın regülerliğini test edebilir ve yüzeyin bir parçasını üçgenlerle kaplayabilir. Bu kısım bu dört işi yapar. Bölüm 4 ile 8 arası ve Bölüm 11, burada kurulan `surface` adlı Go paketini genişletir.

## Normaller ve regülerlik

$h$ adımlı merkezî fark, Bölüm 1'de eğriler için olduğu gibi, $h^2$ mertebesinde bir hatayla $\mathbf{x}_u$ ve $\mathbf{x}_v$ değerlerini verir.

::: algorithm alg:rsf-surface (Bir haritanın normali, alan elemanı ve regülerliği)
Girdi: bir $\mathbf{x}$ haritası, bir $(u, v)$ noktası, bir $h$ adımı ve bir $\epsilon$ toleransı.

1. $\mathbf{x}_u \approx (\mathbf{x}(u + h, v) - \mathbf{x}(u - h, v))/2h$ değerini hesaplayın ve $\mathbf{x}_v$ değerini aynı biçimde hesaplayın.
2. $\mathbf{c} = \mathbf{x}_u \times \mathbf{x}_v$ vektörünü ve $a = \lVert \mathbf{c} \rVert$ alan elemanını hesaplayın.
3. $a \le \epsilon$ ise haritanın $(u, v)$ noktasında bu toleransla regüler olmadığını bildirin. Aksi hâlde $\mathbf{c}/a$ ve $a$ değerlerini döndürün.
4. Bir dikdörtgeni test etmek için adım 1 ve 2'yi bir nokta ızgarasında çalıştırın ve en küçük $a$ değerini, bu değerin oluştuğu noktayla birlikte döndürün.
:::

::: lean alg:rsf-surface
:::

```go file=examples/G3/surface/surface.go region=normal
// Partials returns central difference approximations of x_u and x_v at (u, v) with the step h. The errors are
// of order h^2.
func Partials(x Patch, u, v, h float64) (xu, xv Vec) {
    xu = x(u+h, v).Sub(x(u-h, v)).Scale(1 / (2 * h))
    xv = x(u, v+h).Sub(x(u, v-h)).Scale(1 / (2 * h))
    return xu, xv
}

// Normal returns the unit normal x_u x x_v / |x_u x x_v| at (u, v) and the area element |x_u x x_v|. The third
// result is false when the area element is at most eps, so that x is not regular there to this tolerance.
func Normal(x Patch, u, v, h, eps float64) (Vec, float64, bool) {
    xu, xv := Partials(x, u, v, h)
    c := xu.Cross(xv)
    a := c.Norm()
    if a <= eps {
        return Vec{}, a, false
    }
    return c.Scale(1 / a), a, true
}
```

Bir ızgara testi regülerliği ispatlayamaz, çünkü $a$ ızgara noktalarının arasında sıfır olabilir. Test, bir haritanın tekilliğe yakın olduğu yerleri bulur ve bu bölümün formüllerini kontrol eder. Boylam ve enlemle verilen küre haritası için testler $\mathbf{N} = \mathbf{p}$ ve $a = \cos v$ değerlerini $10^{-8}$ doğrulukla bulur ve üçüncü sonuç kutuplarda `false` olur. $A = 2$ ve $R = 0.8$ olan simit için $60 \times 60$ ızgarada en küçük alan elemanı, @prop:rsf-revolution önermesinin söylediği gibi, iç çember olan $v = \pi$ üzerinde $R(A - R) = 0.96$ olur.

Bir haritanın regüler olması, birebir olmasını gerektirmez. [Enneper yüzeyi]{.idx}
$$ \mathbf{x}(u, v) = \Big( u - \frac{u^3}{3} + uv^2, \ v - \frac{v^3}{3} + vu^2, \ u^2 - v^2 \Big) $$ {#eq:rsf-enneper}
için alan elemanı $(1 + u^2 + v^2)^2 \ge 1$ olur ve test en küçük değer olan $1$'i orijinde bulur. Ama büyük karelerde yüzey kendisiyle kesişir. Paketin `MinSeparation` fonksiyonu, parametreleri en az $0.5$ uzaklıkta olan iki ızgara noktasının görüntüleri arasındaki en küçük uzaklığı bulur. Bu değer $[-1, 1]^2$ üzerinde $0.49$, $[-2.5, 2.5]^2$ üzerinde $0.005$'tir. @exr:rsf-enneper alıştırmasında kendi kendini kesmenin nerede başladığını bulursunuz.

## Ağlar ve alan

Bir haritanın [üçgen ağı]{.idx}, haritadan bir ızgara üzerinde örnek alır, her hücreyi bir köşegen boyunca keser ve üçgenleri tutar. Ağın alanı, yüzeyin o parçasının alanına yaklaşır.

::: algorithm alg:rsf-mesh (Üçgen ağı ve alanı)
Girdi: bir $\mathbf{x}$ haritası, bir $[u_0, u_1] \times [v_0, v_1]$ dikdörtgeni ve $n_u$, $n_v$ sayıları.

1. Eşit aralıklı $(n_u + 1)(n_v + 1)$ noktalık ızgara üzerinde $\mathbf{p}_{ij} = \mathbf{x}(u_i, v_j)$ olsun.
2. Her hücreyi $\mathbf{p}_{ij}\mathbf{p}_{i+1,j}\mathbf{p}_{i+1,j+1}$ ve $\mathbf{p}_{ij}\mathbf{p}_{i+1,j+1}\mathbf{p}_{i,j+1}$ üçgenlerine kesin.
3. Üçgen alanlarının $\tfrac12 \lVert (\mathbf{b} - \mathbf{a}) \times (\mathbf{c} - \mathbf{a}) \rVert$ toplamını döndürün.
:::

::: lean alg:rsf-mesh
:::

```go file=examples/G3/surface/surface.go region=mesh
// Mesh is a grid of points of a patch: P[i][j] = x(u_i, v_j) with u_i and v_j equally spaced.
type Mesh struct {
    P [][]Vec
}

// Grid samples x on the grid of (nu+1)(nv+1) points of the rectangle [u0, u1] x [v0, v1].
func Grid(x Patch, u0, u1, v0, v1 float64, nu, nv int) Mesh {
    p := make([][]Vec, nu+1)
    for i := range p {
        u := u0 + (u1-u0)*float64(i)/float64(nu)
        p[i] = make([]Vec, nv+1)
        for j := range p[i] {
            p[i][j] = x(u, v0+(v1-v0)*float64(j)/float64(nv))
        }
    }
    return Mesh{P: p}
}

// triangle returns the area of the triangle a, b, c.
func triangle(a, b, c Vec) float64 {
    return b.Sub(a).Cross(c.Sub(a)).Norm() / 2
}

// Area returns the area of the mesh: each cell of the grid is cut along a diagonal into two triangles, and the
// areas of the triangles are added.
func (m Mesh) Area() float64 {
    s := 0.0
    for i := 0; i+1 < len(m.P); i++ {
        for j := 0; j+1 < len(m.P[i]); j++ {
            a, b, c, d := m.P[i][j], m.P[i+1][j], m.P[i+1][j+1], m.P[i][j+1]
            s += triangle(a, b, c) + triangle(a, c, d)
        }
    }
    return s
}
```

@fig:rsf-mesh içindeki resim küre üzerinde böyle bir ağı gösterir. Boylam ve enlemde $2n \times n$ hücre alındığında, kürenin $4\pi$ alanındaki hata $n = 25, 50, 100, 200$ için $4.13 \cdot 10^{-2}$, $1.03 \cdot 10^{-2}$, $2.58 \cdot 10^{-3}$ ve $6.46 \cdot 10^{-4}$ olur. Her ikiye katlamada hata $4$'e bölünür, yani hata $1/n^2$ mertebesindedir. $A = 2$, $R = 0.8$ olan simit için $200 \times 100$ ızgara $63.1486$ verir, kesin değer ise $4\pi^2AR = 63.1655$'tir.

::: figure fig:rsf-mesh {fig=g3-rsf-mesh width=1.0}
Solda: üçgenlere kesilmiş, $16 \times 8$ hücreli bir küre ağı. Sağda: ağ alanının hatası, $n$'ye göre, logaritmik eksenlerde ve eğimi $-2$ olan kesikli bir doğruyla.
:::

Izgara iyi bir ızgara olarak kalmalıdır. N2'nin Schwarz feneri (@prop:schwarz-lantern) köşelerini bir silindir üzerine koyar. Çemberler, her çember üzerindeki noktalardan çok daha hızlı yaklaşırsa, örneğin $L(m, m^3)$ durumunda, üçgenler katlanır ve alan sonsuza ıraksar. @alg:rsf-mesh algoritmasında her üçgenin iki kenarı koordinat eğrileri boyunca uzanır, uzunlukları $1/n$ mertebesindedir ve aralarındaki açı, $\mathbf{x}_u$ ile $\mathbf{x}_v$ arasındaki açıya yaklaşır. Bu, üçgenleri teğet düzlemlere yakın tutar.

::: check chk:rsf-numeric
1. Her ızgara noktasında $a > 0$ olduğunu gösteren bir ızgara testi, bir haritanın regüler olduğunu neden ispatlamaz?
2. Kürenin alanındaki hata $1/n^2$ mertebesindedir. Kaç hücre, $10^{-6}$'dan küçük bir hata verir?
:::
