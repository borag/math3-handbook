---
title: Schur tümleyeni
source: content/C3-numerical-linear-algebra/03-lu-cholesky/04-luc-schur.md
source_hash: "ab8ea899"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dış çarpım biçimi @eq:luc-outer bir adımdan sonra $A_{22} - v w^{\mathsf T}/a_{11}$ matrisini bırakır, bloklu biçim @eq:luc-blocked ise $A_{22} - L_{21} U_{12}$ matrisini bırakır. İkisi de aynı nesnedir, yani Schur tümleyenidir ve yok etmenin bir matrisin iyi özelliklerini neden koruduğunu açıklar.

## Tanım ve blok ayrışımı

::: definition def:luc-schur-complement (Schur tümleyeni)
$A$, $n \times n$ boyutlu bir matris olsun ve şu blok biçiminde yazılsın:
$$ A = \begin{pmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{pmatrix} , $$
Burada $A_{11}$ mertebesi $k$ olan tersinir bir bloktur. $A_{11}$'in $A$ içindeki **Schur tümleyeni** (Schur complement), mertebesi $n - k$ olan şu matristir:
$$ S = A_{22} - A_{21} A_{11}^{-1} A_{12} . $$ {#eq:luc-schur}
:::

::: lean def:luc-schur-complement
:::

$k = 1$ için $A_{11}$ bloğu $a_{11}$ sayısıdır ve $S$, @eq:luc-outer içindeki matristir.

::: proposition prop:luc-schur-det (Blok yok etme)
$A$, $A_{11}$ ve $S$, @def:luc-schur-complement içindeki gibi olsun.

1. $A = \begin{pmatrix} I & 0 \\ A_{21} A_{11}^{-1} & I \end{pmatrix} \begin{pmatrix} A_{11} & A_{12} \\ 0 & S \end{pmatrix}$ ve $\det A = \det A_{11} \cdot \det S$.
2. $A$ tersinirdir ancak ve ancak $S$ tersinirse, ve o zaman $A^{-1}$'in $(2, 2)$ bloğu $S^{-1}$'dir.
3. Pivotlamasız yok etme, $A$ üzerinde sıfırdan farklı pivotlarla $k$ adım çalışırsa, bu $k$ adımdan sonra etkin blok $S$'dir.
:::

::: proof
1. Çarpımı açın: çarpımın $(2, 1)$ bloğu $A_{21} A_{11}^{-1} A_{11} = A_{21}$, $(2, 2)$ bloğu ise $A_{21} A_{11}^{-1} A_{12} + S = A_{22}$ olur. Birinci çarpan bloklar bakımından birim alt üçgendir, bu yüzden determinantı 1'dir. İkincisi bloklar bakımından üst üçgendir, bu yüzden determinantı $\det A_{11} \det S$'dir.
2. 1\. maddeye göre $\det A = 0$ ancak ve ancak $\det S = 0$ ise. İkisi de tersinirse $A^{-1}$, ikinci çarpanın tersi ile birinci çarpanın tersinin çarpımıdır. İkinci çarpanın tersinin $(2, 2)$ bloğunda $S^{-1}$, $(2, 1)$ bloğunda 0 vardır. Birinci çarpanın tersi $\begin{pmatrix} I & 0 \\ -A_{21} A_{11}^{-1} & I \end{pmatrix}$'dir. Çarpımın $(2, 2)$ bloğu $0 \cdot 0 + S^{-1} I = S^{-1}$ olur.
3. Yok etmenin her adımı @eq:luc-outer bağıntısını etkin bloğa uygular. $k$ adımdan sonra bu şunu verir:
$$ A = \begin{pmatrix} L_{11} & 0 \\ L_{21} & I \end{pmatrix} \begin{pmatrix} U_{11} & U_{12} \\ 0 & \tilde{A}_{22} \end{pmatrix} , $$
Burada $L_{11}$ birim alt üçgendir, $U_{11}$ köşegeninde $k$ sıfırdan farklı pivot bulunan üst üçgendir ve $\tilde{A}_{22}$ etkin bloktur. Blokları karşılaştırın: $A_{11} = L_{11} U_{11}$, yani $A_{11}$ tersinirdir; ayrıca $A_{12} = L_{11} U_{12}$, $A_{21} = L_{21} U_{11}$ ve $A_{22} = L_{21} U_{12} + \tilde{A}_{22}$ olur. Buradan şunu buluruz:
$$ \tilde{A}_{22} = A_{22} - L_{21} U_{12} = A_{22} - (A_{21} U_{11}^{-1})(L_{11}^{-1} A_{12}) = A_{22} - A_{21} A_{11}^{-1} A_{12} = S . $$
:::

::: lean prop:luc-schur-det
:::

3\. madde, yok etmenin gruplanış biçimine bağlı olmadığını söyler. Sütunları tek tek ya da bloklu algoritmanın yaptığı gibi $k$ sütunluk bir bloğu birden yok edin, geriye aynı matris kalır. Bu aynı zamanda pivotları determinantlar cinsinden verir. $A_k$, mertebesi $k$ olan baştaki blok olsun. 1. ve 3. maddelere göre $\det A_k$, ilk $k$ pivotun çarpımıdır, bu yüzden $k$. adımın pivotu $\det A_k / \det A_{k - 1}$'dir. Wilkinson'ın @eq:luc-complete-bound sınırını kurduğu formül budur.

Şu matrisi alın:
$$ A = \begin{pmatrix} 2 & 1 & 1 \\ 4 & 3 & 3 \\ 8 & 7 & 9 \end{pmatrix} . $$
$a_{11} = 2$ elemanının Schur tümleyeni şudur:
$$ S_1 = \begin{pmatrix} 3 & 3 \\ 7 & 9 \end{pmatrix} - \frac{1}{2} \begin{pmatrix} 4 \\ 8 \end{pmatrix} \begin{pmatrix} 1 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 3 & 5 \end{pmatrix} , $$
$\det S_1 = 2$ olduğundan $\det A = 2 \cdot 2 = 4$ bulunur. $k = 2$ için $A_{11} = \begin{pmatrix} 2 & 1 \\ 4 & 3 \end{pmatrix}$ bloğunda $A_{11}^{-1} \begin{pmatrix} 1 \\ 3 \end{pmatrix} = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$ olur ve Schur tümleyeni $S_2 = 9 - (8, 7) \cdot (0, 1)^{\mathsf T} = 2$ çıkar. Bu aynı zamanda $S_1$ içindeki 1 elemanının Schur tümleyenidir: $5 - 3 \cdot 1 = 2$. `TestSchur` testi her iki tümleyeni ve determinantı hesaplar.

## Schur tümleyeninin koruduğu özellikler

::: theorem thm:luc-schur-spd (Pozitif tanımlı matrislerin Schur tümleyenleri)
$A$ simetrik ve [[positive-definite|pozitif tanımlı]] olsun ve @def:luc-schur-complement içindeki blok biçiminde yazılsın. O zaman $A_{11}$ pozitif tanımlıdır, dolayısıyla tersinirdir, ve Schur tümleyeni $S$ simetrik ve pozitif tanımlıdır.
:::

::: proof
Uzunluğu $k$ olan $x \ne 0$ için $x^{\mathsf T} A_{11} x$, $A$'nın $(x, 0)$ vektöründeki kuadratik formudur, bu yüzden pozitiftir. $A$ simetrik olduğundan $A_{21} = A_{12}^{\mathsf T}$ ve $S^{\mathsf T} = A_{22}^{\mathsf T} - A_{12}^{\mathsf T} A_{11}^{-\mathsf T} A_{21}^{\mathsf T} = S$ olur. Uzunluğu $n - k$ olan $y \ne 0$ alın ve $x = -A_{11}^{-1} A_{12} y$ koyun. O zaman şunu buluruz:
$$ \begin{pmatrix} x \\ y \end{pmatrix}^{\mathsf T} A \begin{pmatrix} x \\ y \end{pmatrix} = x^{\mathsf T} A_{11} x + 2 x^{\mathsf T} A_{12} y + y^{\mathsf T} A_{22} y = y^{\mathsf T} A_{21} A_{11}^{-1} A_{12} y - 2 y^{\mathsf T} A_{21} A_{11}^{-1} A_{12} y + y^{\mathsf T} A_{22} y , $$
Bu ifade $y^{\mathsf T} S y$'ye eşittir. $(x, y)$ vektörü 0 değildir, bu yüzden $y^{\mathsf T} S y > 0$ olur.
:::

::: lean thm:luc-schur-spd
:::

$k = 1$ için teorem, [[cholesky-factorization|Cholesky ayrışımının]] varlığını yeniden verir (@thm:cholesky): $a_{11}$ pivotu pozitiftir, Schur tümleyeni pozitif tanımlıdır ve gerisini tümevarım yapar. Yani pivotlamasız yok etme, pozitif tanımlı bir matris üzerinde asla başarısız olmaz ve her pivot pozitiftir. `TestSchur` testi bunu mertebesi 12 olan rastgele pozitif tanımlı matrislerde her $k$ için kontrol eder.

Aynısı köşegen baskınlık için de geçerlidir. C1, yok etmenin bir adımının satırlara göre kesin olarak köşegen baskınlığı koruduğunu ispatlamıştı (@thm:dls-diagonal-dominance).

::: proposition prop:luc-dominance-kept (Köşegen baskın matrislerin Schur tümleyenleri) {lean="none: C1 ties only the case of one step, thm:dls-diagonal-dominance, and k steps need the quotient property of Schur complements, which Mathlib does not have"}
$A$ satırlara göre [[strictly-diagonally-dominant|kesin olarak köşegen baskın]] ise her $k$ için $A_{11}$ bloğu tersinirdir ve $A_{11}$'in Schur tümleyeni satırlara göre kesin olarak köşegen baskındır. Aynısı sütunlara göre de geçerlidir.
:::

::: proof
@thm:dls-diagonal-dominance gereğince pivotlamasız yok etme, sıfırdan farklı pivotlarla $k$ adım çalışır ve her etkin blok satırlara göre kesin olarak köşegen baskındır. @prop:luc-schur-det içindeki 3. maddeye göre $A_{11}$ tersinirdir ve $k$ adımdan sonra etkin blok $S$'dir. Sütunlar için bunu $A^{\mathsf T}$'ye uygulayın: $A^{\mathsf T}$ içinde $A_{11}^{\mathsf T}$'in Schur tümleyeni $A_{22}^{\mathsf T} - A_{12}^{\mathsf T} A_{11}^{-\mathsf T} A_{21}^{\mathsf T} = S^{\mathsf T}$'dir.
:::

@sec:spm-nested-dissection içindeki çok cepheli yöntem Schur tümleyenlerini bir ağaçta yukarı doğru iletir, bölge ayrıştırma yöntemi ise ara yüzlerde bir Schur tümleyeni sistemini çözer.

::: check chk:luc-schur
1. $\begin{pmatrix} 4 & 2 \\ 2 & 5 \end{pmatrix}$ matrisinde $a_{11} = 4$'ün Schur tümleyenini ve bundan yararlanarak determinantı hesaplayın.
2. Simetrik bir matrisin Schur tümleyeni neden simetriktir?
3. $A$ mertebesi 5 olan pozitif tanımlı bir matrisse, pivotlamasız yok etmenin pivotlarından kaçı pozitiftir?
:::
