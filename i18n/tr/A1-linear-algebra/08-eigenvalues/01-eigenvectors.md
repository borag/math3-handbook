---
title: Dönmeyen yönler
source: content/A1-linear-algebra/08-eigenvalues/01-eigenvectors.md
source_hash: "3238c0cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki resmin $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ matrisini alın ve birkaç vektörle çarpın:
$$ A\begin{bmatrix} 1 \\ 0 \end{bmatrix} = \begin{bmatrix} 4 \\ 2 \end{bmatrix}, \quad A\begin{bmatrix} 0 \\ 1 \end{bmatrix} = \begin{bmatrix} 1 \\ 3 \end{bmatrix}, \quad A\begin{bmatrix} 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 5 \\ 5 \end{bmatrix}, \quad A\begin{bmatrix} 1 \\ -2 \end{bmatrix} = \begin{bmatrix} 2 \\ -4 \end{bmatrix} . $$
İlk iki görüntü yeni yönleri gösterir. Son ikisi, başladığımız vektörlerin katlarıdır: $A(1, 1) = 5(1, 1)$ ve $A(1, -2) = 2(1, -2)$. @fig:av-circle bütün yönleri aynı anda dener. Birim çemberin her $\mathbf{v}$ noktasında $A\mathbf{v}$ vektörünü çizer, resim okunaklı kalsın diye bu vektörü kısaltır. Çoğu noktada ok yarıçaptan sapar. Dört noktada ok yarıçap üzerindedir: bunlar $(1, 1)$ ve $(1, -2)$ vektörlerinin ve negatiflerinin yönleridir.

::: figure fig:av-circle {fig=a1-av-circle width=0.6}
Birim çemberin birbirinden $15^\circ$ uzakta olan 24 $\mathbf{v}$ noktasında ve $(1, -2)$ vektöründen geçen doğru üzerindeki iki noktada, bir ok $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ için $A\mathbf{v}$ yönünü, uzunluğunun beşte biri kadar gösterir. Çoğu ok yarıçaptan sapar. $(1, 1)$ ve $(1, -2)$ vektörlerinden geçen, vurgu renginde çizilen iki doğru üzerinde ok yarıçap üzerindedir: orada $A\mathbf{v}$, $\mathbf{v}$'nin bir katıdır.
:::

## Özvektörler ve özdeğerler

::: definition def:eigenvector (Özvektör)
$A$, $n \times n$ bir matris olsun. $\mathbb{R}^n$ içindeki bir $\mathbf{v}$ vektörü, $\mathbf{v} \neq \mathbf{0}$ ise ve şu eşitliği sağlayan bir $\lambda$ sayısı varsa $A$'nın bir **özvektör**üdür (eigenvector):
$$ A\mathbf{v} = \lambda \mathbf{v} . $$ {#eq:eig-equation}
:::

::: lean def:eigenvector
:::

::: definition def:eigenvalue (Özdeğer)
$A$, $n \times n$ bir matris olsun. $A\mathbf{v} = \lambda\mathbf{v}$ eşitliğini sağlayan bir $\mathbf{v} \neq \mathbf{0}$ vektörü varsa, $\lambda$ sayısı $A$'nın bir **özdeğer**idir (eigenvalue). Böyle her $\mathbf{v}$, $A$'nın $\lambda$ özdeğerine karşılık gelen bir özvektörüdür ve $\lambda$, $\mathbf{v}$ ikilisine [özçift]{.idx} denir.
:::

::: lean def:eigenvalue
:::

“Eigen” sözcüğü Almancada “kendine ait” demektir: özvektör kendi doğrusunu koruyan bir vektördür ve özdeğeri, bu doğru boyunca uzatmanın çarpanıdır. Negatif bir özdeğer vektörü kendi doğrusu üzerinde ters çevirir, 0 özdeğeri ise onu $\mathbf{0}$'a gönderir. Yukarıdaki $A$ matrisi için $5$ ve $2$ özdeğerlerdir ve özvektörleri $(1, 1)$ ve $(1, -2)$'dir.

Bir özvektörün sıfırdan farklı her katı da bir özvektördür. $A\mathbf{v} = \lambda\mathbf{v}$ ise her $c$ sayısı için $A(c\mathbf{v}) = cA\mathbf{v} = \lambda (c\mathbf{v})$ olur ve $\lambda$ aynı kalır. Bu yüzden özvektörlerden, sıfırdan farklı bir çarpan farkıyla söz ederiz ve küçük tam sayılı bir kat seçeriz.

::: example ex:eig-diagonal (Köşegen ve üçgen matrisler)
Köşegen elemanları $d_1, \dots, d_n$ olan bir $D$ köşegen matrisi için, $\mathbf{e}_i$ standart taban vektörü $D\mathbf{e}_i = d_i\mathbf{e}_i$ eşitliğini sağlar. Yani her $d_i$ bir özdeğerdir ve özvektörü $\mathbf{e}_i$'dir. Birim matris için sıfırdan farklı her vektör $\lambda = 1$ özdeğerine karşılık gelen bir özvektördür. Sıfır matrisi için sıfırdan farklı her vektör $\lambda = 0$ özdeğerine karşılık gelen bir özvektördür.

$T = \begin{bmatrix} 2 & 5 \\ 0 & 3 \end{bmatrix}$ gibi bir üst üçgen matriste $T\mathbf{e}_1 = 2\mathbf{e}_1$ olur, yani 2 bir özdeğerdir. İkinci özvektör $\mathbf{e}_2$ değildir: $T\mathbf{e}_2 = (5, 3)$. $\mathbf{v} = (a, 1)$ deneyin. O zaman $T\mathbf{v} = (2a + 5, 3)$ olur ve bu, $2a + 5 = 3a$ iken, yani $a = 5$ iken $3\mathbf{v} = (3a, 3)$ olur. Yani $(5, 1)$, $\lambda = 3$ için bir özvektördür. @sec:characteristic-polynomial, bir üçgen matrisin özdeğerlerinin her zaman köşegen elemanları olduğunu gösterir.
:::

## Bir resimden özvektörler

Gözümüzle görebildiğimiz bir şey yapan bir matrisin özvektörlerini hesap yapmadan buluruz. @fig:eigen-gallery düzlemin dört dönüşümünü gösteriyor.

::: example ex:eig-gallery (Düzlemin dört dönüşümü)
1. $\mathbf{u} = (2, 1)$ vektöründen geçen $L$ doğrusu üzerine izdüşüm $P = \tfrac15 \begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$ matrisidir. $L$'nin her vektörünü korur, yani $P\mathbf{u} = \mathbf{u}$: özdeğer 1'dir. Dik doğrunun her vektörünü $\mathbf{0}$'a gönderir, yani $P(-1, 2) = \mathbf{0}$: özdeğer 0'dır.
2. Aynı $L$ doğrusuna göre yansıma $R = 2P - I = \tfrac15 \begin{bmatrix} 3 & 4 \\ 4 & -3 \end{bmatrix}$ matrisidir. $\mathbf{u}$'yu korur, yani 1 bir özdeğerdir ve $(-1, 2)$ vektörünü ters çevirir: $R(-1, 2) = (1, -2)$, yani $-1$ bir özdeğerdir.
3. $S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kayması her yatay doğruyu yüksekliği kadar kaydırır: $S(x, y) = (x + y, y)$. $x$ ekseni yerinde kalır, yani $\mathbf{e}_1$, $\lambda = 1$ için bir özvektördür. $y \neq 0$ olan her vektör yana kayar ve doğrusundan çıkar. Yani kaymanın iki değil, bir özvektör doğrusu vardır.
4. $90^\circ$ dönme $Q = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ matrisidir. Sıfırdan farklı her vektörü doğrusundan çıkarır, bu yüzden gerçek özvektörü ve gerçek özdeğeri yoktur. @sec:complex-eigenvalues, özdeğerlerini karmaşık sayılar arasında bulur.
:::

::: figure fig:eigen-gallery {fig=a1-eigen-gallery width=1}
Dört dönüşümün özvektörleri vurgu renginde, birkaç başka $\mathbf{x}$ vektörü ve görüntüleri gri renkte gösterilmiştir. (a) $L$ doğrusu üzerine izdüşüm: $L$ boyunca özdeğer 1, ona dik yönde 0. (b) $L$ doğrusuna göre yansıma: özdeğerler 1 ve $-1$. (c) Bir kayma: özdeğer 1 için bir özvektör doğrusu. (d) $90^\circ$ dönme: gerçek özvektör yok.
:::

Önerilen bir özvektörün kontrolü tek bir çarpımdır, önerilen bir özdeğerin kontrolü ise tek bir sistemdir.

::: example ex:eig-test (Bir vektörü ve bir sayıyı denemek)
$(1, 2)$, $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ matrisinin bir özvektörü mü? Çarpım $A(1, 2) = (6, 8)$ olur ve $6/1 \neq 8/2$ olduğu için bu, $(1, 2)$'nin bir katı değildir. Yani değildir.

$3$, $A$'nın bir özdeğeri mi? $A\mathbf{v} = 3\mathbf{v}$ denkleminin, yani $A - 3I = \begin{bmatrix} 1 & 1 \\ 2 & 0 \end{bmatrix}$ için $(A - 3I)\mathbf{v} = \mathbf{0}$ denkleminin sıfırdan farklı bir çözümüne ihtiyacımız var. Yok etme iki pivot verir, bu yüzden tek çözüm $\mathbf{v} = \mathbf{0}$'dır ve 3 bir özdeğer değildir. $\lambda = 5$ için $A - 5I = \begin{bmatrix} -1 & 1 \\ 2 & -2 \end{bmatrix}$ matrisinin bir pivotu vardır ve $(1, 1)$ temel çözümü, bildiğimiz özvektördür.
:::

İkinci test bir sonraki kısmın fikridir: $\lambda$ ancak ve ancak $A - \lambda I$ matrisinin sıfır uzayı sıfırdan farklıysa bir özdeğerdir.

## İlk özellikler

::: proposition prop:eig-zero-singular (0 özdeğeri)
Bir $A$ kare matrisinin ancak ve ancak $A$ tersinir değilse 0 özdeğeri vardır.
:::

::: proof
0 sayısı ancak ve ancak $A\mathbf{v} = 0\mathbf{v} = \mathbf{0}$ denkleminin $\mathbf{v} \neq \mathbf{0}$ olan bir çözümü varsa bir özdeğerdir. @thm:invertible-elementary gereğince bu, ancak ve ancak $A$ tersinir değilse olur.
:::

::: lean prop:eig-zero-singular
:::

Böylece “0, $A$'nın bir özdeğeri değildir” önermesi, $A$'nın tersinir olduğunu söyleyen önermeler listesine katılır.

::: proposition prop:eig-powers (Kuvvetler, tersler ve kaydırmalar)
$A\mathbf{v} = \lambda\mathbf{v}$ ve $\mathbf{v} \neq \mathbf{0}$ olsun, $c$ de bir sayı olsun. O zaman:

1. her $k \ge 1$ için $A^k\mathbf{v} = \lambda^k\mathbf{v}$;
2. $(A + cI)\mathbf{v} = (\lambda + c)\mathbf{v}$;
3. $A$ tersinir ise $\lambda \neq 0$ ve $A^{-1}\mathbf{v} = \lambda^{-1}\mathbf{v}$.

Yani $\mathbf{v}$, $A^k$, $A + cI$ ve $A^{-1}$ matrislerinin sırasıyla $\lambda^k$, $\lambda + c$ ve $1/\lambda$ özdeğerlerine karşılık gelen bir özvektörüdür.
:::

::: proof
1. $k$ üzerinden tümevarımla. $k = 1$ durumu hipotezdir. $A^k\mathbf{v} = \lambda^k\mathbf{v}$ ise $A^{k+1}\mathbf{v} = A(\lambda^k\mathbf{v}) = \lambda^k A\mathbf{v} = \lambda^{k+1}\mathbf{v}$ olur.
2. $(A + cI)\mathbf{v} = A\mathbf{v} + c\mathbf{v} = (\lambda + c)\mathbf{v}$.
3. @prop:eig-zero-singular gereğince $\lambda \neq 0$ olur. $A\mathbf{v} = \lambda\mathbf{v}$ eşitliğini soldan $A^{-1}$ ile çarparsak $\mathbf{v} = \lambda A^{-1}\mathbf{v}$ elde ederiz ve $\lambda$'ya böleriz.
:::

::: lean prop:eig-powers
:::

1\. madde, özvektörlerin aynı adımı yineleyen süreçler için önemli olmasının nedenidir. Bir özvektör üzerinde, $A$'nın yüz adımı $\lambda^{100}$ sayısıyla tek bir çarpmadır.

::: remark rem:eig-other-spaces (Doğrusal dönüşümlerin özvektörleri)
Tanım, herhangi bir vektör uzayının $T \colon V \to V$ doğrusal dönüşümü için de anlamlıdır: $T(\mathbf{v}) = \lambda\mathbf{v}$ eşitliğini sağlayan bir $\mathbf{v} \neq \mathbf{0}$ vektörü, $T$'nin bir özvektörüdür. Türevleri biliyorsanız, $V$'yi $\mathbb{R}$ üzerinde her mertebeden türevi olan fonksiyonların uzayı ve $T(f) = f'$ alın. $f(t) = e^{ct}$ fonksiyonu için $f' = cf$ olur, yani türevin $c$ özdeğerine karşılık gelen bir özvektörüdür. Bölüm 9, diferansiyel denklemlerin çözümlerini bu olgudan kurar.
:::

::: pitfall pit:eig-zero-vector
Sıfır vektörü, her $\lambda$ için $A\mathbf{0} = \lambda\mathbf{0}$ olsa da hiçbir zaman bir özvektör değildir. Ona izin verseydik her sayı bir özdeğer olurdu. Öte yandan 0 özdeğerine izin verilir: bu, sıfırdan farklı bir vektörün $\mathbf{0}$'a gittiği anlamına gelir.
:::

::: pitfall pit:eig-row-operations
Satır işlemleri özdeğerleri değiştirir. Yok etme, $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ matrisini $U = \begin{bmatrix} 4 & 1 \\ 0 & 5/2 \end{bmatrix}$ matrisine götürür ve $U$'nun özdeğerleri 5 ve 2 değil, 4 ve $\tfrac52$'dir. Yok etme, $A\mathbf{x} = \mathbf{b}$ denkleminin çözümlerini korur ama $A\mathbf{v} = \lambda\mathbf{v}$ denkleminde $\mathbf{v}$ iki yanda da bulunur ve $A$ matrisine tek başına uygulanan bir satır işlemi bunu bozar. Yok etmeyi $A - \lambda I$ üzerinde kullanın, hiçbir zaman $A$ üzerinde değil.
:::

::: check chk:eig-eigenvectors
1. $(1, -1)$, $\begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}$ matrisinin bir özvektörü mü? Öyleyse hangi özdeğer için?
2. Bir $A$ matrisi için $A\mathbf{v} = 3\mathbf{v}$ olsun. $A^4\mathbf{v}$ ve $(A - 5I)\mathbf{v}$ değerlerini bulun.
3. Hesap yapmadan, $x$ eksenine göre yansımanın özdeğerlerini ve özvektörlerini verin.
:::
