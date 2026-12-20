---
title: Çokyüzlüler ve ağlar
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/07-ggb-discrete.md
source_hash: "ff95d934"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küpün sekiz köşesi vardır ve her köşede üç kare buluşur. Bu karelerin açıları toplamı $\frac{3\pi}{2}$ eder. Bu, tam dönüşten $\frac{\pi}{2}$ eksiktir. Bölüm 6 bu eksik açıya açı eksikliği dedi (@def:gcv-angle-defect). Küpün sekiz eksikliğinin toplamı $8 \cdot \frac{\pi}{2} = 4\pi$ eder, bu da bir kürenin toplam eğriliğidir. Beş üçgenin buluştuğu düzgün bir yirmiyüzlünün on iki köşesinin her birinde eksiklik $2\pi - \frac{5\pi}{3} = \frac{\pi}{3}$ olur ve yine $12 \cdot \frac{\pi}{3} = 4\pi$ bulunur. @fig:ggb-descartes içindeki resim ikisini de gösteriyor. Bir çokyüzlü eğriliğini köşelerinde taşır ve toplam, pürüzsüz bir yüzeydekiyle aynıdır.

::: figure fig:ggb-descartes {fig=g3-ggb-descartes width=1.0}
(a) Bir köşesindeki üç kareyle birlikte bir küp. (b) Düzleme serilmiş üç kare: aradaki boşluk, $\frac{\pi}{2}$ olan açı eksikliğidir. (c) Bir köşesindeki beş üçgenle birlikte düzgün bir yirmiyüzlü. (d) Düzleme serilmiş beş üçgen ve $\frac{\pi}{3}$ olan boşluk. Her iki durumda da eksiklikler toplamı $4\pi$ eder.
:::

## Descartes teoremi

Dışbükey bir çokyüzlüde, bir $\mathbf{v}$ köşesindeki [[angle-defect|açı eksikliği]], $2\pi$ eksi $\mathbf{v}$'yi içeren yüzlerin $\mathbf{v}$'deki açılarının toplamıdır. Yüzler yalnızca üçgen değil, dışbükey çokgenlerdir. Üçgenlerden oluşan bir ağ için bu, @def:gcv-angle-defect tanımıyla aynıdır. Sıradaki teorem olan **Descartes teoremi** (Descartes's theorem), Gauss-Bonnet teoreminin en eski biçimidir.

::: theorem thm:ggb-descartes (Descartes teoremi)
Dışbükey bir çokyüzlünün açı eksiklikleri toplamı $4\pi$ eder.
:::

::: proof
$n_f$ kenarlı bir yüz dışbükey bir çokgendir, bu yüzden açıları toplamı $(n_f - 2)\pi$ eder. Bunu bütün yüzler üzerinden toplayın. $\sum_f n_f = 2E$ olduğundan bütün yüz açılarının toplamı $2\pi E - 2\pi F$ olur. Açı eksiklikleri toplamı, $2\pi V$ eksi bu toplamdır. Bu da @thm:ggb-euler-polyhedra gereğince $2\pi(V - E + F) = 4\pi$ eder.
:::

Teorem, Euler formülünden eskidir. Descartes'ın 1630 dolaylarına ait bir el yazmasında yer alır. Bu el yazması yalnızca Leibniz'in yaptığı bir kopyadan bilinir ve iki yüzyıl sonra yayımlanmıştır [@federico1982]. @exr:ggb-euler-from-descartes alıştırması ispatı tersten yürütür: Descartes teoreminin doğrudan bir ispatı, Euler formülünün bir ispatını verir.

Eksikliklerin pozitif olması gerekmez. Dışbükey olmayan bir çokyüzlünün bir köşesinde yüzlerin açıları $2\pi$'den fazla olabilir. Bu, eksikliği negatif olan bir eyer köşesidir. Bir resim çerçevesinin deliğinin iç tarafındaki köşeler buna örnektir. Dışbükey bir çokyüzlünün her dışbükey köşesinin eksikliği pozitiftir, çünkü dışbükey bir köşedeki yüz açıları toplamı $2\pi$'den azdır.

## Ayrık Gauss-Bonnet teoremi

Kapalı bir ağ, $\mathbb{R}^3$ içinde köşeleriyle verilen sonlu bir üçgenler kümesidir ve her ayrıt tam iki üçgende bulunur. $\mathbf{x}_i$ köşesindeki $D_i$ açı eksikliği, $2\pi$ eksi $\mathbf{x}_i$'deki üçgenlerin açıları toplamıdır.

::: theorem thm:ggb-discrete-gauss-bonnet (Ayrık Gauss-Bonnet teoremi)
$M$, $V$ köşeli, $E$ ayrıtlı ve $F$ üçgenli kapalı bir ağ olsun ve $D_1, \dots, D_V$ onun açı eksiklikleri olsun. O zaman
$$ \sum_{i=1}^{V} D_i = 2\pi(V - E + F) . $$ {#eq:ggb-discrete-gauss-bonnet}
:::

::: proof
Her üçgenin açıları toplamı $\pi$ eder, bu yüzden bütün köşelerdeki açıların toplamı $\pi F$ eder ve $\sum_i D_i = 2\pi V - \pi F$ olur. Her üçgenin üç ayrıtı vardır ve her ayrıt iki üçgende bulunur, bu yüzden $3F = 2E$ olur ve $\pi F = 2\pi E - 2\pi F$ bulunur. Dolayısıyla $\sum_i D_i = 2\pi V - 2\pi E + 2\pi F$.
:::

İspat üç satırdır ve hiç limit kullanmaz. @thm:ggb-gauss-bonnet-region teoreminin ispatının ayrık ikizidir: orada da açılar köşelere göre gruplanmıştı ve $3F = 2E_i + E_b$ sayımı gerisini yapmıştı. Aşağıdaki $g$ delikli katıların yüzeylerinin ağları için sayım, $g$ cinsli pürüzsüz bir yüzeydeki gibi $\chi = 2 - 2g$ verir ve toplam $4\pi(1 - g)$ olur.

Teorem, Bölüm 6'nın deneyle bulduğu bir şeyi gösterir. $D_i/A_i$ oranı, bir köşede $K$'ye yalnızca düzenli bir örüntüsü olan ağlarda yaklaşır. Ama $D_i$'lerin toplamı, ne kadar kaba ya da düzensiz olursa olsun her kapalı ağda kesindir. Bir yüzeyin toplam eğriliği, şeklinin bir bütün olarak özelliğidir ve bir ağ bunu korur.

## Bilgisayarla bir kontrol

::: algorithm alg:ggb-discrete (Bir ağın Euler karakteristiği ve toplam eksikliği)
Girdi: $\mathbf{x}_i$ köşeleri ve üçgenleriyle bir ağ.

1. Her üçgen ve onun her üç ayrıtı $\{i, j\}$ için, $i < j$ olarak yazılmış hâliyle, $\{i, j\}$ sayacına $1$ ekleyin.
2. Her sayaç $2$ ise ağ kapalıdır. $E$ sayısı, sayacı olan ayrıtların sayısıdır.
3. $\chi = V - E + F$ değerini ve @alg:gcv-discrete algoritmasındaki $D_i$ açı eksikliklerinin toplamını döndürün.
4. Kapalı bir ağ için $\lvert \sum_i D_i - 2\pi\chi \rvert$ değerinin yuvarlama hatası farkıyla $0$ olduğunu kontrol edin.
:::

Adım 1'deki sayım, indeks çiftlerinden tam sayılara giden bir dönüşümdür. Her ayrıt, iki üçgeninin her birinden bir kez bulunur.

```go file=examples/G3/mesh/topology.go region=euler
// EdgeCounts returns each edge {i, j} of m, written with i < j, with the number of triangles that contain it.
func (m Mesh) EdgeCounts() map[[2]int]int {
    c := make(map[[2]int]int)
    for _, t := range m.T {
        for k := 0; k < 3; k++ {
            i, j := t[k], t[(k+1)%3]
            if i > j {
                i, j = j, i
            }
            c[[2]int{i, j}]++
        }
    }
    return c
}

// Closed reports whether every edge of m lies in exactly two triangles.
func (m Mesh) Closed() bool {
    for _, n := range m.EdgeCounts() {
        if n != 2 {
            return false
        }
    }
    return true
}

// EulerCharacteristic returns V - E + F for the vertices, edges and triangles of m.
func (m Mesh) EulerCharacteristic() int {
    return len(m.V) - len(m.EdgeCounts()) + len(m.T)
}

// DefectSum returns the sum of the angle defects of the vertices of m.
func (m Mesh) DefectSum() float64 {
    _, d, _ := m.Curvatures()
    s := 0.0
    for _, x := range d {
        s += x
    }
    return s
}
```

Her cinsten test ağları için, birim küplerden oluşan bir katının yüzeyini alırız. Katı, $2g + 1$ küplük üç sıradan oluşur ve orta sırada her ikinci küp eksiktir. Bu da $g$ kare delik bırakır. Yüzeydeki her kare, dış normale göre yönlendirilmiş iki üçgene dönüşür.

```go file=examples/G3/mesh/topology.go region=genus
// Slab returns the closed mesh of the boundary of a solid made of unit cubes: the cells (i, j, 0) with
// 0 <= i < 3 and 0 <= j < 2g + 1, without the g cells (1, 2k + 1). The solid has g holes, so its boundary
// has the genus g. Each square of the boundary is cut into two triangles, oriented by the outer normal.
func Slab(g int) Mesh {
    full := func(i, j, k int) bool {
        if i < 0 || i >= 3 || j < 0 || j >= 2*g+1 || k != 0 {
            return false
        }
        return !(i == 1 && j%2 == 1)
    }
    var m Mesh
    index := make(map[[3]int]int)
    vertex := func(p [3]int) int {
        if n, ok := index[p]; ok {
            return n
        }
        index[p] = len(m.V)
        m.V = append(m.V, Vec{float64(p[0]), float64(p[1]), float64(p[2])})
        return index[p]
    }
    for i := 0; i < 3; i++ {
        for j := 0; j < 2*g+1; j++ {
            if !full(i, j, 0) {
                continue
            }
            cell := [3]int{i, j, 0}
            for a := 0; a < 3; a++ {
                for _, s := range []int{1, -1} {
                    nb := cell
                    nb[a] += s
                    if full(nb[0], nb[1], nb[2]) {
                        continue
                    }
                    // The face of the cell across the axis a, with b, c the next axes in cyclic order.
                    b, c := (a+1)%3, (a+2)%3
                    corner := func(db, dc int) int {
                        p := cell
                        if s > 0 {
                            p[a]++
                        }
                        p[b] += db
                        p[c] += dc
                        return vertex(p)
                    }
                    q := [4]int{corner(0, 0), corner(1, 0), corner(1, 1), corner(0, 1)}
                    if s < 0 {
                        q[1], q[3] = q[3], q[1]
                    }
                    m.T = append(m.T, [3]int{q[0], q[1], q[2]}, [3]int{q[0], q[2], q[3]})
                }
            }
        }
    }
    return m
}
```

Paketin testleri her ağın kapalı olduğunu, her ayrıtın iki üçgeni tarafından her yönde bir kez dolaşıldığını, $\chi = 2 - 2g$ olduğunu ve eksikliklerin toplamının $2\pi\chi$ ettiğini kontrol eder. Sonuçlar:

| $g$ | $V$ | $E$ | $F$ | $\chi$ | $\sum_i D_i$ | $2\pi\chi$ |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 16 | 42 | 28 | 2 | 12.566370614359 | 12.566370614359 |
| 1 | 32 | 96 | 64 | 0 | 0.000000000000 | 0 |
| 2 | 48 | 150 | 100 | -2 | -12.566370614359 | -12.566370614359 |
| 3 | 64 | 204 | 136 | -4 | -25.132741228718 | -25.132741228718 |

Her delik $16$ köşe, $54$ ayrıt ve $36$ üçgen ekler ve $16 - 54 + 36 = -2$ olur. @fig:ggb-mesh-check içindeki resim dört ağı toplamlarıyla birlikte gösteriyor. Testler ayrıca Bölüm 6'daki simit ağlarını da kontrol eder: köşegenlerin iki örüntüsünde de $\chi = 0$ olur ve eksiklikler toplamı $0$ eder. Düzgün yirmiyüzlüyü de kontrol eder: on iki eksiklik, her biri $\frac{\pi}{3}$.

::: figure fig:ggb-mesh-check {fig=g3-ggb-mesh-check width=1.0}
$g = 0, 1, 2, 3$ delikli, birim küplerden oluşan katıların yüzeylerinin ağları. Açı eksikliği pozitif olan köşeler koyu noktalarla, eksikliği negatif olan köşeler açık noktalarla işaretlenmiştir. Her ağın altında $V - E + F$ ve eksiklikleri toplamı yer alır: $\chi = 2 - 2g$ ve $2\pi\chi$.
:::

::: pitfall pit:ggb-mesh-not-closed
Ayrık teorem, her ayrıtın tam iki üçgende bulunmasını ister. İçinde delik olan bir ağ ya da bir köşenin iki kopyasının birleştirilmediği bir ağ, $3F = 2E$ sayımını bozar ve o zaman eksiklikler toplamı hiçbir şey söylemez. Bir dosya her üçgeni kendi üç köşesiyle saklıyorsa, önce eşit köşeleri birleştirin. @alg:ggb-discrete algoritmasının 2. adımı iki hatayı da yakalar.
:::

::: check chk:ggb-discrete
1. Düzgün bir sekizyüzlünün bir köşesindeki ve yüzleri düzgün beşgen olan düzgün bir onikiyüzlünün bir köşesindeki açı eksikliğini bulun ve @thm:ggb-descartes teoremini kontrol edin.
2. Kapalı bir ağın yalnızca altı üçgenin buluştuğu köşeleri var ve her üçgen eşkenar. Euler karakteristiği kaçtır?
3. Tablodaki katının her deliği neden $16$ köşe ekler?
:::
