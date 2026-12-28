---
title: Elemanter matrisler
source: content/A1-linear-algebra/03-matrices/04-elementary-matrices.md
source_hash: "14dc6e7d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, bir matrisi [[row-operation|satır işlemleri]] ile değiştirdi. Her satır işlemi aynı zamanda bir çarpımdır: bir matrisle soldan çarpmadır. Bu, yok etmeyi matrislerle yapılan cebire dönüştürür ve tersinirlik için ana ölçütü verir.

::: definition def:elementary-matrix (Elemanter matris)
$n \times n$ boyutlu bir **elemanter matris** (elementary matrix), birim matris $I_n$'den tek bir satır işlemiyle elde edilen matristir. Üç türü vardır:

1. $P_{ij}$, $I$'dan $R_i \leftrightarrow R_j$ yer değiştirmesiyle elde edilir;
2. $D_i(c)$, $I$'dan $c \neq 0$ olmak üzere $R_i \to cR_i$ ile elde edilir;
3. $E_{ij}(c)$, $I$'dan $i \neq j$ olmak üzere $R_i \to R_i + cR_j$ ile elde edilir.
:::

::: lean def:elementary-matrix
:::

$n = 3$ için üç örnek şunlardır:
$$ P_{12} = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad D_2(5) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 5 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad E_{31}(-2) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ -2 & 0 & 1 \end{bmatrix}. $$

::: proposition prop:row-operation-product (Satır işlemi bir çarpımdır)
$A$ bir $n \times p$ matrisi olsun ve $E$, bir satır işleminin $I_n$'den elde ettiği elemanter matris olsun. O zaman aynı satır işlemi $A$'dan $EA$'yı elde eder.
:::

::: proof
Çarpımın satır görünümüne göre, $EA$'nın $i$. satırı, $E$'nin $i$. satırının $A$ ile çarpımıdır. Bu, $A$'nın satırlarının, $E$'nin $i$. satırındaki elemanlar ağırlık olmak üzere bir bileşimidir. İşlemin değiştirmediği bir $i$ satırı için $E$'nin $i$. satırı $\mathbf{e}_i$'dir ve $EA$'nın $i$. satırı $A$'nın $i$. satırıdır. Yer değiştirmede $P_{ij}$'nin $i$. satırı $\mathbf{e}_j$'dir, bu yüzden $P_{ij}A$'nın $i$. satırı $A$'nın $j$. satırıdır; $j$. satırı da aynı biçimde $A$'nın $i$. satırıdır. $D_i(c)$ için $D_i(c)$'nin $i$. satırı $c\mathbf{e}_i$'dir ve bu, $A$'nın $i$. satırının $c$ katını verir. $E_{ij}(c)$ için $i$. satır $\mathbf{e}_i + c\mathbf{e}_j$'dir ve bu, $A$'nın $i$. satırı artı $A$'nın $j$. satırının $c$ katını verir.
:::

::: lean prop:row-operation-product
:::

Demek ki bir satır işlemi yapmak için matrisi işlemin elemanter matrisiyle soldan çarpın. Sağdan çarpma ise sütunlara etki eder: $AE$, aynı işlemin $A$'nın sütunlarına uygulanmasının sonucudur. $E_{ij}(c)$ için $i$ ve $j$'nin rolleri yer değiştirir.

## Düzlemin üç elemanter dönüşümü

Düzlemde üç tür, üç basit dönüşümdür. $P_{12}$ yer değiştirmesi, $y = x$ doğrusuna göre yansımadır. $D_1(c)$ ölçeklemesi, $x$ ekseni boyunca $c$ çarpanıyla uzatır ve $c < 0$ olduğunda düzlemi ters çevirir. $E_{12}(c)$ matrisi bir kaymadır: $x$ eksenini sabit tutar ve her yatay doğruyu yüksekliğinin $c$ katı kadar kaydırır. @fig:elementary-matrices üç dönüşümü gösteriyor.

::: figure fig:elementary-matrices {fig=a1-elementary-matrices width=1.0}
Üç tür elemanter matris, ızgaraya ve bir eve etki eder. (a) $P_{12}$ yer değiştirmesi $y = x$ doğrusuna göre yansıtır. (b) $D_1(2)$ ölçeklemesi $x$ ekseni boyunca uzatır. (c) $E_{12}(1)$ matrisi sağa doğru kaydırır. Her dönüşümün aynı türden bir tersi vardır.
:::

## Elemanter matrislerin tersleri

Bölüm 2, her satır işleminin aynı türden bir satır işlemiyle geri alınabildiğini gösterdi. Matris diliyle bu şunu söyler:
$$ P_{ij}^{-1} = P_{ij}, \qquad D_i(c)^{-1} = D_i(1/c), \qquad E_{ij}(c)^{-1} = E_{ij}(-c). $$ {#eq:elementary-inverses}
Örneğin @prop:row-operation-product gereğince $E_{ij}(-c)E_{ij}(c)$, $E_{ij}(c)$ üzerinde $R_i \to R_i - cR_j$ işleminin sonucudur. Bu işlem $R_i \to R_i + cR_j$ işlemini geri alır ve $I$'yı verir. Böylece her elemanter matris tersinirdir ve tersi de elemanterdir.

## Çarpım olarak yok etme

$A$'nın satır indirgemesi bir satır işlemleri dizisidir. Bu işlemlerin elemanter matrisleri sırasıyla $E_1, E_2, \dots, E_k$ ise @prop:row-operation-product gereğince
$$ E_k \cdots E_2 E_1 A = R , $$ {#eq:elimination-product}
olur. Burada $R$, $A$'nın indirgenmiş basamak biçimidir. $E = E_k \cdots E_1$ çarpımı @prop:inverse-product gereğince tersinirdir ve $EA = R$ olur.

::: example ex:elimination-product (Çarpım olarak yok etme)
$A = \begin{bmatrix} 2 & 1 \\ 6 & 4 \end{bmatrix}$ olsun. $R_2 \to R_2 - 3R_1$ işlemi $\begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$ verir. Sonra $R_1 \to R_1 - R_2$ işlemi $\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$ verir ve $R_1 \to \tfrac12 R_1$ işlemi $I$'yı verir. Böylece
$$ D_1(\tfrac12)\, E_{12}(-1)\, E_{21}(-3)\, A = I . $$
@thm:one-sided-inverse gereğince $A^{-1} = D_1(\tfrac12) E_{12}(-1) E_{21}(-3) = \begin{bmatrix} 2 & -\tfrac12 \\ -3 & 1 \end{bmatrix}$ olur ve bu, @eq:inverse-two ile uyuşur. Her çarpanı ters sırayla geri alın:
$$ A = E_{21}(3)\, E_{12}(1)\, D_1(2) . $$
Demek ki $A$, üç elemanter matrisin çarpımıdır: bir uzatma, bir kayma ve ikinci bir kayma.
:::

Örnek her tersinir matris için işler. Bu, kısmın ana teoremini verir.

::: theorem thm:invertible-elementary (Tersinir matrisler)
$n \times n$ boyutlu bir $A$ matrisi için şu önermeler denktir:

1. $A$ tersinirdir;
2. $A\mathbf{x} = \mathbf{0}$ sisteminin tek çözümü $\mathbf{x} = \mathbf{0}$'dır;
3. $A$'nın indirgenmiş basamak biçimi $I$'dır;
4. $A$, elemanter matrislerin çarpımıdır.
:::

::: proof
1'den 2'ye: $A\mathbf{x} = \mathbf{0}$ için $\mathbf{x} = A^{-1}A\mathbf{x} = \mathbf{0}$ olur. 2'den 3'e: serbest değişken yoksa $n$ sütunun her birinde bir pivot vardır, bu yüzden kare matris $A$'nın indirgenmiş basamak biçimi $I$'dır. 3'ten 4'e: @eq:elimination-product gereğince $E_k \cdots E_1 A = I$ olur. Soldan $E_1^{-1} \cdots E_k^{-1}$ ile çarparsak $A = E_1^{-1} \cdots E_k^{-1}$ elde ederiz. Bu, @eq:elementary-inverses gereğince elemanter matrislerin çarpımıdır. 4'ten 1'e: elemanter matrisler tersinirdir ve @prop:inverse-product gereğince tersinir matrislerin çarpımı da tersinirdir.
:::

::: lean thm:invertible-elementary
:::

@fig:elementary-matrices ile birlikte okunduğunda 4. önerme bir resimdir: düzlemin her tersinir dönüşümü, yansımalar, uzatmalar ve kaymalar dizisidir. Bölüm 6 listeye başka önermeler ekler, Bölüm 7 ise determinantla ilgili bir önerme ekler.

::: pitfall pit:left-or-right
Çarpanların sırası önemlidir. @eq:elimination-product içinde ilk satır işlemi $E_1$'dir ve $A$'nın hemen yanında, yani $E$'lerin çarpımının en sağında durur. $E$ ile sağdan çarpmak bir satır işlemi değil, bir sütun işlemi yapar.
:::

::: check chk:elementary-matrices
1. $R_3 \to R_3 + 4R_1$ için $3 \times 3$ elemanter matrisi ve tersini yazın.
2. $P_{12} \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ ve $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} P_{12}$ çarpımlarını hesaplayın. Hangisi satırların yerini değiştirir?
3. $\begin{bmatrix} 1 & 0 \\ 3 & 2 \end{bmatrix}$ matrisini elemanter matrislerin çarpımı olarak yazın.
:::
