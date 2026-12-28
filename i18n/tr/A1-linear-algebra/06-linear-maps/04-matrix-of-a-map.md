---
title: Doğrusal dönüşümün matrisi
source: content/A1-linear-algebra/06-linear-maps/04-matrix-of-a-map.md
source_hash: "00d75b77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her matris bir doğrusal dönüşüm verir. Bu kısım ters yönde ilerler: sonlu boyutlu uzaylar arasındaki her doğrusal dönüşüm, her uzayda bir taban seçtiğimizde bir matrisle verilir. Matrisle birlikte dönüşüm hakkındaki bir soru bir hesaba dönüşür ve yok etme bu soruyu yanıtlayabilir.

## $\mathbb{R}^n$'den $\mathbb{R}^m$'ye dönüşümler

@rem:every-linear-map, $\mathbb{R}^n$'den $\mathbb{R}^m$'ye bir doğrusal dönüşümün matrisini buldu. Bu olguyu bir teorem olarak, tekliğiyle birlikte yeniden söyleyelim.

::: theorem thm:matrix-of-map ($\mathbb{R}^n$ üzerindeki her doğrusal dönüşüm bir matristir)
$T \colon \mathbb{R}^n \to \mathbb{R}^m$ doğrusal olsun ve $A$, sütunları $T\mathbf{e}_1, \dots, T\mathbf{e}_n$ olan $m \times n$ matrisi olsun. O zaman $\mathbb{R}^n$ içindeki her $\mathbf{x}$ için $T\mathbf{x} = A\mathbf{x}$ olur ve bu özelliğe sahip tek matris $A$'dır.
:::

::: proof
Her $\mathbf{x}$ vektörü $x_1\mathbf{e}_1 + \dots + x_n\mathbf{e}_n$ biçimindedir, bu yüzden @eq:linear-combination-map gereğince $T\mathbf{x} = x_1\,T\mathbf{e}_1 + \dots + x_n\,T\mathbf{e}_n$ olur. Bu, $A$'nın sütunlarının $x_j$ ağırlıklarıyla bir doğrusal bileşimidir ve $A\mathbf{x}$'e eşittir. Her $\mathbf{x}$ için ayrıca $T\mathbf{x} = B\mathbf{x}$ ise $B$'nin $j$. sütunu $B\mathbf{e}_j = T\mathbf{e}_j$ olur, bu da $A$'nın $j$. sütunudur. Demek ki $B = A$.
:::

$A$'ya $T$'nin [standart matris]{.idx}i diyoruz. Sütunları, @fig:matrix-columns içinde görüldüğü gibi, standart taban vektörlerinin görüntüleridir. Onu bulmak için $T$'yi $\mathbf{e}_1, \dots, \mathbf{e}_n$ vektörlerine uygulayın ve sonuçları sütun olarak yazın.

::: figure fig:matrix-columns {fig=a1-matrix-columns width=0.95}
$\mathbb{R}^3$'ten $\mathbb{R}^2$'ye giden $T(x, y, z) = (x + 2y,\ -x + 3z)$ dönüşümünün matrisi. (a) Tanım kümesinin standart tabanı $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{e}_3$. (b) Düzlemdeki görüntüleri: $T\mathbf{e}_1 = (1, -1)$, $T\mathbf{e}_2 = (2, 0)$ ve $T\mathbf{e}_3 = (0, 3)$. (c) Görüntüler matrisin sütunlarıdır.
:::

::: example ex:standard-matrix (Standart matrisler)
1. $\mathbb{R}^3$'ün $z = 0$ düzlemi üzerine $(x, y, z) \mapsto (x, y, 0)$ izdüşümü, $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{e}_3$ vektörlerini $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{0}$ vektörlerine gönderir. Bu yüzden matrisinin sütunları $(1, 0, 0)$, $(0, 1, 0)$, $(0, 0, 0)$ olur.
2. $\mathbb{R}^n$'den $\mathbb{R}$'ye giden $\mathbf{x} \mapsto \mathbf{a} \cdot \mathbf{x}$ dönüşümü $\mathbf{e}_j$ vektörünü $a_j$ sayısına gönderir. Matrisi $1 \times n$ boyutlu $\begin{bmatrix} a_1 & \cdots & a_n \end{bmatrix}$ matrisidir, yani $\mathbf{a}^{\mathsf T}$ satırıdır.
3. $\mathbb{R}^3$'ten kendisine giden $\mathbf{x} \mapsto \mathbf{a} \times \mathbf{x}$ dönüşümü, vektörel çarpımın kurallarıyla doğrusaldır. $\mathbf{e}_1$'i $(0, a_3, -a_2)$'ye, $\mathbf{e}_2$'yi $(-a_3, 0, a_1)$'e ve $\mathbf{e}_3$'ü $(a_2, -a_1, 0)$'a gönderir. Bu yüzden matrisi
$$ \begin{bmatrix} 0 & -a_3 & a_2 \\ a_3 & 0 & -a_1 \\ -a_2 & a_1 & 0 \end{bmatrix} . $$
:::

## Herhangi iki uzay arasındaki dönüşümler

$\mathcal{P}_3$'ten $\mathcal{P}_2$'ye bir doğrusal dönüşüm sayı sütunlarına etki etmez. Ama @def:coordinates içindeki koordinatlar her vektörü bir sayı sütununa, her doğrusal dönüşümü de bir matrise çevirir. $\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_n)$, $V$'nin bir tabanı ve $\mathcal{C} = (\mathbf{w}_1, \dots, \mathbf{w}_m)$, $W$'nin bir tabanı olsun.

::: definition def:matrix-of-map (Doğrusal dönüşümün matrisi)
$T \colon V \to W$ doğrusal olsun. $\mathcal{B}$ ve $\mathcal{C}$ tabanlarında $T$ **doğrusal dönüşümün matrisi** (matrix of a linear map), $j$. sütunu $\mathbf{v}_j$'nin görüntüsünün $[T\mathbf{v}_j]_{\mathcal{C}}$ koordinat vektörü olan $m \times n$ boyutlu $[T]_{\mathcal{C}\mathcal{B}}$ matrisidir.
:::

::: lean def:matrix-of-map
:::

Yani $[T]_{\mathcal{C}\mathcal{B}}$ matrisinin $(i, j)$ elemanı, $T\mathbf{v}_j = a_{1j}\mathbf{w}_1 + \dots + a_{mj}\mathbf{w}_m$ ifadesindeki $a_{ij}$ katsayısıdır. Değer kümesinin tabanı önce, tanım kümesinin tabanı sonra yazılır. Böylece sonraki formülde iki $\mathcal{B}$ harfi yan yana durur. $V$ üzerindeki bir operatör için aynı tabanı iki kez kullanırız ve $[T]_{\mathcal{B}\mathcal{B}}$ yerine $[T]_{\mathcal{B}}$ yazarız. $\mathbb{R}^n$'den $\mathbb{R}^m$'ye standart tabanlarda bir dönüşüm için bir vektörün koordinatları elemanlarıdır ve $[T]_{\mathcal{C}\mathcal{B}}$, @thm:matrix-of-map içindeki standart matristir.

::: proposition prop:matrix-coordinates (Matris koordinatlara etki eder)
$V$ içindeki her $\mathbf{v}$ için
$$ [T\mathbf{v}]_{\mathcal{C}} = [T]_{\mathcal{C}\mathcal{B}}\,[\mathbf{v}]_{\mathcal{B}} . $$ {#eq:matrix-coordinates}
:::

::: proof
$[\mathbf{v}]_{\mathcal{B}} = (c_1, \dots, c_n)$ olsun, yani $\mathbf{v} = \sum c_j\mathbf{v}_j$. @eq:linear-combination-map gereğince $T\mathbf{v} = \sum c_j\,T\mathbf{v}_j$ olur. Koordinatlar toplamlara ve katlara uyar (@prop:coordinates-linear), bu yüzden $[T\mathbf{v}]_{\mathcal{C}} = \sum c_j\,[T\mathbf{v}_j]_{\mathcal{C}}$ olur. Bu, $[T]_{\mathcal{C}\mathcal{B}}$ sütunlarının $c_j$ ağırlıklarıyla bir doğrusal bileşimidir ve $[T]_{\mathcal{C}\mathcal{B}}\,[\mathbf{v}]_{\mathcal{B}}$'ye eşittir.
:::

::: lean prop:matrix-coordinates
:::

$T$'yi uygulamak için artık koordinatları alabilir, matrisle çarpabilir ve sonucu $\mathcal{C}$ tabanında okuyabiliriz. Matris bütün dönüşümü $mn$ sayıda saklar.

::: example ex:derivative-matrix (Türevin matrisi)
$D \colon \mathcal{P}_3 \to \mathcal{P}_3$ dönüşümünü $\mathcal{B} = (1, x, x^2, x^3)$ tabanında alın. Taban vektörlerinin görüntüleri $D1 = 0$, $Dx = 1$, $Dx^2 = 2x$ ve $Dx^3 = 3x^2$'dir. Koordinatları $(0, 0, 0, 0)$, $(1, 0, 0, 0)$, $(0, 2, 0, 0)$ ve $(0, 0, 3, 0)$'dır. Bu yüzden
$$ [D]_{\mathcal{B}} = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 3 \\ 0 & 0 & 0 & 0 \end{bmatrix} . $$
$p = 2 - x + 3x^2 + x^3$ için $[D]_{\mathcal{B}}(2, -1, 3, 1) = (-1, 6, 3, 0)$ çarpımı, @fig:derivative-matrix ile gösterildiği gibi $p' = -1 + 6x + 3x^2$ verir.
:::

::: figure fig:derivative-matrix {fig=a1-derivative-matrix width=0.95}
Matris olarak türev. (a) $p = 2 - x + 3x^2 + x^3$ polinomu ve türevi $p' = -1 + 6x + 3x^2$. (b) Aynı adım koordinatlarda: $[D]_{\mathcal{B}}$ matrisi her katsayıyı bir yer yukarı kaydırır ve kuvvetiyle çarpar.
:::

$D$'nin matrisinin rankı 3'tür ve bir sıfır sütunu vardır. Bu sütun çekirdeği, yani sabitleri gösterir. Matris tabanlara bağlıdır. @exr:shift-polynomial içinde $D$'nin matrisini başka bir tabanda bulursunuz ve @sec:change-of-basis kısmında matrisin nasıl değiştiğini görürüz.

## Bileşke çarpımdır

Bölüm 3, $AB$ matrisi dönüşümlerin bileşkesinin matrisi olacak biçimde matris çarpımını tanımladı. Aynı durum herhangi tabanlardaki doğrusal dönüşümler için de geçerlidir.

::: theorem thm:composition-matrix (Bileşkenin matrisi)
$T \colon V \to W$ ve $S \colon W \to U$ doğrusal olsun, $\mathcal{B}$, $\mathcal{C}$, $\mathcal{D}$ de sırasıyla $V$, $W$, $U$ uzaylarının tabanları olsun. O zaman
$$ [S \circ T]_{\mathcal{D}\mathcal{B}} = [S]_{\mathcal{D}\mathcal{C}}\,[T]_{\mathcal{C}\mathcal{B}} . $$ {#eq:composition-matrix}
:::

::: proof
Sol tarafın $j$. sütunu $[S(T\mathbf{v}_j)]_{\mathcal{D}}$'dir. Önce $S$ için, sonra $T$ için @eq:matrix-coordinates gereğince bu, $[S]_{\mathcal{D}\mathcal{C}}\,[T\mathbf{v}_j]_{\mathcal{C}} = [S]_{\mathcal{D}\mathcal{C}}\,[T]_{\mathcal{C}\mathcal{B}}\,[\mathbf{v}_j]_{\mathcal{B}}$ olur. $[\mathbf{v}_j]_{\mathcal{B}} = \mathbf{e}_j$ olduğundan bu, sağdaki çarpımın $j$. sütunudur.
:::

::: lean thm:composition-matrix
:::

İç tabanlar eşleşir: $\mathcal{C}$, $T$'nin değer kümesindeki tabanı ve $S$'nin tanım kümesindeki tabanıdır. @eq:composition-matrix içinde iki $\mathcal{C}$ harfi ortada buluşur. Tıpkı $m \times n$ ile $n \times p$ çarpımında iç boyutların $n$ olarak buluşması gibi.

::: example ex:derivative-integral (Türev ve integral)
$J \colon \mathcal{P}_2 \to \mathcal{P}_3$ ve $D \colon \mathcal{P}_3 \to \mathcal{P}_2$ dönüşümlerini tek terimli tabanlarda alın. $J1 = x$, $Jx = x^2/2$ ve $Jx^2 = x^3/3$ olduğundan
$$ [J] = \begin{bmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & \tfrac12 & 0 \\ 0 & 0 & \tfrac13 \end{bmatrix}, \qquad [D] = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 3 \end{bmatrix} . $$
$[D][J]$ çarpımı $3 \times 3$ birim matristir, yani $\mathcal{P}_2$ üzerinde $DJ = I$ olur. $[J][D]$ çarpımı köşegeni $0, 1, 1, 1$ olan $4 \times 4$ matristir, bu yüzden $JD$ birim dönüşüm değildir: $p$'yi $p - p(0)$'a gönderir. İki matris birbirinin tek yanlı tersidir. @thm:one-sided-inverse buna yalnızca kare olmayan matrisler için izin verir.
:::

## Matrisi hesaplamak

$\mathbb{R}^n$'den $\mathbb{R}^m$'ye başka tabanlarla verilen dönüşümler için koordinatlar bir doğrusal denklem sisteminden gelir. $\mathcal{C}$ tabanını $m \times m$ boyutlu bir $C$ matrisinin sütunları olarak yazın. @eq:coordinates-inverse gereğince $\mathbf{y} = [T\mathbf{v}_j]_{\mathcal{C}}$ koordinat vektörü $C\mathbf{y} = T\mathbf{v}_j$ denklemini çözer. Bütün $n$ sistemin aynı $C$ matrisi vardır, bu yüzden tek bir yok etme hepsini birlikte çözer.

::: algorithm alg:matrix-of-map (Doğrusal dönüşümün matrisi)
1. $\mathcal{B}$ tabanının $T\mathbf{v}_1, \dots, T\mathbf{v}_n$ görüntülerini hesaplayın
2. $m \times (m + n)$ boyutlu $[\,C \mid T\mathbf{v}_1 \cdots T\mathbf{v}_n\,]$ matrisini kurun
3. onu Gauss-Jordan yok etmesiyle $[\,I \mid M\,]$ biçimine indirgeyin
4. bir pivot eksikse durun: $C$'nin sütunları bir taban değildir
5. $M = [T]_{\mathcal{C}\mathcal{B}}$ değerini döndürün
:::

3\. adım işe yarar, çünkü satır işlemleri bir sistemin çözümlerini değiştirmez. $\mathbf{m}_j$, $M$'nin $j$. sütunu olsun. $[\,I \mid M\,]$ satırları $\mathbf{m}_j$'nin $I\mathbf{y} = \mathbf{m}_j$ denklemini çözdüğünü söyler, bu yüzden $C\mathbf{y} = T\mathbf{v}_j$ denklemini de çözer. Bu, @sec:inverses kısmındaki $C^{-1}$ yönteminin $I$ yerine görüntülerle uygulanmış hâlidir ve $M = C^{-1}\,[\,T\mathbf{v}_1 \cdots T\mathbf{v}_n\,]$ değerini verir. Standart tabanlar için çözülecek bir şey yoktur. Go dilinde standart matris, birim vektörler üzerinde bir döngüdür:

```go file=examples/A1/mat/ofmap.go region=standard
// MatrixOf returns the m by n matrix of a linear map t of R^n to R^m.
// Its column j is the image t(e_j) of the standard basis vector e_j.
func MatrixOf(t func(Vec) Vec, n, m int) (Matrix, error) {
    a := Zero(m, n)
    for j := 0; j < n; j++ {
        e := make(Vec, n)
        e[j] = 1
        col := t(e)
        if len(col) != m {
            return nil, ErrSize
        }
        for i := 0; i < m; i++ {
            a[i][j] = col[i]
        }
    }
    return a, nil
}
```

Başka tabanlar için `MatrixIn` fonksiyonu $\mathcal{C}$ tabanını `c` sütunları olarak, görüntüleri `images` sütunları olarak alır. 3. adımdaki indirgemeyi, @sec:lu kısmındaki kısmi pivotlama ile çalıştırır:

```go file=examples/A1/mat/ofmap.go region=bases
// MatrixIn returns the matrix of a linear map in two bases. The columns of
// c are the basis C of the target R^m, and the columns of images are the
// images T b_1, ..., T b_n of the basis B. Column j of the result holds the
// coordinates of T b_j in C: it solves C y = T b_j. The function reduces
// [C | images] to [I | M] and returns M.
func MatrixIn(c, images Matrix) (Matrix, error) {
    m, n := len(c), cols(images)
    if cols(c) != m || len(images) != m {
        return nil, ErrShape
    }
    w := Zero(m, m+n) // the augmented matrix [C | images]
    for i := 0; i < m; i++ {
        copy(w[i], c[i])
        copy(w[i][m:], images[i])
    }
    for k := 0; k < m; k++ {
        p := k // the row with the largest entry in column k
        for i := k + 1; i < m; i++ {
            if math.Abs(w[i][k]) > math.Abs(w[p][k]) {
                p = i
            }
        }
        if math.Abs(w[p][k]) < 1e-12 {
            return nil, ErrBasis // no pivot: the columns of c are dependent
        }
        w[k], w[p] = w[p], w[k]
        pivot := w[k][k]
        for j := k; j < m+n; j++ {
            w[k][j] /= pivot
        }
        for i := 0; i < m; i++ {
            if i != k && w[i][k] != 0 {
                f := w[i][k]
                for j := k; j < m+n; j++ {
                    w[i][j] -= f * w[k][j]
                }
            }
        }
    }
    out := Zero(m, n)
    for i := 0; i < m; i++ {
        copy(out[i], w[i][m:])
    }
    return out, nil
}
```

::: example ex:matrix-in-bases (Başka tabanlarda bir matris)
@fig:matrix-columns içindeki $T(x, y, z) = (x + 2y,\ -x + 3z)$ dönüşümünü, $\mathbb{R}^3$'ün standart tabanını ve $\mathbb{R}^2$'nin $\mathcal{C} = ((1, 1), (1, -1))$ tabanını alın. Görüntüler $(1, -1)$, $(2, 0)$ ve $(0, 3)$'tür ve tek bir indirgeme şunu verir:
$$ \left[\begin{array}{cc|ccc} 1 & 1 & 1 & 2 & 0 \\ 1 & -1 & -1 & 0 & 3 \end{array}\right] \longrightarrow \left[\begin{array}{cc|ccc} 1 & 0 & 0 & 1 & \tfrac32 \\ 0 & 1 & 1 & 1 & -\tfrac32 \end{array}\right] . $$
Böylece $[T]_{\mathcal{C}\mathcal{E}} = \begin{bmatrix} 0 & 1 & \tfrac32 \\ 1 & 1 & -\tfrac32 \end{bmatrix}$ olur. Kontrol olarak $T\mathbf{e}_3 = (0, 3) = \tfrac32(1, 1) - \tfrac32(1, -1)$.
:::

3\. adım her seferinde, ters için olduğu gibi yaklaşık $m^2(m + n)$ işleme mal olur. Go kodundaki $10^{-12}$ toleranslı test, çok küçük bir pivotu sıfır sayar. Bu, kayan noktalı sayılar için olağan bir seçimdir.

::: pitfall pit:columns-are-coordinates
$[T]_{\mathcal{C}\mathcal{B}}$ matrisinin sütunları, $T\mathbf{v}_j$ görüntülerinin kendisi değil, onların $\mathcal{C}$ içindeki koordinatlarıdır. İkisi yalnızca $\mathbb{R}^m$'nin standart tabanında aynıdır. @ex:matrix-in-bases içinde $T\mathbf{e}_1 = (1, -1)$ görüntüsü $(0, 1)$ sütunu olarak görünür.
:::

::: pitfall pit:basis-order
Taban bir listedir ve sırası önemlidir. $\mathcal{B}$'nin iki vektörünün yerini değiştirirsek matrisin iki sütunu yer değiştirir. $\mathcal{C}$'nin iki vektörünün yerini değiştirirsek iki satır yer değiştirir.
:::

Bu kitabın Lean kütüphanesi `matrixOf T` standart matrisini $T\mathbf{e}_j$ sütunlarıyla tanımlar ve @thm:matrix-of-map teoremini ispatlar. Ayrıca `matrixOf` fonksiyonunun Mathlib'in `LinearMap.toMatrix'` fonksiyonuyla uyuştuğunu ispatlar. İki tabandaki matris `matrixIn` fonksiyonudur ve Mathlib'in `LinearMap.toMatrix` fonksiyonuyla uyuşur. Bu köprülerle @prop:matrix-coordinates ve @thm:composition-matrix, Mathlib'in `toMatrix` hakkındaki teoremlerinden çıkar.

::: lean thm:matrix-of-map
:::

::: check chk:matrix-of-a-map
1. $(x, y) \mapsto (y, x)$ yansımasının ve $(x, y, z) \mapsto (z, x)$ dönüşümünün standart matrisini bulun.
2. @ex:map-from-basis içindeki $T(a + bx + cx^2) = (a + b,\ b + 2c)$ dönüşümünün matrisini $1, x, x^2$ tabanında ve $\mathbb{R}^2$'nin standart tabanında bulun.
3. $D \colon \mathcal{P}_2 \to \mathcal{P}_2$ dönüşümünün matrisini $1, x, x^2$ tabanında bulun ve onunla $D(4 - 2x + 5x^2)$ ifadesini bulun.
:::
