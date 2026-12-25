---
title: Vektör demetleri
source: content/G4-manifolds/06-vector-bundles/02-vbd-definition.md
source_hash: "9a6adb0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tanım, @sec:vbd-pictures içindeki iki özelliği ister: her noktanın üzerinde bir vektör uzayı ve küçük açık kümeler üzerinde, işlemlere uyan bir çarpım yapısı.

::: definition def:vbd-vector-bundle (Vektör demeti)
$M$ pürüzsüz bir manifold ve $k \ge 0$ bir tam sayı olsun. $M$ üzerinde $k$ rankında pürüzsüz bir **vektör demeti** (vector bundle), pürüzsüz ve örten bir $\pi \colon E \to M$ dönüşümü olan pürüzsüz bir $E$ manifoldudur ve şu koşulları sağlar:

1. her $E_p = \pi^{-1}(p)$ lifi $k$ boyutlu bir gerçek vektör uzayıdır;
2. $M$'nin her noktasının öyle bir açık $U$ komşuluğu vardır ki her $E_p$ lifini, $p \in U$, doğrusal bir izomorfizmayla $\{ p \} \times \mathbb{R}^k$ üzerine götüren bir $\Phi \colon \pi^{-1}(U) \to U \times \mathbb{R}^k$ difeomorfizması vardır.

$E$ manifoldu toplam uzay, $M$ taban ve $\pi$ izdüşümdür. Rankı $1$ olan bir demet bir doğru demetidir.
:::

::: lean def:vbd-vector-bundle
:::

::: definition def:vbd-trivialization (Yerel aşikârlaştırma)
@def:vbd-vector-bundle tanımındaki 2. koşulda olduğu gibi bir $\Phi$ dönüşümüne, $E$'nin $U$ üzerinde **yerel aşikârlaştırma**sı (local trivialization) denir. $\xi \in E_p$ için $\Phi(\xi) = (\pi(\xi), \Phi_p(\xi))$ yazarız. Böylece $\Phi_p \colon E_p \to \mathbb{R}^k$ doğrusal bir izomorfizmadır. Bütün $M$ üzerinde bir yerel aşikârlaştırma, global bir aşikârlaştırmadır.
:::

::: lean def:vbd-trivialization
:::

@fig:vbd-trivialization, üst üste binen aralıklar üzerinde aynı doğru demetinin iki yerel aşikârlaştırmasını çiziyor.

::: figure fig:vbd-trivialization {fig=g4-vbd-trivialization width=1.0}
$U_\alpha \cup U_\beta$ aralığı üzerinde, doğrulardan oluşan bir şerit olarak çizilen bir doğru demeti. (a) $U_\alpha$ üzerindeki $\Phi_\alpha$ aşikârlaştırması, $U_\alpha$ üzerindeki doğruları düşey yapar ve $\pm 1$ yüksekliklerini işaretler. (b) $U_\beta$ üzerindeki $\Phi_\beta$ aşikârlaştırması aynısını başka işaretlerle yapar. (c) Kesişimde $\Phi_\alpha$ içindeki yükseklik, $\Phi_\beta$ içindeki yüksekliğin $g_{\alpha\beta}(p)$ katıdır ve $g_{\alpha\beta}(p)$ çarpanı $p$ ile değişir.
:::

## İlk örnekler

::: example ex:vbd-product (Çarpım demetleri)
$\pi(p, v) = p$ ile $M \times \mathbb{R}^k$, rankı $k$ olan bir demettir ve birim dönüşüm global bir aşikârlaştırmadır. @ex:vbd-cylinder içindeki $E_0$ silindiri, $M = S^1$, $k = 1$ durumudur.
:::

::: example ex:vbd-tangent (Teğet ve kotanjant demetler)
$M$ pürüzsüz bir $n$-manifoldu ve $(U, \varphi) = (x^i)$ pürüzsüz bir harita olsun. Şu dönüşüm
$$ \Phi \Big( p, \sum_{i=1}^n v^i \frac{\partial}{\partial x^i}\Big|_p \Big) = \big( p, \, (v^1, \dots, v^n) \big) $$ {#eq:vbd-tangent-trivialization}
$\pi^{-1}(U) \subseteq TM$ kümesini $U \times \mathbb{R}^n$ üzerine götürür ve her teğet uzayda doğrusaldır. Ardından $\varphi \times \mathrm{id}$ uygulanırsa, $TM$'nin @eq:tgt-natural-chart doğal haritası elde edilir, dolayısıyla bu bir difeomorfizmadır. Böylece @thm:tgt-tangent-bundle gereğince $TM$, rankı $n$ olan bir vektör demetidir ve her harita bir yerel aşikârlaştırma verir. Aynı biçimde $\sum_i \xi_i \, dx^i|_p$ ifadesinin $(\xi_1, \dots, \xi_n)$ bileşenleri, $T^*M$'nin yerel aşikârlaştırmalarını verir (@def:tgt-cotangent-bundle).
:::

$E_1$ Möbius şeridinin @eq:vbd-mobius-chart yerel aşikârlaştırmaları vardır, ama şerit henüz pürüzsüz bir manifold değildir. Aşağıdaki @prop:vbd-mobius onu genel bir yapıyla pürüzsüz bir manifold yapar.

## Geçiş fonksiyonları

Üst üste binen kümeler üzerindeki iki yerel aşikârlaştırma, aynı lifi $\mathbb{R}^k$ ile iki yolla karşılaştırır. Tersinir gerçek $k \times k$ matrislerin grubunu $\mathrm{GL}(k, \mathbb{R})$ ile yazarız. Bu grup $\mathbb{R}^{k^2}$ içinde açık bir kümedir.

::: definition def:vbd-transition (Geçiş fonksiyonu)
$\Phi_\alpha$ ve $\Phi_\beta$, $E$'nin sırasıyla $U_\alpha$ ve $U_\beta$ üzerindeki yerel aşikârlaştırmaları olsun. $p \in U_\alpha \cap U_\beta$ için $\Phi_{\alpha, p} \circ \Phi_{\beta, p}^{-1}$ dönüşümü, $\mathbb{R}^k$'nin doğrusal bir izomorfizmasıdır. Bu dönüşümün $g_{\alpha\beta}(p)$ matrisi şöyle tanımlanır:
$$ \Phi_\alpha \circ \Phi_\beta^{-1}(p, v) = \big( p, \, g_{\alpha\beta}(p) \, v \big) , \qquad p \in U_\alpha \cap U_\beta , \ v \in \mathbb{R}^k . $$ {#eq:vbd-transition}
$g_{\alpha\beta} \colon U_\alpha \cap U_\beta \to \mathrm{GL}(k, \mathbb{R})$ dönüşümüne, $\Phi_\beta$'dan $\Phi_\alpha$'ya **geçiş fonksiyonu** (transition function) denir.
:::

::: lean def:vbd-transition
:::

Geçiş fonksiyonu pürüzsüzdür. $p$ noktasındaki $j$. sütunu, $\Phi_\alpha \circ \Phi_\beta^{-1}(p, \mathbf{e}_j)$ ifadesinin ikinci bileşenidir ve bu, $p$'nin pürüzsüz bir fonksiyonudur.

::: example ex:vbd-tangent-transition (TM'nin geçiş fonksiyonları)
$(U_\alpha, (x^i))$ ve $(U_\beta, (\tilde{x}^j))$ haritalar olsun ve aşikârlaştırmalar @eq:vbd-tangent-trivialization olsun. @eq:tgt-change-components gereğince $\tilde{x}$ haritasındaki $v^i$ bileşenleri, $x$ haritasında $\sum_i (\partial x^j/\partial \tilde{x}^i) \, v^i$ olur. Yani $TM$'nin $g_{\alpha\beta}(p)$ geçiş fonksiyonu, $\varphi_\alpha \circ \varphi_\beta^{-1}$ dönüşümünün $\varphi_\beta(p)$ noktasındaki Jacobi matrisidir. $T^*M$ için @eq:tgt-covector-change gereğince, bu matrisin devriğinin tersidir.
:::

$\varphi_N$ ve $\varphi_S$ stereografik haritalarıyla $TS^2$ için, $\varphi_N$'den $\varphi_S$'ye geçiş, @eq:smf-inversion terslemesinin Jacobi matrisidir. $\mathbf{u} = \varphi_N(p)$ ile bu matris şudur:
$$ g_{SN}(p) = D\Big( \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} \Big) = \frac{1}{\lVert \mathbf{u} \rVert^4} \big( \lVert \mathbf{u} \rVert^2 I - 2 \mathbf{u}\mathbf{u}^{\mathsf T} \big) . $$ {#eq:vbd-ts2-transition}
$\lVert \mathbf{u} \rVert = 1$ olan ekvatorda bu matris $I - 2\mathbf{u}\mathbf{u}^{\mathsf T}$'dir, yani $\mathbf{u}$'ya ortogonal doğruya göre yansımadır. @sec:vbd-clutching kısmında bundan bir dolanım sayısı okunur.

## Koçevrim koşulu

::: theorem thm:vbd-cocycle (Geçiş fonksiyonları ve koçevrim koşulu)
1. $(\Phi_\alpha)$, rankı $k$ olan bir vektör demetinin $U_\alpha$ kümeleri üzerindeki yerel aşikârlaştırmaları ve $g_{\alpha\beta}$ de geçiş fonksiyonları olsun. O zaman $p \in U_\alpha$ için $g_{\alpha\alpha}(p) = I$ olur ve şu eşitlik geçerlidir:
$$ g_{\alpha\beta}(p) \, g_{\beta\gamma}(p) = g_{\alpha\gamma}(p) , \qquad p \in U_\alpha \cap U_\beta \cap U_\gamma . $$ {#eq:vbd-cocycle}
2. Tersine, $(U_\alpha)$ pürüzsüz bir $n$-manifoldu $M$'nin açık bir örtüsü olsun ve $g_{\alpha\beta} \colon U_\alpha \cap U_\beta \to \mathrm{GL}(k, \mathbb{R})$ pürüzsüz dönüşümleri $g_{\alpha\alpha} = I$ ve @eq:vbd-cocycle koşullarını sağlasın. O zaman, $U_\alpha$ üzerinde yerel aşikârlaştırmaları $\Phi_\alpha$ olan ve geçiş fonksiyonları $g_{\alpha\beta}$ dönüşümleri olan, rankı $k$ olan bir $\pi \colon E \to M$ vektör demeti vardır.
:::

::: lean thm:vbd-cocycle
:::

@eq:vbd-cocycle kuralına **koçevrim koşulu** (cocycle condition) denir ve ona uyan bir $(g_{\alpha\beta})$ ailesi bir koçevrimdir. $\gamma = \alpha$ ile bu kural $g_{\alpha\beta} \, g_{\beta\alpha} = I$ verir, yani $g_{\beta\alpha}(p) = g_{\alpha\beta}(p)^{-1}$.

::: proof
1. $\Phi_\alpha \circ \Phi_\alpha^{-1}$ birim dönüşümdür ve $U_\alpha \cap U_\beta \cap U_\gamma$ üzerinde $(\Phi_\alpha \circ \Phi_\beta^{-1}) \circ (\Phi_\beta \circ \Phi_\gamma^{-1}) = \Phi_\alpha \circ \Phi_\gamma^{-1}$ olur. İki tarafın matrislerini karşılaştırın.

2. $p \in U_\alpha$ ve $v \in \mathbb{R}^k$ olan $(\alpha, p, v)$ üçlüleri üzerinde $(\beta, p, w) \sim (\alpha, p, g_{\alpha\beta}(p) w)$ olsun. Bu bağıntı, $g_{\alpha\alpha} = I$ olduğu için yansımalı, $g_{\beta\alpha} = g_{\alpha\beta}^{-1}$ olduğu için simetrik ve @eq:vbd-cocycle gereğince geçişkendir. $E$, $[\alpha, p, v]$ sınıflarının kümesi ve $\pi[\alpha, p, v] = p$ olsun. $E_p$ lifi, $p \in U_\alpha$ olan herhangi bir $\alpha$ üzerinden, $[\alpha, p, v] + [\alpha, p, w] = [\alpha, p, v + w]$ ile bir vektör uzayıdır. $g_{\alpha\beta}(p)$ doğrusal olduğu için bu, $\alpha$'ya bağlı değildir.

Her $\alpha$ için ve $M$'nin $V \subseteq U_\alpha$ olan her $(V, \varphi)$ haritası için, $\pi^{-1}(V)$ üzerinde $\psi[\alpha, p, v] = (\varphi(p), v)$ olsun. @thm:smf-chart-lemma teoreminin koşullarını, $\mathbb{R}^{n + k}$ içine giden bu dönüşümler için kontrol ederiz. Her $\psi$, $\varphi(V) \times \mathbb{R}^k$ açık kümesi üzerine birebir örtendir. Bir kesişimin görüntüsü açık olan $\varphi(V \cap V') \times \mathbb{R}^k$ kümesidir. $V' \subseteq U_\beta$ olan ikinci bir $\psi'$ dönüşümü için geçiş şudur:
$$ \psi' \circ \psi^{-1}(\mathbf{x}, v) = \big( \varphi' \circ \varphi^{-1}(\mathbf{x}), \ g_{\beta\alpha}(\varphi^{-1}(\mathbf{x})) \, v \big) , $$
ve bu pürüzsüzdür. $M$ ikinci sayılabilir olduğundan, sayılabilir çoklukta böyle $V$ kümesi $M$'yi örter. $E$'nin aynı lifteki iki noktası aynı tanım kümesinde yer alır ve farklı liflerdeki iki nokta, $M$ Hausdorff olduğundan, ayrık $V$ kümelerinin ters görüntülerinde yer alır. Böylece $E$, $n + k$ boyutlu pürüzsüz bir manifolddur.

Bu haritalarda $\pi$, $(\mathbf{x}, v) \mapsto \mathbf{x}$ ve ardından $\varphi^{-1}$ olur, dolayısıyla pürüzsüzdür. $\Phi_\alpha[\alpha, p, v] = (p, v)$ dönüşümü, $\pi^{-1}(U_\alpha)$ kümesinden $U_\alpha \times \mathbb{R}^k$ üzerine birebir örten bir dönüşümdür ve liflerde doğrusaldır. Haritalarda birim dönüşümdür, bu yüzden bir difeomorfizmadır. Son olarak $\Phi_\alpha \circ \Phi_\beta^{-1}(p, w) = \Phi_\alpha[\beta, p, w] = \Phi_\alpha[\alpha, p, g_{\alpha\beta}(p) w] = (p, g_{\alpha\beta}(p) w)$ olur.
:::

$TM$ için koçevrim koşulu zincir kuralıdır: $\varphi_\alpha \circ \varphi_\gamma^{-1}$ dönüşümünün Jacobi matrisi, $\varphi_\alpha \circ \varphi_\beta^{-1}$ ve $\varphi_\beta \circ \varphi_\gamma^{-1}$ dönüşümlerinin Jacobi matrislerinin çarpımıdır. Bunu $TS^2$ üzerinde sayısal olarak deneyebiliriz. Kürenin $\varphi_N$ ve $\varphi_S$ dışında altı grafik haritası da vardır: $x^i$ koordinatının işaretinin sabit olduğu yarım kürede bu koordinatı atın.

::: algorithm alg:vbd-cocycle (TS^2 için koçevrim koşulu)
Girdi: $S^2$'nin üç haritası $a$, $b$, $c$; her biri $\mathbb{R}^3$'ün açık bir kümesinde pürüzsüz olan bir $\varphi$ formülüyle ve tersi $\psi$ ile verilir; ortak tanım kümelerinden bir $p$ noktası.

1. Haritalardan iki tanesi için $g_{ba}(p) = D\varphi_b(p) \, D\psi_a(\varphi_a(p))$ değerini hesaplayın; bu, bir $2 \times 3$ matrisin bir $3 \times 2$ matrisle çarpımıdır. Zincir kuralı gereğince bu, $\varphi_b \circ \psi_a$ dönüşümünün $\varphi_a(p)$ noktasındaki Jacobi matrisidir.
2. $g_{ca}(p)$, $g_{cb}(p)$ ve $g_{ba}(p)$ değerlerini bu yolla hesaplayın.

Çıktı: @thm:vbd-cocycle teoreminin $0$ olduğunu söylediği $\lvert g_{ca}(p) - g_{cb}(p) \, g_{ba}(p) \rvert$ matrisinin en büyük elemanı.
:::

```go file=examples/G4/bundle/bundle.go region=cocycle
// Chart is a chart of S^2 with the derivatives that the transition functions of TS^2 need. Phi is the chart, given
// by a formula that is smooth on an open set of R^3, and DPhi is the 2 by 3 matrix of its derivative there. Psi is
// the inverse of the chart, and DPsi the 3 by 2 matrix of its derivative, whose columns span the tangent plane.
type Chart struct {
    Name string
    In   func(p Vec3) bool
    Phi  func(p Vec3) Vec2
    Psi  func(u Vec2) Vec3
    DPhi func(p Vec3) [2][3]float64
    DPsi func(u Vec2) [3][2]float64
}

// North is the stereographic chart (x, y)/(1 - z) from the north pole, defined off the north pole.
var North = Chart{
    Name: "N",
    In:   func(p Vec3) bool { return p[2] < 1-1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 - p[2]), p[1] / (1 - p[2])} },
    Psi: func(u Vec2) Vec3 {
        s := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (s + 1), 2 * u[1] / (s + 1), (s - 1) / (s + 1)}
    },
    DPhi: func(p Vec3) [2][3]float64 {
        d := 1 - p[2]
        return [2][3]float64{{1 / d, 0, p[0] / (d * d)}, {0, 1 / d, p[1] / (d * d)}}
    },
    DPsi: func(u Vec2) [3][2]float64 { return stereoInvD(u, 1) },
}

// South is the stereographic chart (x, y)/(1 + z) from the south pole, defined off the south pole.
var South = Chart{
    Name: "S",
    In:   func(p Vec3) bool { return p[2] > -1+1e-9 },
    Phi:  func(p Vec3) Vec2 { return Vec2{p[0] / (1 + p[2]), p[1] / (1 + p[2])} },
    Psi: func(u Vec2) Vec3 {
        s := u[0]*u[0] + u[1]*u[1]
        return Vec3{2 * u[0] / (s + 1), 2 * u[1] / (s + 1), (1 - s) / (s + 1)}
    },
    DPhi: func(p Vec3) [2][3]float64 {
        d := 1 + p[2]
        return [2][3]float64{{1 / d, 0, -p[0] / (d * d)}, {0, 1 / d, -p[1] / (d * d)}}
    },
    DPsi: func(u Vec2) [3][2]float64 { return stereoInvD(u, -1) },
}

// stereoInvD is the derivative of u -> (2u, e(|u|^2 - 1))/(|u|^2 + 1), the inverse of North for e = 1 and of
// South for e = -1.
func stereoInvD(u Vec2, e float64) [3][2]float64 {
    s := u[0]*u[0] + u[1]*u[1]
    q := (s + 1) * (s + 1)
    var d [3][2]float64
    for j := 0; j < 2; j++ {
        for i := 0; i < 2; i++ {
            d[i][j] = -4 * u[i] * u[j] / q
        }
        d[j][j] += 2 / (s + 1)
        d[2][j] = e * 4 * u[j] / q
    }
    return d
}

// Graph returns the graph chart of the hemisphere where the coordinate i has the sign s (1 or -1): it drops the
// coordinate i, and its inverse puts back s*sqrt(1 - |u|^2) in that place.
func Graph(i int, s float64) Chart {
    keep := [2]int{(i + 1) % 3, (i + 2) % 3}
    if keep[0] > keep[1] {
        keep[0], keep[1] = keep[1], keep[0]
    }
    var dphi [2][3]float64
    dphi[0][keep[0]], dphi[1][keep[1]] = 1, 1
    name := []string{"x", "y", "z"}[i] + map[bool]string{true: "+", false: "-"}[s > 0]
    return Chart{
        Name: name,
        In:   func(p Vec3) bool { return s*p[i] > 1e-9 },
        Phi:  func(p Vec3) Vec2 { return Vec2{p[keep[0]], p[keep[1]]} },
        Psi: func(u Vec2) Vec3 {
            var p Vec3
            p[keep[0]], p[keep[1]] = u[0], u[1]
            p[i] = s * math.Sqrt(1-u[0]*u[0]-u[1]*u[1])
            return p
        },
        DPhi: func(Vec3) [2][3]float64 { return dphi },
        DPsi: func(u Vec2) [3][2]float64 {
            var d [3][2]float64
            d[keep[0]][0], d[keep[1]][1] = 1, 1
            r := math.Sqrt(1 - u[0]*u[0] - u[1]*u[1])
            d[i][0], d[i][1] = -s*u[0]/r, -s*u[1]/r
            return d
        },
    }
}

// Transition returns the transition function g_ba(p) of TS^2 at a point p of the overlap of the charts a and b:
// the Jacobian matrix of Phi_b o Psi_a at Phi_a(p), as the product DPhi_b(p) DPsi_a(Phi_a(p)) by the chain rule.
// It sends the components of a tangent vector in the chart a to its components in the chart b.
func Transition(a, b Chart, p Vec3) Mat2 {
    db, da := b.DPhi(p), a.DPsi(a.Phi(p))
    var g Mat2
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            for k := 0; k < 3; k++ {
                g[i][j] += db[i][k] * da[k][j]
            }
        }
    }
    return g
}

// Mul returns the product AB.
func Mul(A, B Mat2) Mat2 {
    var C Mat2
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            C[i][j] = A[i][0]*B[0][j] + A[i][1]*B[1][j]
        }
    }
    return C
}

// CocycleDefect returns the largest entry of |g_ca(p) - g_cb(p) g_ba(p)| at a point p of the three charts, which
// the cocycle condition says is 0.
func CocycleDefect(a, b, c Chart, p Vec3) float64 {
    lhs, rhs := Transition(a, c, p), Mul(Transition(b, c, p), Transition(a, b, p))
    d := 0.0
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            d = math.Max(d, math.Abs(lhs[i][j]-rhs[i][j]))
        }
    }
    return d
}

// InversionJacobian is the closed form of the transition from North to South, the Jacobian of u -> u/|u|^2:
// (|u|^2 I - 2 u u^T)/|u|^4.
func InversionJacobian(u Vec2) Mat2 {
    s := u[0]*u[0] + u[1]*u[1]
    var g Mat2
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            g[i][j] = -2 * u[i] * u[j] / (s * s)
        }
        g[i][i] += 1 / s
    }
    return g
}
```

`TestCocycle` testi, $x^+, y^+, z^+$ grafik haritalarının, $x^-, y^+, z^-$ haritalarının ve $z^-, x^+, y^-$ haritalarının, ayrıca $\varphi_N, \varphi_S$ ve $x^+$ haritalarının üçlü kesişimlerinin her birinde $1000$ rastgele nokta seçer. En büyük sapmalar yaklaşık $4 \times 10^{-14}$, $6 \times 10^{-14}$, $5 \times 10^{-14}$ ve $5 \times 10^{-15}$'tir; bunlar yuvarlama hatalarıdır. Yanlış sıradaki çarpım, yani $g_{ba} \, g_{cb}$, bir test noktasında $g_{ca}$'dan $10^{-3}$'ten fazla sapar. `TestStereographicTransition` testi, $g_{SN}$'yi @eq:vbd-ts2-transition kapalı formülüyle karşılaştırır.

## Demet dönüşümleri

::: definition def:vbd-bundle-map (Demet homomorfizması)
$\pi \colon E \to M$ ve $\pi' \colon E' \to M'$ vektör demetleri olsun. Pürüzsüz bir $f \colon M \to M'$ dönüşümü üzerinde bir **demet homomorfizması** (bundle homomorphism), $\pi' \circ F = f \circ \pi$ koşulunu sağlayan ve her lifte, $E_p \to E'_{f(p)}$ dönüşümü olarak, doğrusal olan pürüzsüz bir $F \colon E \to E'$ dönüşümüdür. $M' = M$ ve $f = \mathrm{id}$ olduğunda bu, $M$ üzerinde bir demet homomorfizmasıdır. Bir demet izomorfizması, tersi de bir demet homomorfizması olan, $M$ üzerinde bir demet homomorfizmasıdır. İzomorf demetler $E \cong E'$ ile yazılır.
:::

::: lean def:vbd-bundle-map
:::

$U$ üzerindeki yerel aşikârlaştırmalarda, $M$ üzerinde bir demet homomorfizması, $U$'dan $k' \times k$ matrislerine giden pürüzsüz bir $A$ dönüşümü için $(p, v) \mapsto (p, A(p) v)$ biçimindedir.

::: lemma lem:vbd-fibrewise-iso (Liflerde izomorfizmalar) {lean="none: this library has not stated it yet"}
Her lifte doğrusal bir izomorfizma olan, $M$ üzerindeki bir $F \colon E \to E'$ demet homomorfizması bir demet izomorfizmasıdır.
:::

::: proof
$F$ birebir örtendir ve tersi her lifte doğrusaldır. Her noktanın yakınında, $E$'nin $\Phi$ ve $E'$'nin $\Phi'$ yerel aşikârlaştırmalarını aynı $U$ kümesi üzerinde seçin. O zaman $A(p)$ tersinir olmak üzere $\Phi' \circ F \circ \Phi^{-1}(p, v) = (p, A(p) v)$ ve $\Phi \circ F^{-1} \circ \Phi'^{-1}(p, w) = (p, A(p)^{-1} w)$ olur. Cramer kuralı gereğince $A(p)^{-1}$'in elemanları pürüzsüzdür, dolayısıyla $F^{-1}$ pürüzsüzdür.
:::

Bir örtü üzerindeki iki koçevrim, pürüzsüz $\lambda_\alpha \colon U_\alpha \to \mathrm{GL}(k, \mathbb{R})$ dönüşümleri için $g'_{\alpha\beta} = \lambda_\alpha \, g_{\alpha\beta} \, \lambda_\beta^{-1}$ olduğunda izomorf demetler verir: $[\alpha, p, v] \mapsto [\alpha, p, \lambda_\alpha(p) v]$ dönüşümleri bir araya gelerek bir izomorfizma oluşturur. $\Phi_\alpha$ aşikârlaştırmaları olan bir $E$ demeti, $\xi \mapsto [\alpha, \pi(\xi), \Phi_{\alpha, \pi(\xi)}(\xi)]$ ile, geçiş fonksiyonlarından @thm:vbd-cocycle teoreminin kurduğu demete izomorftur. Dolayısıyla o demet, izomorfizma farkıyla tektir.

::: proposition prop:vbd-mobius (Möbius demeti) {lean="none: this library has not stated it yet"}
$S^1$'i $U_1 = S^1 \setminus \{ (1, 0) \}$ ve $U_2 = S^1 \setminus \{ (-1, 0) \}$ ile örtün. Kesişimleri, çemberin açık üst yarısı $A$ ile açık alt yarısı $B$'nin birleşimidir. Şunu alın:
$$ g_{12} = 1 \ \text{şu kümede: } A , \qquad g_{12} = -1 \ \text{şu kümede: } B , $$ {#eq:vbd-mobius-cocycle}
$g_{21} = g_{12}^{-1} = g_{12}$ ve $g_{11} = g_{22} = 1$ olsun. Bu bir koçevrimdir ve demeti $E_1$ Möbius şerididir: $t_0 = 0$ ve $t_0 = -\pi$ için @eq:vbd-mobius-chart dönüşümleri, geçiş fonksiyonu bu olan yerel aşikârlaştırmalardır. Sabit $1$ koçevrimi $E_0$ silindirini verir. Bu iki demet izomorf değildir.
:::

::: proof
İki küme olduğunda, her indis üçlüsünde bir indis tekrar eder ve @eq:vbd-cocycle koşulu $g_{12} g_{21} = 1$ eşitliğine iner; bu eşitlik doğrudur. $\Phi_1$ ve $\Phi_2$, $t_0 = 0$ ve $t_0 = -\pi$ için @eq:vbd-mobius-chart dönüşümleri olsun ve sırasıyla $U_1$ ve $U_2$ üzerinde olsun. $A$ üzerindeki bir $[t, v]$ noktasının açısı $t \in (0, \pi)$'dir ve bu açı hem $(0, 2\pi)$ hem de $(-\pi, \pi)$ aralığındadır. Bu yüzden $\Phi_1$ ve $\Phi_2$ ikisi de $v$ yüksekliğini verir ve $g_{12} = 1$ olur. $B$ üzerindeki bir noktanın $\Phi_1$ için açısı $t \in (\pi, 2\pi)$'dir. $\Phi_2$ için onu $[t - 2\pi, -v]$ olarak yazmamız gerekir ve burada $t - 2\pi \in (-\pi, 0)$'dır. Böylece $\Phi_1 \circ \Phi_2^{-1}(p, w) = (p, -w)$ ve $g_{12} = -1$ olur. $E_1$'e, $p \in U_i$ için $[t, v]$ noktasını $[i, p, \Phi_{i, p}[t, v]]$ noktasına götüren birebir örten dönüşüm aracılığıyla, @thm:vbd-cocycle teoremindeki demetin pürüzsüz yapısını veririz. $U_1$ ve $U_2$ üzerindeki $(p, v) \mapsto (p, v)$ aşikârlaştırmalarının geçiş fonksiyonu $1$'dir, dolayısıyla sabit koçevrim $E_0$'ı verir. Bir $E_0 \to E_1$ izomorfizması, $(p, 1)$ kesitini $E_1$'in hiçbir yerde sıfır olmayan bir kesitine taşırdı. @ex:vbd-mobius-section bunun olamayacağını gösterir.
:::

@fig:vbd-mobius-cocycle yapıştırmayı gösteriyor: her yay üzerinde bir tane olmak üzere iki şerit; $A$ üzerinde düz, $B$ üzerinde ters çevrilerek yapıştırılmıştır.

::: figure fig:vbd-mobius-cocycle {fig=g4-vbd-mobius-cocycle width=1.0}
@eq:vbd-mobius-cocycle koçevriminden Möbius şeridi. (a) $U_1 \times \mathbb{R}$ ve $U_2 \times \mathbb{R}$ şeritleri, $(0, 2\pi)$ ve $(-\pi, \pi)$ açı yayları üzerinde iki dikdörtgen olarak. Üst yarı $A$ üzerinde yükseklikler uyuşur. Alt yarı $B$ üzerinde bir şeridin $v$ yüksekliği, öbür şeridin $-v$ yüksekliğiyle yapıştırılır. (b) Ortaya çıkan şerit, (a) panelindeki işaretli yüksekliklerle.
:::

::: check chk:vbd-definition
1. $\Phi_\alpha$ ve $\Phi_\beta$, bir doğru demetinin $U$ üzerindeki aşikârlaştırmaları olsun ve her lifte $\Phi_\beta = 2\Phi_\alpha$ olsun. $g_{\alpha\beta}$ nedir?
2. @eq:vbd-ts2-transition içindeki $g_{SN}$'yi $\mathbf{u} = (2, 0)$ için bulun ve determinantının $-1/\lVert \mathbf{u} \rVert^4$ olduğunu kontrol edin.
3. @prop:vbd-mobius içindeki örtüde $g_{12} = -1$ ($A$ üzerinde) ve $g_{12} = 1$ ($B$ üzerinde) olsun. Bu hangi demettir?
:::
