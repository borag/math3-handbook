---
title: Kuadratik formlar ve esas eksenler
source: content/A1-linear-algebra/12-symmetric/03-principal-axes.md
source_hash: "8a3b5cac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$5x^2 + 4xy + 2y^2$ gibi bir ifadede yalnızca 2. dereceden terimler vardır. Bu ifade, simetrik bir matris için $\mathbf{x}^{\mathsf T}A\mathbf{x}$ çarpımıdır:
$$ \begin{bmatrix} x & y \end{bmatrix} \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} = 5x^2 + 2xy + 2yx + 2y^2 = 5x^2 + 4xy + 2y^2 . $$
$xy$ teriminin katsayısı olan 4, iki yarıya bölünür: biri $(1, 2)$ konumunda, biri $(2, 1)$ konumunda durur.

::: definition def:quadratic-form (Kuadratik form)
$\mathbb{R}^n$ üzerinde bir **kuadratik form** (quadratic form), formun matrisi denen simetrik bir $n \times n$ $A$ matrisiyle
$$ q(\mathbf{x}) = \mathbf{x}^{\mathsf T}A\mathbf{x} = \sum_{i=1}^n \sum_{j=1}^n a_{ij}x_ix_j $$
biçiminde yazılan bir fonksiyondur.
:::

::: lean def:quadratic-form
:::

$x_1, \dots, x_n$ değişkenlerinde yalnızca 2. dereceden terimler içeren her polinom, tek bir biçimde kuadratik form olarak yazılır. $x_i^2$ teriminin katsayısı $a_{ii}$ konumuna gider. $i \neq j$ için $x_ix_j$ teriminin katsayısı $a_{ij}$ ile $a_{ji}$ arasında eşit olarak bölünür. Simetrik olmayan bir matris de bir kuadratik form verir, ama $\mathbf{x}^{\mathsf T}B\mathbf{x} = \mathbf{x}^{\mathsf T}\tfrac12(B + B^{\mathsf T})\mathbf{x}$ olduğu için yalnızca $B$'nin simetrik kısmı hesaba girer. Tanım bu yüzden simetrik bir matris ister.

Fizikte $\tfrac12\mathbf{x}^{\mathsf T}A\mathbf{x}$ çoğu zaman bir enerjidir. Örneğin kütleler $\mathbf{x}$ kadar hareket ettiğinde yaylarda depolanan enerji böyledir. Bu kitapta, fizik dışında bile, $\mathbf{x}^{\mathsf T}A\mathbf{x}$ değerine $\mathbf{x}$'in [enerji]{.idx}si diyoruz. @fig:quadratic-surfaces düzlemde üç kuadratik formun grafiğini, @fig:level-sets ise bu formların sabit bir değer aldığı eğrileri çiziyor.

::: figure fig:quadratic-surfaces {fig=a1-quadratic-surfaces width=0.95}
$-1 \le x, y \le 1$ karesi üzerinde $z = \mathbf{x}^{\mathsf T}A\mathbf{x}$ grafikleri. (a) Özdeğerleri 3 ve 1 olan $2x^2 + 2xy + 2y^2$: bir kâse. (b) Özdeğerleri 1 ve $-1$ olan $x^2 - y^2$: bir eyer. (c) Özdeğerleri 2 ve 0 olan $(x + y)^2$: $y = -x$ doğrusu boyunca düz olan bir oluk.
:::

::: figure fig:level-sets {fig=a1-level-sets width=0.95}
@fig:quadratic-surfaces içindeki üç formun $\mathbf{x}^{\mathsf T}A\mathbf{x} = c$ seviye eğrileri. (a) $c = 1, 2, 4, 8$ için elipsler. (b) Formun 0 olduğu iki doğrunun çevresinde, $c = 1, 4$ için (düz çizgi) ve $c = -1, -4$ için (kesikli çizgi) hiperboller. (c) Formun 0 olduğu doğrunun çevresinde, $c = 1, 4$ için paralel doğru çiftleri.
:::

## Esas eksenler

$4xy$ çapraz terimi, $5x^2 + 4xy + 2y^2 = 6$ eğrisinin şeklini gizler. Spektral teorem, koordinatları döndürerek bu terimi ortadan kaldırır.

::: corollary cor:principal-axes (Esas eksenler)
$A = Q\Lambda Q^{\mathsf T}$, simetrik $A$ matrisinin bir spektral ayrışımı olsun ve her $\mathbf{x}$'e $\mathbf{y} = Q^{\mathsf T}\mathbf{x}$ yeni koordinatlarını verin, yani $y_k = \mathbf{q}_k \cdot \mathbf{x}$. O zaman
$$ \mathbf{x}^{\mathsf T}A\mathbf{x} = \lambda_1y_1^2 + \lambda_2y_2^2 + \dots + \lambda_ny_n^2 . $$ {#eq:principal-axes}
$\mathbf{q}_1, \dots, \mathbf{q}_n$ vektörlerinin doğruları formun **esas eksenler**idir (principal axes).
:::

::: proof
$QQ^{\mathsf T} = I$ olduğundan $\mathbf{x} = Q\mathbf{y}$ olur. Sonra $\mathbf{x}^{\mathsf T}A\mathbf{x} = \mathbf{y}^{\mathsf T}Q^{\mathsf T}Q\Lambda Q^{\mathsf T}Q\mathbf{y} = \mathbf{y}^{\mathsf T}\Lambda\mathbf{y} = \sum_k \lambda_ky_k^2$ bulunur.
:::

::: lean cor:principal-axes
:::

$y_1, \dots, y_n$ sayıları, $\mathbf{x}$'in $\mathbf{q}_1, \dots, \mathbf{q}_n$ ortonormal tabanındaki koordinatlarıdır. $\mathbf{x}$'ten $\mathbf{y}$'ye geçiş uzunlukları ve açıları korur, bu yüzden bir eğri yeni koordinatlarda şeklini ve büyüklüğünü korur.

::: example ex:sym-ellipse (Bir elips)
$5x^2 + 4xy + 2y^2$ ifadesinin matrisi $A = \begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$'dir. Karakteristik polinomu $\lambda^2 - 7\lambda + 6 = (\lambda - 6)(\lambda - 1)$'dir. $\lambda = 6$ için $A - 6I = \begin{bmatrix} -1 & 2 \\ 2 & -4 \end{bmatrix}$ matrisi $\mathbf{q}_1 = (2, 1)/\sqrt5$ verir. $\lambda = 1$ için $\mathbf{q}_2 = (-1, 2)/\sqrt5$ bulunur. $u = (2x + y)/\sqrt5$ ve $v = (-x + 2y)/\sqrt5$ ile
$$ 5x^2 + 4xy + 2y^2 = 6u^2 + v^2 . $$
Böylece $5x^2 + 4xy + 2y^2 = 6$ eğrisi $u^2 + v^2/6 = 1$ elipsidir: yarı eksenleri $\mathbf{q}_1$ boyunca 1, $\mathbf{q}_2$ boyunca $\sqrt6$'dır. @fig:principal-axes elipsi iki koordinat sisteminde gösteriyor. Bir noktayı kontrol edelim: $u = 1$, $v = 0$ noktası $\mathbf{x} = \mathbf{q}_1 = (2, 1)/\sqrt5$'tir ve $5 \cdot \tfrac45 + 4 \cdot \tfrac25 + 2 \cdot \tfrac15 = \tfrac{30}{5} = 6$ olur.
:::

::: figure fig:principal-axes {fig=a1-principal-axes width=0.95}
$5x^2 + 4xy + 2y^2 = 6$ eğrisi. (a) $x, y$ düzleminde eğik bir elipstir ve eksenleri $\mathbf{q}_1$ ve $\mathbf{q}_2$ özvektörlerinin doğrularıdır, yani $u$ ve $v$ eksenleridir. (b) $u$, $v$ koordinatlarında denklem $6u^2 + v^2 = 6$ olur ve elipsin eksenleri koordinat eksenleridir.
:::

Büyük özdeğer kısa ekseni verir. Genel olarak, $\lambda_1$, $\lambda_2$ pozitifken $\lambda_1u^2 + \lambda_2v^2 = 1$ eğrisinin yarı eksenleri $1/\sqrt{\lambda_1}$ ve $1/\sqrt{\lambda_2}$'dir. @fig:symmetric-opening ile karşılaştırın: orada elips, birim çemberin $S\mathbf{x}$ görüntüsüydü ve büyük özdeğer uzun ekseni veriyordu. İki elips birbiriyle ilişkilidir: $\|\mathbf{x}\| = 1$ iken $\mathbf{y} = S\mathbf{x}$ olması $\mathbf{y}^{\mathsf T}S^{-2}\mathbf{y} = 1$ demektir. Bu, özdeğerleri $1/\lambda_k^2$ olan $S^{-2}$ matrisinin formunun bir seviye eğrisidir.

## Konikler

Düzlemde iki özdeğerin işaretleri $\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$ eğrisini belirler:

- ikisi de pozitif: bir elips, $\lambda_1 = \lambda_2$ ise bir çember;
- biri pozitif, biri negatif: bir hiperbol;
- biri pozitif, biri sıfır: iki paralel doğru;
- hiçbiri pozitif değil: hiç nokta yok.

Özdeğerlerin çarpımı $\det A$'dır (çarpım kuralına göre $\det A = \det Q \det\Lambda \det Q^{\mathsf T} = \det\Lambda$, çünkü $\det Q \det Q^{\mathsf T} = \det(QQ^{\mathsf T}) = 1$). Toplamları ise iz olan $a_{11} + a_{22}$'dir, yani $\lambda^2 - (a_{11} + a_{22})\lambda + \det A$ karakteristik polinomundaki katsayıdır. Bu yüzden $A = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$ için işaretler özdeğerleri bulmadan okunabilir: $ac - b^2 > 0$ ve $a > 0$ bir elips, $ac - b^2 < 0$ bir hiperbol verir.

::: example ex:sym-hyperbola (Bir hiperbol)
$x^2 + 4xy + y^2 = 1$ eğrisinin matrisi $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$'dir ve $\det = -3 < 0$'dır. Özdeğerleri 3 ve $-1$, özvektörleri $(1, 1)/\sqrt2$ ve $(-1, 1)/\sqrt2$'dir. Bu koordinatlarda eğri $3u^2 - v^2 = 1$ olur. Bu hiperbol $u$ eksenini $u = \pm 1/\sqrt3$ noktalarında keser ve $v$ eksenine hiç değmez. Asimptotları $v = \pm\sqrt3\, u$ doğrularıdır.
:::

@fig:conic-classification, $b = 1$ alır ve $ax^2 + 2xy + cy^2$ formlarının hepsini bir arada gösterir: bir düzlemin her $(a, c)$ noktası için bir form vardır. $ac = 1$ hiperbolü bu düzlemi yukarıdaki listenin bölgelerine ayırır.

::: figure fig:conic-classification {fig=a1-conic-classification width=0.75}
Her $(a, c)$ noktası için $ax^2 + 2xy + cy^2 = 1$ eğrisi. $ac = 1$ eğrisinin sağ kolunun üstünde formun iki özdeğeri pozitiftir ve eğri bir elipstir. Kollar arasında özdeğerlerin işaretleri zıttır ve eğri bir hiperboldür. Sol kolun altında ikisi de negatiftir ve denklemi sağlayan hiçbir nokta yoktur. Kollar üzerinde bir özdeğer 0'dır. $(2, 2)$ noktası @fig:quadratic-surfaces içindeki kâsedir, $(1, 1)$ ise oluktur.
:::

Uzayda aynı akıl yürütme $\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$ yüzeylerini sınıflandırır. Üç pozitif özdeğer bir [elipsoit]{.idx} verir; yarı eksenleri özvektörler boyunca $1/\sqrt{\lambda_k}$'dir. İki pozitif ve bir negatif özdeğer tek kanatlı hiperboloit, bir pozitif ve iki negatif özdeğer iki kanatlı hiperboloit verir. Mekanikte bir katı cismin eylemsizliği simetrik bir $3 \times 3$ matristir ve esas eksenleri, cismin sallanmadan döndüğü eksenlerdir.

::: check chk:sym-principal
1. $3x^2 - 2xy + 3y^2$ ifadesini $\mathbf{x}^{\mathsf T}A\mathbf{x}$ biçiminde yazın, esas eksenlerini bulun ve $3x^2 - 2xy + 3y^2 = 1$ eğrisinin adını söyleyin.
2. Özdeğerleri hesaplamadan $x^2 + 6xy + 2y^2 = 1$ ve $2x^2 + 2xy + 2y^2 = 1$ eğrilerinin adlarını söyleyin.
3. $x_1^2 + 2x_2^2 - x_3^2 + 4x_1x_3 - 2x_2x_3$ kuadratik formunu $\mathbf{x}^{\mathsf T}A\mathbf{x}$ biçiminde yazın.
:::
