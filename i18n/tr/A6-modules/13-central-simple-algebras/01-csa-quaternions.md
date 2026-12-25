---
title: Kuaterniyon cebirleri
source: content/A6-modules/13-central-simple-algebras/01-csa-quaternions.md
source_hash: "fa904c8e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $k$ bir cisimdir ve metin başka türlü söylemedikçe cebir, $k$ üzerinde sonlu boyutlu bir cebirdir (@def:tnsm-algebra). Bu kısım, sıfırdan farklı her $a, b \in k$ ikilisi için Hamilton'ın $\mathbb{H}$ kuaterniyonları (@sec:rng-examples) gibi bir cebir kurar.

## (a, b) cebiri

Bu kısımda $k$ içinde $1 + 1 \neq 0$ olsun. A4, Hamilton'ın $ij$ çarpımı için $k$ yazar. Burada $k$ cisimdir, bu yüzden o çarpımı $ij$ diye yazarız.

::: definition def:csa-quaternion-algebra (Kuaterniyon cebiri)
$a, b \in k$ sıfırdan farklı olsun ve $k^2$ üzerinde $q(x, y) = ax^2 + by^2$ olsun. $\operatorname{Cl}(k^2, q)$ Clifford cebirine (@def:talg-clifford-algebra) $(a, b)_k$ **kuaterniyon cebiri** (quaternion algebra) denir. $k^2$'nin $e_1$ ve $e_2$ taban vektörlerinin görüntülerine $i$ ve $j$ deriz.
:::

::: lean def:csa-quaternion-algebra
:::

Burada $B_q(e_1, e_2) = q(1, 1) - q(1, 0) - q(0, 1) = 0$ olur, yani $e_1, e_2$ ortogonal bir tabandır. @thm:talg-clifford-dimension gereğince $1, i, j, ij$ dört elemanı $(a, b)_k$ cebirinin bir tabanıdır ve @eq:talg-clifford-rule şunu verir:
$$ i^2 = a, \qquad j^2 = b, \qquad ji = -ij . $$ {#eq:csa-quaternion-rules}
Örneğin $(ij)^2 = ijij = -i^2j^2 = -ab$ ve $(ij)i = -i^2 j = -aj$ olur. @fig:csa-quaternion-table hepsini listeler.

::: figure fig:csa-quaternion-table {fig=a6-csa-quaternion-table width=0.72}
$(a, b)_k$ cebirinin $1, i, j, ij$ tabanındaki çarpım tablosu. $x$ satırı ile $y$ sütunundaki eleman $xy$ çarpımıdır. Köşegenin dışında $i$, $j$, $ij$ içinden herhangi ikisi ters değişmelidir. Köşegende $a$, $b$ ve $-ab$ kareleri bulunur.
:::

$k = \mathbb{R}$ ve $a = b = -1$ için kurallar Hamilton'ın @eq:rng-hamilton-rules kurallarıdır ve @prop:talg-clifford-quaternions gereğince $(-1, -1)_{\mathbb{R}} \cong \mathbb{H}$ olur. @def:talg-clifford-algebra sonrasında verilen Clifford cebiri özelliği, $(a, b)_k$ cebirinden çıkan dönüşümleri verir.

::: lemma lem:csa-quaternion-maps (Kuaterniyon cebirinden çıkan dönüşümler)
$B$ bir cebir olsun ve $u, w \in B$ için $u^2 = a$, $w^2 = b$ ve $wu = -uw$ olsun. $\varphi(i) = u$ ve $\varphi(j) = w$ olan tek bir $\varphi : (a, b)_k \to B$ cebir homomorfizması vardır.
:::

::: proof
$f : k^2 \to B$, $f(e_1) = u$ ve $f(e_2) = w$ olan doğrusal dönüşüm olsun. O zaman $f(x, y)^2 = x^2u^2 + xy(uw + wu) + y^2w^2 = ax^2 + by^2 = q(x, y)$ olur. Böylece $f$, tek bir $\operatorname{Cl}(k^2, q) \to B$ homomorfizmasına genişler.
:::

::: lean lem:csa-quaternion-maps
:::

## Norm

$x = x_0 + x_1 i + x_2 j + x_3 ij$ için eşlenik $\bar x = x_0 - x_1 i - x_2 j - x_3 ij$ olur ve $N(x) = x \bar x$ elemanına $x$'in normu, yani **kuaterniyonun normu** (norm of a quaternion) denir. $x = x_0 + v$ yazın, burada $v = x_1 i + x_2 j + x_3 ij$ olur. O zaman $\bar x = x_0 - v$ ve $x \bar x = x_0^2 - v^2 = \bar x x$ olur. $v^2$ içinde çapraz terimler sadeleşir, çünkü $i$, $j$, $ij$ içinden farklı iki taban vektörü ters değişmelidir. Dolayısıyla
$$ N(x) = x\bar x = \bar x x = x_0^2 - a x_1^2 - b x_2^2 + ab x_3^2 . $$ {#eq:csa-norm}
Koordinatların bir fonksiyonu olarak $N$, $k^4$ üzerinde bir kuadratik formdur ve $(a, b)_k$ cebirinin norm formudur.

::: proposition prop:csa-quaternion-norm (Kuaterniyonun normu) {lean="none: this library has stated only part 1, on products, not the units and the division ring"}
$x, y \in (a, b)_k$ olsun.

1. $\overline{xy} = \bar y \bar x$ ve $N(xy) = N(x)N(y)$.
2. $x$ elemanı ancak ve ancak $N(x) \neq 0$ ise tersinirdir ve bu durumda $x^{-1} = N(x)^{-1} \bar x$ olur.
3. $(a, b)_k$ cebiri, ancak ve ancak $N(x) = 0$ eşitliği yalnızca $x = 0$ için sağlanıyorsa bir bölme halkasıdır.
:::

::: proof
1. $\overline{xy} = \bar y \bar x$ eşitliğinin iki tarafı da $x$ ve $y$ içinde çift doğrusaldır, bu yüzden taban vektörleri almak yeter. $x$ ya da $y$ elemanı $1$ ise iki taraf eşittir. $x, y \in \{i, j, ij\}$ olsun, yani $\bar x = -x$ ve $\bar y = -y$ olur. $x = y$ ise $x^2 \in k$ ve $\overline{x^2} = x^2 = \bar x \bar x$ olur. $x \neq y$ ise $xy = -yx$ çarpımı üçüncü taban vektörünün bir katıdır, dolayısıyla $\overline{xy} = -xy = yx = \bar y \bar x$ olur. Şimdi $N(xy) = xy\bar y \bar x = x N(y) \bar x = N(x)N(y)$ olur, çünkü $N(y) \in k$ elemanı $x$ ile değişmelidir.
2. $N(x) \neq 0$ ise @eq:csa-norm eşitliğinden $x \cdot N(x)^{-1}\bar x = 1 = N(x)^{-1}\bar x \cdot x$ olur. $xy = 1$ ise 1. madde gereğince $N(x)N(y) = N(1) = 1$ olur, yani $N(x) \neq 0$ olur.
3. Bu, 2. maddeden çıkar.
:::

::: example ex:csa-hamilton (Kuaterniyonlarda tersler)
$\mathbb{H} = (-1, -1)_{\mathbb{R}}$ cebirinde norm, @eq:rng-quaternion-norm içindeki gibi $x_0^2 + x_1^2 + x_2^2 + x_3^2$ olur. Bu yalnızca $x = 0$ için $0$ olur, dolayısıyla $\mathbb{H}$ bir bölme halkasıdır. $x = 1 + i + j$ için $N(x) = 3$ olur ve tersi şudur:
$$ (1 + i + j)^{-1} = \tfrac{1}{3}(1 - i - j) . $$
Aynı norm, $(-1, -1)_{\mathbb{Q}}$ cebirinin bir bölme halkası olduğunu gösterir.
:::

$(1, 1)_{\mathbb{R}}$ için norm $x_0^2 - x_1^2 - x_2^2 + x_3^2$ ve $N(1 + i) = 0$ olur. Dolayısıyla $1 + i$ tersinir değildir ve $(1 + i)(1 - i) = 1 - i^2 = 0$ olur. @fig:csa-norm, iki norm formunu $x_1 i + x_2 j + x_3 ij$ saf kuaterniyonları üzerinde karşılaştırır.

::: figure fig:csa-norm {fig=a6-csa-norm width=0.9}
$v = x_1 i + x_2 j + x_3 ij$ saf kuaterniyonları üzerinde norm. Solda: $(-1, -1)_{\mathbb{R}}$ içinde $N(v) = x_1^2 + x_2^2 + x_3^2$ olur ve $N(v) = 1$ olan elemanlar birim küreyi oluşturur. Sağda: $(1, 1)_{\mathbb{R}}$ içinde $N(v) = x_3^2 - x_1^2 - x_2^2$ olur ve $N(v) = 0$ olan elemanlar bir koni oluşturur. Koninin sıfırdan farklı her noktası bir sıfır bölendir.
:::

## Bir bölme halkası ya da bir matris halkası

::: proposition prop:csa-quaternion-simple (İki tür kuaterniyon cebiri) {lean="none: the center, the simplicity and the split test need a case analysis on the standard basis, a long computation that is not in Lean yet"}
$(a, b)_k$ cebirinin merkezi $k$'dir ve $(a, b)_k$ bir basit halkadır. Bu halka bir bölme halkasıdır ya da $M_2(k)$'ye izomorftur. Bu halka, ancak ve ancak bir $x \neq 0$ için $N(x) = 0$ ise $M_2(k)$'ye izomorftur.
:::

::: proof
$x = x_0 + x_1 i + x_2 j + x_3 ij$ olsun. Tablodan $ix - xi = 2x_2\, ij + 2ax_3\, j$ ve $jx - xj = -2x_1\, ij - 2bx_3\, i$ olur. $2 \neq 0$, $a \neq 0$ ve $b \neq 0$ olduğundan, merkezin bir elemanı için $x_1 = x_2 = x_3 = 0$ olur. Demek ki merkez $k$'dir.

Basitliği ispatlamak için @sec:artw-wedderburn içindeki $\mathbb{H}_p$ ispatını genel $a, b$ ile izleyin. $J$ bir ideal ve $0 \neq x \in J$ olsun. Önce $i$ ile, sonra $j$ ile eşleme $4x_0 \in J$ verir. $xi$, $xj$ ve $x\,ij$ elemanlarında $1$'in katsayıları $ax_1$, $bx_2$ ve $-abx_3$ olur, dolayısıyla $4ax_1, 4bx_2, 4abx_3 \in J$ olur. Bunlardan biri sıfırdan farklıdır, bu yüzden $J$ bir tersinir eleman içerir ve $J = (a, b)_k$ olur.

Demek ki $(a, b)_k$ boyutu $4$ olan bir basit halkadır ve merkezinde $k$ vardır. @sec:artw-wedderburn içindeki sayım onu bir bölme halkası ya da $M_2(k)$ yapar. Bir bölme halkasında her $x \neq 0$ için @prop:csa-quaternion-norm gereğince $N(x) \neq 0$ olur. $M_2(k)$ içinde $E_{11} \neq 0$ matrisi tersinir değildir. Bu yüzden $(a, b)_k \cong M_2(k)$ durumunda $E_{11}$'e giden $x$ elemanı tersinir değildir ve $N(x) = 0$ olur.
:::

::: example ex:csa-one-b ($(1, b)_k$ cebiri bir matris halkasıdır)
$M_2(k)$ içinde şu matrisleri alın:
$$ I = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad J = \begin{bmatrix} 0 & b \\ 1 & 0 \end{bmatrix}, \qquad IJ = \begin{bmatrix} 0 & b \\ -1 & 0 \end{bmatrix} = -JI . $$
O zaman $I^2 = 1$ ve $J^2 = b$ olur, dolayısıyla @lem:csa-quaternion-maps, $\varphi(i) = I$ ve $\varphi(j) = J$ olan bir $\varphi : (1, b)_k \to M_2(k)$ verir. Görüntü $E_{11} = \frac{1}{2}(1 + I)$, $E_{22} = \frac{1}{2}(1 - I)$, $E_{12} = \frac{1}{2b}(J + IJ)$ ve $E_{21} = \frac{1}{2}(J - IJ)$ elemanlarını içerir. Yani $\varphi$ örtendir ve iki tarafın boyutu $4$ olduğundan bir izomorfizmadır. $1 + i$ elemanının normu $1 - 1 = 0$ ve $\varphi(1 + i) = 2E_{11}$ olur.
:::

## Bir asal modülünde kuaterniyonlar

$p$, tek sayı olan bir asal olsun. @sec:artw-wedderburn, bir sıfır bölenden yola çıkarak $\mathbb{H}_p = (-1, -1)_{\mathbb{F}_p}$ cebirinin $M_2(\mathbb{F}_p)$ olduğunu gösterdi. $\mathbb{F}_p$ içinde $x^2 + y^2 + 1$ ifadesinin bir sıfırı açık matrisler verir ve @sec:csa-little-wedderburn sayım yoluyla her $p$ için böyle bir sıfırın var olduğunu gösterir. Böyle $x, y$ için $x + yi + j$ elemanının normu, @eq:csa-norm gereğince $0$ olur. Şu matrisleri alın:
$$ I = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}, \qquad J = \begin{bmatrix} x & y \\ y & -x \end{bmatrix}, \qquad IJ = \begin{bmatrix} -y & x \\ x & y \end{bmatrix} = -JI . $$ {#eq:csa-fp-matrices}
O zaman $I^2 = -1$ ve $J^2 = (x^2 + y^2) \cdot 1 = -1$ olur. Dolayısıyla @lem:csa-quaternion-maps bir $\varphi : (-1, -1)_{\mathbb{F}_p} \to M_2(\mathbb{F}_p)$ verir. Bu dönüşüm @prop:csa-quaternion-simple gereğince birebirdir ve iki tarafın boyutu $4$ olduğundan bir izomorfizmadır.

$p = 3$ için $x = y = 1$, $p = 5$ için $x = 0$, $y = 2$, $p = 7$ için $x = 2$, $y = 3$ alın. Bu şunu verir:
$$ J_3 = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}, \qquad J_5 = \begin{bmatrix} 0 & 2 \\ 2 & 0 \end{bmatrix}, \qquad J_7 = \begin{bmatrix} 2 & 3 \\ 3 & 5 \end{bmatrix} . $$
@fig:csa-norm-mod-p bu üç asal için $x^2 + y^2 + 1$ ifadesinin bütün sıfırlarını işaretler. $p \equiv 1 \pmod 4$ iken $p - 1$, $p \equiv 3 \pmod 4$ iken $p + 1$ sıfır vardır. @exr:csa-count-zeros bunun ispatını ister.

::: figure fig:csa-norm-mod-p {fig=a6-csa-norm-mod-p width=0.95}
$p = 3$, $5$ ve $7$ için $\mathbb{F}_p^2$ içinde $x^2 + y^2 + 1 = 0$ olan $(x, y)$ noktaları. Sırasıyla $4$, $4$ ve $8$ nokta vardır. Her nokta, $(-1, -1)_{\mathbb{F}_p}$ cebirinin norm formunun $x + yi + j$ sıfırını ve @eq:csa-fp-matrices matrislerini verir. Halkayla çevrili nokta metinde kullanılandır.
:::

## Bir kuaterniyon cebirinde hesap

::: algorithm alg:csa-quaternion (Bir kuaterniyon cebirinde aritmetik)
Girdi: $1 + 1 \neq 0$ olan sıfırdan farklı $a, b \in k$ ve $x, y \in (a, b)_k$ elemanları, $1, i, j, ij$ tabanındaki koordinatlarıyla. Çıktı: $xy$, $N(x)$ ve $N(x) \neq 0$ ise $x^{-1}$.

1. $xy = \sum_{s, t} x_s y_t\, e_s e_t$ olsun; burada $e_0, \dots, e_3$, $1, i, j, ij$ tabanıdır ve her $e_s e_t$ çarpımı @fig:csa-quaternion-table tablosundan okunur
2. $N(x) = x_0^2 - ax_1^2 - bx_2^2 + abx_3^2$ olsun ve $x\bar x = N(x)$ eşitliğini 1. adımla kontrol edin
3. $N(x) = 0$ ise durun: $x$ tersinir değildir; değilse $x^{-1} = N(x)^{-1}\bar x$ olsun, $xx^{-1} = x^{-1}x = 1$ eşitliğini kontrol edin ve döndürün
:::

::: lean alg:csa-quaternion
:::

Adım 2 ve adım 3, @prop:csa-quaternion-norm önermesidir. `examples/A6/quaternion` içindeki `Mul`, `Norm` ve `Inv` fonksiyonları bunu $\mathbb{Q}$ üzerinde ve $\mathbb{F}_p$ üzerinde izler. Koordinatlara göre toplanmış çarpım şudur:

```go file=examples/A6/quaternion/quaternion.go region=mul
ab := m(a, b)
c0 := f.Add(f.Add(m(x[0], y[0]), m(a, m(x[1], y[1]))),
    f.Sub(m(b, m(x[2], y[2])), m(ab, m(x[3], y[3]))))
c1 := f.Add(f.Add(m(x[0], y[1]), m(x[1], y[0])),
    m(b, f.Sub(m(x[3], y[2]), m(x[2], y[3]))))
c2 := f.Add(f.Add(m(x[0], y[2]), m(x[2], y[0])),
    m(a, f.Sub(m(x[1], y[3]), m(x[3], y[1]))))
c3 := f.Add(f.Add(m(x[0], y[3]), m(x[3], y[0])),
    f.Sub(m(x[1], y[2]), m(x[2], y[1])))
return Q[E]{c0, c1, c2, c3}
```

ve $N(x)$ bulunup tersi alındıktan sonra ters şudur:

```go file=examples/A6/quaternion/quaternion.go region=inv
c := h.Conj(x)
var y Q[E]
for t := range 4 {
    y[t] = h.F.Mul(c[t], ninv)
}
one := h.Elem(1, 0, 0, 0)
if !h.Equal(h.Mul(x, y), one) || !h.Equal(h.Mul(y, x), one) {
    return Q[E]{}, errors.New("quaternion: the inverse does not check")
}
```

::: check chk:csa-quaternions
1. $(2, 3)_{\mathbb{Q}}$ içinde $(i + j)^2$ ve $N(1 + i + j)$ değerlerini bulun.
2. $\mathbb{H}$ içinde $2 + ij$ elemanının tersini bulun.
3. $(-1, 1)_{\mathbb{Q}}$ bir bölme halkası mıdır?
:::
