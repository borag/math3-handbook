---
title: Bir sınıfın kesip çıkarabildiği kümeler
source: content/P8-high-dimensional-probability/09-vc-dimension/03-vcu-dimension.md
source_hash: "6630f71c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kümelerden oluşan bir $\mathcal{A}$ sınıfı için @thm:vcu-symmetrization içindeki işaretli toplamlar yalnızca $A \cap \{X_1, \ldots, X_N\}$ kümelerine bağlıdır. $\mathcal{A}$ sayılamaz olsa bile bunlardan en çok $2^N$ tane vardır. Yarı doğrular ve $N$ farklı nokta için yalnızca $N + 1$ tane vardır. En büyük hatanın büyüklüğünü bu sayı belirler.

::: definition def:vcu-dimension (Parçalama, büyüme fonksiyonu, VC boyutu) {lean="none: Mathlib has Finset.Shatters and Finset.vcDim for finite families only; the tie is planned"}
$\mathcal{A}$, boş olmayan bir $S$ kümesinin alt kümelerinden oluşan boş olmayan bir sınıf olsun.

1. Bir $A \in \mathcal{A}$ için $B = A \cap F$ ise $\mathcal{A}$, $B$ alt kümesini sonlu $F \subset S$ kümesinden kesip çıkarır. $\mathcal{A}$, $F$ kümesinin $2^{\lvert F \rvert}$ alt kümesinin hepsini kesip çıkarıyorsa $F$ kümesine **parçalanan küme** (shattered set) denir.
2. Bütün $x_1, \ldots, x_N \in S$ seçimleri üzerinden, $A \in \mathcal{A}$ olmak üzere farklı $(\mathbf{1}_A(x_1), \ldots, \mathbf{1}_A(x_N))$ vektörlerinin en büyük sayısı olan $\Pi(N)$'ye **sınıfın büyüme fonksiyonu** (growth function of a class) denir.
3. Parçalanan bir kümenin en büyük eleman sayısına, her büyüklükte parçalanan küme varsa $\infty$ değerine, $\mathcal{A}$ sınıfının **VC boyutu** (VC dimension) denir.
:::

Ad, Vladimir Vapnik ve Alexey Chervonenkis'ten gelir. Boş küme her zaman parçalanır, bu yüzden boyut en az $0$'dır. Boyutun $0$ olduğu sınıflar yalnızca tek üyeli sınıflardır, çünkü iki farklı $A$ ve $A'$ kümesi $A \mathbin{\triangle} A'$ kümesinin her noktasını parçalar. Parçalanan bir kümenin alt kümesi de parçalanır. Dolayısıyla boyuta kadar olan (boyut dahil) $N$ değerleri için $\Pi(N) = 2^N$, boyutun üstünde ise $\Pi(N) < 2^N$ olur.

::: example ex:vcu-classes (Dört sınıf)
*Yarı doğruların*, yani $(-\infty, t]$ kümelerinin boyutu $1$'dir. $x < y$ için hiçbir yarı doğru $\{y\}$ kümesini kesip çıkarmaz.

*Sınırlı aralıkların* boyutu $2$'dir. İki noktayı parçalarlar. $x < y < z$ için hiçbir aralık $\{x, z\}$ kümesini kesip çıkarmaz.

*Dikdörtgenlerin*, yani düzlemdeki $[a, b] \times [c, d]$ kümelerinin boyutu $4$'tür. @fig:vcu-rectangles parçalanan dört nokta gösteriyor. Beş noktadan en solda olan birini, en sağda olan birini, en yüksek olan birini ve en alçak olan birini alın. En çok dört tane olan bu noktaları içeren bir dikdörtgen beş noktanın hepsini içerir.

Düzlemin *kompakt dışbükey kümelerinin* boyutu $\infty$'dur. Bir çember üzerinde $N$ nokta ve bunların herhangi bir $B$ alt kümesini alın. $B$'nin dışbükey örtüsü çemberle yalnızca $B$'de kesişir (@fig:vcu-convex).
:::

::: figure fig:vcu-rectangles {fig=p8-vcu-rectangles width=0.85 panels=2}
(a) Dikdörtgenlerin parçaladığı dört nokta. Çizilen dikdörtgenler bir tek noktayı, iki ikiliyi ve bir üçlüyü kesip çıkarır. (b) Dıştaki dört noktayı çevreleyen en küçük dikdörtgen beşinci noktayı (içi boş nokta) içerir, bu yüzden hiçbir dikdörtgen dıştaki dört noktayı kesip çıkarmaz.
:::

::: figure fig:vcu-convex {fig=p8-vcu-convex width=0.4}
Bir çember üzerinde on iki nokta ve köşeleri bunların beşinde (dolu noktalar) olan çokgen. Çokgen diğer yedi noktanın (içi boş noktalar) hiçbirini içermez.
:::

Yarı uzaylar, doğrusal karar kurallarının arkasındaki sınıftır. @fig:vcu-half-planes yarı düzlemlerin üç noktayı parçaladığını gösteriyor.

::: proposition prop:vcu-half-spaces (Yarı uzaylar) {lean="none: planned for the line; Mathlib has no VC dimension of an infinite class"}
$\mathbb{R}^n$ uzayının, $a \in \mathbb{R}^n$ ve $b \in \mathbb{R}$ olmak üzere $\{x : \langle a, x \rangle \le b\}$ yarı uzaylarının VC boyutu $n + 1$'dir. $b = 0$ olanların VC boyutu $n$'dir. Her iki önerme $\le$ yerine $<$ konduğunda da geçerlidir.
:::

::: figure fig:vcu-half-planes {fig=p8-vcu-half-planes width=0.95 panels=8}
Üç noktanın sekiz alt kümesi (dolu noktalar) ve her biri için bir yarı düzlem (gri).
:::

Üstten sınır bir doğrusal cebir olgusudur ve başka birçok sınıf için de geçerlidir.

::: proposition prop:vcu-linear (Bir doğrusal uzayın pozitiflik kümeleri) {lean="none: Mathlib has no VC dimension of an infinite class"}
$L$, $S$ üzerindeki gerçek değerli fonksiyonların sonlu $k$ boyutlu bir doğrusal uzayı olsun. O zaman $f \in L$ olmak üzere $\{f > 0\}$ kümelerinin sınıfının VC boyutu $k$'dir.
:::

Fikir şudur: $k + 1$ noktada $(f(x_1), \ldots, f(x_{k+1}))$ vektörleri $\mathbb{R}^{k+1}$ uzayını doldurmaz, bu yüzden bir $v \ne 0$ vektörüne ortogonaldirler. O zaman $v$'nin işaretleri, hiçbir $f$'nin sahip olmadığı bir örüntüdür. İspat @exr:vcu-linear alıştırmasında isteniyor. Bir doğrusal uzayın bir parçası için boyut daha küçük olabilir ve o zaman $k$ yalnızca bir üst sınırdır.

::: proof (@prop:vcu-half-spaces için ispat)
$\{x : \langle a, x \rangle \le b\}$ kümesinin tümleyeni, $f(x) = \langle a, x \rangle - b$ için $\{f > 0\}$ kümesidir. Bu $f$ fonksiyonları $n + 1$ boyutlu, $b = 0$ için ise $n$ boyutlu bir doğrusal uzay oluşturur. @prop:vcu-linear gereğince tümleyenlerin VC boyutu $n + 1$ ya da $n$'dir ve bir sınıf ile tümleyenlerin sınıfı aynı kümeleri parçalar (@exr:vcu-complement). $\{x : \langle a, x \rangle < b\}$ kümelerinin kendileri $\{f > 0\}$ biçimindedir.
:::

Yarı düzlemler için bu $3$ verir. @fig:vcu-four-points, herhangi üçü bir doğru üzerinde olmayan dört noktanın olanaklı iki konumunu gösteriyor.

::: figure fig:vcu-four-points {fig=p8-vcu-four-points width=0.8 panels=2}
Düzlemin dört noktası. (a) Dolu noktalar karşılıklı iki köşedir. Aralarındaki doğru parçası, içi boş noktalar arasındaki doğru parçasıyla kesişir. (b) Dolu noktalar, içi boş noktayı çevreleyen bir üçgenin köşeleridir. Her iki durumda da dolu noktaları içeren bir yarı düzlem, içi boş noktaların örtüsünün bir noktasını içerir, bu yüzden içi boş bir nokta içerir.
:::

Bir sınıfın parametre sayısı, boyutu hakkında hiçbir şey söylemez.

::: example ex:vcu-sine (Bir parametre ve sonsuz boyut)
$m = 1, 2, 3, \ldots$ için $A_m = \{x \in \mathbb{R} : \sin(\pi m x) > 0\}$ olsun. Bu sınıf her $N$ için $x_i = 2^{-i}$, $i = 1, \ldots, N$, noktalarını parçalar. Bir $B$ alt kümesi için, $x_i \in B$ ise $y_i = 1$, değilse $y_i = 0$ koyun ve $m = 1 + \sum_{i=1}^N (1 - y_i) 2^i$ alın. O zaman $\sin(\pi m x_j) > 0$ olması ancak ve ancak $y_j = 1$ ise geçerlidir (@exr:vcu-sine). Örneğin $N = 3$ ve $B = \{\frac12, \frac18\}$ için $m = 5$ bulunur ve üç sinüs $1$, $-0.71$ ve $0.92$ olur.
:::

::: check chk:vcu-dimension
1. $\mathbb{R}$'nin yarı doğruları ve sınırlı aralıkları (boş aralıkla birlikte) için $\Pi(N)$'yi bulun.
2. İki sınıf $\mathcal{A} \subset \mathcal{B}$ koşulunu sağlıyor. Boyutlarını karşılaştırın.
3. Hangi $L$ fonksiyon kümesi, @prop:vcu-linear gereğince, düzlemin bütün $\{x : \lvert x - c \rvert^2 < r^2\}$ disklerinin sınıfının boyutu için bir sınır verir? Hangi sınırı verir?
:::
