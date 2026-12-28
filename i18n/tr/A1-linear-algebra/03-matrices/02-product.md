---
title: Çarpım
source: content/A1-linear-algebra/03-matrices/02-product.md
source_hash: "f87643a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemin bir dönüşümünü yapın, sonra bir başkasını yapın. Sonuç yine toplamları ve katları koruyan bir dönüşümdür, bu yüzden @rem:every-linear-map gereğince bir matrisi vardır. Bu kısım o matrisi bulur. Ona iki matrisin çarpımı diyoruz ve çarpımın bütün kuralı bu tek fikirden çıkar.

## Bileşke olarak çarpım

$B$ bir $n \times p$ matrisi, $A$ bir $m \times n$ matrisi olsun. $B$'nin dönüşümü $\mathbb{R}^p$'yi $\mathbb{R}^n$'ye, $A$'nın dönüşümü $\mathbb{R}^n$'yi $\mathbb{R}^m$'ye götürür. Böylece önce $B$'yi, sonra $A$'yı uygulayabiliriz: $\mathbf{x} \mapsto A(B\mathbf{x})$. @eq:columns-images gereğince bu dönüşümün matrisinin $j$. sütunu $\mathbf{e}_j$'nin görüntüsüdür, bu da $A(B\mathbf{e}_j) = A\mathbf{b}_j$ olur.

::: definition def:matrix-product (Matris çarpımı)
$A$ bir $m \times n$ matrisi, $B$ sütunları $\mathbf{b}_1, \dots, \mathbf{b}_p$ olan bir $n \times p$ matrisi olsun. $AB$ **matris çarpımı** (matrix product), sütunları $A\mathbf{b}_1, \dots, A\mathbf{b}_p$ olan $m \times p$ matrisidir:
$$ AB = \begin{bmatrix} A\mathbf{b}_1 & A\mathbf{b}_2 & \cdots & A\mathbf{b}_p \end{bmatrix}. $$
Çarpım yalnızca $A$'nın sütun sayısı $B$'nin satır sayısına eşit olduğunda tanımlıdır.
:::

::: lean def:matrix-product
:::

::: theorem thm:product-composition (Çarpım bileşkedir)
$A$ bir $m \times n$ matrisi, $B$ bir $n \times p$ matrisi olsun. $\mathbb{R}^p$ içindeki her $\mathbf{x}$ için
$$ (AB)\mathbf{x} = A(B\mathbf{x}). $$
Yani $AB$'nin dönüşümü, önce $B$'nin sonra $A$'nın dönüşümüdür.
:::

::: proof
$\mathbf{x} = x_1\mathbf{e}_1 + \dots + x_p\mathbf{e}_p$ yazın. O zaman $B\mathbf{x} = x_1\mathbf{b}_1 + \dots + x_p\mathbf{b}_p$ olur. @prop:mulvec-linear gereğince $A$'nın dönüşümü toplamları ve katları korur, bu yüzden
$$ A(B\mathbf{x}) = x_1 A\mathbf{b}_1 + \dots + x_p A\mathbf{b}_p . $$
Sağ taraf, $AB$'nin sütunlarının $x_1, \dots, x_p$ ağırlıklarıyla doğrusal bileşimidir, yani $(AB)\mathbf{x}$'tir.
:::

::: lean thm:product-composition
:::

$AB$'yi sağdan sola okuyun: önce $B$ etki eder. Bu sıra, önce $g$'nin etki ettiği $f(g(x))$ ile aynıdır.

## Çarpımı hesaplamanın dört yolu

Tanım çarpımı sütun sütun verir. Diğer üç yol aynı sayıların farklı bir sırayla kullanılmasından çıkar ve her biri işe yarar. $A$ bir $m \times n$, $B$ bir $n \times p$ matrisi olsun.

1. *Elemanlar.* $AB$'nin $i$. satırı ve $j$. sütunundaki eleman, $A$'nın $i$. satırı ile $B$'nin $j$. sütununun çarpımıdır:
$$ (AB)_{ij} = a_{i1}b_{1j} + a_{i2}b_{2j} + \dots + a_{in}b_{nj} = \sum_{k=1}^{n} a_{ik} b_{kj} . $$ {#eq:product-entry}
Bu, $A$'nın $i$. satırıyla $B$'nin $j$. sütununun iç çarpımıdır.
2. *Sütunlar.* $AB$'nin $j$. sütunu $A\mathbf{b}_j$'dir; bu, $A$'nın sütunlarının, $\mathbf{b}_j$'nin elemanları ağırlık olarak alınan doğrusal bileşimidir. Bu, tanımın kendisidir.
3. *Satırlar.* $AB$'nin $i$. satırı, $A$'nın $i$. satırının $B$ ile çarpımıdır; bu, $B$'nin satırlarının, $A$'nın $i$. satırının elemanları ağırlık olarak alınan doğrusal bileşimidir.
4. *Sütun çarpı satır toplamları.* $AB$, $k$ üzerinden $A$'nın $k$. sütunu ile $B$'nin $k$. satırının çarpımlarının toplamıdır. Her terim, elemanları $a_{ik}b_{kj}$ olan bir $m \times p$ matrisidir ve [dış çarpım]{.idx} adını alır.

Dördü de $(i, j)$ yerinde aynı $\sum_k a_{ik}b_{kj}$ toplamını verir, bu yüzden aynı sonucu verirler. Eleman formülü için $A\mathbf{b}_j$ sütununun $i$. elemanı $a_{i1}b_{1j} + \dots + a_{in}b_{nj}$'dir, bu da @eq:product-entry formülüdür.

::: example ex:product-four-ways (Bir çarpım, dört yol)
Şu matrisleri alın:
$$ A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}, \qquad B = \begin{bmatrix} 2 & 0 \\ 1 & 3 \end{bmatrix}. $$
Elemanlarla $(AB)_{11} = 1 \cdot 2 + 2 \cdot 1 = 4$, $(AB)_{12} = 1 \cdot 0 + 2 \cdot 3 = 6$, $(AB)_{21} = 3 \cdot 2 + 4 \cdot 1 = 10$ ve $(AB)_{22} = 3 \cdot 0 + 4 \cdot 3 = 12$ olur. Sütunlarla ilk sütun $2(1, 3) + 1(2, 4) = (4, 10)$'dur. Satırlarla ilk satır $1 \cdot (2, 0) + 2 \cdot (1, 3) = (4, 6)$'dır. Dış çarpımlarla
$$ AB = \begin{bmatrix} 1 \\ 3 \end{bmatrix} \begin{bmatrix} 2 & 0 \end{bmatrix} + \begin{bmatrix} 2 \\ 4 \end{bmatrix} \begin{bmatrix} 1 & 3 \end{bmatrix} = \begin{bmatrix} 2 & 0 \\ 6 & 0 \end{bmatrix} + \begin{bmatrix} 2 & 6 \\ 4 & 12 \end{bmatrix} = \begin{bmatrix} 4 & 6 \\ 10 & 12 \end{bmatrix}. $$
:::

@fig:product-four-ways, dört yolun her birinin kullandığı sayıları renklendirir.

::: figure fig:product-four-ways {fig=a1-product-four-ways width=1.0}
@ex:product-four-ways içindeki çarpımın dört görünümü. $A$ ve $B$'nin renkli hücreleri, $AB$'nin renkli hücrelerini oluşturan sayılardır. (a) Bir eleman, bir satır çarpı bir sütundur. (b) Bir sütun, $A$ çarpı $B$'nin bir sütunudur. (c) Bir satır, $A$'nın bir satırı çarpı $B$'dir. (d) Çarpım, iki dış çarpımın toplamıdır.
:::

## Sıra önemlidir

Aynı örnekte,
$$ BA = \begin{bmatrix} 2 & 0 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} = \begin{bmatrix} 2 & 4 \\ 10 & 14 \end{bmatrix} \neq AB . $$
Yani matris çarpımı değişmeli değildir. Resim bunun nedenini açıklar. Önce dönme sonra kayma, bir evi, önce kayma sonra dönmenin taşıdığı yerden farklı bir yere taşır.

::: example ex:composition-order (Döndürün ve kaydırın)
$S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kayma, $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ise $90^\circ$ dönme olsun. Önce dönmenin, sonra kaymanın matrisi
$$ SR = \begin{bmatrix} 1 & -1 \\ 1 & 0 \end{bmatrix}, \qquad \text{ve} \qquad RS = \begin{bmatrix} 0 & -1 \\ 1 & 1 \end{bmatrix} $$
ise önce kaymanın, sonra dönmenin matrisidir. $\mathbf{e}_1$'i izleyin: dönme onu $\mathbf{e}_2$'ye çevirir, kayma da $\mathbf{e}_2$'yi $(1, 1)$'e taşır. Diğer sırada kayma $\mathbf{e}_1$'i korur, dönme onu $(0, 1)$'e çevirir.
:::

@fig:composition her iki sırayı bir ev resmi üzerinde çizer.

::: figure fig:composition {fig=a1-composition width=1.0}
Aynı iki dönüşüm bir ev üzerinde iki sırayla. Üst satır: (a) ev, (b) $R$ dönmesinden sonra, (c) $S$ kaymasından sonra; bu $SR$'yi verir. Alt satır: (d) ev, (e) $S$'den sonra, (f) $R$'den sonra; bu $RS$'yi verir. Son resimler farklıdır, bu yüzden $SR \neq RS$.
:::

Bazı matris çiftleri değişmelidir. Her matris kendisiyle, sıfır matrisiyle ve aşağıdaki birim matrisle değişmelidir. Düzlemin iki dönmesi değişmelidir, çünkü her iki sıra da açıların toplamı kadar döndürür. @exr:commuting, verilen bir matrisle hangi matrislerin değişmeli olduğunu sorar.

## Birim matris ve çarpımın kuralları

::: definition def:identity-matrix (Birim matris)
$n \times n$ **birim matris** (identity matrix) $I$ ya da $I_n$, elemanları köşegende 1, başka yerlerde 0 olan matristir. Sütunları $\mathbf{e}_1, \dots, \mathbf{e}_n$'dir, bu yüzden $\mathbb{R}^n$ içindeki her $\mathbf{x}$ için $I\mathbf{x} = \mathbf{x}$ olur.
:::

::: lean def:identity-matrix
:::

::: proposition prop:product-rules (Çarpımın kuralları)
$A$, $B$ ve $C$ matris, $c$ bir sayı olsun. Boyutlar her iki tarafı tanımlı kıldığında

1. $(AB)C = A(BC)$;
2. $A(B + C) = AB + AC$ ve $(A + B)C = AC + BC$;
3. $c(AB) = (cA)B = A(cB)$;
4. $m \times n$ bir $A$ matrisi için $I_m A = A = A I_n$.
:::

::: proof
Kural 1 için, @thm:product-composition iki kez uygulanınca her iki taraf da dönüşümü $\mathbf{x} \mapsto A(B(C\mathbf{x}))$ olan matrislerdir. Bir matris dönüşümüyle belirlenir, çünkü sütunları $\mathbf{e}_1, \dots, \mathbf{e}_n$'nin görüntüleridir. Böylece iki taraf eşittir. Kural 2 ve 3, @eq:product-entry formülünden çıkar, çünkü $\sum_k a_{ik}(b_{kj} + c_{kj}) = \sum_k a_{ik}b_{kj} + \sum_k a_{ik}c_{kj}$ olur ve diğer kurallar için de aynısı geçerlidir. Kural 4 için $IA$'nın $j$. sütunu $I\mathbf{a}_j = \mathbf{a}_j$, $AI$'nın $j$. sütunu $A\mathbf{e}_j = \mathbf{a}_j$'dir.
:::

::: lean prop:product-rules
:::

Kural 1 sayesinde $ABC$'yi parantezsiz yazabiliriz ve bir kare matrisin kuvvetlerini tanımlamamıza izin verir: $A^2 = AA$, $A^3 = AAA$ ve $A^0 = I$. $90^\circ$ dönme olan $R$ için $R^2 = -I$, yani yarım tur, ve $R^4 = I$, yani tam turdur.

::: pitfall pit:cancel
$AB = AC$ eşitliğinden $B = C$ sonucunu, $AB = 0$ eşitliğinden de $A = 0$ ya da $B = 0$ sonucunu çıkaramazsınız. Örneğin $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ için $A^2 = 0$ olur ama $A \neq 0$'dır. $A$'nın dönüşümü $\mathbf{e}_2$'yi $\mathbf{e}_1$'e, $\mathbf{e}_1$'i $\mathbf{0}$'a gönderir, bu yüzden iki adım her şeyi $\mathbf{0}$'a gönderir. Sadeleştirme yalnızca $A$'nın bir tersi olduğunda mümkündür; bu, @sec:inverses konusudur.
:::

::: pitfall pit:entrywise
Çarpım, eleman eleman çarpım değildir. Elemanları $a_{ij}b_{ij}$ olan matrisin Hadamard çarpımı diye ayrı bir adı vardır ve bir bileşkenin matrisi değildir.
:::

## Çarpımı hesaplamak

Eleman formülü @eq:product-entry, ders kitaplarındaki $i$, $j$, $k$ indisli üç katlı döngüdür. $mp$ elemanın her biri $n$ çarpma ve $n - 1$ toplama ister, bu yüzden çarpımın maliyeti yaklaşık $2mnp$ işlemdir, iki $n \times n$ matris için de $2n^3$'tür.

::: algorithm alg:matrix-product (Matris çarpımı)
1. $C$, $m \times p$ boyutlu sıfır matrisi olsun
2. $i = 1, 2, \dots, m$ için
3. | $k = 1, 2, \dots, n$ için
4. | | $B$'nin $k$. satırının $a_{ik}$ katını $C$'nin $i$. satırına ekleyin
5. $C$'yi döndürün
:::

Algoritmadaki döngüde $k$ ortadadır. Böylece iç döngü $B$'nin bir satırı boyunca ve $C$'nin bir satırı boyunca ilerler; bu satırlar bellekte yan yanadır. Bu, çarpımın satır görünümüdür ve bir bilgisayarda eleman formülündeki $i$, $j$, $k$ sırasından daha hızlıdır. Liste, kitabın Go kodudur.

```go file=examples/A1/mat/mul.go region=ijk
// Mul returns the product ab of an m by n matrix a and an n by p
// matrix b. The loop order i, k, j reads b and c row by row.
func Mul(a, b Matrix) (Matrix, error) {
    m, n, p := len(a), len(b), cols(b)
    if cols(a) != n {
        return nil, ErrShape
    }
    c := Zero(m, p)
    for i := 0; i < m; i++ {
        ci := c[i]
        for k := 0; k < n; k++ {
            aik := a[i][k]
            bk := b[k]
            for j := 0; j < p; j++ {
                ci[j] += aik * bk[j]
            }
        }
    }
    return c, nil
}
```

Büyük matrislerde maliyet yalnızca işlemlerde değildir. Bir işlemci kendine yakın küçük bir bellek tutar: önbellek. $B$ önbelleğe sığmadığında, $B$ üzerindeki her geçiş onu yeniden ana bellekten getirir. @sec:blocks matrisleri önbelleğe sığan karolara böler ve kazancı ölçer.

::: check chk:product
1. $A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ ve $B = \begin{bmatrix} 3 & 0 \\ 1 & 1 \end{bmatrix}$ için $AB$ ve $BA$'yı hesaplayın.
2. $A$ bir $2 \times 3$, $B$ bir $3 \times 4$ matrisi ise $AB$ ve $BA$'dan hangisi tanımlıdır ve boyutu nedir?
3. @sec:matrices-as-maps kısmındaki dönme matrisleri için $R_\alpha R_\beta = R_{\alpha + \beta}$ olduğunu gösterin.
:::
