---
title: Dirichlet problemi
source: content/N24-integral-equations/05-boundary-integral-equations/05-layr-dirichlet.md
source_hash: "b4ea0350"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \in C(\Gamma)$ olsun. $\Omega$'daki Dirichlet problemi, $\Omega \cup \Gamma$ üzerinde sürekli, $\Omega$'da harmonik ve $\Gamma$ üzerinde $f$'ye eşit olan bir fonksiyon ister (@def:harm-dirichlet-problem). $u = D\varphi$'yi deneriz. @thm:layr-double-jump gereğince $u$, ancak ve ancak aşağıdaki denklem sağlanıyorsa problemi çözer:
$$ \big( K - \tfrac12 \big) \varphi = f \qquad \text{şunun üzerinde: } \Gamma . $$ {#eq:layr-dirichlet}
Buna bir **sınır integral denklemi** (boundary integral equation) denir: bilinmeyen fonksiyon sınırda yaşar ve oradaki bir denklem, bölgedeki bir diferansiyel denklemin yerini alır. Elips için bu, @eq:layr-opening-equation olur. $-2$ ile çarpınca, $\lambda = 2$ ile, Bölüm 2'nin $\varphi - 2K\varphi = -2f$ biçimini alır.

Çekirdek süreklidir, dolayısıyla Fredholm alternatifi uygulanır. $f = 0$ ile denklemin yalnızca 0 çözümünün olduğunu göstermeliyiz. Bu, $K$'nin kendisi için basit değildir. $K'$ devrik operatörü için basittir, çünkü $K'$ bir tek tabaka potansiyelinin normal türevine aittir ve orada Green özdeşliği elimizdedir.

::: theorem thm:layr-dirichlet (Dirichlet problemi) {lean="none: the library has no layer potentials and no integral equations on a curve"}
Her $f \in C(\Gamma)$ için $(K - \frac12)\varphi = f$ denkleminin tam olarak bir $\varphi \in C(\Gamma)$ çözümü vardır ve maksimum normunda, yalnızca $\Gamma$'ya bağlı bir $A$ sayısıyla, $\lVert \varphi \rVert \le A \lVert f \rVert$'dir. Şu fonksiyon,
$$ u = D\varphi \text{ şurada: } \Omega , \qquad u = f \text{ şunun üzerinde: } \Gamma $$
$f$ için Dirichlet probleminin $\Omega \cup \Gamma$ üzerinde sürekli olan tek çözümüdür.
:::

::: proof
Planın dört adımı vardır.

1. $(K' - \frac12)\psi = 0$'ın bir $\psi$ çözümünün toplam yükü 0'dır, dolayısıyla $v = S_0\psi$ sonsuzda 0'a yakınsar.
2. $v$'nin dışarıdan normal türevi 0'dır. Green özdeşliği gereğince $\Omega'$'da $v = 0$'dır, dolayısıyla $\Gamma$ üzerinde $v = 0$'dır.
3. O zaman $\Omega$'da $v = 0$'dır. İki normal türev de 0'dır, dolayısıyla farkları $\psi$ 0'dır.
4. Fredholm alternatifi $K'$'den $K$'ye geçer.

*Adım 1.* $\psi \in C(\Gamma)$ ve $K'\psi = \frac12 \psi$ olsun. $\Gamma$ üzerinde integral alır ve @eq:layr-adjoint-charge eşitliğini kullanırız. Bu $-\frac12 \int_\Gamma \psi \, ds = \frac12 \int_\Gamma \psi \, ds$ verir, dolayısıyla $\int_\Gamma \psi \, ds = 0$'dır.

*Adım 2.* @eq:layr-single-jump gereğince $\partial_n^{\mathrm{ex}} v = K'\psi - \frac12 \psi = 0$'dır. @eq:layr-single-infinity ve 1. adım gereğince $v$, @lem:layr-parallel içindeki madde 2'nin varsayımlarını sağlar. Demek ki $\int_{\Omega'} |\nabla v|^2 \, dx = 0$'dır. $\Omega'$ bağlantılı olduğundan $v$, $\Omega'$'da sabittir ve sabit, sonsuzdaki limit olan 0'dır. $v$ fonksiyonu düzlemde süreklidir, dolayısıyla $\Gamma$ üzerinde $v = 0$'dır.

*Adım 3.* $\Omega$'da $v$ fonksiyonu harmoniktir ve sınır değerleri 0'dır. @cor:harm-uniqueness gereğince $\Omega$'da $v = 0$'dır. Demek ki $\partial_n^{\mathrm{in}} v = 0$ da geçerlidir ve $\psi = \partial_n^{\mathrm{in}} v - \partial_n^{\mathrm{ex}} v = 0$'dır.

*Adım 4.* $\Gamma$ üzerindeki $2k$ çekirdeği için @thm:fdet-alternative teoremini kullanırız. $\psi = 2K'\psi$'nin yalnızca 0 çözümünün olduğunu gösterdik. O teoremin 1. maddesi gereğince $\varphi = 2K\varphi$'nin yalnızca 0 çözümü vardır ve 3. maddesi gereğince $\varphi - 2K\varphi = -2f$ denkleminin her $f$ için tam olarak bir çözümü vardır ve ters operatör sınırlıdır.

@thm:layr-double-jump gereğince $u$ fonksiyonu $\Omega \cup \Gamma$ üzerinde süreklidir ve $\Omega$'da harmoniktir. @cor:harm-uniqueness gereğince Dirichlet probleminin başka çözümü yoktur.
:::

Teorem, geniş bir bölge sınıfı için bir varlık teoremidir ve aynı zamanda bir hesap yöntemidir. $f$'nin hiçbir türevi gerekmez. Problem içeride olduğu hâlde ispat dışarıyı kullanır: 2. adımı, sonsuzdaki koşulla birlikte bağlantılı $\Omega'$ kümesi verir. $\Omega$'da bir delik varsa tümleyen bağlantılı değildir, ispat orada durur ve $K - \frac12$'nin gerçekten sıfırdan farklı fonksiyonlar içeren bir sıfır uzayı vardır (@exr:layr-hole).

::: algorithm alg:layr-dirichlet ($N$ düğümle Dirichlet problemi)
**Girdi:** $\gamma'$ ve $\gamma''$ ile birlikte bir $\gamma$ eğrisi, $\Gamma$ üzerinde bir $f$ fonksiyonu, bir $x \in \Omega$ noktası ve yeterince büyük bir $N$ tam sayısı (Bölüm 12).

**Çıktı:** $u(x)$'in bir yaklaşık değeri.

1. $0 \le j < N$ için $t_j = \frac{2\pi j}{N}$ koyun. $y_j = \gamma(t_j)$ noktalarını, normalleri, $\kappa_j$ eğriliklerini ve $w_j = \frac{2\pi}{N} |\gamma'(t_j)|$ ağırlıklarını hesaplayın.
2. Elemanları $a_{ij} = k(y_i, y_j) \, w_j - \frac12 \delta_{ij}$ olan matrisi kurun; burada $k(y_i, y_i) = - \frac{\kappa_i}{4\pi}$'dir.
3. $\sum_j a_{ij} \varphi_j = f(y_i)$ sistemini çözün.
4. $\sum_j \frac{(x - y_j) \cdot n(y_j)}{2\pi |x - y_j|^2} \, \varphi_j w_j$ değerini döndürün.
:::

`examples/N24/layers` Go programı bunu $C^2$ sınıfından her eğri için yapar. İlk fonksiyon çekirdektir, üçüncüsü 2. ve 3. adımlardır, sonuncusu 4. adımdır.

```go file=examples/N24/layers/layers.go region=nystrom
// Kernel returns the kernel of K for the nodes i and j: the derivative of
// Phi(x - y) along the normal at y, and its limit for i = j.
func (q Nodes) Kernel(i, j int) float64 {
    if i == j {
        return -q.Kappa[i] / (4 * math.Pi)
    }
    return q.dipole(q.X[i], q.Y[i], j)
}

// dipole returns (x - y).n(y)/(2 pi |x - y|^2) for the node y with index j.
func (q Nodes) dipole(x, y float64, j int) float64 {
    dx, dy := x-q.X[j], y-q.Y[j]
    return (dx*q.NX[j] + dy*q.NY[j]) / (2 * math.Pi * (dx*dx + dy*dy))
}

// Dirichlet solves (K - 1/2) phi = f at the nodes.
func (q Nodes) Dirichlet(f []float64) []float64 {
    a := make([][]float64, len(f))
    for i := range a {
        a[i] = make([]float64, len(f))
        for j := range a[i] {
            a[i][j] = q.Kernel(i, j) * q.W[j]
        }
        a[i][i] -= 0.5
    }
    return Solve(a, f)
}

// Double returns the double layer potential of phi at a point off the curve.
func (q Nodes) Double(phi []float64, x, y float64) float64 {
    u := 0.0
    for j := range phi {
        u += q.dipole(x, y, j) * phi[j] * q.W[j]
    }
    return u
}
```

Bölüm 12, yaklaşık değerlerin yakınsadığını ve ne kadar hızlı yakınsadığını ispatlar. Bir elips için çekirdek ve $f$, periyodu $2\pi$ olan analitik fonksiyonlardır ve hatalar, @sec:layr-opening kısmındaki tablonun birinci nokta için gösterdiği gibi, $e^{-cN}$ gibi azalır.

::: example ex:layr-disc-poisson (Poisson formülü geri geliyor)
$\Gamma$, 0 çevresindeki $r$ yarıçaplı çember olsun. @ex:layr-disc-kernel gereğince denklem $- \frac12 \bar\varphi - \frac12 \varphi = f$'dir; burada $\bar\varphi$, $\varphi$'nin ortalamasıdır. Ortalamaları almak $\bar\varphi = - \bar f$ verir, dolayısıyla $\varphi = -2f + \bar f$'dir. $|x| < r$ için çekirdeğin integrali $-1$'dir, dolayısıyla
$$ D\varphi(x) = - 2 \int_\Gamma \frac{x \cdot y - r^2}{2\pi r \, |x - y|^2} \, f(y) \, ds(y) - \bar f = \int_\Gamma \frac{2r^2 - 2 x \cdot y - |x - y|^2}{2\pi r \, |x - y|^2} \, f(y) \, ds(y) . $$
$|x - y|^2 = |x|^2 - 2x \cdot y + r^2$ olduğundan bu şudur:
$$ u(x) = \int_\Gamma \frac{r^2 - |x|^2}{2\pi r \, |x - y|^2} \, f(y) \, ds(y) , $$ {#eq:layr-poisson}
ve bu Poisson formülüdür (1 yarıçapına ölçeklemeden sonra @thm:harm-poisson-formula).
:::

::: example ex:layr-ellipse-density (Açılış örneğinin yoğunluğu)
Yarı eksenleri 2 ve 1 olan elips üzerinde $f = e^{x_1} \cos x_2$ için 64 düğümlü program, üç noktadaki yoğunluğu verir.

| nokta | $f$ | $\varphi$ |
| --- | --- | --- |
| $(2, 0)$ | 7.3891 | $-11.0749$ |
| $(0, 1)$ | .5403 | .5096 |
| $(-2, 0)$ | .1353 | .4814 |

Yoğunluk $f$ fonksiyonu değildir ve doğrudan bir anlamı yoktur. Örneğin $f = 1$'in yoğunluğu $-1$ olduğu hâlde $\varphi$, $(0, 1)$'de pozitiftir. $\varphi$'nin her değerine $f$'nin bütün değerleri girer. $\varphi$ ile program $u(.5, .3) = 1.5750835903$ bulur ve kesin değer $e^{.5} \cos .3 = 1.5750835903$'tür.
:::

::: check chk:layr-dirichlet
1. Herhangi bir $\Gamma$ eğrisi üzerinde sabit $f = c$ fonksiyonu için $\varphi$ ve $u$'yu bulun.
2. $\Gamma$ birim çember ve $f = \cos 2\theta$ olsun. $\varphi$'yi @ex:layr-disc-poisson ile bulun.
3. $f$ fonksiyonu gerçektir. $\varphi$ neden gerçektir?
:::
