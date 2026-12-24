---
title: Batırmalar ve Hopf dönüşümü
source: content/G4-manifolds/03-submersions-immersions/06-sie-submersions.md
source_hash: "c25d615d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $\pi \colon M \to N$ batırması yerel olarak $(\mathbf{x}, \mathbf{y}) \mapsto \mathbf{x}$ izdüşümüdür. Bu kısım üç sonuç çıkarır: yerel kesitler vardır, batırmalar açık dönüşümlerdir ve $N$'den çıkan pürüzsüz dönüşümler $M$ üzerinde test edilebilir. Sonra, lifleri çember olan bir batırma olan $S^3 \to S^2$ Hopf dönüşümünü inceler.

## Yerel kesitler

::: theorem thm:sie-submersion-sections (Yerel kesitler) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
Pürüzsüz bir $\pi \colon M \to N$ dönüşümü ancak ve ancak her $p \in M$ noktası $\pi$'nin pürüzsüz bir yerel kesitinin görüntüsünde bulunuyorsa bir batırmadır. Böyle bir kesit, $\pi(p)$ noktasını içeren bir $V$ açık kümesi üzerinde tanımlı, $\pi \circ \sigma = \mathrm{id}_V$ ve $\sigma(\pi(p)) = p$ koşullarını sağlayan pürüzsüz bir $\sigma \colon V \to M$ dönüşümüdür.
:::

::: proof
$\pi$ bir batırma ve $p \in M$ olsun. @cor:sie-local-forms gereğince, $p$ noktasında bir $(U, \varphi)$ haritası ve $\pi(p)$ noktasında $\pi(U) \subseteq V_0$ olacak biçimde bir $(V_0, \psi)$ haritası vardır ve bu haritalarda $\psi \circ \pi \circ \varphi^{-1}(\mathbf{x}, \mathbf{y}) = \mathbf{x}$ olur. Burada $\mathbf{x} \in \mathbb{R}^n$ ve $\mathbf{y} \in \mathbb{R}^{m-n}$'dir. Bir ötelemeden sonra $\varphi(p) = \mathbf{0}$ olur. $U$'yu küçültelim ki $\varphi(U) = A \times B$, $\mathbf{0}$ çevresindeki açık yuvarların çarpımı olsun. $\psi(\pi(p)) = \mathbf{0}$ noktası $A$ içinde olduğundan $V = \psi^{-1}(A)$ kümesi $\pi(p)$ noktasının açık bir komşuluğudur. Şunu tanımlayalım:
$$ \sigma(q) = \varphi^{-1}\big( \psi(q), \mathbf{0} \big) , \qquad q \in V . $$
Bu dönüşüm pürüzsüzdür, $\sigma(\pi(p)) = \varphi^{-1}(\mathbf{0}) = p$ olur ve $\psi(\pi(\sigma(q))) = \psi(q)$ olduğundan $\pi(\sigma(q)) = q$ bulunur.

Tersine, $\sigma$ bir yerel kesit olsun ve $\sigma(\pi(p)) = p$ sağlansın. Zincir kuralına göre $T_{\pi(p)}N$ üzerinde $d\pi_p \circ d\sigma_{\pi(p)} = \mathrm{id}$ olur. Yani $d\pi_p$ örtendir.
:::

@fig:sie-section içindeki resim, $\mathbb{R}^2$'den $\mathbb{R}$ üzerine $F(x, y) = x + y^2/4$ batırmasının bir yerel kesitini gösterir. Kesit, $p$ noktasından geçen ve $p$ yakınındaki her seviye eğrisini bir kez kesen bir eğridir.

::: figure fig:sie-section {fig=g4-sie-section width=1.0}
Bir yerel kesit. (a) $F(x, y) = x + y^2/4$ batırmasının $x + y^2/4 = c$ seviye eğrileri ve $p = (0.5, 1)$ noktasından geçen, $p$ yakınındaki her seviye eğrisini bir kez kesen, $F(\sigma(c)) = c$ koşulunu sağlayan bir $\sigma$ eğrisi. (b) $\sigma$'nın tanım kümesi, $F(p) = 0.75$ çevresinde bir aralık.
:::

::: proposition prop:sie-open-map (Batırmalar açık dönüşümlerdir) {lean="none: the proof needs the theorem on local sections of a submersion, which this library has not stated yet"}
Bir $\pi \colon M \to N$ batırması açık kümeleri açık kümelere gönderir. $M$ kompaktsa ve boş değilse, $N$ de bağlantılıysa, bir $\pi \colon M \to N$ batırması örtendir ve $N$ kompakttır.
:::

::: proof
$W \subseteq M$ açık ve $p \in W$ olsun. $\sigma(\pi(p)) = p$ olan bir $\sigma \colon V \to M$ yerel kesiti alalım. $\sigma^{-1}(W)$ kümesi açıktır, $\pi(p)$ noktasını içerir ve $\pi(W)$ içinde kalır, çünkü $q = \pi(\sigma(q))$ ve $\sigma(q) \in W$'dir. Yani $\pi(W)$ açıktır. $M$ kompaktsa $\pi(M)$ kompakttır, dolayısıyla Hausdorff uzayı $N$ içinde kapalıdır, ayrıca açıktır. $N$ bağlantılıysa ve $M$ boş değilse $\pi(M) = N$ olur.
:::

Dolayısıyla boş olmayan kompakt bir manifoldun $\mathbb{R}^n$ içine ($n \ge 1$) batırması yoktur, çünkü $\mathbb{R}^n$ bağlantılıdır ve kompakt değildir. Özel olarak, boş olmayan kompakt bir manifold üzerindeki her pürüzsüz fonksiyonun bir kritik noktası vardır. Bu, bir maksimumun varlığından da çıkar.

## Bir bölümden çıkan dönüşümler

Örten bir batırma bölüm dönüşümü gibi davranır ve hedefinden çıkan pürüzsüz dönüşümler yukarıda test edilebilir.

::: corollary cor:sie-characteristic (Bir batırma üzerinden pürüzsüz dönüşümler) {lean="none: the proof needs the theorem on local sections of a submersion, which this library has not stated yet"}
$\pi \colon M \to N$ örten bir batırma ve $P$ bir manifold olsun.

1. Bir $G \colon N \to P$ dönüşümü ancak ve ancak $G \circ \pi$ pürüzsüz ise pürüzsüzdür.
2. $F \colon M \to P$ pürüzsüzse ve her $\pi^{-1}(q)$ lifi üzerinde sabitse, $G \circ \pi = F$ olacak biçimde tek bir pürüzsüz $G \colon N \to P$ dönüşümü vardır.
:::

::: proof
$G$ pürüzsüzse $G \circ \pi$ de pürüzsüzdür. Tersine, $G \circ \pi$ pürüzsüz ve $q \in N$ olsun. $\pi$ örten olduğundan bir $p$ için $q = \pi(p)$ olur. $V \ni q$ üzerinde bir $\sigma$ yerel kesiti alalım. $V$ üzerinde $G = G \circ \pi \circ \sigma$ olur ve bu pürüzsüz dönüşümlerin bileşkesidir. Yani $G$ her noktanın yakınında pürüzsüzdür.

Madde 2 için, $\pi(p) = q$ olan herhangi bir $p$ ile $G(q) = F(p)$ tanımlayalım. $F$ lif üzerinde sabit olduğundan bu, $p$'nin seçimine bağlı değildir ve $G \circ \pi = F$ olur. $\pi$ örten olduğundan böyle başka bir dönüşüm yoktur ve 1. madde gereğince bu dönüşüm pürüzsüzdür.
:::

$\pi \colon S^2 \to \mathbb{R}P^2$ bölüm dönüşümü örten bir batırmadır, çünkü @prop:tgt-double-cover gereğince yerel bir difeomorfizmadır. $S^2$'den $\mathbb{R}^6$'ya giden $F(x, y, z) = (x^2, y^2, z^2, xy, yz, zx)$ dönüşümü $\mathbf{p}$ ve $-\mathbf{p}$ noktalarında aynı değeri alır. @cor:sie-characteristic gereğince bu, pürüzsüz bir $G \colon \mathbb{R}P^2 \to \mathbb{R}^6$ dönüşümü verir.

## Hopf dönüşümü

$\mathbb{C}^2 = \mathbb{R}^4$ noktalarını $z_1 = x_1 + i x_2$ ve $z_2 = x_3 + i x_4$ olmak üzere $(z_1, z_2)$ ile, $\mathbb{R}^3$ noktalarını ise $w \in \mathbb{C}$ ve $h \in \mathbb{R}$ olmak üzere $(w, h)$ ile yazalım. $S^3$ küresi $|z_1|^2 + |z_2|^2 = 1$ kümesidir. Şu dönüşüme **Hopf dönüşümü** (Hopf map) denir:
$$ H \colon S^3 \to S^2 , \qquad H(z_1, z_2) = \big( 2 z_1 \bar{z}_2, \; |z_1|^2 - |z_2|^2 \big) . $$ {#eq:sie-hopf}
Bu, bir $\mathbb{R}^4 \to \mathbb{R}^3$ polinom dönüşümünün kısıtlamasıdır, bu yüzden $S^3$ üzerinde pürüzsüzdür.

::: proposition prop:sie-hopf-map (Hopf dönüşümü) {lean="none: this library has not stated it yet"}
$H$ dönüşümü $S^2$ içinde değer alır, örten bir batırmadır ve $(z_1, z_2)$ noktasından geçen lif $\{ (\lambda z_1, \lambda z_2) : |\lambda| = 1 \}$ çemberidir.
:::

::: proof
*$S^2$ içinde değerler.* $|2 z_1 \bar{z}_2|^2 + (|z_1|^2 - |z_2|^2)^2 = (|z_1|^2 + |z_2|^2)^2 = 1$.

*Bir haritada formül.* $\varphi_N(w, h) = w/(1 - h)$, @eq:smf-stereographic içindeki stereografik harita olsun; bu harita $S^2$'den $N = (0, 1)$ kuzey kutbu çıkarılınca kalan küme üzerinde tanımlıdır ve burada karmaşık değerlerle yazılmıştır. $S^3$ üzerinde $1 - h = 1 - |z_1|^2 + |z_2|^2 = 2|z_2|^2$ olur. Böylece $\{ z_2 \ne 0 \} = H^{-1}(S^2 \setminus \{N\})$ açık kümesi üzerinde şu eşitlik sağlanır:
$$ \varphi_N \circ H(z_1, z_2) = \frac{2 z_1 \bar{z}_2}{2 |z_2|^2} = \frac{z_1}{z_2} . $$ {#eq:sie-hopf-chart}
Aynı biçimde, $\varphi_S(w, h) = w/(1 + h)$ ve $1 + h = 2|z_1|^2$ ile $\{ z_1 \ne 0 \}$ üzerinde $\varphi_S \circ H = \bar{z}_2/\bar{z}_1$ buluruz.

*Lifler.* Önce, $\lambda \bar\lambda = 1$ olduğundan $|\lambda| = 1$ için $H(\lambda z) = H(z)$ olur. $H(z) = H(z')$ olsun. Üçüncü koordinatlar ve $|z_1|^2 + |z_2|^2 = 1$ koşulu $|z_1| = |z_1'|$ ve $|z_2| = |z_2'|$ verir. $z_2 \ne 0$ ise @eq:sie-hopf-chart gereğince $z_1/z_2 = z_1'/z_2'$ olur, dolayısıyla $\lambda = z_2'/z_2$ ile $z' = \lambda z$ ve $|\lambda| = 1$ bulunur. $z_2 = 0$ ise $z_2' = 0$ olur ve $\lambda = z_1'/z_1$ ile $z' = \lambda z$ elde edilir.

*Örtenlik.* $H(1, 0) = N$ olur ve $a \in \mathbb{C}$ için $(a, 1)/\sqrt{1 + |a|^2}$ noktası, @eq:sie-hopf-chart gereğince $\varphi_N^{-1}(a)$ noktasına gider.

*Batırma.* $z \in S^3$ ve $z_2 \ne 0$ olsun. $\mathbf{v} = (-\bar{z}_2, \bar{z}_1)$ ve $i\mathbf{v}$ vektörleri $\mathbb{R}^4$ içinde $z$'ye ortogonaldir, yani $T_z S^3 = z^\perp$ içinde yer alırlar. $f(z) = z_1/z_2$ fonksiyonu $\mathbb{C}^2$'nin $z_2 \ne 0$ açık kümesi üzerinde pürüzsüzdür ve bir $(a, b)$ vektörü boyunca türevi $(a z_2 - z_1 b)/z_2^2$'dir. $c \in \mathbb{C}$ ve $c\mathbf{v}$ vektörü için bu formül şunu verir:
$$ \frac{-c \bar{z}_2 z_2 - z_1 c \bar{z}_1}{z_2^2} = -\frac{c}{z_2^2} . $$
$c$, $\mathbb{C}$ üzerinde dolaşırken bu değerler $\mathbb{C} = \mathbb{R}^2$'yi doldurur. Yani $\varphi_N \circ H$'nin $z$ noktasındaki diferansiyeli örtendir ve $H$, $z$ noktasında bir batırmadır. $z_2 = 0$ olan noktalarda $z_1 \ne 0$ olur ve $\bar{z}_2/\bar{z}_1$ ile aynı hesap $\bar{c}/\bar{z}_1^2$ değerlerini verir. Bunlar da $\mathbb{C}$'yi doldurur.
:::

Lifin $iz$ yönü, $z$ noktasındaki üçüncü teğet vektördür ve $dH_z(iz) = 0$ olur. $T_zS^3$'ün $iz, \mathbf{v}, i\mathbf{v}$ ortonormal tabanında $dH_z$'nin matrisinin bir sütunu sıfırdır ve diğer iki sütun uzunluğu $2$ olan ortogonal vektörlerdir.

Lifleri görmek için, $S^3$'ten $(0, i)$ noktasını çıkarıp $(x_1, x_2, x_3, x_4) \mapsto (x_1, x_2, x_3)/(1 - x_4)$ stereografik dönüşümüyle $\mathbb{R}^3$'e izdüşürelim. $S^3$ içindeki bir çember, $\mathbb{R}^3$ içinde bir çembere gider. $(0, i)$ noktasından geçiyorsa bir doğruya gider. $N$ üzerindeki lif $\{ (e^{it}, 0) \}$ kümesidir ve $(x_1, x_2)$ düzleminin birim çemberine gider. Güney kutbu üzerindeki lif $\{ (0, e^{it}) \}$ kümesidir, $(0, i)$ noktasından geçer ve $x_3$ eksenine gider. @fig:sie-hopf içindeki resim bu ikisini ve bir enlem çemberinin altı noktası üzerindeki lifleri gösterir. Herhangi iki lif birbirine bir kez halka gibi geçmiştir: biri ötekinin sınırladığı diskin içinden geçer.

::: figure fig:sie-hopf {fig=g4-sie-hopf width=1.0}
Hopf dönüşümü. (a) $S^2$ üzerinde kuzey kutbu, güney kutbu ve $30^\circ$ kuzey enlem çemberi üzerindeki altı nokta. (b) Bunların $S^3$ içindeki lifleri, stereografik izdüşümle $\mathbb{R}^3$ içinde çizilmiş. Kuzey kutbu üzerindeki lif birim çemberdir, güney kutbu üzerindeki lif düşey eksendir ve diğer altısı birim çemberin çevresindeki bir simit üzerinde durur. Bunlardan herhangi ikisi birbirine halka gibi geçmiştir.
:::

Hopf dönüşümü bir ailenin ilk örneğidir. $S^{2n+1} \subseteq \mathbb{C}^{n+1}$ küresi $z \mapsto [z]$ ile karmaşık projektif uzay üzerine gider ve lifler yine $\lambda z$ çemberleridir. $n = 1$ için $\mathbb{C}P^1$, $S^2$ küresidir ve $z_1/z_2$ haritası üzerinden dönüşüm $H$'dir. $S^n \to \mathbb{R}P^n$ bölüm dönüşümü, $\pm\mathbf{p}$ gibi iki noktalı lifleri olan gerçek benzeridir.

## Hopf dönüşümünün diferansiyelini hesaplamak

Aşağıdaki algoritma, önermeyi $S^3$ üzerindeki rastgele noktalarda sayısal olarak kontrol eder.

::: algorithm alg:sie-hopf (Hopf dönüşümünün diferansiyeli)
Girdi: $S^3$'ün bir $z = (z_1, z_2)$ noktası ve bir $h$ adımı.

1. $T_zS^3$'ün $iz$, $\mathbf{v} = (-\bar{z}_2, \bar{z}_1)$, $i\mathbf{v}$ tabanını $\mathbb{R}^4$ vektörleri olarak oluşturun.
2. Her $\mathbf{u}$ taban vektörü için $dH_z(\mathbf{u}) = J\mathbf{u}$ değerini hesaplayın. Burada $J$, @eq:sie-hopf polinom formülünün $\mathbb{R}^4$ üzerindeki $3 \times 4$ Jacobi matrisidir ve @alg:tgt-pushforward içindeki gibi $h$ adımlı merkezî farklarla bulunur.
3. Üç sonucu $3 \times 3$ bir matrisin sütunları olarak yazın ve tekil değerlerini @alg:sie-rank ile hesaplayın.

Çıktı: $dH_z$'nin matrisi ve tekil değerleri.
:::

```go file=examples/G4/rank/rank.go region=hopf
// Hopf returns the Hopf map of the point (z1, z2) of S^3 in C^2: the point (2 z1 conj(z2), |z1|^2 - |z2|^2) of
// S^2 in C x R = R^3.
func Hopf(z1, z2 complex128) [3]float64 {
    w := 2 * z1 * cmplx.Conj(z2)
    a, b := cmplx.Abs(z1), cmplx.Abs(z2)
    return [3]float64{real(w), imag(w), a*a - b*b}
}

// HopfReal is the Hopf map as a map from R^4 to R^3, with z1 = x0 + i x1 and z2 = x2 + i x3. Its formula makes
// sense on all of R^4, so tangent.Jacobian can differentiate it.
func HopfReal(x []float64) []float64 {
    p := Hopf(complex(x[0], x[1]), complex(x[2], x[3]))
    return p[:]
}

// Fibre returns the point e^{it} (z1, z2) of the fibre of the Hopf map through (z1, z2).
func Fibre(z1, z2 complex128, t float64) (complex128, complex128) {
    e := cmplx.Exp(complex(0, t))
    return e * z1, e * z2
}

// TangentBasis returns an orthonormal basis of the tangent space of S^3 at (z1, z2), as vectors of R^4: the
// direction i z of the fibre, then w = (-conj(z2), conj(z1)) and i w, which span the complex line orthogonal to z.
func TangentBasis(z1, z2 complex128) [3][]float64 {
    vec := func(a, b complex128) []float64 { return []float64{real(a), imag(a), real(b), imag(b)} }
    w1, w2 := -cmplx.Conj(z2), cmplx.Conj(z1)
    return [3][]float64{vec(1i*z1, 1i*z2), vec(w1, w2), vec(1i*w1, 1i*w2)}
}

// HopfDifferential returns the 3 x 3 matrix of dH at (z1, z2) in the basis TangentBasis of the tangent space of
// S^3 and the standard basis of R^3.
func HopfDifferential(z1, z2 complex128) [][]float64 {
    x := []float64{real(z1), imag(z1), real(z2), imag(z2)}
    basis := TangentBasis(z1, z2)
    out := make([][]float64, 3)
    for i := range out {
        out[i] = make([]float64, 3)
    }
    for j, v := range basis {
        col := tangent.Pushforward(HopfReal, x, v, 1e-6)
        for i := 0; i < 3; i++ {
            out[i][j] = col[i]
        }
    }
    return out
}
```

$S^3$ üzerindeki $200$ rastgele noktada testler $|H(z)| = 1$ eşitliğini $10^{-12}$ duyarlıkla, $H$'nin $e^{it}z$ lifi boyunca sabit olduğunu ve tekil değerlerin $2, 2, 0$ olduğunu $10^{-6}$ duyarlıkla bulur. Yani @prop:sie-hopf-map içinde söylendiği gibi rank her noktada $2$'dir.

::: check chk:sie-submersions
1. $H(1/\sqrt{2}, i/\sqrt{2})$ değerini hesaplayın.
2. $\mathbb{R}^2 \to \mathbb{R}$, $(x, y) \mapsto x$ izdüşümünün $S^1$ çemberine kısıtlaması bir batırma mıdır?
3. @prop:sie-open-map yardımıyla $S^2$'nin $S^1 \times \mathbb{R}$ üzerine bir batırması olmadığını gösterin.
:::
