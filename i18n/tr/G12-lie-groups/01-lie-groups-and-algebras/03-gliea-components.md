---
title: "Bileşenler ve merkezler"
source: content/G12-lie-groups/01-lie-groups-and-algebras/03-gliea-components.md
source_hash: "bd4c7331"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lie cebiri yalnızca $e$'nin yakınında olanı görür. G4, $O(n)$'nin iki parçası olduğunu ve bağlantılı bir grubun, $e$'nin her komşuluğu tarafından üretildiğini belirtti (@lem:lgp-generated). Burada yeni olanlar, normal bir alt grup olarak $e$'nin bileşeni, klasik grupların bileşenleri ve küçük normal alt grupların merkezî olmasının nedenidir. G4, $e$'nin bileşeni için $G_e$ yazar.

$U(1)$ çemberi bir eğridir. $O(2)$ iki eğridir: dönmeler ve $\begin{pmatrix} \cos\varphi & \sin\varphi \\ \sin\varphi & -\cos\varphi \end{pmatrix}$ yansımaları. İkinci eğri, birincinin sabit tutulan bir yansımayla çarpımıdır. @fig:gliea-components içindeki resim bu grubu ve dört parçası olan $O(1, 1)$'i gösterir.

::: figure fig:gliea-components {fig=g12-gliea-components width=1.0}
İki grubun matrislerinin $(a, c)$ birinci sütunu. (a) $O(2)$: iki çember; ikisinin de birinci sütunları birim çemberin noktaları olduğundan farklı yarıçaplarla çizilmişlerdir. (b) $O(1, 1)$: $a^2 - c^2 = 1$'in iki kolu vardır. Her kol, biri $\det = 1$ (düz çizgi), öteki $\det = -1$ (kesikli çizgi) olan ve birbirinden biraz ayrık çizilmiş iki bileşen taşır. Noktalar her bileşende bir eleman işaretler.
:::

::: definition def:gliea-identity-component (Birim bileşen)
Bir $G$ Lie grubunun $e$'yi içeren bağlantılı bileşenine $G$'nin **birim bileşen**i (identity component) denir ve bu bileşen $G_0$ ile gösterilir.
:::

::: lean def:gliea-identity-component
:::

::: proposition prop:gliea-components (Bileşenler ve normal alt gruplar)
$G$ bir Lie grubu olsun.

1. $G_0$, $G$ içinde açık ve kapalıdır ve normal bir alt gruptur. $G$'nin bileşenleri $gG_0$ yan kümeleridir.
2. $G$'nin her açık alt grubu kapalıdır ve $G_0$'ı içerir. Demek ki bağlantılı bir Lie grubunun, kendisi dışında açık alt grubu yoktur.
3. $G$ bağlantılı olsun ve $N$, $G$'nin ayrık bir normal alt grubu olsun; ayrık olması, $N$'nin her noktasının, içinde $N$'nin başka bir noktası bulunmayan bir komşuluğu olması demektir. O zaman $N$, $Z(G)$ [[center-of-group|merkezinin]] içindedir.
:::

::: proof
1. Bir manifoldun her noktasının bağlantılı bir komşuluğu vardır, dolayısıyla bütün bileşenler açıktır. $G_0$ kapalıdır, çünkü tümleyeni bileşenlerin bir birleşimidir. $G_0 \times G_0$'ın $(g, h) \mapsto gh^{-1}$ altındaki görüntüsü bağlantılıdır ve $e$'yi içerir, dolayısıyla $G_0$'ın içindedir. Demek ki $G_0$ bir alt gruptur. Aynı biçimde her $g \in G$ için $gG_0g^{-1} \subseteq G_0$'dır, dolayısıyla $G_0$ normaldir. $L_g$ dönüşümü $G$'nin bir homeomorfizmasıdır. Demek ki $e$'nin bileşenini $g$'nin bileşenine götürür ve bu $gG_0$'dır.
2. $U$ açık bir alt grup olsun. $U$'nun tümleyeni, açık olan $gU$ yan kümelerinin bir birleşimidir. Demek ki $U$ kapalıdır. O zaman $U \cap G_0$, bağlantılı $G_0$ uzayında açık ve kapalıdır ve $e$'yi içerir. Demek ki $G_0$'ın tümüdür.
3. $n \in N$ olsun. $G \to N$, $g \mapsto gng^{-1}$ dönüşümü süreklidir. Görüntüsü bağlantılıdır ve ayrık bir kümede bağlantılı bir görüntü tek bir noktadır. $g = e$ için bu nokta $n$'dir. Demek ki bütün $g \in G$ için $gng^{-1} = n$'dir.
:::

::: lean prop:gliea-components
:::

2\. madde, $e$'nin bir $U$ komşuluğunun bağlantılı bir grubu ürettiğini bir kez daha söyler: $U$'nun ürettiği grup açıktır. @fig:gliea-coset içindeki resimde bunun çember üzerinde gerçekleştiğini ve bir boşlukta nasıl durduğunu görürsünüz.

::: figure fig:gliea-coset {fig=g12-gliea-coset width=1.0}
$e$'nin bir $U$ komşuluğunun $k$ elemanının çarpımları. (a) Çember grubunda $U$, $-0.5$'ten $0.5$ radyana kadar olan açıların yayıdır ve $U^k$, $-0.5k$'den $0.5k$'ye kadar olan yaydır. $k = 1, \dots, 7$ için yaylar içeriden dışarıya halkalar olarak çizilmiştir. $3.5 > \pi$ olduğundan yedincisi çemberi örter. (b) $O(2)$'de aynı çarpımlar dönmelerin çemberini doldurur ve hiçbir zaman bir yansımaya ulaşmaz.
:::

## Hangi klasik gruplar bağlantılıdır

::: proposition prop:gliea-connected (Bağlantılı klasik gruplar) {lean="none: the proof needs the connectedness of matrix groups, which Mathlib does not have"}
$n \ge 1$ için $U(n)$, $SU(n)$, $SO(n)$, $Sp(n)$, $SL(n, \mathbb{R})$ ve $SL(n, \mathbb{C})$ grupları bağlantılıdır.
:::

::: proof
Her elemanı grubun içindeki bir yolla $I$'ya bağlarız.

*$U(n)$ ve $SU(n)$.* @thm:spec-complex gereğince, $V$ üniter ve $D$, elemanları $e^{i\theta_1}, \dots, e^{i\theta_n}$ olan köşegen matris olmak üzere $A = VDV^*$'dır. $\theta_k$'nin yerine $s\theta_k$ koyun ve $s$'yi $1$'den $0$'a götürün. $\det A = 1$ ise $\theta_k$'lerin toplamı $2\pi$'nin bir katıdır. $\theta_1$'i bu kat kadar değiştiririz. O zaman toplam $0$'dır ve yolun tümünün determinantı $1$'dir.

*$SO(n)$ ve $Sp(n)$.* $n$ üzerinde tümevarım kullanırız. $SO(1)$, $\{1\}$'dir ve $Sp(1)$, $S^3$ küresidir. $n \ge 2$ olsun ve $u$, $A$'nın birinci sütunu, yani bir birim vektör olsun. $f$, $e_1$'e ortogonal bir birim vektör ve $b \ge 0$ gerçek olmak üzere $u = e_1a + fb$ yazın. $Sp(n)$ için önce $A$'yı $(h, 1, \dots, 1)$ köşegen matrisiyle çarparız; burada $h$, $S^3$ içinde $1$'den $ha = |a|$ olan bir noktaya gider. Demek ki $a$'yı gerçek alabiliriz ve $u = e_1\cos\varphi + f\sin\varphi$ olur. $e_1$ ve $f$'nin düzlemindeki, ona ortogonal vektörleri sabit bırakan, açıları $0$'dan $-\varphi$'ye giden dönmeler şimdi $u$'yu $e_1$'e taşır. Bunlar grubun içindedir. Demek ki $A$'dan, birinci sütunu $e_1$ olan bir $A'$ matrisine bir yol gider. $A'$, $e_1$'e ortogonal vektörlerin uzayını korur, dolayısıyla $1$ elemanından ve $SO(n-1)$ ya da $Sp(n-1)$ içindeki bir bloktan oluşur.

*$SL(n)$.* $E_{ij}$'nin $(i, j)$ yerindeki elemanı $1$, öteki elemanları $0$ olsun. $n \ge 2$ için $A$'nın, $i \ne j$ olan $I + tE_{ij}$ matrislerinin bir çarpımı olduğunu gösteririz. O zaman her $t$'yi $0$'a götüren yol $A$'yı $I$'ya bağlar. $I + tE_{ij}$ ile çarpma, bir satırın ya da bir sütunun bir katını bir başkasına ekler. $A$'nın birinci sütunu $0$ değildir. Demek ki $a_{21}$, $0$ ise, böyle bir adım $a_{21} \ne 0$ yapar. Sonraki adım 2. satırın bir katını 1. satıra ekler ve $a_{11} = 1$ yapar. Daha sonraki adımlar birinci sütunun ve birinci satırın geri kalanını temizler. Geriye, büyüklüğü $n - 1$ ve determinantı $1$ olan bir blok kalır. Bloğun büyüklüğü 1 olana kadar sürdürün.
:::

$pq > 0$ olan $SO(p, q)$ grupları bağlantılı değildir. Grubun hiçbir elemanı, $v^*I_{p,q}v > 0$ olan bir vektörü $\{0\} \times \mathbb{R}^q$ içine göndermez, dolayısıyla ilk $p$ satır ve sütunun bloğunun determinantı hiçbir zaman $0$ değildir. Bu determinant $I$'da $1$, ilk ve son yerlerinde $-1$ olan köşegen matriste $-1$'dir. $SO(1, 1)$'de blok tek bir $a$ elemanıdır ve onun işareti iki bileşeni ayırır. $GL(n, \mathbb{R})$'nin iki bileşeni vardır ve $GL(n, \mathbb{C})$ bağlantılıdır (@exr:gliea-gl-components).

::: example ex:gliea-center-sun ($SU(n)$'nin merkezi)
$n \ge 2$ olsun ve $A$, $SU(n)$'nin merkezinde olsun. $n$ farklı elemanı olan bir $D \in SU(n)$ köşegen matrisi vardır. $AD = DA$'dan $A$'nın köşegen olduğu çıkar. $j \ne k$ için grup, $Be_j = e_k$, $Be_k = -e_j$ olan ve öteki taban vektörlerini sabit bırakan $B$ matrisini içerir. $AB = BA$'dan $A$'nın $j$ ve $k$ numaralı elemanlarının eşit olduğu çıkar. Demek ki $z^n = \det A = 1$ olmak üzere $A = zI$'dır. Merkez, $n$ tane $e^{2\pi i k/n} I$ matrisinin devirli grubudur.

Bu grup, @prop:gliea-components önermesinin 3. maddesindeki gibi, ayrık ve normaldir. $n = 2$ için $SU(2) \to SO(3)$'ün çekirdeği olan $\{I, -I\}$'dır.
:::

::: pitfall pit:gliea-connected-hypothesis
3\. madde bağlantılı bir grup gerektirir. Boyutu $0$ olan bir Lie grubu olan $S_3$ sonlu grubunda dönmeler, merkezî olmayan normal bir alt grup oluşturur. Aynısı $O(2)$'de de olur (@exr:gliea-o2-normal).
:::

::: check chk:gliea-components
1. $O(3)$'ün kaç bileşeni vardır ve hangisi bir alt gruptur?
2. $\mathbb{R}^\times$ grubunun $\mathbb{R}_{>0}$ açık alt grubu vardır. Bu neden @prop:gliea-components önermesinin 2. maddesiyle çelişmez?
3. Merkezi $\{e\}$ olan bağlantılı bir Lie grubunun iki elemanlı bütün normal alt gruplarını bulun.
:::
