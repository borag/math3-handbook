---
title: Katlılıklar
source: content/A1-linear-algebra/08-eigenvalues/05-multiplicities.md
source_hash: "03469e60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$$ 2I = \begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix} \quad\text{ve}\quad J = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix} $$
matrisleri aynı karakteristik polinoma sahiptir: $(\lambda - 2)^2$. $2I$ için sıfırdan farklı her vektör bir özvektördür ve $E_2$ özuzayı bütün düzlemdir. $J$ için $J - 2I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ matrisinin rankı 1'dir ve $E_2$ yalnızca $x$ eksenidir. Polinom 2 özdeğerini iki kez sayar ama $J$'nin iki değil, tek bir özvektör yönü vardır. @fig:shear-defective farkı gösteriyor. Bu kısım iki sayıma ad verir ve onları karşılaştırır.

::: figure fig:shear-defective {fig=a1-shear-defective}
Birim çember üzerindeki $\mathbf{x}$ noktalarından, görüntü vektörleri boyunca, uzunluklarının dörtte biri kadar çizilmiş oklar. (a) $2I$ için her ok orijinden dışarı doğru uzanır: her yön bir özvektör yönüdür. (b) $J = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$ için oklar eksenin üstünde sağa, altında sola yatar ve yalnızca $x$ ekseni üzerindeki iki noktanın oku kendi yönündedir.
:::

## İki sayım

::: definition def:algebraic-multiplicity (Cebirsel katlılık)
$\lambda$, $n \times n$ boyutlu $A$ matrisinin bir özdeğeri olsun. $\lambda$ özdeğerinin **cebirsel katlılık**ı (algebraic multiplicity), $(t - \lambda)^m$ ifadesinin $p_A(t)$'yi böldüğü en büyük $m$ sayısıdır. Bu sayı, $\lambda$'nın karakteristik polinomun kökü olarak kaç kez geçtiğini gösterir.
:::

::: lean def:algebraic-multiplicity
:::

::: definition def:geometric-multiplicity (Geometrik katlılık)
$A$'nın bir $\lambda$ özdeğerinin **geometrik katlılık**ı (geometric multiplicity), özuzayının boyutudur: $\dim E_\lambda = n - \operatorname{rank}(A - \lambda I)$.
:::

::: lean def:geometric-multiplicity
:::

Bu kısımda $p_A$'nın değişkenine $t$ diyoruz, böylece $\lambda$ sabit bir özdeğer olarak kalabilir.

::: example ex:eig-multiplicities (İkisini birlikte saymak)
1. $2I$ için 2 özdeğerinin cebirsel katlılığı 2, geometrik katlılığı 2'dir.
2. $J$ için 2 özdeğerinin cebirsel katlılığı 2, geometrik katlılığı 1'dir.
3. @ex:eig-eigenspaces-b içindeki $B = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$ için, $p_B(t) = (t - 1)^2(t - 4)$ olduğundan, 1 özdeğerinin iki katlılığı da 2'ye, 4 özdeğerinin iki katlılığı da 1'e eşittir.
4. $M = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$ için iz 4, determinant 4'tür, yani $p_M(t) = t^2 - 4t + 4 = (t - 2)^2$. O zaman $M - 2I = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$ matrisinin rankı 1'dir. 2 özdeğerinin cebirsel katlılığı 2, geometrik katlılığı 1'dir ve $E_2$, $(1, -1)$ noktasından geçen doğrudur. $M$'nin elemanlarına bakarak bunu ilk bakışta görmek mümkün değildir.
:::

Her örnekte geometrik katlılık cebirsel katlılıktan büyük değildir. Bu her zaman böyledir.

::: theorem thm:multiplicity-bound (Geometrik katlılık cebirsel katlılığı aşmaz)
$\lambda$, $n \times n$ boyutlu $A$ matrisinin bir özdeğeri olsun. O zaman
$$ 1 \le \dim E_\lambda \le \text{(şu özdeğerin cebirsel katlılığı: } \lambda) . $$ {#eq:eig-multiplicity-bound}
:::

::: proof
İlk eşitsizlik doğrudur, çünkü bir özdeğerin bir özvektörü vardır, yani $E_\lambda \neq \{\mathbf{0}\}$.

İkincisi için $g = \dim E_\lambda$ olsun ve $\mathbf{v}_1, \dots, \mathbf{v}_g$, $E_\lambda$'nın bir tabanı olsun. Bölüm 5'in izin verdiği gibi bunu $\mathbb{R}^n$'nin bir $\mathbf{v}_1, \dots, \mathbf{v}_n$ tabanına tamamlayın ve $P$'nin sütunları bu vektörler olsun. O zaman $P$ tersinirdir ve $M = P^{-1}AP$ matrisine bakarız. $j \le g$ için $M$'nin $j$. sütunu
$$ P^{-1}A\mathbf{v}_j = P^{-1}(\lambda\mathbf{v}_j) = \lambda P^{-1}\mathbf{v}_j = \lambda\mathbf{e}_j , $$
çünkü $P\mathbf{e}_j = \mathbf{v}_j$. Yani $M$'nin ilk $g$ sütunu, $I$'nın ilk $g$ sütununun $\lambda$ katıdır:
$$ M = \begin{bmatrix} \lambda I_g & X \\ 0 & Y \end{bmatrix} $$
Burada $X$ bir $g \times (n - g)$ bloğu, $Y$ ise bir kare bloktur. $tI - M$'nin ilk sütunu $(t - \lambda)\mathbf{e}_1$'dir. $\det(tI - M)$'yi bu sütun boyunca @prop:cofactor-expansion ile açın. Bu, $(t - \lambda)$ ile 1. satır ve 1. sütun atılmış matrisin determinantının çarpımını verir. Bu matris aynı biçimdedir, yalnızca $g$ yerine $g - 1$ vardır. $g$ adım sonra
$$ \det(tI - M) = (t - \lambda)^g \det(tI - Y) . $$
(Bu, @exr:block-triangular içindeki blok üçgen matrisler kuralıdır.) @prop:similar-charpoly gereğince $p_A(t) = p_M(t) = (t - \lambda)^g \det(tI - Y)$. Böylece $(t - \lambda)^g$, $p_A$'yı böler ve cebirsel katlılık en az $g$'dir.
:::

::: lean thm:multiplicity-bound
:::

## Köşegenleştirmeye dönüş

$p_A$ gerçek doğrusal çarpanların çarpımı olduğunda cebirsel katlılıkların toplamı $n$ derecesidir. O zaman bu sınır, köşegenleştirme için özdeğer özdeğer uygulanan bir test verir.

::: corollary cor:eig-diagonalizable-multiplicities (Köşegenleştirilebilir olmak eksik olmamak demektir)
$A$, karakteristik polinomu gerçek doğrusal çarpanların çarpımı olan bir $n \times n$ matris olsun: $p_A(t) = (t - \lambda_1)^{m_1} \cdots (t - \lambda_k)^{m_k}$, burada $\lambda_i$ sayıları birbirinden farklıdır. O zaman $A$ ancak ve ancak her $i$ için $\dim E_{\lambda_i} = m_i$ ise köşegenleştirilebilirdir.
:::

::: proof
Dereceler $m_1 + \dots + m_k = n$ verir. @thm:multiplicity-bound gereğince her $i$ için $\dim E_{\lambda_i} \le m_i$, yani
$$ \sum_i \dim E_{\lambda_i} \le \sum_i m_i = n , $$
ve eşitlik ancak ve ancak her $\dim E_{\lambda_i} = m_i$ ise sağlanır. @thm:diagonalizable-criterion gereğince eşitlik, $A$'nın köşegenleştirilebilir olması için gerek ve yeter koşuldur.
:::

::: lean cor:eig-diagonalizable-multiplicities
:::

Köşegenleştirilemeyen bir matrise [kusurlu]{.idx} (defective) denir. Sonuca göre, gerçek özdeğerli kusurlu bir matrisin, özuzayı çok küçük kalan tekrarlı bir özdeğeri vardır. Cebirsel katlılığı 1 olan bir özdeğer hiçbir zaman sorun çıkarmaz, çünkü o zaman $1 \le \dim E_\lambda \le 1$ olur.

::: example ex:eig-family (Bir matris ailesi)
$a$ bir sayı olmak üzere $J_a = \begin{bmatrix} 2 & a \\ 0 & 2 \end{bmatrix}$ olsun. Her $a$ için $p_{J_a}(t) = (t - 2)^2$. $a = 0$ ise $J_0 = 2I$ köşegendir. $a \neq 0$ ise $J_a - 2I = \begin{bmatrix} 0 & a \\ 0 & 0 \end{bmatrix}$ matrisinin rankı 1'dir, geometrik katlılık 1'dir ve $J_a$ kusurludur. Yani bütün gerçek sayılar içinde yalnızca bir $a$ değeri köşegenleştirilebilir bir matris verir.

Şimdi köşeyi değiştirelim: $K_\varepsilon = \begin{bmatrix} 2 & 1 \\ 0 & 2 + \varepsilon \end{bmatrix}$. $\varepsilon \neq 0$ için 2 ve $2 + \varepsilon$ özdeğerleri farklıdır, bu yüzden $K_\varepsilon$, @cor:distinct-eigenvalues gereğince köşegenleştirilebilirdir ve özvektörleri $(1, 0)$ ile $(1, \varepsilon)$'dur. $\varepsilon \to 0$ iken ikinci özvektör birincisine dönüşür ve özvektörlerin tabanı tek bir doğru üzerine çöker.
:::

::: remark rem:eig-jordan (Köşegen biçimin yerini ne alır)
Kusurlu bir matris köşegen yapılamaz ama neredeyse köşegen yapılabilir. Karakteristik polinomu tamamen çarpanlara ayrılan her kare matris, bir [Jordan biçimi]{.idx} matrisine benzerdir. Bu, blokları $J$'ye benzeyen bir blok köşegen matristir [@axler2024, Bölüm 8]. Her bloğun köşegeninde tek bir özdeğer vardır ve ilki dışında her köşegen elemanın üstünde 1 elemanı bulunur. Bunu doğrusal cebirin ikinci cildi ispatlar. Bu kitapta kusurlu matrislerle Bölüm 9'da yeniden karşılaşırsınız. Orada diferansiyel denklemlerin $t e^{\lambda t}$ gibi çözümlerini üretirler.
:::

::: pitfall pit:eig-repeated-not-defective
Tekrarlı bir özdeğer, bir matrisi kusurlu yapmaz. $B$ matrisinin 1 özdeğeri tekrarlıdır ama matris köşegenleştirilebilirdir. Bilmek için $\operatorname{rank}(A - \lambda I)$ değerini hesaplamanız gerekir.
:::

::: pitfall pit:eig-count-roots
İzi ve determinantı kullanırken kökleri katlılıklarıyla sayın. $J$ için “özdeğerlerin toplamı izdir” demek $2 + 2 = 4$ demektir, $2 = 4$ değil.
:::

::: check chk:eig-multiplicities
1. $\begin{bmatrix} 3 & 1 & 0 \\ 0 & 3 & 0 \\ 0 & 0 & 3 \end{bmatrix}$ matrisinin her özdeğerinin iki katlılığını da bulun. Matris köşegenleştirilebilir mi?
2. $5 \times 5$ boyutlu bir matrisin bir özdeğerinin cebirsel katlılığı 2'dir. Geometrik katlılığı ne olabilir?
3. $b$ hangi sayılar olduğunda $\begin{bmatrix} 1 & b \\ 0 & 4 \end{bmatrix}$ köşegenleştirilebilirdir?
:::
