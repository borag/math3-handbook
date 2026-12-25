---
title: Regüler değerler ve seviye kümeleri
source: content/G4-manifolds/03-submersions-immersions/05-sie-level-sets.md
source_hash: "ae03eb25"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2, $\mathbb{R}^m$ üzerindeki pürüzsüz bir dönüşümün $\mathbf{G} = \mathbf{c}$ seviye kümesinin, her regüler nokta civarında pürüzsüz bir yüzey olduğunu ispatlamıştı (@def:regular-value, @prop:tangent-space-kernel). Bu kısım aynı sonucu manifoldlar arasındaki pürüzsüz dönüşümler için ispatlar ve seviye kümesinin gömülü bir altmanifold olduğu sonucuna varır. Bu sonuç örneklerin ana kaynağıdır: küreler, ortogonal gruplar ve özel doğrusal grup birkaç satırda ortaya çıkar.

## Kritik noktalar ve regüler değerler

::: definition def:sie-critical-point (Kritik noktalar ve kritik değerler)
$F \colon M \to N$ pürüzsüz bir dönüşüm olsun. $dF_p \colon T_pM \to T_{F(p)}N$ örten değilse $p \in M$ noktasına bu **pürüzsüz dönüşümün kritik noktası** (critical point of a smooth map), $dF_p$ örten ise $F$'nin bir regüler noktası denir. $F^{-1}(c)$ seviye kümesi bir kritik nokta içeriyorsa $c \in N$ noktasına bu **pürüzsüz dönüşümün kritik değeri** (critical value of a smooth map) denir.
:::

::: lean def:sie-critical-point
:::

::: definition def:sie-regular-value (Regüler değer)
$F^{-1}(c)$ kümesinin her noktası $F \colon M \to N$ pürüzsüz dönüşümünün bir regüler noktası ise $c \in N$ noktasına bu **pürüzsüz dönüşümün regüler değeri** (regular value of a smooth map) denir. Bir regüler değerin $F^{-1}(c)$ seviye kümesine **regüler seviye kümesi** (regular level set) denir.
:::

::: lean def:sie-regular-value
:::

Yani $F$ ancak ve ancak $M$'nin her noktası regüler nokta ise bir batırmadır. $F(M)$ görüntüsünün dışındaki bir $c$ noktası regüler değerdir, çünkü $F^{-1}(c) = \varnothing$ üzerindeki koşul boştur. $\dim M < \dim N$ ise hiçbir $dF_p$ örten değildir. Bu yüzden $M$'nin her noktası kritiktir ve regüler değerler $F(M)$'nin dışındaki noktalardır. $f \colon M \to \mathbb{R}$ fonksiyonu için $p$ noktası ancak ve ancak $df_p = 0$ ise kritiktir, çünkü $\mathbb{R}$'ye giden doğrusal bir dönüşüm sıfır olmadıkça örtendir. @ex:sie-torus-height örneğindeki simitte yüksekliğin dört kritik noktası vardır ve kritik değerleri $3, 1, -1, -3$'tür.

## Regüler seviye kümesi teoremi

::: theorem thm:sie-regular-level-set (Regüler seviye kümeleri) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
$F \colon M \to N$ pürüzsüz bir dönüşüm olsun, $m = \dim M$ ve $n = \dim N$ olsun. $c \in N$, $F$'nin $F^{-1}(c) \ne \varnothing$ olan bir regüler değeri olsun. O zaman $S = F^{-1}(c)$, $M$'nin $m - n$ boyutlu kapalı bir gömülü altmanifoldudur ve her $p \in S$ için şu eşitlik sağlanır:
$$ T_pS = \ker dF_p . $$ {#eq:sie-kernel}
:::

::: proof
$S$ kümesi kapalıdır, çünkü sürekli bir dönüşüm altında bir noktanın ters görüntüsüdür.

$W$, $F$'nin rankının $n$ olduğu regüler noktaların kümesi olsun. $W$ açıktır: @prop:sie-rank-semicontinuous gereğince rank, $W$'nin her noktası civarında en az $n$'dir; rank zaten en çok $n$'dir. Böylece $F|_W$ bir batırmadır ve $S \subseteq W$ olur. $p \in S$ olsun. @cor:sie-local-forms gereğince $p$ noktasında bir $(U, \varphi)$ haritası ve $c$ noktasında bir $(V, \psi)$ haritası vardır. Bu haritalar için $U \subseteq W$, $F(U) \subseteq V$ olur ve $\psi \circ F \circ \varphi^{-1}(x^1, \dots, x^m) = (x^1, \dots, x^n)$ sağlanır. $\psi$'den $\psi(c)$ sabitini ve $\varphi$'den $(\psi(c), \mathbf{0})$ noktasını çıkarırsak $\psi(c) = \mathbf{0}$ alabiliriz. O zaman şu eşitlik sağlanır:
$$ \varphi(U \cap S) = \{ \mathbf{x} \in \varphi(U) : x^1 = \dots = x^n = 0 \} . $$
İlk $n$ koordinatı sona taşırsak bu, $S$ için $m - n$ boyutlu bir dilim haritası olur. @thm:sie-slice-chart gereğince $S$, $m - n$ boyutlu gömülü bir altmanifolddur.

$F \circ \iota \colon S \to N$ dönüşümü sabittir. Zincir kuralı gereğince $dF_p \circ d\iota_p = 0$ olur ve $T_pS \subseteq \ker dF_p$ çıkar. $dF_p$ dönüşümü $n$ boyutlu $T_cN$ üzerine örtendir, dolayısıyla çekirdeğinin boyutu $m - n = \dim T_pS$ olur. Bu yüzden iki uzay eşittir.
:::

İspat yalnızca $S$ civarındaki regüler noktaları kullanır. Bu yüzden $F^{-1}(c)$ yerine, seviye kümesinin her noktasının regüler olduğu bir açık kümeyle kesişimi alınsa da aynı sonuç geçerlidir.

İlk örnek küredir. $\mathbb{R}^{n+1}$ üzerindeki $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$ fonksiyonunun diferansiyeli $df_{\mathbf{x}}(\mathbf{v}) = 2\, \mathbf{x} \cdot \mathbf{v}$'dir ve bu, $\mathbf{x} \ne \mathbf{0}$ için $\mathbb{R}$ üzerine örtendir. Yani $1$ bir regüler değerdir ve $S^n = f^{-1}(1)$, $T_{\mathbf{p}} S^n = \mathbf{p}^\perp$ olan $n$ boyutlu kapalı bir gömülü altmanifolddur. @thm:sie-slice-chart gereğince böyle yalnızca bir yapı vardır. Demek ki bu yapı @thm:smf-sphere içindeki yapıdır; @sec:sie-submanifolds kısmında bu, grafiklerle de gösterilmişti.

## Bir koni

$\mathbb{R}^3$ üzerinde $g(x, y, z) = x^2 + y^2 - z^2$ olsun. Diferansiyelinin matrisi $(2x, 2y, -2z)$'dir ve bu yalnızca orijinde sıfırdır. Yani tek kritik nokta $\mathbf{0}$, tek kritik değer $g(\mathbf{0}) = 0$'dır. @fig:sie-level-sets içindeki resim üç seviye kümesini gösterir.

::: figure fig:sie-level-sets {fig=g4-sie-level-sets width=1.0}
$g(x, y, z) = x^2 + y^2 - z^2$ fonksiyonunun seviye kümeleri. (a) $g = 1$ regüler seviye kümesi, tek kanatlı bir hiperboloit. (b) $g = -1$ regüler seviye kümesi, iki kanatlı bir hiperboloit. (c) Kritik değerin $g = 0$ seviye kümesi, kritik noktası tepesinde olan bir çift koni.
:::

$c \ne 0$ için $g^{-1}(c)$ seviye kümesi, @thm:sie-regular-level-set gereğince gömülü bir yüzeydir. $C = g^{-1}(0)$ konisi ise $\mathbf{0}$ civarında hiçbir boyutta gömülü altmanifold değildir. Öyle olduğunu ve boyutunun $k$ olduğunu varsayalım. Her $u$ açısı için $t \mapsto t(\cos u, \sin u, 1)$ doğrusu, $\mathbb{R}^3$'te, değerleri $C$'de olan pürüzsüz bir eğridir. @prop:sie-tangent-subspace gereğince hızı $(\cos u, \sin u, 1)$, $T_{\mathbf{0}}C$ içinde yer alır. Bu vektörler $\mathbb{R}^3$'ü gerer, yani $k = 3$ olur. Koboyutu $0$ olan gömülü bir altmanifold açıktır, çünkü bir dilim haritasında haritanın tanım kümesini doldurur. Oysa $C$ hiçbir açık yuvar içermez. Bu yüzden $C$ gömülü altmanifold değildir.

Teoremin koşulu yeterlidir ama gerekli değildir. $\mathbb{R}^2$ üzerindeki $h(x, y) = y^2$ fonksiyonunun kritik değeri $0$'dır ve $h^{-1}(0)$ içindeki her nokta kritiktir. Buna rağmen $h^{-1}(0)$, $x$ ekseni olduğundan gömülü bir altmanifolddur.

## Matris grupları

$M(n, \mathbb{R})$, $n^2$ boyutlu bir vektör uzayı olan gerçek $n \times n$ matrisler uzayı olsun. $\mathrm{Sym}(n)$ ise simetrik matrislerin $n(n+1)/2$ boyutlu alt uzayı olsun. Ortogonal grup $O(n)$, $A^{\mathsf{T}} A = I$ olan $A$ matrislerinin kümesidir.

::: proposition prop:sie-orthogonal-group (Ortogonal grup) {lean="none: the proof needs the theorem on regular level sets, which this library has not stated yet"}
Ortogonal grup $O(n)$, $M(n, \mathbb{R})$'nin $n(n-1)/2$ boyutlu kompakt bir gömülü altmanifoldudur. $I$'daki teğet uzayı çarpık simetrik matrisler uzayıdır: $T_I O(n) = \{ B : B^{\mathsf{T}} = -B \}$.
:::

::: proof
$F \colon M(n, \mathbb{R}) \to \mathrm{Sym}(n)$, $F(A) = A^{\mathsf{T}} A$ olsun. Değerleri simetriktir ve $O(n) = F^{-1}(I)$ olur. Bir $B$ matrisi için
$$ dF_A(B) = \frac{d}{dt}\Big|_{t=0} (A + tB)^{\mathsf{T}} (A + tB) = B^{\mathsf{T}} A + A^{\mathsf{T}} B . $$
$A \in O(n)$ ve $C \in \mathrm{Sym}(n)$ olsun ve $B = AC/2$ alalım. O zaman $B^{\mathsf{T}} A + A^{\mathsf{T}} B = C^{\mathsf{T}} A^{\mathsf{T}} A/2 + A^{\mathsf{T}} A C/2 = C$ olur. Yani $dF_A$ örtendir ve $I$, $F$'nin regüler değeridir. @thm:sie-regular-level-set gereğince $O(n)$, $n^2 - n(n+1)/2 = n(n-1)/2$ boyutlu kapalı bir gömülü altmanifolddur ve $T_I O(n) = \ker dF_I = \{ B : B^{\mathsf{T}} + B = 0 \}$ olur. $A \in O(n)$ matrisinin sütunları birim vektörlerdir, bu yüzden $A$'nın elemanları $[-1, 1]$ aralığındadır ve $O(n)$ sınırlıdır. $\mathbb{R}^{n^2}$ içinde kapalı ve sınırlı olduğundan kompakttır.
:::

$n = 2$ için boyut $1$'dir. $O(2)$'nin matrisleri $\begin{pmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{pmatrix}$ dönmeleri ve $\begin{pmatrix} \cos t & \sin t \\ \sin t & -\cos t \end{pmatrix}$ yansımalarıdır, yani iki çemberdir. Dönmeler eğrisinin $I$'daki teğet vektörü $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ çarpık simetrik matrisidir. @fig:sie-orthogonal içindeki resim bunları gösterir.

::: figure fig:sie-orthogonal {fig=g4-sie-orthogonal width=1.0}
Ortogonal grup $O(2)$. (a) $A \mapsto (a_{11}, a_{21}, \det A)$ dönüşümü altındaki görüntüsü: dönmeler $1$ yüksekliğindeki çemberi, yansımalar $-1$ yüksekliğindeki çemberi oluşturur. Birim matris $I$ ve çarpık simetrik teğet vektörü de gösterilmiştir. (b) $O(2)$'nin bir matrisinin birinci sütunu bir $\mathbf{a}_1$ birim vektörü, ikinci sütunu ise ona ortogonal iki birim vektörden biridir.
:::

$O(n)$ içindeki bir matrisin determinantı $\pm 1$'dir. Bu yüzden özel ortogonal grup $SO(n) = \{ A \in O(n) : \det A = 1 \}$, $O(n)$ içinde hem açık hem kapalıdır. $M(n, \mathbb{R})$'nin aynı boyutlu bir gömülü altmanifoldudur ve $I$'daki teğet uzayı aynıdır.

::: proposition prop:sie-so3 (Dönme grubundaki iki yapı uyuşur) {lean="none: the statement uses the Cayley atlas of the rotation group, which this library has not defined yet"}
$SO(3)$'ün, @thm:smf-so3 içindeki Cayley haritalarının verdiği pürüzsüz yapısı, $M(3, \mathbb{R}) = \mathbb{R}^9$ içinde gömülü altmanifold yapısıdır. Yani @prop:sie-orthogonal-group içindeki $3$ boyutlu yapıyla aynıdır.
:::

::: proof
Cayley haritasının tersi olan $\mathbf{w} \mapsto (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1}$ dönüşümü, $\mathbb{R}^9$'a giden bir dönüşüm olarak pürüzsüzdür. Haritanın kendisi, yani $A \mapsto (I - A)(I + A)^{-1}$ ve ardından çarpık simetrik matrislerden $\mathbb{R}^3$'e giden dönüşüm, $M(3, \mathbb{R})$'nin $\{ \det(I + A) \ne 0 \}$ açık kümesi üzerindeki pürüzsüz bir dönüşümün kısıtlamasıdır. Aynısı $c_B(A) = c(B^{-1}A)$ haritaları için de geçerlidir. Böylece Cayley haritaları @prop:tgt-level-set koşullarını sağlar ve $d\iota_A$ her $A$ noktasında birebirdir. Bölüm 1'deki topoloji alt uzay topolojisidir, dolayısıyla içerme dönüşümü bir pürüzsüz gömmedir. @thm:sie-slice-chart içindeki teklik gereğince iki yapı eşittir.
:::

Özel doğrusal grup $SL(n, \mathbb{R}) = \{ A : \det A = 1 \}$ başka bir regüler seviye kümesidir. $\det$ fonksiyonu derecesi $n$ olan homojen bir fonksiyondur, yani $\det\big( (1 + t)A \big) = (1 + t)^n \det A$ ve $d\det_A(A) = n \det A$ olur. $\det A = 1$ iken bu $n \ne 0$'dır, dolayısıyla $d\det_A$, $\mathbb{R}$ üzerine örtendir. Yani $SL(n, \mathbb{R})$, $n^2 - 1$ boyutlu kapalı bir gömülü altmanifolddur. $\det(I + tB) = 1 + t \operatorname{tr} B + O(t^2)$ açılımı $d\det_I(B) = \operatorname{tr} B$ verir. Bu yüzden $T_I SL(n, \mathbb{R})$, izi $0$ olan matrisler uzayıdır.

Aynı yöntem, yukarıdaki koninin $x^2 + y^2 - z^2$ formunu koruyan grup için de işler. $J = \operatorname{diag}(1, 1, -1)$ olsun ve $O(2, 1) = \{ A \in M(3, \mathbb{R}) : A^{\mathsf{T}} J A = J \}$ alalım.

::: proposition prop:sie-lorentz (Koninin bir grubu) {lean="none: the proof needs the theorem on regular level sets, which this library has not stated yet"}
$O(2, 1)$ grubu, $M(3, \mathbb{R})$'nin $3$ boyutlu kapalı bir gömülü altmanifoldudur ve kompakt değildir. Matrislerinden $a_{33} \ge 1$ olanların kümesi $O^+(2, 1)$, $O(2, 1)$ içinde hem açık hem kapalıdır.
:::

::: proof
$M(3, \mathbb{R})$'den $\mathrm{Sym}(3)$'e giden $F(A) = A^{\mathsf{T}} J A$ olsun. O zaman $dF_A(B) = B^{\mathsf{T}} J A + A^{\mathsf{T}} J B$ olur. $A \in O(2, 1)$ ve $C \in \mathrm{Sym}(3)$ için $B = AJC/2$ alalım. $J^2 = I$ ve $A^{\mathsf{T}} J A = J$ ile,
$$ B^{\mathsf{T}} J A + A^{\mathsf{T}} J B = \tfrac12 C J A^{\mathsf{T}} J A + \tfrac12 A^{\mathsf{T}} J A J C = \tfrac12 C J^2 + \tfrac12 J^2 C = C . $$
Yani $J$, $F$'nin regüler değeridir ve $O(2, 1) = F^{-1}(J)$ grubunun boyutu $9 - 6 = 3$'tür. $I$'daki teğet uzayı $dF_I$'nın çekirdeğidir, yani $B^{\mathsf{T}} J + J B = 0$ olan $B$ matrisleri uzayıdır. Her $s$ için şu matrisler $O(2, 1)$ içindedir:
$$ \begin{pmatrix} \cosh s & 0 & \sinh s \\ 0 & 1 & 0 \\ \sinh s & 0 & \cosh s \end{pmatrix} $$
Dolayısıyla grup sınırlı değildir. $A \in O(2, 1)$ matrisinin üçüncü sütunu $a_{13}^2 + a_{23}^2 - a_{33}^2 = -1$ eşitliğini sağlar, yani $a_{33}^2 \ge 1$ olur. Böylece $O(2, 1)$, ayrık olan iki kapalı kümenin, $\{ a_{33} \ge 1 \}$ ve $\{ a_{33} \le -1 \}$ kümelerinin birleşimidir ve her biri $O(2, 1)$ içinde açıktır.
:::

$O(2, 1)$ matrisleri, @fig:sie-level-sets içindeki her $g = c$ seviye kümesini kendisine gönderir ve $O^+(2, 1)$, $g = -1$ kümesinin her kanadını yerinde tutar. Bu grup $\mathbb{R}^3$ üzerindeki $x^2 + y^2 - z^2$ formunu korur ve G2 onu bu formun Lorentz grubu olarak inceler.

## Rankı hesaplamak

Bir bilgisayar, $dF_p$'nin rankını haritalardaki Jacobi matrisinden bulur. Kayan noktalı sayılarla hesaplanan bir matrisin rankı iyi tanımlı bir tam sayı değildir, çünkü yuvarlama rankı $1$ olan bir matrisi rankı $2$ olan bir matrise çevirebilir. Tekil değerler, bir matrisin daha küçük her rankın matrislerinden ne kadar uzak olduğunu ölçer. Bu yüzden bir tolerans değerinin üzerindeki tekil değerleri sayarız.

::: algorithm alg:sie-rank (Pürüzsüz bir dönüşümün sayısal rankı)
Girdi: koordinatlarla verilmiş pürüzsüz bir $F$ dönüşümü, bir $\mathbf{x}$ noktası, bir $h$ adımı ve bir $\tau$ toleransı.

1. @alg:tgt-pushforward içindeki gibi merkezî farklarla $F$'nin $\mathbf{x}$'teki Jacobi matrisi $A$'yı hesaplayın.
2. $A^{\mathsf{T}} A$'nın özdeğerlerini döngüsel Jacobi yöntemiyle hesaplayın ve bunların $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$ kareköklerini, yani $A$'nın tekil değerlerini alın.
3. $\sigma_i > \tau \max(\sigma_1, 1)$ olan $\sigma_i$ değerlerini sayın.

Çıktı: sayı, yani $F$'nin $\mathbf{x}$'teki sayısal rankı.
:::

```go file=examples/G4/rank/rank.go region=rank
// Rank returns the numerical rank of a: the number of its singular values above tol times the larger of 1 and the
// largest singular value.
func Rank(a [][]float64, tol float64) int {
    sv := SingularValues(a)
    r := 0
    for _, s := range sv {
        if s > tol*math.Max(sv[0], 1) {
            r++
        }
    }
    return r
}

// RankAt returns the numerical rank of the Jacobian matrix of f at x, by central differences with the step h.
func RankAt(f tangent.Map, x []float64, h, tol float64) int {
    return Rank(tangent.Jacobian(f, x, h), tol)
}
```

Testler, @chk:sie-rank içindeki $(x, y) \mapsto (x^2, y)$ dönüşümünü denetler: sayısal rankı $(0.5, 1)$'de $2$, $(0, 1)$'de $1$'dir. Aynı paketteki `Critical` fonksiyonu, açılar karesi üzerindeki bir ızgarayı gradyanın en küçük olduğu noktalar için tarar ve bunları Newton yöntemiyle iyileştirir. @ex:sie-torus-height içindeki simit yüksekliği için $(\pm\pi/2, 0)$ ve $(\pm\pi/2, -\pi)$ dört kritik noktasını, $-3, -1, 1, 3$ kritik değerleriyle birlikte bulur. $(-3, 3)$ aralığındaki diğer her değer regülerdir ve simit üzerindeki seviye kümesi $1$ boyutlu kompakt bir gömülü altmanifolddur.

::: check chk:sie-level-sets
1. $0$, $f(x, y) = x^2 - y^2$ fonksiyonunun regüler değeri midir? $1$ midir?
2. $O(4)$'ün boyutu kaçtır? $SL(3, \mathbb{R})$'nin boyutu kaçtır?
3. @eq:sie-kernel kullanarak $T_{\mathbf{p}} S^2 = \mathbf{p}^\perp$ olduğunu gösterin.
:::
