---
title: Afin sınıflandırma
source: content/G2-classical-geometry/06-conics-quadrics/04-cnq-affine.md
source_hash: "e968497a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir afin dönüşüm düzlemi bir yönde uzatabilir. Bu yüzden bir çemberi istenen biçimdeki bir elipse çevirir ve Öklid normal biçimlerindeki $a$, $b$, $p$ sayıları anlamını yitirir. Geriye imza kalır; bu, Sylvester'in eylemsizlik yasasından gelir. Gerçek bir simetrik matrisin [[signature|imzasının]], ona kongrüent bir köşegen matristeki pozitif ve negatif elemanların sayıları olan $(n_+, n_-)$ ikilisi olduğunu hatırlayın (@def:form-signature).

“$q$ bir çarpan farkıyla” ifadesindeki $\lambda$ çarpanı negatif olabilir ve $q \mapsto -q$ her iki imzada da $n_+$ ile $n_-$'nin yerini değiştirir. Bu yüzden normalleştiririz: $q$'nun işaretini, $A$ için $n_+ \ge n_-$ olacak şekilde seçeriz. $A$'da $n_+ = n_-$ ise $\hat A$ için de $n_+ \ge n_-$ olacak şekilde seçeriz. Bu işaret seçimiyle elde edilen iki imza, $q$'nun imza çiftini oluşturur. @eq:cnq-change ve @thm:form-sylvester gereğince, koordinatların afin değişimi bu çifti değiştirmez.

::: theorem thm:cnq-affine-classification (Konikler için afin sınıflandırma)
Her konik için, onu sıfırdan farklı bir çarpan farkıyla tablodaki dokuz konikten tek birine götüren bir afin dönüşüm vardır. İki konik ancak ve ancak imza çiftleri aynıysa aynı koniğe götürülür.

| Normal biçim | Ad | $A$'nın imzası | $\hat A$'nın imzası |
| --- | --- | --- | --- |
| $x^2 + y^2 - 1$ | elips | $(2, 0)$ | $(2, 1)$ |
| $x^2 + y^2 + 1$ | sanal elips | $(2, 0)$ | $(3, 0)$ |
| $x^2 - y^2 - 1$ | hiperbol | $(1, 1)$ | $(2, 1)$ |
| $x^2 - y$ | parabol | $(1, 0)$ | $(2, 1)$ |
| $x^2 + y^2$ | nokta | $(2, 0)$ | $(2, 0)$ |
| $x^2 - y^2$ | birbirini kesen iki doğru | $(1, 1)$ | $(1, 1)$ |
| $x^2 - 1$ | paralel iki doğru | $(1, 0)$ | $(1, 1)$ |
| $x^2 + 1$ | sanal paralel iki doğru | $(1, 0)$ | $(2, 0)$ |
| $x^2$ | çift doğru | $(1, 0)$ | $(1, 0)$ |
:::

::: proof
Önce koniği Öklid normal biçimine götürün (@thm:cnq-euclidean-normal-form). $(x, y) \mapsto (a x, b y)$ afin dönüşümü $x^2/a^2 \pm y^2/b^2$ ifadesini $x^2 \pm y^2$ ifadesine çevirir. Bu dönüşüm elipsi, sanal elipsi, hiperbolü, noktayı ve birbirini kesen doğruları tablodaki biçimlere götürür. $(x, y) \mapsto (a x, y)$ dönüşümü aynısını paralel doğrular ve sanal paralel doğrular için yapar. $y^2 - 2px$ parabolü için $x$ ile $y$'yi değiştirin ve $y$'yi $2p$ ile ölçekleyin.

Tablodaki her konik köşegendir ya da köşegene yakındır ve imzaları doğrudan okunabilir. Köşegen olmayan tek konik paraboldür. Onun $\hat A$ matrisi, $\operatorname{diag}(1)$ ile satırları $(0, -1/2)$ ve $(-1/2, 0)$ olan bloğun yan yana gelmesidir ve bu bloğun imzası $(1, 1)$'dir. Hiperbol için $\hat A = \operatorname{diag}(1, -1, -1)$ matrisinde $n_+ < n_-$ olur. $A$'da $n_+ = n_-$ olduğundan $-q$ kullanırız; onun $\hat A$ matrisinin imzası $(2, 1)$'dir. Dokuz imza çifti birbirinden farklıdır, bu yüzden hiçbir afin dönüşüm tablodaki bir koniği bir başkasına götürmez. İmza çifti verilen bir konik, tablodaki aynı imza çiftli koniğe götürülür.
:::

Bir koniğin türü determinantlardan kolayca bulunur. $\det A > 0$ ise konik bir elips, bir sanal elips ya da bir noktadır. $\det A < 0$ ise bir hiperbol ya da birbirini kesen iki doğrudur. $\det A = 0$ ise bir parabol ya da üç tür paralel doğrudan biridir. Her durumda $\det \hat A = 0$ koşulu, @prop:cnq-degenerate-det içindeki gibi dejenere koniği seçer. Yalnızca elips ile sanal elipsi ayırt etmek için imza gerekir ve bunu $a_{11} \det \hat A$ ifadesinin işareti yapar: elips için negatiftir.

$\mathbb{C}$ üzerinde daha az tür vardır. Sıfırdan farklı her karmaşık sayı bir karedir, bu yüzden simetrik bir karmaşık matris $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$ matrisine kongrüenttir ve yalnızca rankı önemlidir. Elips, sanal elips ve hiperbol tek bir tür olur, çünkü üçünde de $\operatorname{rank} A = 2$ ve $\operatorname{rank} \hat A = 3$ olur. Mümkün her rank çiftine bir tane olmak üzere beş karmaşık tür vardır.

## Elipsler bir çemberin görüntüleridir

::: corollary cor:cnq-ellipse-image-circle (Afin çemberler olarak elipsler)
Her elips, birim çemberin bir afin dönüşüm altındaki görüntüsüdür. Her hiperbol $xy = 1$ hiperbolünün, her parabol $y = x^2$ parabolünün görüntüsüdür.
:::

::: proof
@thm:cnq-affine-classification gereğince, bir $q$ elipsi için $q \circ f = \lambda (x^2 + y^2 - 1)$ olacak şekilde bir $f$ afin dönüşümü vardır. O zaman $f$, birim çemberi $Z(q)$ üzerine götürür. $(x, y) \mapsto ((x + y)/2, (x - y)/2)$ dönüşümü $xy = 1$ hiperbolünü $x^2 - y^2 = 1$ üzerine götürür, çünkü $((x + y)/2)^2 - ((x - y)/2)^2 = xy$. $y = x^2$ parabolü, tablodaki paraboldür.
:::

Bir afin dönüşüm doğruları, paralel doğruları, orta noktaları ve paralel doğru parçalarının oranlarını korur (@prop:afg-ratio-kept). Bu yüzden yalnızca bu kavramları kullanan, çemberler hakkındaki bir olgu bütün elipsler için geçerlidir.

::: example ex:cnq-diameters (Paralel kirişler)
Bir çemberin paralel kirişler ailesinin orta noktaları, simetri gereği, kirişlere dik olan çap üzerinde yer alır. Bir $f$ afin dönüşümü çemberi herhangi bir elips üzerine götürür, paralel kirişleri paralel kirişlere ve orta noktaları orta noktalara götürür. Bu yüzden bir elipsin paralel kirişlerinin orta noktaları, merkezinden geçen bir doğru üzerinde yer alır. Kirişlerle bu doğru arasındaki açının dik açı olması gerekmez.
:::

::: example ex:cnq-ellipse-area (Bir elipsin alanı)
$(x, y) \mapsto (a x, b y)$ dönüşümü birim daireyi $x^2/a^2 + y^2/b^2 \le 1$ bölgesi üzerine götürür. @exr:afg-area-ratio gereğince, alanları $\det \operatorname{diag}(a, b) = ab$ ile çarpar. Bu yüzden elipsin alanı $\pi a b$'dir.
:::

::: check chk:cnq-affine
1. $x^2 + 4xy + y^2 - 1$ koniğinin afin türünü bulun.
2. $x^2 + 2xy + y^2 + x$ koniğinin afin türünü bulun.
3. Hangi afin türlerin gerçek noktası yoktur? Hangilerinin tek bir noktası vardır?
:::
