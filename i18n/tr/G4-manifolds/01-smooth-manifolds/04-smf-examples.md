---
title: İlk örnekler
source: content/G4-manifolds/01-smooth-manifolds/04-smf-examples.md
source_hash: "24653611"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, kitabın geri kalanında kullanılacak pürüzsüz manifold dağarcığını kurar. Örneklerin çoğu üç işlemden gelir: bir açık alt küme almak, bir grafik almak, bir çarpım almak. Sonunda küreye dönüp onun iki doğal atlasının tek bir pürüzsüz yapı verdiğini göstereceğiz.

## Açık alt kümeler ve vektör uzayları

$\mathbb{R}^n$ uzayının, tek haritası $(\mathbb{R}^n, \mathrm{id})$ olan bir atlası vardır. Bu atlasın maksimal atlası, $\mathbb{R}^n$'nin standart pürüzsüz yapısıdır. $\mathbb{R}^n$'nin bir haritası bu yapıya ancak ve ancak $\mathbb{R}^n$'nin bir açık kümesinden $\mathbb{R}^n$'nin bir açık kümesine bir difeomorfizma ise aittir.

::: proposition prop:smf-open-subset (Açık alt kümeler)
$M$ pürüzsüz bir $n$-manifold ve $W \subseteq M$ bir açık küme olsun. $M$'nin pürüzsüz $(U, \varphi)$ haritaları için $(U \cap W, \varphi|_{U \cap W})$ haritaları $W$'nin pürüzsüz bir atlasını oluşturur. Bu yapıyla $W$ pürüzsüz bir $n$-manifolddur ve $M$'nin bir açık altmanifoldudur.
:::

::: proof
$W$, $M$'nin bir alt uzayı olarak Hausdorff ve ikinci sayılabilirdir. $U \cap W$ kümesi $U$ içinde açıktır, bu yüzden $\varphi(U \cap W)$ kümesi $\mathbb{R}^n$ içinde açıktır ve $\varphi$ kısıtlandığında $U \cap W$'yi onun üzerine bir homeomorfizma ile götürür. Bu tanım kümeleri $W$'yi örter. İki kısıtlanmış haritanın geçiş dönüşümü, $M$'nin bir geçiş dönüşümünün bir açık kümeye kısıtlanmasıdır, dolayısıyla pürüzsüzdür.
:::

Böylece $\mathbb{R}^n$'nin her açık kümesi pürüzsüz bir manifolddur. $S^2$'nin her açık kümesi de öyledir, örneğin kutupları çıkarılmış $S^2$.

$n$ boyutlu gerçek bir $V$ vektör uzayının tercih edilen koordinatları yoktur. Her $\mathbf{b}_1, \dots, \mathbf{b}_n$ tabanı, $E \colon \mathbb{R}^n \to V$, $E(\mathbf{x}) = x^1 \mathbf{b}_1 + \dots + x^n \mathbf{b}_n$ doğrusal izomorfizmasını verir. $V$'ye, $E$'yi homeomorfizma yapan topolojiyi ve $(V, E^{-1})$ haritasını veririz. İki taban, geçiş dönüşümü $E'^{-1} \circ E$ doğrusal ve tersinir olan haritalar verir. Bu dönüşüm pürüzsüzdür ve tersi de pürüzsüzdür. Yani $V$'nin topolojisi ve pürüzsüz yapısı tabana bağlı değildir. Bu, $V$'nin standart pürüzsüz yapısıdır. Bir örnek, $m \times n$ gerçek matrislerin $M(m \times n, \mathbb{R})$ uzayıdır. Bu uzay, elemanları koordinat olan $mn$ boyutlu bir manifolddur.

::: example ex:smf-gl (Tersinir matrisler)
Tersinir $n \times n$ matrisler şu kümeyi oluşturur:
$$ \mathrm{GL}_n(\mathbb{R}) = \{ A \in M(n \times n, \mathbb{R}) : \det A \ne 0 \} . $$
Determinant, $n^2$ elemanın bir polinomudur, bu yüzden süreklidir ve $\mathrm{GL}_n(\mathbb{R})$, $\mathbb{R} \setminus \{ 0 \}$ açık kümesinin ters görüntüsüdür. Dolayısıyla $\mathbb{R}^{n^2}$ içinde açıktır ve @prop:smf-open-subset onu $n^2$ boyutlu pürüzsüz bir manifold yapar. $n = 1$ için bu küme, iki açık yarı doğru olan $\mathbb{R} \setminus \{ 0 \}$'dır. Her $n$ için $\det A > 0$ ve $\det A < 0$ kümeleri ayrık, açık ve boş değildir ve $\mathrm{GL}_n(\mathbb{R})$'yi örter. Bu yüzden küme bağlantılı değildir.
:::

$SO(3)$ grubu $\mathrm{GL}_3(\mathbb{R})$ içinde yer alır ama orada açık değildir: bir dönme matrisinin bir elemanını biraz değiştirmek ortogonal olmayan bir matris verir. Bu yüzden @prop:smf-open-subset ona uygulanmaz. @sec:smf-rotations kısmında ona başka bir yolla haritalar verilir.

## Grafikler

::: proposition prop:smf-graph-charts (Pürüzsüz dönüşümlerin grafikleri)
$U \subseteq \mathbb{R}^n$ açık ve $f \colon U \to \mathbb{R}^k$ pürüzsüz olsun. Grafiği
$$ \Gamma(f) = \{ (\mathbf{x}, f(\mathbf{x})) : \mathbf{x} \in U \} \subseteq \mathbb{R}^{n+k} $$
alt uzay topolojisiyle topolojik bir $n$-manifolddur ve tek haritalı $\pi(\mathbf{x}, \mathbf{y}) = \mathbf{x}$ atlası onun pürüzsüz bir atlasıdır.
:::

::: proof
$\Gamma(f)$, $\mathbb{R}^{n+k}$'nin bir alt uzayı olarak Hausdorff ve ikinci sayılabilirdir. $\pi \colon \Gamma(f) \to U$ dönüşümü doğrusal bir dönüşümün kısıtlamasıdır, bu yüzden süreklidir. Bire bir ve örtendir ve tersi $\mathbf{x} \mapsto (\mathbf{x}, f(\mathbf{x}))$'tir. Bu ters, $f$ sürekli olduğu için süreklidir. Yani $\pi$, $U$ açık kümesi üzerine bir homeomorfizmadır ve $\Gamma(f)$ yerel Öklidyendir. Tek haritalı bir atlas pürüzsüzdür.
:::

$S^2$'nin üst yarım küresi $\{ z > 0 \}$, açık birim daire üzerinde $f(x, y) = \sqrt{1 - x^2 - y^2}$ fonksiyonunun grafiğidir. Demek ki @sec:smf-four-examples içindeki grafik haritaları bu türden haritalardır. Kısmın devamı bunların birbirine uyduğunu gösterir.

## Çarpımlar

::: proposition prop:smf-product (Çarpımlar)
$M_1, \dots, M_k$, boyutları $n_1, \dots, n_k$ olan pürüzsüz manifoldlar olsun. $M_i$'nin pürüzsüz $(U_i, \varphi_i)$ haritaları için çarpım haritaları
$$ \big( U_1 \times \dots \times U_k, \ \varphi_1 \times \dots \times \varphi_k \big) , $$
[[product-topology|çarpım topolojisi]] ile birlikte $M_1 \times \dots \times M_k$ kümesinin pürüzsüz bir atlasını oluşturur. Bu yapıyla çarpım, $n_1 + \dots + n_k$ boyutlu pürüzsüz bir manifolddur.
:::

::: proof
Hausdorff uzayların sonlu çarpımı Hausdorff'tur. İkinci sayılabilir uzayların sonlu çarpımı da ikinci sayılabilirdir: sayılabilir tabanların kümelerinin çarpımları sayılabilir bir taban oluşturur. $\varphi_i \colon U_i \to \varphi_i(U_i)$ homeomorfizmalarının çarpımı, $U_1 \times \dots \times U_k$ açık kümesini $\mathbb{R}^{n_1 + \dots + n_k}$'nin $\varphi_1(U_1) \times \dots \times \varphi_k(U_k)$ açık kümesi üzerine götüren bir homeomorfizmadır. Bu tanım kümeleri çarpımı örter. İki çarpım haritasının geçiş dönüşümü şudur:
$$ (\psi_1 \times \dots \times \psi_k) \circ (\varphi_1 \times \dots \times \varphi_k)^{-1} = (\psi_1 \circ \varphi_1^{-1}) \times \dots \times (\psi_k \circ \varphi_k^{-1}) , $$
ve bileşenleri ayrı değişken gruplarının pürüzsüz fonksiyonları olan bir dönüşüm pürüzsüzdür.
:::

$S^1$ çemberinin, $n = 1$ için @sec:smf-charts içindeki iki stereografik haritası vardır. Açı haritaları da vardır. $\theta \mapsto (\cos\theta, \sin\theta)$ dönüşümü, $(0, 2\pi)$ aralığından $S^1 \setminus \{ (1, 0) \}$ üzerine ve $(-\pi, \pi)$ aralığından $S^1 \setminus \{ (-1, 0) \}$ üzerine bir homeomorfizmadır. Bunların tersleri olan $\alpha_0$ ve $\alpha_\pi$ birer haritadır. Üst yarım çemberde $\alpha_\pi \circ \alpha_0^{-1}$ geçiş dönüşümü $\theta \mapsto \theta$'dır, alt yarım çemberde ise $\theta \mapsto \theta - 2\pi$'dir. Dolayısıyla pürüzsüzdür ve aynı biçimde tersi de pürüzsüzdür. Açı haritalarının stereografik haritalarla uyumlu olduğu @exr:smf-circle-charts alıştırmasında gösterilir. Böylece dördü de $S^1$ üzerindeki tek bir pürüzsüz yapıda yer alır.

::: example ex:smf-torus ($T^n$ simidi)
$n$ çarpanlı $T^n = S^1 \times \dots \times S^1$ simidi, @prop:smf-product gereğince pürüzsüz bir $n$-manifolddur. Açı haritalarının çarpımları $2^n$ harita verir. Her biri, her açı için $(0, 2\pi)$ ya da $(-\pi, \pi)$ aralığından birinin seçimidir. Bunların geçiş dönüşümleri, tanım kümelerinin her parçasında $2\pi$'nin katları kadar ötelemelerdir. $n = 2$ için bunlar, $S^1 \times S^1$'in @eq:smf-torus dönel simidi üzerine homeomorfizması aracılığıyla @sec:smf-four-examples içindeki dört haritadır. @fig:smf-torus-charts dört tanım kümesini gösteriyor.
:::

::: figure fig:smf-torus-charts {fig=g4-smf-torus-charts width=1.0}
Simidin dört açı haritası. Her panelde bir haritanın tanım kümesi boyalıdır. Harita, panel başlıklarında söylendiği gibi, tüpün çevresindeki $u = 0$ ya da $u = \pi$ çemberini ve deliğin çevresindeki $v = 0$ ya da $v = \pi$ çemberini dışarıda bırakır. Simidin her noktası en az bir tanım kümesinde yer alır.
:::

Başka çarpımlar daha fazla örnek verir: $S^1 \times \mathbb{R}$ silindiri, $3$ boyutlu $S^2 \times S^1$ manifoldu ve $4$ boyutlu $S^2 \times S^2$. Bölüm 3, $\mathbb{R}^3$ içindeki dönel simidin kendi başına pürüzsüz bir manifold olduğunu ve $S^1 \times S^1$ ile aynı yapıya sahip olduğunu gösterir.

## $S^n$ küresi

$S^n = \{ \mathbf{x} \in \mathbb{R}^{n+1} : \lVert \mathbf{x} \rVert = 1 \}$ olsun ve koordinatlar $\mathbf{x} = (x^1, \dots, x^{n+1})$ olsun. Kürenin iki doğal atlası vardır. Stereografik atlasın iki haritası şunlardır:
$$ \varphi_N(\mathbf{x}) = \frac{(x^1, \dots, x^n)}{1 - x^{n+1}} , \qquad \varphi_S(\mathbf{x}) = \frac{(x^1, \dots, x^n)}{1 + x^{n+1}} , $$ {#eq:smf-stereo-n}
tersi ise @ex:smf-stereographic içindeki gibi $\varphi_N^{-1}(\mathbf{u}) = \big( 2\mathbf{u}, \lVert \mathbf{u} \rVert^2 - 1 \big)/\big( \lVert \mathbf{u} \rVert^2 + 1 \big)$'dir. Grafik atlasının $2n + 2$ haritası vardır. $i = 1, \dots, n + 1$ için $U_i^\pm = \{ \mathbf{x} \in S^n : \pm x^i > 0 \}$ bir açık yarım küre olsun ve $\gamma_i^\pm \colon U_i^\pm \to B^n$ dönüşümü $x^i$ koordinatını unutsun. Burada $B^n$, $\mathbb{R}^n$'nin açık birim yuvarıdır. Ters dönüşüm koordinatı geri koyar:
$$ (\gamma_i^\pm)^{-1}(u^1, \dots, u^n) = \big( u^1, \dots, u^{i-1}, \ \pm\sqrt{1 - \lVert \mathbf{u} \rVert^2}, \ u^i, \dots, u^n \big) . $$
@prop:smf-graph-charts gereğince her $\gamma_i^\pm$, $B^n$ üzerine bir homeomorfizmadır.

İki atlasın ortak bir özelliği vardır. Her harita, $\mathbb{R}^{n+1}$'nin bir açık kümesi üzerindeki pürüzsüz bir dönüşümün $S^n$'ye kısıtlamasıdır ve her ters harita, $\mathbb{R}^{n+1}$'e giden bir dönüşüm olarak pürüzsüzdür. Uyumluluk için bu yeterlidir.

::: lemma lem:smf-ambient-charts (Çevreleyen uzaydan gelen haritalar)
$M \subseteq \mathbb{R}^N$, alt uzay topolojisiyle topolojik bir $n$-manifold olsun. $(U, \varphi)$ ve $(V, \psi)$, $\varphi^{-1}$ ve $\psi^{-1}$ dönüşümleri $\mathbb{R}^N$'ye giden dönüşümler olarak pürüzsüz olan, $M$'nin haritaları olsun. Ayrıca $\varphi$ ve $\psi$, $\mathbb{R}^N$'nin $O_\varphi \supseteq U$ ve $O_\psi \supseteq V$ açık kümelerinde tanımlı pürüzsüz $\Phi$ ve $\Psi$ dönüşümlerinin kısıtlamaları olsun. O zaman iki harita pürüzsüz uyumludur.
:::

::: proof
$\varphi(U \cap V)$ açık kümesi üzerinde $\psi \circ \varphi^{-1} = \Psi \circ \varphi^{-1}$ olur, çünkü $\varphi^{-1}$ değerlerini $U \cap V \subseteq O_\psi$ içinde alır. Bu, pürüzsüz dönüşümlerin bileşkesidir, dolayısıyla pürüzsüzdür. Öbür geçiş dönüşümü için iki haritanın yerini değiştirin.
:::

::: theorem thm:smf-sphere (Küre üzerinde tek pürüzsüz yapı)
$S^n$'nin stereografik haritaları ve grafik haritaları birlikte pürüzsüz bir atlas oluşturur. Dolayısıyla stereografik atlas ve grafik atlası, $S^n$ üzerinde aynı pürüzsüz yapıyı, yani standart pürüzsüz yapıyı tanımlar.
:::

::: proof
@lem:smf-ambient-charts koşullarını kontrol ediyoruz. $\varphi_N$ için @eq:smf-stereo-n formülü $\mathbb{R}^{n+1}$'nin $\{ x^{n+1} < 1 \}$ açık kümesinde anlamlıdır ve orada pürüzsüzdür. Aynısı $\{ x^{n+1} > -1 \}$ üzerinde $\varphi_S$ için de geçerlidir. $\varphi_N^{-1}$ ters dönüşümü, paydası en az $1$ olan polinomların bir oranıdır, bu yüzden $\mathbb{R}^n$ üzerinde pürüzsüzdür. $\varphi_S^{-1}$ de öyledir. $\gamma_i^\pm$ haritası, bir koordinatı unutan, $\mathbb{R}^{n+1}$ üzerindeki doğrusal bir dönüşümün kısıtlamasıdır. Tersi $B^n$ üzerinde pürüzsüzdür, çünkü orada $1 - \lVert \mathbf{u} \rVert^2 > 0$'dır ve karekök $(0, \infty)$ üzerinde pürüzsüzdür. Dolayısıyla $2n + 4$ haritanın herhangi ikisi uyumludur ve haritalar $S^n$'yi örter. @thm:smf-maximal-atlas gereğince stereografik atlas, grafik atlası ve bunların birleşimi tek bir maksimal atlasta yer alır.
:::

İspat hiçbir geçiş dönüşümünü yazmadı. Doğrudan bir hesap yine de yararlıdır: bir kontrol olarak ve sayı kaynağı olarak. $n = 2$ alın. $\varphi_N^{-1}(\mathbf{u})$'nun üçüncü koordinatı $(\lVert \mathbf{u} \rVert^2 - 1)/(\lVert \mathbf{u} \rVert^2 + 1)$'dir ve bu, ancak ve ancak $\lVert \mathbf{u} \rVert > 1$ olduğunda pozitiftir. Yani $U_N$ ile $U_3^+$ üst yarım küresinin kesişimi, kuzey haritasında birim daire değil $\lVert \mathbf{u} \rVert > 1$ kümesidir ve orada $\gamma_3^+ \circ \varphi_N^{-1}(\mathbf{u}) = 2\mathbf{u}/(\lVert \mathbf{u} \rVert^2 + 1)$ olur. Yanlış tanım kümesi gibi bu türden hatalar kolayca yapılır ve bir bilgisayar testi onları bulur.

`examples/G4/atlas` paketi $S^2$'nin sekiz haritasını bu biçimde verir. Her sıralı ikili için @alg:smf-transition algoritmasını çalıştırır. $8 \cdot 7 = 56$ sıralı ikiliden tam $50$'sinde haritalar örtüşür: yalnızca karşılıklı grafik haritaları $U_i^+$ ve $U_i^-$ örtüşmez. Her kesişimde Jacobi determinantı, @thm:smf-sphere teoreminin öngördüğü gibi $0$'dan uzak kalır.

```go file=examples/G4/atlas/atlas.go region=charts
// Chart is a chart of S^2: its domain as a test on points of S^2, the map Phi to R^2, the inverse Inv, and a test
// for the points of R^2 in the image.
type Chart struct {
    Name  string
    In    func(p Vec3) bool
    Phi   func(p Vec3) Vec2
    Inv   func(u Vec2) Vec3
    Image func(u Vec2) bool
}

// North is the stereographic projection from the north pole (0, 0, 1), defined on S^2 minus that pole.
var North = Chart{
    Name: "north",
    In:   func(p Vec3) bool { return p[2] < 1-1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 - p[2]), p[1] / (1 - p[2])} },
    Inv: func(u Vec2) Vec3 {
        r := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (r + 1), 2 * u[1] / (r + 1), (r - 1) / (r + 1)}
    },
    Image: func(u Vec2) bool { return true },
}

// South is the stereographic projection from the south pole (0, 0, -1), defined on S^2 minus that pole.
var South = Chart{
    Name: "south",
    In:   func(p Vec3) bool { return p[2] > -1+1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 + p[2]), p[1] / (1 + p[2])} },
    Inv: func(u Vec2) Vec3 {
        r := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (r + 1), 2 * u[1] / (r + 1), (1 - r) / (r + 1)}
    },
    Image: func(u Vec2) bool { return true },
}

// Graph returns the graph chart of S^2 on the open hemisphere where the coordinate i has the sign s (+1 or -1). The
// chart forgets the coordinate i, and the inverse puts it back as s sqrt(1 - |u|^2).
func Graph(i int, s float64) Chart {
    keep := [2]int{(i + 1) % 3, (i + 2) % 3}
    if keep[0] > keep[1] {
        keep[0], keep[1] = keep[1], keep[0]
    }
    name := [3]string{"x", "y", "z"}[i]
    if s > 0 {
        name += "+"
    } else {
        name += "-"
    }
    return Chart{
        Name: name,
        In:   func(p Vec3) bool { return s*p[i] > 1e-9 },
        Phi:  func(p Vec3) Vec2 { return Vec2{p[keep[0]], p[keep[1]]} },
        Inv: func(u Vec2) Vec3 {
            var p Vec3
            p[keep[0]], p[keep[1]] = u[0], u[1]
            p[i] = s * math.Sqrt(1-u[0]*u[0]-u[1]*u[1])
            return p
        },
        Image: func(u Vec2) bool { return u[0]*u[0]+u[1]*u[1] < 1 },
    }
}

// GraphAtlas returns the six graph charts of S^2.
func GraphAtlas() []Chart {
    var out []Chart
    for i := 0; i < 3; i++ {
        out = append(out, Graph(i, 1), Graph(i, -1))
    }
    return out
}

// Inversion is the closed form u / |u|^2 of the transition map from the north chart to the south chart.
func Inversion(u Vec2) Vec2 {
    r := u[0]*u[0] + u[1]*u[1]
    return Vec2{u[0] / r, u[1] / r}
}
```

::: check chk:smf-examples
1. Rankı tam olarak $1$ olan $2 \times 2$ matrisler kümesi $M(2 \times 2, \mathbb{R})$'nin bir açık alt kümesi midir?
2. $T^3$ çarpımı, $S^1$'in iki açı haritasından kaç açı haritası alır ve boyutu kaçtır?
3. $S^2$ için $\gamma_3^+ \circ \varphi_S^{-1}(\mathbf{u})$ ifadesini hesaplayın ve tanımlı olduğu $\mathbf{u}$ kümesini bulun.
:::
