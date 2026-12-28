---
title: Bloklar ve ilkel gruplar
source: content/A15-finite-group-theory/01-permutation-groups/03-prim-blocks.md
source_hash: "038654f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir altıgenin $0, 1, \dots, 5$ köşelerini sırayla kırmızıya ve maviye boyayın. Altıgenin 12 simetrisinin her biri renkleri korur ya da birbiriyle değiştirir. Şimdi bunun yerine karşılıklı köşeleri bir çizgiyle birleştirin. Her simetri üç çizgiyi permüte eder. Demek ki $D_6$, altı köşenin iki bölünüşünü korur: iki üçgene ve üç çifte. @fig:prim-blocks bunları gösterir.

::: figure fig:prim-blocks {fig=a15-prim-blocks width=0.9}
$D_6$'nın bir altıgenin köşeleri üzerindeki iki blok sistemi. Solda: her birinde karşılıklı iki köşe olan üç blok. Sağda: her birinde üç köşe olan iki blok; birinin noktaları dolu, öbürününkiler boştur.
:::

$\{0, 1\}, \{2, 3\}, \{4, 5\}$ bölünüşü farklıdır. 60 derecelik dönme $\{0, 1\}$'i, parçaların ikisiyle örtüşen $\{1, 2\}$'ye gönderir.

## Bloklar

::: definition def:prim-block (Blok, blok sistemi) {lean="none: Mathlib has both notions, and no tie of this book points to them yet"}
$G$, $X$ üzerinde geçişli olarak etki etsin. $X$'in boş olmayan bir $B$ alt kümesinde her $g \in G$ için ya $gB = B$ ya da $gB \cap B = \varnothing$ oluyorsa $B$'ye bu **etkinin bloğu** (block of imprimitivity) ya da kısaca *blok* denir. Tek noktalı kümeler ve $X$ kümesi *aşikâr* bloklardır. $X$'in, parçaları $G$ tarafından permüte edilen bir bölüntüsüne **blok sistemi** (block system) denir.
:::

İki kavram birbirine uyar. $B$ bir bloksa $gB$ görüntüleri bir blok sistemi oluşturur: ortak bir noktası olan $gB$ ve $hB$ görüntüleri $h^{-1}gB \cap B \ne \varnothing$ koşulunu sağlar, dolayısıyla $gB = hB$ olur. $G$ geçişli olduğundan görüntüler $X$'i örter. Tersine, bir blok sisteminin her parçası bir bloktur, çünkü bir $g$ elemanı bir parçayı bir parçaya gönderir ve iki parça ya eşit ya da ayrıktır. $B$'nin bütün görüntülerinin nokta sayısı aynıdır. Demek ki $|B|$, $|X|$'i böler ve blokların sayısı $|X|/|B|$'dir.

## Bloklar ve alt gruplar

Belirli bir $x$ noktasını içeren bloklar $G$'nin alt gruplarından okunabilir. Bağlantıyı $G_{\{B\}}$ kümesel sabitleyeni kurar.

::: theorem thm:prim-blocks (Bloklar ve bir sabitleyeni içeren alt gruplar) {lean="none: Mathlib has this as an order isomorphism, and the tie is not made yet"}
$G$, $X$ üzerinde geçişli olarak etki etsin ve $x \in X$ olsun. $B \mapsto G_{\{B\}}$ dönüşümü, $x$'i içeren blokların kümesinden $G_x \le H \le G$ olan $H$ alt gruplarının kümesine birebir örten bir fonksiyondur. Tersi, $H$'yi $Hx$ yörüngesine gönderir. $B$, $H$'ye karşılık geliyorsa $|B| = |H : G_x|$ olur. Bir $B$ bloğu ancak ve ancak $G_{\{B\}} \le G_{\{B'\}}$ ise bir $B'$ bloğunun içindedir.
:::

::: proof
$B$, $x \in B$ olan bir blok olsun ve $H = G_{\{B\}}$ olsun. $g \in G_x$ ise $x$ hem $gB$'dedir hem $B$'dedir. Demek ki $gB = B$ ve $g \in H$ olur. Bu, $G_x \le H$ olduğunu gösterir. Sonra $Hx = B$ olduğunu gösterelim. $h \in H$ için $hx \in hB = B$ olduğundan $Hx \subseteq B$ kapsaması geçerlidir. $y \in B$ olsun ve $gx = y$ olan bir $g \in G$ seçin. O zaman $y \in gB \cap B$'dir, bu yüzden $gB = B$, $g \in H$ ve $y \in Hx$ olur.

Tersine, $G_x \le H \le G$ ve $B = Hx$ olsun. $gB$ ile $B$'nin, $h, h' \in H$ olmak üzere $ghx = h'x$ biçiminde ortak bir noktası olduğunu varsayalım. O zaman $h'^{-1}gh$, $x$'i sabit bırakır, bu yüzden $G_x \le H$'nin elemanıdır ve $g \in H$ olur. Dolayısıyla $gB = gHx = Hx = B$'dir. Demek ki $B$ bir bloktur. $gB = B$ eşitliğinin $g \in H$ olmasını gerektirdiğini de göstermiş olduk, dolayısıyla $G_{\{B\}} = H$ olur.

Böylece iki dönüşüm birbirinin tersidir. $H$'nin $B = Hx$ üzerindeki etkisi için yörünge-sabitleyen teoremi $|B| = |H : G_x|$ verir. $H \le H'$ ise $Hx \subseteq H'x$ olur. $B \subseteq B'$, $x$'i içeren bloklarsa ve $gB = B$ ise, $gB'$ ile $B'$ kümelerinin $gx \in B$ noktası ortaktır, bu yüzden $gB' = B'$ olur.
:::

::: example ex:prim-hexagon-lattice (Altıgenin blokları)
$D_6$'da $\rho$, $t \mapsto t + 1$ dönmesi ve $\sigma$, $t \mapsto -t$ yansıması olsun. 0'ın sabitleyeni $\langle \sigma \rangle$'dır. $\sigma$'yı içeren bir alt grup, $d$ 6'nın bir böleni olmak üzere $\langle \rho^d, \sigma \rangle$ biçimindedir, çünkü içindeki dönmeler devirli bir grup oluşturur. Demek ki bunlardan dört tane vardır ve bunlar 0 köşesini içeren dört bloğu verir:
$$
\begin{array}{lcccc} \text{alt grup} & \langle \sigma \rangle & \langle \rho^3, \sigma \rangle & \langle \rho^2, \sigma \rangle & D_6 \\ \text{mertebe} & 2 & 4 & 6 & 12 \\ \text{blok} & \{0\} & \{0, 3\} & \{0, 2, 4\} & X \end{array}
$$
@fig:prim-lattice alt grupları blokların yanında gösterir. Altıgenin, @fig:prim-blocks içindeki iki blok sistemi ve iki aşikâr sistem dışında blok sistemi yoktur.
:::

::: figure fig:prim-lattice {fig=a15-prim-lattice width=0.9}
Solda: $D_6$'nın, 0 köşesinin $\langle \sigma \rangle$ sabitleyenini içeren alt grupları. Her çizgi bir alt grubu üstündeki daha büyük bir alt gruba bağlar ve çizginin yanındaki sayı indekstir. Sağda: 0 köşesini içeren karşılık gelen bloklar, kapsamalar için aynı çizgilerle. Çizginin yanındaki sayı büyüklüklerin oranıdır.
:::

## İlkel gruplar

::: definition def:prim-primitive (İlkel grup) {lean="none: Mathlib has primitive actions, and the tie is not made yet"}
$G$, $|X| \ge 2$ olan bir $X$ kümesi üzerinde geçişli olarak etki etsin. Yalnızca aşikâr blokları varsa etki *ilkeldir*, aksi hâlde *ilkel olmayan* bir etkidir. $\operatorname{Sym}(X)$'in $X$ üzerindeki etkisi ilkel olan bir alt grubuna **ilkel permütasyon grubu** (primitive permutation group) denir.
:::

İlkel sözü yalnızca geçişli etkiler için kullanılır. İki noktanın ikisini de sabit bırakan bir grup yalnızca aşikâr bölünüşleri korur, yine de ona ilkel demeyiz.

::: corollary cor:prim-maximal (Maksimal sabitleyenler) {lean="none: Mathlib has this for its primitive actions, and the tie is not made yet"}
$G$, $|X| \ge 2$ olan $X$ üzerinde geçişli olarak etki etsin. Etki ancak ve ancak $G_x$, $G$'nin maksimal bir alt grubu ise ilkeldir.
:::

::: proof
@thm:prim-blocks gereğince $x$'i içeren bloklar, $G_x$ ile $G$ arasındaki alt gruplara karşılık gelir. $\{x\}$ bloğu $G_x$'e, $X$ ise $G$'ye karşılık gelir. Demek ki ancak ve ancak bu ikisinin arasında, ikisinden de farklı hiçbir alt grup yoksa $x$ noktasını içeren bloklar yalnızca $\{x\}$ ve $X$'tir. Her bloğun $x$'i içeren bir görüntüsü vardır, bu yüzden $x$ noktası bütün bloklar için karar verir.
:::

Demek ki ilkel etkileri sınıflandırmak, maksimal alt grupları sınıflandırmaktır. İlkel grupların herhangi bir sonlu grubun yapısı için önemli olmasının nedeni budur.

::: proposition prop:prim-two-transitive (İlkel grupların iki kaynağı) {lean="none: Mathlib has the first part, and the tie is not made yet"}
1. 2 kat geçişli bir etki (@def:indr-doubly-transitive) ilkeldir.
2. Nokta sayısı asal olan geçişli bir etki ilkeldir.
:::

::: proof
Madde 1 için: $B$, farklı $x$ ve $y$ noktalarını içeren bir blok olsun ve $z$ üçüncü bir nokta olsun. $gx = x$ ve $gy = z$ olan bir $g \in G$ vardır. O zaman $x \in gB \cap B$'dir, bu yüzden $gB = B$ ve $z \in B$ olur. Dolayısıyla $B = X$'tir. Madde 2 için: bir bloğun büyüklüğü $|X|$ asalını böler.
:::

Birinci maddenin karşıtı doğru değildir. $D_5$ dihedral grubu, 2. madde gereğince, bir beşgenin beş köşesi üzerinde ilkeldir. Ama komşu iki köşeyi komşu olmayan iki köşeye gönderemez.

$r$ ve $s$ karıştırmalarının grubunun 2 kat geçişli olduğunu Kısım 1.1'de elle gördük. Demek ki bu grup ilkeldir. İki kusursuz karıştırmanın grubunun $\{t, 11 - t\}$ blokları vardır ve bu grup ilkel değildir.

## Normal alt gruplar

$G$'nin bir $H$ alt grubunun yörüngeleri blok olmayabilir. $D_6$'da $\sigma$ yansımasının yörüngeleri $\{0\}, \{1, 5\}, \{2, 4\}, \{3\}$'tür. Bunların büyüklükleri bile aynı değildir. Normal bir alt grup için bu olamaz.

::: theorem thm:prim-normal-transitive (Normal bir alt grubun yörüngeleri) {lean="none: Mathlib has the first part for blocks, and the tie is not made yet"}
$G$, $X$ üzerinde geçişli olarak etki etsin ve $N$, $G$'nin normal bir alt grubu olsun. O zaman $N$'nin yörüngeleri bir blok sistemi oluşturur. $G$ ilkel bir permütasyon grubu ve $N \ne 1$ ise $N$, $X$ üzerinde geçişlidir.
:::

::: proof
$g \in G$ ve $x \in X$ için $g(Nx) = (gNg^{-1})gx = N(gx)$ olur. Demek ki $g$, $N$'nin bir yörüngesini $N$'nin bir yörüngesine gönderir ve yörüngeler bir blok sistemi oluşturur. $G$ ilkel olsun. O zaman ya $N$'nin her yörüngesinde tam olarak bir nokta vardır ya da $X$ bir yörüngedir. Birinci durumda $N$'nin her elemanı her noktayı sabit bırakır ve $G$, $\operatorname{Sym}(X)$'in bir alt grubu olduğundan $N = 1$ olur.
:::

Bu teorem bölümün ana aracıdır. İlkel bir grubun küçük normal alt grupları olmadığını söyler: @lem:prim-transitive gereğince her $N \ne 1$ normal alt grubu $G = NG_x$ koşulunu sağlar ve mertebesi $|X|$'in bir katıdır.

::: pitfall pit:prim-quasiprimitive (Karşıtı doğru değildir)
1'den farklı her normal alt grubun geçişli olması, ama grubun yine de ilkel olmaması mümkündür. $A_5$, mertebesi 5 olan bir $H$ alt grubunun yan kümeleri üzerinde etki etsin. Derece 12'dir ve $A_5$ basit olduğundan etki sadıktır. 1'den farklı tek normal alt grup $A_5$'in kendisidir ve o da geçişlidir. Ama $H$, mertebesi 10 olan bir dihedral alt grubun içindedir, dolayısıyla $H$ maksimal değildir ve iki noktalı bloklar vardır. Bu etkiyi bir yirmiyüzlünün on iki köşesi üzerinde görebilirsiniz; bloklar altı karşılıklı köşe çiftidir.
:::

En küçük geçişli gruplar düzenli olanlardır.

::: corollary cor:prim-regular-primitive (Düzenli ve ilkel) {lean="none: a short consequence that no later library uses"}
$G \ne 1$'in düzenli bir etkisi ancak ve ancak $|G|$ bir asalsa ilkeldir.
:::

::: proof
Sabitleyen $1$'dir. Bu, ancak ve ancak $G$'nin $1$ ve $G$ dışında alt grubu yoksa maksimaldir. O zaman $G$ herhangi bir $a \ne 1$ elemanı tarafından üretilir ve başka alt grubu olmayan devirli bir grubun mertebesi asaldır. Tersine, mertebesi asal olan bir grubun başka alt grubu yoktur.
:::

::: check chk:prim-blocks
1. $D_4$ grubu bir karenin $0, 1, 2, 3$ köşeleri üzerinde etki eder. 0'ı içeren bütün blokları ve bunlara karşılık gelen alt grupları bulun.
2. 12 nokta üzerindeki geçişli bir grubun 3 noktalı bir bloğu ve 4 noktalı bir bloğu vardır ve ikisi de $x$ noktasını içerir. Kesişimlerinin bir blok olduğunu gösterin. Kesişimin kaç noktası vardır?
3. $N \ne 1$, derecesi 10 olan ilkel bir grubun normal bir alt grubu olsun. @thm:prim-normal-transitive gereğince $N$ için 1 ile 40 arasındaki hangi mertebeler olanaklıdır?
:::
