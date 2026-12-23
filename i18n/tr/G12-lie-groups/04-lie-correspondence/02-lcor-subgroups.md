---
title: "Alt cebirler ve bağlantılı alt gruplar"
source: content/G12-lie-groups/04-lie-correspondence/02-lcor-subgroups.md
source_hash: "51bfcd63"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$'nin bir Lie alt grubu (@def:gsub-lie-subgroup), $H$ bir Lie grubu ve $H \to G$ içerme dönüşümü bir [[immersion|daldırma]] olacak biçimde kendi topolojisi ve pürüzsüz yapısı olan bir $H$ alt grubudur. Lie cebiri $\mathfrak{g}$'nin bir alt cebiridir. Simit üzerindeki yoğun doğru, $H$'nin neden kendi topolojisi olması gerektiğini gösterir. Bu kısımda cebirden gruba gidiyoruz.

$\mathfrak{h}$, $\mathfrak{g}$'nin boyutu $k \ge 1$ olan bir alt cebiri olsun. Her $x \in G$'de şunu tanımlayalım:
$$ \mathcal{D}^{\mathfrak{h}}_x = \{ (v^L)_x : v \in \mathfrak{h} \} \subseteq T_xG , $$ {#eq:lcor-distribution}
burada $v^L$, $e$'deki değeri $v$ olan sol değişmez alandır. Bu, rankı $k$ olan pürüzsüz bir [[distribution-on-manifold|distribüsyondur]], çünkü $\mathfrak{h}$'nin bir tabanı için $v^L$ alanları bir çatıdır. Bu distribüsyon [[involutive-distribution|involütiftir]]: @thm:lgp-lie-algebra gereğince $[v^L, w^L] = [v, w]^L$'dir ve $\mathcal{D}^{\mathfrak{h}}$ içindeki her alan, bir çatının, katsayıları pürüzsüz fonksiyonlar olan bir bileşimidir. Cebiri $\mathfrak{h}$ olan bir $H$ alt grubu $\mathcal{D}^{\mathfrak{h}}$'nin bir integral manifoldudur (@def:frb-integral-manifold). Gerçekten de $x \in H$ ile sol öteleme $H$'yi kendisine gönderir ve $T_eH = \mathfrak{h}$'yi $T_xH$'ye götürür.

## Bir integral manifoldunun içine dönüşümler

Bir integral manifoldu, yoğun doğrunun yaptığı gibi, bir noktanın yakınına tekrar tekrar geri dönebilir (@fig:lcor-leaf). Demek ki $G$'nin içine pürüzsüz olan ve değerleri $H$ içinde olan bir dönüşüm, $H$'nin topolojisine göre sıçrayabilirdi. Sonraki lemma bunun olmadığını söyler.

::: figure fig:lcor-leaf {fig=g12-lcor-leaf width=1.0}
(a) İntegral manifoldlarının yatay olduğu bir harita. $S \cap U$ kümesi, farklı yüksekliklerdeki sayılabilir çoklukta parçadan oluşur. Değerleri $S$ içinde olan sürekli bir eğri bir tek parçada kalır, çünkü yüksekliği yalnızca sayılabilir çoklukta değer alır. (b) Sekiz şekli daldırılmış bir doğrudur, ama bir distribüsyonun integral manifoldu değildir: kesişme noktasındaki iki dalın teğetleri farklıdır. Kesikli yol düzlemde pürüzsüzdür. Doğruda ise sağ uçtan dışarı çıkar, bir an için $0$'da olur ve sol uçtan geri gelir.
:::

::: lemma lem:lcor-leaf (Bir integral manifoldunun içine dönüşümler) {lean="none: Mathlib has no integral manifolds of a distribution"}
$M$ bir manifold, $\mathcal{D}$, $M$ üzerinde involütif bir distribüsyon ve $S$, $\mathcal{D}$'nin bir integral manifoldu olsun. $f \colon P \to M$, bir $P$ manifoldundan, $f(P) \subseteq S$ olan pürüzsüz bir dönüşüm olsun. O zaman $f$, $P$'den $S$'ye bir dönüşüm olarak pürüzsüzdür.
:::

::: proof
$n = \dim M$ ve $k$, $\mathcal{D}$'nin rankı olsun. $p \in P$ olsun. @thm:frb-frobenius gereğince $f(p)$'de, $\mathcal{D}$'nin $\partial/\partial x^1, \dots, \partial/\partial x^k$ ile gerildiği bir $(U, (x^1, \dots, x^n))$ haritası vardır. Bir dilim, $U$'nun, $x^{k+1}, \dots, x^n$'nin verilen değerleri aldığı noktalarının kümesidir. @fig:lcor-leaf iki adımı gösterir.

*Adım 1: $S \cap U$ sayılabilir çoklukta dilimin içindedir.* $S$ içinde açık olan $S \cap U$ üzerinde $x^{k+1}, \dots, x^n$'nin diferansiyelleri sıfırdır, çünkü $T_qS = \mathcal{D}_q$'dur. Demek ki bu fonksiyonlar $S \cap U$'nun her bileşeni üzerinde sabittir. Bileşenler $S$ içinde açık ve ayrıktır. $S$ manifoldunun sayılabilir bir tabanı vardır, dolayısıyla bileşenler en çok sayılabilir çokluktadır. Buradan $(x^{k+1}, \dots, x^n)$'nin $S \cap U$ üzerinde en çok sayılabilir çoklukta değer aldığı çıkar.

*Adım 2: $f$ bir tek dilimde kalır.* $W$, $p$'nin $f(W) \subseteq U$ olan bağlantılı bir komşuluğu olsun. $j > k$ için $x^j \circ f$ fonksiyonu $W$ üzerinde süreklidir ve en çok sayılabilir çoklukta değer alır. Görüntüsü bir aralıktır, dolayısıyla bir tek noktadır. Buradan $f(W)$ bir tek $\Sigma$ diliminin içindedir.

*Adım 3: $S$ ile $\Sigma$ uyuşur.* $S \cap \Sigma$ kümesi $S \cap U$'nun bileşenlerinin bir birleşimidir, dolayısıyla $S$ içinde açıktır. $S \cap \Sigma \to \Sigma$ içerme dönüşümü pürüzsüz ve birebirdir ve her $q$'daki diferansiyeli $\mathcal{D}_q$'nun birim dönüşümüdür. Demek ki $S$'nin yapısıyla alınan $S \cap \Sigma$'dan $\Sigma$'nın açık bir alt kümesi üzerine bir difeomorfizmadır. $f \colon W \to \Sigma$ dönüşümü pürüzsüzdür, çünkü $x^1 \circ f, \dots, x^k \circ f$ koordinatları pürüzsüzdür. Demek ki $f \colon W \to S$ pürüzsüzdür.
:::

Lemma genel olarak daldırılmış altmanifoldlar için yanlıştır. @fig:lcor-leaf içindeki (b) bir örnek gösterir.

## Bir alt cebirin alt grubu

::: theorem thm:lcor-subgroup (Alt cebirler ve bağlantılı Lie alt grupları) {lean="none: the proof needs the Frobenius theorem on integral manifolds, which Mathlib does not have"}
$G$, Lie cebiri $\mathfrak{g}$ olan bir Lie grubu, $\mathfrak{h} \subseteq \mathfrak{g}$ bir alt cebir ve $H$, $G$'nin $\exp \mathfrak{h}$ ile üretilen alt grubu olsun.

1. $H$'nin, onu $G$'nin, Lie cebiri $\mathfrak{h}$ olan bağlantılı bir Lie alt grubu yapan bir topolojisi ve bir pürüzsüz yapısı vardır.
2. $G$'nin, Lie cebiri $\mathfrak{h}$ olan her bağlantılı Lie alt grubu, aynı topoloji ve pürüzsüz yapıyla $H$'dir.
3. $\mathfrak{h} = \{ X \in \mathfrak{g} : \exp tX \in H \text{, şu değerlerin her biri için: } t \in \mathbb{R} \}$.

Demek ki $\mathfrak{h} \mapsto H$, $\mathfrak{g}$'nin alt cebirlerinden $G$'nin bağlantılı Lie alt gruplarına birebir örten bir dönüşümdür.
:::

Plan, $\mathfrak{h}$'nin küçük bir yuvarı üzerinde $\exp$'i harita olarak kullanmak ve bu haritayı sol ötelemelerle taşımaktır. Geçiş dönüşümlerini Bölüm 2'deki $X * Y$ çarpımı verir. Bu, parantezlerin bir serisidir, dolayısıyla $\mathfrak{h}$'den çıkmaz.

::: proof
*Adım 1: küçük yuvarlar.* $\mathfrak{g}$ üzerinde bir norm seçin ve $B_r$, merkezi $0$ ve yarıçapı $r$ olan açık yuvar olsun. @thm:gexp-bch-integral ve ters fonksiyon teoremi gereğince öyle bir $r > 0$ vardır ki $\exp$, $B_r$'den $G$'nin açık bir alt kümesi üzerine bir difeomorfizmadır ve $X * Y$, $B_r \times B_r$ üzerinde tanımlıdır, pürüzsüzdür ve $\exp(X * Y) = \exp X \exp Y$ eşitliğini sağlar. $X, Y \in \mathfrak{h}$ için $X * Y$ elemanı, $X$ ve $Y$'nin parantezlerinin yakınsak @eq:gexp-dynkin serisinin toplamıdır. Her terim $\mathfrak{h}$ içindedir ve $\mathfrak{h}$ alt uzayı kapalıdır, dolayısıyla $X * Y \in \mathfrak{h}$'dir. $0 < s \le r$ için $V_s = \mathfrak{h} \cap B_s$ olsun.

*Adım 2: haritalar.* $a \in H$ ve $0 < s \le r$ için $X \mapsto a \exp X$ dönüşümü, $V_s$'den $H$'nin bir $a \exp V_s$ alt kümesi üzerine birebirdir. Bütün bu dönüşümlerin terslerini harita olarak alıyor ve @thm:smf-chart-lemma koşullarını kontrol ediyoruz. $X_0 \in V_s$ ve $Y_0 \in V_{s'}$ olmak üzere $a \exp X_0 = b \exp Y_0$ olsun. O zaman $b^{-1}a = \exp Y_0 \exp(-X_0)$'dır ve $X_0$'ın yakınındaki $X \in \mathfrak{h}$ için
$$ a \exp X = b \exp Y_0 \exp(-X_0) \exp X = b \exp\big( Y_0 * ((-X_0) * X) \big) . $$ {#eq:lcor-transition}
Burada $(-X_0) * X$, $X = X_0$'da $0$ olduğundan $0$'a yakındır. Demek ki $Y = Y_0 * ((-X_0) * X)$ tanımlıdır, $\mathfrak{h}$ içindedir, $X$'e pürüzsüz olarak bağlıdır ve $X_0$'da $Y_0$'dır. Demek ki $X_0$'ın yakınında $a \exp X$ noktaları $b \exp V_{s'}$ içindedir ve geçiş dönüşümü $X \mapsto Y$'dir. Bu, lemmanın 1, 2 ve 3 numaralı koşullarını verir.

5 numaralı koşul için $H$ içinde $x \ne y$ olsun. $G$ bir Hausdorff uzayı ve $\exp$ sürekli olduğundan, $x \exp V_s$ ile $y \exp V_s$ ayrık olacak biçimde bir $s$ vardır.

*Adım 3: sayılabilir çoklukta harita yeter.* $Q$, $V_r$'nin sayılabilir yoğun bir alt kümesi ve $E$, $\exp Q$'nun ürettiği alt grup olsun. $E$ sayılabilirdir. Her $h \in H$ ve her $\varepsilon > 0$ için $h = d \exp X$ olan $d \in E$ ve $X \in V_\varepsilon$ bulunduğunu gösteriyoruz. O zaman $d \in E$ olmak üzere $d \exp V_r$ kümeleri $H$'yi örter ve bu, 4 numaralı koşuldur. $h$ elemanı, $Z_i \in V_r$ olmak üzere $m$ tane $\exp Z_i$ elemanının çarpımıdır, çünkü her $j \ge 1$ tam sayısı için $\exp Z = (\exp(Z/j))^j$'dir. $m$ üzerinden tümevarım kullanıyoruz. $m = 0$ için $d = e$ ve $X = 0$ alın. $h = h' \exp Z$ olsun; burada $d' \in E$ ve istediğimiz kadar küçük bir $X'$ ile $h' = d' \exp X'$'dür. $q \in Q$ için
$$ h = d' \exp q \cdot \exp(-q) \exp X' \exp Z = d' \exp q \, \exp\big( (-q) * (X' * Z) \big) . $$
$X' \to 0$ ve $q \to Z$ için son argüman $(-Z) * Z = 0$'a gider. Demek ki $X'$ ve $q$'nun iyi bir seçimi için $V_\varepsilon$ içindedir ve $d' \exp q \in E$'dir.

Demek ki $H$, boyutu $\dim \mathfrak{h}$ olan bir manifolddur.

*Adım 4: $H$ bağlantılı bir Lie alt grubudur.* Haritalarda $H \to G$ içerme dönüşümü, $V_s$ üzerinde $X \mapsto a \exp X$'tir. Bu bir daldırmadır ve $e$'deki diferansiyeli $\mathfrak{h} \subseteq \mathfrak{g}$'dir. $Z \in \mathfrak{h}$ için @thm:gliea-ad gereğince $\operatorname{Ad}(\exp Z) = e^{\operatorname{ad} Z}$'dir ve bu, $\mathfrak{h}$'yi kendisine gönderir. Demek ki her $b \in H$ için $\operatorname{Ad}(b)\mathfrak{h} = \mathfrak{h}$'dir. Küçük $X, Y \in \mathfrak{h}$ için bu şunu verir:
$$ a \exp X \cdot b \exp Y = ab \exp\big( (\operatorname{Ad}(b^{-1})X) * Y \big) , \qquad (a \exp X)^{-1} = a^{-1} \exp(-\operatorname{Ad}(a)X) . $$
Demek ki çarpım ve ters alma $H$ üzerinde, her $(a, b)$ çiftinin ve her $a$'nın yakınında pürüzsüzdür. $Z \in \mathfrak{h}$ için $t \mapsto \exp tZ$ eğrisi $H$ içinde süreklidir: $t_0$'ın yakınında $\exp(t_0Z)\exp((t - t_0)Z)$'dir ve bu, bir haritada bir doğrudur. Dolayısıyla $t \mapsto \exp tZ_1 \cdots \exp tZ_m$, $H$ içinde $e$'den $\exp Z_1 \cdots \exp Z_m$'ye bir yoldur ve $H$ bağlantılıdır.

*Adım 5: 2. madde.* $H'$, cebiri $\mathfrak{h}$ olan bağlantılı bir Lie alt grubu olsun. $H' \to G$ içerme dönüşümü, diferansiyeli $\mathfrak{h} \subseteq \mathfrak{g}$ olan bir homomorfizmadır, dolayısıyla $H'$'nün üstel dönüşümü $\exp$'in $\mathfrak{h}$'ye kısıtlamasıdır (@thm:lgp-homomorphism). $H'$ bağlantılı olduğundan bunun görüntüsü $H'$'yü üretir (@lem:lgp-generated). Demek ki gruplar olarak $H' = H$'dir. $0$'ın yakınında $\exp$ dönüşümü her iki yapı için de $e$'de bir haritadır. Demek ki $H \to H'$ birim dönüşümü ve tersi $e$'nin yakınında pürüzsüzdür. Homomorfizma olduklarından her yerde pürüzsüzdürler.

*Adım 6: 3. madde.* $X \in \mathfrak{h}$ ise her $t$ için $\exp tX \in H$'dir. Tersine, her $t$ için $\exp tX \in H$ olsun. $\mathfrak{h} = 0$ ise $H = \{e\}$ ve $X = 0$'dır. $\mathfrak{h} \ne 0$ ise $H$, $\mathcal{D}^{\mathfrak{h}}$'nin bir integral manifoldudur. @lem:lcor-leaf gereğince $t \mapsto \exp tX$ eğrisi $H$'nin içine bir dönüşüm olarak pürüzsüzdür. Demek ki $0$'daki hızı olan $X$, $T_eH = \mathfrak{h}$ içindedir.

$\mathfrak{h} \mapsto H$ dönüşümü 1. madde gereğince tanımlıdır, 2. madde gereğince örtendir ve 3. madde gereğince birebirdir.
:::

İspatın $\mathcal{D}^{\mathfrak{h}}$'nin yapraklarına ihtiyacı yoktur, ama onları bulur. $xH$ yan kümeleri bağlantılı integral manifoldlarıdır ve $G$'yi doldurur. $S$ başka bir bağlantılı integral manifoldu olsun ve $q \in S \cap xH$ olsun. @lem:lcor-leaf ispatının 3. adımı gereğince, $q$'nun yakınında hem $S$ hem $xH$ aynı dilimin açık alt kümeleridir. Demek ki $S \cap xH$, her $x$ için $S$ içinde açıktır. Bu kümeler ayrıktır ve $S$ bağlantılıdır, dolayısıyla $S$ bir tek yan kümenin içindedir. Buradan $H$'nin $e$'den geçen yaprak olduğu çıkar.

::: example ex:lcor-subgroups (Üç alt grup)
1\. $\mathbb{R}^2/\mathbb{Z}^2$ simidinde boyutu $1$ olan alt cebirler $\mathbb{R}^2$ içindeki doğrulardır. $\mathbb{R}(1, a)$ doğrusu $\{(t, at)\}$ alt grubunu verir. Rasyonel $a$ için bu bir çemberdir. İrrasyonel $a$ için yoğundur ve kendi topolojisiyle $\mathbb{R}$'ye izomorftur.

2\. $SO(3)$'te $\mathfrak{so}(3)$'ün elemanları, vektörel çarpımla birlikte $\mathbb{R}^3$'ün vektörleridir (@prop:lgp-so3-cross). Bir düzlem alt cebir değildir: onu geren iki vektörün vektörel çarpımı ona normaldir. Demek ki $SO(3)$'ün, boyutu $2$ olan hiçbir Lie alt grubu yoktur. Bağlantılı Lie alt grupları $\{I\}$, tek bir eksen çevresindeki dönmeler ve $SO(3)$'tür.

3\. $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$ içinde $(X, X)$ çiftleri bir alt cebir oluşturur. Bunun grubu $SU(2) \times SU(2)$ içindeki $\{(q, q)\}$'dur.
:::

::: pitfall pit:lcor-closed (Alt grup kapalı olmayabilir)
Teorem her alt cebir için bir alt grup verir, ama bu alt grup yoğun olabilir. Bir Lie cebiri olarak $\mathfrak{h}$ üzerindeki hiçbir test, $H$'nin kapalı olup olmadığına karar veremez, çünkü $\mathbb{R}^2$ içindeki bütün doğrular izomorftur. $H$ kapalı değilse $H$'nin açık kümeleri, $O$, $G$ içinde açık olmak üzere $H \cap O$ kümeleri değildir.
:::

::: check chk:lcor-subgroups
1. $GL(n, \mathbb{R})$'nin hangi bağlantılı Lie alt grubu $\mathfrak{sl}(n, \mathbb{R})$ alt cebirine aittir?
2. $\mathfrak{h}_1 \subseteq \mathfrak{h}_2$, $\mathfrak{g}$'nin alt cebirleri olsun. $H_1$ ve $H_2$ gruplarını karşılaştırın.
3. @thm:lcor-subgroup ispatı, $\mathfrak{h}$'nin parantez altında kapalı olduğunu nerede kullanır?
:::
