---
title: Ayrıt örtüleri ve Gallai özdeşlikleri
source: content/D3-graph-theory/02-general-matchings/07-gmat-gallai-identities.md
source_hash: "3ac9d80b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eşleme, ortak ucu olmayan çok sayıda ayrıt ister. Dual soru, her köşeye değen az sayıda ayrıt ister. Gallai 1959'da bir en büyük eşlemenin her iki soruyu da yanıtladığını gösterdi [@gallai1959].

::: definition def:gmat-edge-cover (Ayrıt örtüsü)
$G$, yalıtılmış köşesi olmayan bir çizge olsun. $G$'nin **ayrıt örtüsü** (edge cover), $G$'nin her köşesinin $L$ içindeki bir ayrıtın ucu olduğu bir $L$ ayrıt kümesidir. Ayrıt örtüsü sayısı $\beta'(G)$, bir ayrıt örtüsünün en küçük büyüklüğüdür.
:::

::: lean def:gmat-edge-cover
:::

Yalıtılmış köşesi olan bir çizgenin ayrıt örtüsü yoktur, bu yüzden tanım bu çizgeleri dışarıda bırakır. Bir ayrıt iki köşeyi örter, bu yüzden $\beta'(G) \ge n/2$ olur. Eşitlik ancak ve ancak $G$'nin bir mükemmel eşlemesi varsa sağlanır. $\alpha$, $\beta$, $\nu$ ve $\beta'$ sayıları iki çift oluşturur: biri köşeler için, biri ayrıtlar için.

::: theorem thm:gmat-gallai-identities (Gallai özdeşlikleri) {lean="none: Mathlib has the first identity as `isIndepSet_compl_iff_isVertexCover`, but has no matching number or edge cover number for the second"}
$n$ köşeli her $G$ çizgesi için şu eşitlik geçerlidir:
$$ \alpha(G) + \beta(G) = n . $$
$G$'nin yalıtılmış köşesi yoksa ayrıca şu da geçerlidir:
$$ \nu(G) + \beta'(G) = n . $$
:::

::: proof
Bir $S$ köşe kümesi, ancak ve ancak tümleyeni bir köşe örtüsüyse bağımsızdır: tümleyende ucu olmayan bir ayrıtın iki ucu da $S$ içindedir. Bu yüzden en büyük bağımsız kümenin ve en küçük köşe örtüsünün büyüklükleri toplanınca $n$ eder.

İkinci özdeşlik için $M$ bir en büyük eşleme olsun. $M$'nin örtmediği $n - 2\nu$ köşenin her birinin bir ayrıtı vardır, çünkü bu köşeler yalıtılmış değildir. Bunların her biri için böyle bir ayrıt ekleyin. Elde edilen küme her köşeyi örter ve $\nu + (n - 2\nu) = n - \nu$ ayrıta sahiptir, bu yüzden $\beta' \le n - \nu$ olur.

Tersine, $L$ en küçük bir ayrıt örtüsü olsun. $L$'nin bir ayrıtının iki ucu da $L$'nin başka ayrıtlarıyla örtülüyorsa o ayrıtı çıkarabiliriz. Bu yüzden $L$ içinde üç ayrıtlı bir yol yoktur, üçgen de yoktur. $(V, L)$ alt çizgesinin her bileşeni bir yıldızdır. $n$ köşeli ve $\beta'$ ayrıtlı bir yıldız ormanının $n - \beta'$ bileşeni vardır. Her bileşenden bir ayrıt almak, $n - \beta'$ ayrıtlı bir eşleme verir. Böylece $\nu \ge n - \beta'$ olur.
:::

İspat bir algoritmadır. @alg:gmat-blossom ile bulunan bir en büyük eşleme, $n + m$ ile orantılı ek bir sürede en küçük bir ayrıt örtüsü verir. @fig:gmat-edge-cover bu adımı gösteriyor.

::: figure fig:gmat-edge-cover {fig=d3-gmat-edge-cover width=0.45}
$\{05, 26, 34\}$ en büyük eşlemesi yalnızca 1 köşesini örtmez. Eklenen $12$ ayrıtı, $4 = 7 - 3$ ayrıtlı bir ayrıt örtüsü verir ve 7 köşeyi örten 3 ayrıt yoktur.
:::

İki parçalı bir çizgede Kőnig teoremi iki çifti birbirine bağlar.

::: proposition prop:gmat-konig-edge-cover (Ayrıt örtüleri için Kőnig teoremi) {lean="none: rests on the Gallai identities and Kőnig's theorem for matchings"}
$G$ iki parçalı ise ve yalıtılmış köşesi yoksa $\alpha(G) = \beta'(G)$ olur.
:::

::: proof
@thm:konig ile $\nu(G) = \beta(G)$ olur. @thm:gmat-gallai-identities ile $\alpha = n - \beta = n - \nu = \beta'$ bulunur.
:::

Sözle: yalıtılmış köşesi olmayan iki parçalı bir çizgede, ikişer ikişer komşu olmayan köşelerin en büyük kümesinin büyüklüğü, bütün köşelere değen ayrıtların en küçük kümesinin büyüklüğüne eşittir. Uzunluğu tek sayı olan $C_5$ döngüsü için iki sayı farklıdır: $\alpha(C_5) = 2$ ve $\beta'(C_5) = 3$. Genel durumda aradaki farkı eksiklik ölçer: @thm:gmat-tutte-berge ile $\beta'(G) = (n + \operatorname{def}(G))/2$ olur.

::: check chk:gmat-gallai-identities
1. 5 köşeli $P_5$ yol çizgesi için $\alpha$, $\beta$, $\nu$ ve $\beta'$ değerlerini bulun.
2. En küçük bir ayrıt örtüsü neden bir üçgen içeremez?
3. $\beta'(K_{1,k})$ değerini bulun ve @thm:gmat-gallai-identities ile kontrol edin.
:::
