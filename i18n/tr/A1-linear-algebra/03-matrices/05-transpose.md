---
title: Devrik ve simetrik matrisler
source: content/A1-linear-algebra/03-matrices/05-transpose.md
source_hash: "33b73c6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir matrisin satırları ve sütunları bir çarpımda iki farklı rol oynar. Devrik, bu ikisinin yerini değiştirir.

::: definition def:transpose (Devrik)
$m \times n$ boyutlu bir $A$ matrisinin **devrik**i (transpose), $n \times m$ boyutlu $A^{\mathsf T}$ matrisidir. Elemanları şöyledir:
$$ (A^{\mathsf T})_{ij} = a_{ji} . $$
$A^{\mathsf T}$ matrisinin $i$. satırı, $A$ matrisinin $i$. sütunudur.
:::

::: lean def:transpose
:::

Örneğin,
$$ \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}^{\mathsf T} = \begin{bmatrix} 1 & 4 \\ 2 & 5 \\ 3 & 6 \end{bmatrix}. $$
$\mathbb{R}^n$ içindeki bir $\mathbf{x}$ sütun vektörünün devriği, $1 \times n$ boyutlu bir matristir, yani bir satırdır. Bu gösterimle [[dot-product|iç çarpım]] bir matris çarpımı olur: $\mathbf{x}^{\mathsf T}\mathbf{y} = x_1y_1 + \dots + x_ny_n = \mathbf{x} \cdot \mathbf{y}$. Burada $1 \times 1$ boyutlu matrisi bir sayı olarak okuruz.

::: proposition prop:transpose-rules (Devrik kuralları)
Boyutlar her iki tarafı da tanımlı kıldığında $(A^{\mathsf T})^{\mathsf T} = A$, $(A + B)^{\mathsf T} = A^{\mathsf T} + B^{\mathsf T}$, $(cA)^{\mathsf T} = cA^{\mathsf T}$ ve $I^{\mathsf T} = I$ olur.
:::

::: lean prop:transpose-rules
:::

Her kural eleman eleman sağlanır. Çarpım kuralı, tersin kuralı gibi sırayı tersine çevirir.

::: proposition prop:transpose-product (Çarpımın devriği)
$A$, $m \times n$ ve $B$, $n \times p$ boyutlu ise $(AB)^{\mathsf T} = B^{\mathsf T} A^{\mathsf T}$ olur. $A$ tersinir ise $A^{\mathsf T}$ de tersinirdir ve $(A^{\mathsf T})^{-1} = (A^{-1})^{\mathsf T}$ olur.
:::

::: proof
$(AB)^{\mathsf T}$ matrisinin $(i, j)$ elemanı, $AB$ matrisinin $(j, i)$ elemanıdır ve bu $\sum_k a_{jk}b_{ki}$ toplamına eşittir. $B^{\mathsf T}A^{\mathsf T}$ matrisinin $(i, j)$ elemanı $\sum_k (B^{\mathsf T})_{ik}(A^{\mathsf T})_{kj} = \sum_k b_{ki}a_{jk}$ toplamıdır ve bu aynı toplamdır. İkinci iddia için $AA^{-1} = I$ eşitliğinin devriğini alın: $(A^{-1})^{\mathsf T}A^{\mathsf T} = I^{\mathsf T} = I$ elde edilir. Sonra @thm:one-sided-inverse sonucunu kullanın.
:::

::: lean prop:transpose-product
:::

İlk kural, bir matrisi iç çarpımın bir yanından diğer yanına taşır. $\mathbb{R}^n$ içindeki $\mathbf{x}$ ve $\mathbb{R}^m$ içindeki $\mathbf{y}$ için
$$ (A\mathbf{x}) \cdot \mathbf{y} = (A\mathbf{x})^{\mathsf T}\mathbf{y} = \mathbf{x}^{\mathsf T}A^{\mathsf T}\mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y}) . $$ {#eq:transpose-dot}
Devriğin önemli olmasının nedeni bu özdeşliktir. Özdeşlik, Bölüm 10'da izdüşümler için ve Bölüm 11'de en küçük kareler için yeniden karşımıza çıkar.

## Simetrik ve çarpık simetrik matrisler

::: definition def:symmetric-matrix (Simetrik matris)
Bir kare $A$ matrisi, $A^{\mathsf T} = A$ olduğunda, yani her $i$ ve $j$ için $a_{ij} = a_{ji}$ olduğunda **simetrik** (symmetric) matristir. $A^{\mathsf T} = -A$ olduğunda [çarpık simetrik]{.idx} matristir.
:::

::: lean def:symmetric-matrix
:::

Simetrik bir matris, köşegenine göre kendisinin ayna görüntüsüdür:
$$ \begin{bmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{bmatrix} \text{ simetriktir}, \qquad \begin{bmatrix} 0 & 3 \\ -3 & 0 \end{bmatrix} \text{ çarpık simetriktir}. $$
$a_{ii} = -a_{ii}$ olduğundan çarpık simetrik bir matrisin köşegeni sıfırdır. Her kare matris, bir simetrik ve bir çarpık simetrik matrisin toplamıdır:
$$ A = \tfrac12 (A + A^{\mathsf T}) + \tfrac12 (A - A^{\mathsf T}) , $$
ve @exr:symmetric-split sizden bu iki parçanın tek olduğunu göstermenizi ister.

Simetrik matrisler birçok kaynaktan gelir. Şehirler arasındaki uzaklıkların tablosu, @sec:walks kısmındaki bir yol ağının komşuluk matrisi ve çok değişkenli bir fonksiyonun ikinci türevleri bunlara örnektir. Bölüm 12, simetrik bir matrisin, yalnızca uzattığı ve birbirine dik olan yönlerden oluşan tam bir takımı olduğunu gösterir.

## A devrik A matrisi

Her $m \times n$ boyutlu $A$ matrisi için $n \times n$ boyutlu $A^{\mathsf T}A$ matrisi simetriktir, çünkü @prop:transpose-product gereğince $(A^{\mathsf T}A)^{\mathsf T} = A^{\mathsf T}(A^{\mathsf T})^{\mathsf T} = A^{\mathsf T}A$ olur. Bu matrisin $(i, j)$ elemanı $\mathbf{a}_i \cdot \mathbf{a}_j$ değeridir, yani $A$ matrisinin $i$. ve $j$. sütunlarının iç çarpımıdır. Köşegeninde $\|\mathbf{a}_i\|^2$ uzunluk kareleri bulunur. @eq:transpose-dot gereğince
$$ \mathbf{x} \cdot (A^{\mathsf T}A\mathbf{x}) = (A\mathbf{x}) \cdot (A\mathbf{x}) = \|A\mathbf{x}\|^2 \ge 0 . $$
Bu sayı yalnızca $A\mathbf{x} = \mathbf{0}$ olduğunda sıfırdır. Bu yüzden $A^{\mathsf T}A$ ve $A$ matrislerinin homojen sistemlerinin çözümleri aynıdır: $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$ ise $\|A\mathbf{x}\|^2 = 0$ olur, dolayısıyla $A\mathbf{x} = \mathbf{0}$ olur.

::: example ex:gram (İç çarpımlar matrisi)
$A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 0 & 1 \end{bmatrix}$ olsun. Sütunları $\mathbf{a}_1 = (1, 1, 0)$ ve $\mathbf{a}_2 = (0, 1, 1)$ vektörleridir. O zaman
$$ A^{\mathsf T}A = \begin{bmatrix} \mathbf{a}_1 \cdot \mathbf{a}_1 & \mathbf{a}_1 \cdot \mathbf{a}_2 \\ \mathbf{a}_2 \cdot \mathbf{a}_1 & \mathbf{a}_2 \cdot \mathbf{a}_2 \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \qquad AA^{\mathsf T} = \begin{bmatrix} 1 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 1 \end{bmatrix}. $$
İkisi de simetriktir ve boyutları farklıdır. Sütunlar arasındaki açı için $\cos\theta = 1/(\sqrt2\sqrt2) = \tfrac12$ olur, dolayısıyla $\theta = 60^\circ$ bulunur.
:::

::: pitfall pit:transpose-order
$(AB)^{\mathsf T}$ matrisi $B^{\mathsf T}A^{\mathsf T}$ matrisine eşittir, $A^{\mathsf T}B^{\mathsf T}$ matrisine değil. $2 \times 3$ boyutlu bir $A$ matrisi ve $3 \times 4$ boyutlu bir $B$ matrisi için $A^{\mathsf T}B^{\mathsf T}$ çarpımı tanımlı bile değildir.
:::

::: pitfall pit:symmetric-product
İki simetrik matrisin çarpımı genel olarak simetrik değildir. $(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T} = BA$ olur ve bu yalnızca $A$ ile $B$ değişmeli olduğunda $AB$ matrisine eşittir.
:::

::: check chk:transpose
1. $\begin{bmatrix} 1 & 0 & 2 \\ 3 & -1 & 4 \end{bmatrix}$ matrisinin devriğini yazın.
2. Her kare $A$ matrisi için $A + A^{\mathsf T}$ matrisinin simetrik olduğunu gösterin.
3. $\mathbf{u} = (1, 2)$ için $2 \times 2$ boyutlu $\mathbf{u}\mathbf{u}^{\mathsf T}$ matrisini ve $\mathbf{u}^{\mathsf T}\mathbf{u}$ sayısını hesaplayın.
:::
