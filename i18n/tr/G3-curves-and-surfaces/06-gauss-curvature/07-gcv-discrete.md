---
title: Bir ağın eğriliği
source: content/G3-curves-and-surfaces/06-gauss-curvature/07-gcv-discrete.md
source_hash: "969f40a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayar bir yüzeyi üçgenlerden oluşan bir ağ olarak saklar: $\mathbb{R}^3$ içinde $\mathbf{x}_i$ köşelerinin bir listesi ve her biri üç köşeyle verilen üçgenlerin bir listesi. Bir ağ pürüzsüz değildir. Normali her üçgen üzerinde sabittir ve ayrıtlar boyunca sıçrar, bu yüzden şekil operatörü üçgenlerin içinde $0$'dır ve ayrıtlar üzerinde tanımlı değildir. Eğriliği ayrıtlarda ve köşelerde toplanır ve onu orada ölçmemiz gerekir.

## Açı eksikliği

Bir iç köşe $\mathbf{x}_i$ çevresinde, $\mathbf{x}_i$ noktasındaki açıları $\theta_1, \ldots, \theta_m$ olan üçgenler bulunur. Ağ $\mathbf{x}_i$ yakınında düzse, açıların toplamı $2\pi$ eder.

::: definition def:gcv-angle-defect (Açı eksikliği)
Bir ağın $\mathbf{x}_i$ köşesindeki **açı eksikliği** (angle defect) $D_i = 2\pi - (\theta_1 + \cdots + \theta_m)$ sayısıdır. $A_i$, $\mathbf{x}_i$ köşesindeki üçgenlerin toplam alanının üçte biri olsun. $D_i/A_i$ oranı, $\mathbf{x}_i$ köşesindeki ayrık Gauss eğriliğidir.
:::

::: lean def:gcv-angle-defect
:::

@fig:gcv-angle-defect içindeki gibi, $\mathbf{x}_i$ köşesindeki üçgenleri bir ayrıt boyunca kesin ve her birinin kendi kenar uzunluklarını koruyarak düzleme serin. $D_i > 0$ ise aralarında bir boşluk kalır ve köşe bir koninin tepesidir. $D_i < 0$ ise üst üste biner ve köşe bir eyerdir. $D_i = 0$ ise kapanır ve üçgenler gerilmeden düz serilebilir.

::: figure fig:gcv-angle-defect {fig=g3-gcv-angle-defect width=0.85}
Solda: çevresinde beş üçgen olan bir ağ köşesi. Sağda: kenar uzunlukları korunarak bir ayrıt boyunca kesilip düz serilmiş beş üçgen. Köşedeki açıların toplamı $2\pi - D_i$ eder ve boşluk, $D_i \approx 1.26$ olan açı eksikliğidir.
:::

Dışbükey bir köşede açı eksikliği bir toplam eğriliktir, tıpkı @thm:gcv-area-ratio içindeki gibi. Ağa $\mathbf{x}_i$ köşesinde dışarıdan değen düzlemlerin birim normalleri $S^2$ üzerinde bir çokgeni doldurur. Köşeleri üçgenlerin normalleridir ve bir üçgenin normalindeki açısı $\pi - \theta_j$'dir. $m$ köşeli bir küresel çokgenin alanı, açılarının toplamından $(m - 2)\pi$ çıkarılarak bulunur; bu, Girard'ın bir formülüdür. Böylece bu çokgenin alanı $\sum (\pi - \theta_j) - (m - 2)\pi = D_i$ olur.

Bir küpün köşesinde üç dik açı vardır, bu yüzden açı eksikliği $\pi/2$'dir. Sekiz köşe, kürenin toplam eğriliği olan $4\pi$'yi verir. @alg:gcv-discrete algoritmasının testleri bunu kontrol eder ve simidin her ağında açı eksikliklerinin toplamının, simidin toplam eğriliği olan $0$ ettiğini de bulur. Bölüm 10 her iki toplamı açıklar.

## Kotanjant formülü

Bir yüzeyin ortalama eğriliği, yüzey normaller boyunca hareket ettiğinde alanının nasıl değiştiğini söyler (@thm:gcv-steiner). Bir ağda bir köşeyi oynatır ve çevresindeki üçgenlerin alanını izleriz.

::: proposition prop:gcv-cotangent (Alanın gradyanı)
$\mathbf{x}_i$ bir ağın iç köşesi olsun ve $A$, diğer köşeler sabitken $\mathbf{x}_i$'nin fonksiyonu olarak $\mathbf{x}_i$ köşesindeki üçgenlerin toplam alanı olsun. $\mathbf{x}_i$'den $\mathbf{x}_j$'ye giden her ayrıt için $\alpha_{ij}$ ve $\beta_{ij}$, bu ayrıtı içeren iki üçgende ona karşı olan açılar olsun. O zaman
$$ \nabla_{\mathbf{x}_i} A = \frac{1}{2}\sum_j \big( \cot\alpha_{ij} + \cot\beta_{ij} \big) (\mathbf{x}_i - \mathbf{x}_j) . $$ {#eq:gcv-cotangent}
:::

::: proof
Bir $\mathbf{x}_i\mathbf{x}_j\mathbf{x}_k$ üçgenini alın; $\mathbf{x}_j$ noktasındaki açısı $\theta_j$, $\mathbf{x}_k$ noktasındaki açısı $\theta_k$ olsun. Alanı, $b = \lVert \mathbf{x}_k - \mathbf{x}_j \rVert$ tabanı ile $h$ yüksekliğinin çarpımının yarısıdır; $h$, $\mathbf{x}_i$ noktasının $\mathbf{x}_j$ ve $\mathbf{x}_k$ noktalarından geçen doğruya uzaklığıdır. $\mathbf{x}_i$ noktasının bu doğru boyunca ya da üçgenin düzleminden dışarı hareketi $h$'yi birinci mertebeden değiştirmez. Böylece gradyan $\frac{b}{2h}(\mathbf{x}_i - \mathbf{f})$ olur; burada $\mathbf{f}$, $\mathbf{x}_i$ noktasından inen yüksekliğin ayağıdır.

Ayak, tabanı $\mathbf{x}_j$ noktasından itibaren $h\cot\theta_j$ ve $\mathbf{x}_k$ noktasından itibaren $h\cot\theta_k$ işaretli uzunluklarına böler. Böylece $b = h(\cot\theta_j + \cot\theta_k)$ ve
$$ \mathbf{f} = \frac{\cot\theta_k\,\mathbf{x}_j + \cot\theta_j\,\mathbf{x}_k}{\cot\theta_j + \cot\theta_k} . $$
O zaman gradyan $\frac12(\cot\theta_j + \cot\theta_k)(\mathbf{x}_i - \mathbf{f}) = \frac12\big( \cot\theta_k(\mathbf{x}_i - \mathbf{x}_j) + \cot\theta_j(\mathbf{x}_i - \mathbf{x}_k) \big)$ olur. $\theta_k$ açısı, $\mathbf{x}_i\mathbf{x}_j$ ayrıtına karşıdır. Üçgenler üzerinden toplayın: $\mathbf{x}_i$'den çıkan her ayrıt iki üçgende bulunur ve karşı açıları $\alpha_{ij}$ ile $\beta_{ij}$'dir.
:::

$\mathbf{L}_i = -\nabla_{\mathbf{x}_i} A = \frac12\sum_j (\cot\alpha_{ij} + \cot\beta_{ij})(\mathbf{x}_j - \mathbf{x}_i)$ olsun. Pürüzsüz bir yüzeyde @thm:gcv-steiner ispatı, bir noktanın çevresindeki $A_i$ alanlı küçük bir parçanın normalleri boyunca $t$ uzaklığı kadar hareket ettirildiğinde alanının yaklaşık $-2HA_i\,t$ kadar değiştiğini gösterir. Ağda, $\mathbf{x}_i$ köşesinin köşedeki bir $\mathbf{N}_i$ birim normali yönünde $t\,\mathbf{N}_i$ kadar hareketi alanı yaklaşık $-t\,\langle \mathbf{L}_i, \mathbf{N}_i \rangle$ kadar değiştirir. Böylece $\langle \mathbf{L}_i, \mathbf{N}_i \rangle/(2A_i)$ **ayrık ortalama eğrilik**tir (discrete mean curvature) ve $\mathbf{L}_i/A_i$, $2H\mathbf{N}$ vektörünün ayrık bir biçimidir. Düz bir üçgen yıldızında $\mathbf{L}_i = \mathbf{0}$ olur. $\mathbf{x}_i$ köşesinin düzlem içinde hareketi dış çokgenin alanını korur ve düzlem dışına hareket alanı birinci mertebeden değiştirmez.

## Bilgisayarla eğrilikler

::: algorithm alg:gcv-discrete (Bir ağın ayrık eğrilikleri)
Girdi: $\mathbf{x}_i$ köşeleri ve üçgenleri olan kapalı bir ağ.

1. Her köşe için $D_i = 2\pi$, $A_i = 0$ ve $\mathbf{L}_i = \mathbf{0}$ olsun.
2. Her üçgen ve üç köşesinden her biri $\mathbf{x}_l$ için, karşı ayrıt $\mathbf{x}_i\mathbf{x}_j$ olmak üzere: $\mathbf{x}_l$ noktasındaki $\theta$ açısını ve kotanjantını bulun. $D_l$ değerinden $\theta$ çıkarın, üçgenin alanının üçte birini $A_l$ değerine ekleyin, $\frac12\cot\theta\,(\mathbf{x}_j - \mathbf{x}_i)$ vektörünü $\mathbf{L}_i$ değerine ekleyin ve $\mathbf{L}_j$ değerinden çıkarın.
3. $A_i$, $D_i$ ve $\mathbf{L}_i$ değerlerini döndürün. O zaman $D_i/A_i$, $K$ için, $\langle \mathbf{L}_i, \mathbf{N}_i \rangle/(2A_i)$ de $H$ için bir yaklaşımdır.
:::

::: lean alg:gcv-discrete
:::

Her açı, bir vektörel çarpımın normu ve bir iç çarpım ile `atan2` kullanılarak bulunur; bu yöntem küçük ve büyük açılar için hassastır.

```go file=examples/G3/mesh/mesh.go region=mesh
// Mesh is a triangle mesh: the vertices V and the triangles T, each a triple of indices into V. On a closed
// mesh every edge lies in exactly two triangles.
type Mesh struct {
    V []Vec
    T [][3]int
}

// angle returns the angle at a of the triangle a, b, c, and its cotangent.
func angle(a, b, c Vec) (theta, cot float64) {
    p, q := b.Sub(a), c.Sub(a)
    cos, sin := p.Dot(q), p.Cross(q).Norm()
    return math.Atan2(sin, cos), cos / sin
}
```

```go file=examples/G3/mesh/mesh.go region=discrete
// Curvatures returns, at each vertex i, the barycentric area A_i (a third of the areas of the triangles at i),
// the angle defect D_i = 2 pi minus the sum of the angles at i, and the cotangent vector
// L_i = (1/2) sum_j (cot alpha_ij + cot beta_ij) (x_j - x_i), where alpha_ij and beta_ij are the angles opposite
// the edge ij. D_i / A_i approximates K, and L_i / A_i approximates 2 H N.
func (m Mesh) Curvatures() (area, defect []float64, lap []Vec) {
    n := len(m.V)
    area, defect, lap = make([]float64, n), make([]float64, n), make([]Vec, n)
    for i := range defect {
        defect[i] = 2 * math.Pi
    }
    for _, t := range m.T {
        x := [3]Vec{m.V[t[0]], m.V[t[1]], m.V[t[2]]}
        a := x[1].Sub(x[0]).Cross(x[2].Sub(x[0])).Norm() / 2
        for k := 0; k < 3; k++ {
            i, j, l := k, (k+1)%3, (k+2)%3
            theta, cot := angle(x[l], x[i], x[j]) // the angle at l, opposite the edge ij
            defect[t[l]] -= theta
            area[t[l]] += a / 3
            d := x[j].Sub(x[i]).Scale(cot / 2)
            lap[t[i]] = lap[t[i]].Add(d)
            lap[t[j]] = lap[t[j]].Sub(d)
        }
    }
    return area, defect, lap
}
```

Paketin testleri, $(u, v)$ içinde $n \times n/2$ noktalık ızgaralar üzerinde $A = 2$ ve $R = 0.8$ olan simit ağları kurar ve $D_i/A_i$ ile $\langle \mathbf{L}_i, \mathbf{N}_i \rangle/(2A_i)$ değerlerini @eq:gcv-torus ile karşılaştırır. Izgara karelerinin bütün köşegenleri aynı yönde uzandığında her köşenin altı üçgeni vardır ve en büyük hatalar şunlardır.

| $n$ | $K$ hatası | $H$ hatası |
|---:|---:|---:|
| 16 | 0.060 | 0.024 |
| 32 | 0.0171 | 0.00674 |
| 64 | 0.00441 | 0.00173 |
| 128 | 0.00111 | 0.000437 |

$n$ iki katına çıktığında her hata yaklaşık dörtte birine iner, yani hata $1/n^2$ mertebesindedir. Köşegenler bir satranç tahtasının kareleri gibi sırayla yön değiştirdiğinde köşelerin dört ya da sekiz üçgeni olur ve hatalar her $n$ için $K$ için $0.52$, $H$ için $0.4$ civarında kalır. @fig:gcv-convergence içindeki resim her iki durumu gösterir.

::: figure fig:gcv-convergence {fig=g3-gcv-convergence width=0.7}
Simit ağlarında ayrık eğriliklerin en büyük hataları, ızgara adımı sayısı $n$'ye karşı, logaritmik ölçeklerde. Dolu noktalar: bütün köşegenler aynı yönde. Boş noktalar: yönü değişen köşegenler. Düz çizgiler: $K$ hatası; kesikli çizgiler: $H$ hatası.
:::

Demek ki ayrık eğrilikler yalnızca üçgenleri düzenli biçimde dizilmiş ağlarda yakınsar. Köşegenlerinin yönü değişen ağlarda hata, her köşenin yıldızının biçiminden gelir ve bu biçim ağ inceldikçe değişmez. Buna karşılık açı eksikliklerinin toplamı simidin her ağında $0$'dır. Bir ağ, her noktadaki eğriliği yitirdiği yerde bile toplam eğriliği tam olarak korur.

::: check chk:gcv-discrete
1. Düzgün bir sekizyüzlünün bir köşesindeki açı eksikliğini ve altı köşe üzerindeki toplamı bulun.
2. Bir düzlemde altı eşkenar üçgen bir köşede buluşur. $D_i = 0$ ve $\mathbf{L}_i = \mathbf{0}$ olduğunu gösterin.
:::
