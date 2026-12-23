---
title: "Yörüngeler"
source: content/G12-lie-groups/03-closed-subgroups/05-gsub-orbits.md
source_hash: "5f4b3203"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G4, geçişli bir etkisi olan bir manifoldun grubun bir bölüm uzayı olduğunun ispatını taslak olarak vermişti (@thm:lgp-homogeneous). @thm:gsub-quotient ile her pürüzsüz etkinin her [[orbit|yörüngesini]] ele alabilir ve o ispatı tamamlayabiliriz.

::: proposition prop:gsub-orbit (Yörüngeler bölüm uzaylarıdır) {lean="none: the proof needs the smooth structure on the quotient G/H, which Mathlib does not have"}
Bir $G$ Lie grubu bir $M$ manifoldu üzerinde pürüzsüz olarak etki etsin. $x \in M$'nin yörüngesi $Gx$ ve sabitleyeni $G_x$ olsun ve şunu alalım:
$$ j \colon G/G_x \to M , \qquad j(gG_x) = gx . $$ {#eq:gsub-orbit-map}

1. $j$, görüntüsü $Gx$ olan birebir bir daldırmadır. $j(g \cdot p) = g \cdot j(p)$ eşitliğini sağlar. $G/G_x$'in boyutu, $\{ V_X(x) : X \in \mathfrak{g} \}$ vektör uzayının boyutudur.
2. $G$'nin topolojisinin sayılabilir bir tabanı olsun. $Gx$ yerel kapalı ise, yani $M$'nin bir açık kümesinin kapalı bir alt kümesi ise $j$ bir gömmedir. Demek ki $Gx$ gömülü bir altmanifolddur.
3. $G$'nin topolojisinin sayılabilir bir tabanı olsun. $G$ geçişli olarak etki ediyorsa $j$ bir $G/G_x \to M$ difeomorfizmasıdır.
:::

::: proof
1\. $G_x$ kapalıdır, dolayısıyla $G/G_x$ bir manifolddur. $j$ dönüşümü iyi tanımlı ve birebirdir, $j \circ \pi$ de pürüzsüz $\theta(g) = gx$ dönüşümüdür. Demek ki $j$ pürüzsüzdür. $p = eG_x$ noktasında $dj_p(v) = 0$ olsun ve $v = d\pi_e(X)$ olsun. O zaman $0 = d\theta_e(X) = V_X(x)$ olur, dolayısıyla @cor:gsub-centralizer gereğince $X$, $G_x$'in Lie cebirindedir. @thm:gsub-quotient gereğince $v = 0$'dır. Demek ki $dj$, $eG_x$'te birebirdir ve görüntüsü bütün $V_X(x)$'lerin kümesidir. $j(g \cdot p) = g \cdot j(p)$ eşitliği $j$'nin tanımından açıktır. $g$ her iki tarafta da difeomorfizmayla etki ettiğinden $dj$ her yerde birebirdir.

2\. $Gx$'in alt uzay topolojisi için $\theta \colon G \to Gx$'in açık bir dönüşüm olduğunu gösteriyoruz. O zaman $j$ görüntüsü üzerine açıktır, dolayısıyla bir gömmedir. Bir manifoldun yerel kapalı bir alt kümesi yerel kompakt bir Hausdorff uzayıdır, dolayısıyla $Gx$ bir [[baire-space|Baire uzayıdır]] (@thm:cplt-baire-lch). $U$, $e$'nin bir komşuluğu olsun. $e$'nin, $A^{-1}A \subseteq U$ olan kompakt bir $A$ komşuluğu seçin. $G$'nin sayılabilir bir tabanı olduğundan sayılabilir çoklukta $g_iA$ kümesi $G$'yi örter. Demek ki $Gx$, $Gx$ içinde kapalı olan $g_iAx$ kompakt kümelerinin birleşimidir. Baire özelliği gereğince bunlardan birinin $Gx$ içinde bir iç noktası vardır, dolayısıyla $Ax$'in de bir iç noktası vardır; bu, $a \in A$ olmak üzere $ax$ olsun. O zaman $x$, $a^{-1}Ax \subseteq Ux$'in bir iç noktasıdır. Her $U$ için $Ux$'in $Gx$ içinde $x$'in bir komşuluğu olduğunu göstermiş olduk. $U' \subseteq G$ açık ve $g \in U'$ ise $g^{-1}U'x$, $x$'in bir komşuluğudur, dolayısıyla $U'x$, $gx$'in bir komşuluğudur. Buradan $U'x$'in $Gx$ içinde açık olduğu çıkar.

3\. Şimdi $Gx = M$, $M$ içinde kapalıdır. 2. madde gereğince $M$, $M$'nin, boyutu $G/G_x$'in boyutu olan gömülü bir altmanifoldudur. Bir dilim haritasında bu boyutun $\dim M$ olduğunu görürüz. Demek ki $j$, aynı boyutlu manifoldlar arasında birebir örten bir daldırmadır, dolayısıyla bir difeomorfizmadır.
:::

Yerel kapalı olmayan bir yörünge de daldırılmış bir altmanifolddur. $\mathbb{R}$ grubu $T^2$ üzerinde $t \cdot (u, v) = (u + t, v + \sqrt 2 \, t)$ ile etki eder ve bütün yörüngeleri yoğundur. $G$ kompakt ise her yörünge kompakttır, dolayısıyla her yörünge gömülüdür. $G$'nin topolojisinin sayılabilir bir tabanı yoksa 3. madde geçersiz olabilir. Ayrık $\mathbb{R}$ grubu, $\mathbb{R}$ üzerinde ötelemelerle geçişli olarak etki eder.

::: example ex:gsub-sl2-orbits ($SL(2, \mathbb{R})$'nin adjoint yörüngeleri)
$\mathfrak{sl}(2, \mathbb{R})$'nin bir elemanını $X = \begin{pmatrix} x & y + z \\ y - z & -x \end{pmatrix}$ olarak yazın. O zaman $-\det X = x^2 + y^2 - z^2$'dir ve $gXg^{-1}$'in determinantı da aynıdır. Demek ki her yörünge bir $x^2 + y^2 - z^2 = c$ seviye kümesinin içindedir. $X \ne 0$ için $\mathfrak{sl}(2, \mathbb{R})$'nin $X$ ile değişmeli olan matrisleri $X$'in katlarıdır, dolayısıyla $\{0\}$ dışındaki her yörüngenin boyutu $3 - 1 = 2$'dir. @thm:sie-regular-level-set gereğince, $0$ çıkarıldığında bir seviye kümesi bir yüzeydir. $X$'in yörünge dönüşümü, boyutu $2$ olan bir manifoldun onun içine birebir bir daldırmasıdır, dolayısıyla yörünge bu yüzeyin açık bir alt kümesidir. Grup bağlantılıdır, dolayısıyla her yörünge bağlantılıdır. Farklı yörüngeler ayrıktır, dolayısıyla yörüngeler tam olarak, $0$ çıkarılmış seviye kümelerinin bileşenleri ve $\{0\}$'dır. $c > 0$ için yörünge tek yapraklı bir hiperboloittir. $c < 0$ için iki yaprağın her biri bir yörüngedir. $c = 0$ için koni, $\{0\}$ ile iki yarım koniye ayrılır (@fig:gsub-orbits). Bir yarım koni yerel kapalıdır ama kapalı değildir.
:::

::: figure fig:gsub-orbits {fig=g12-gsub-orbits width=1.0}
$SL(2, \mathbb{R})$'nin adjoint yörüngeleri, @ex:gsub-sl2-orbits örneğindeki $(x, y, z)$ koordinatlarında. (a) $c = 0$ konisi, $0$ noktası ile iki yarım koniden oluşur. (b) $c > 0$ olan tek yapraklı bir hiperboloit bir tek yörüngedir. (c) $c < 0$ iken iki yaprak iki yörüngedir.
:::

## Çatılar, alt uzaylar ve bayraklar

$F$, $\mathbb{R}$ ya da $\mathbb{C}$ olsun ve $K(n)$, $O(n)$ ya da $U(n)$ olsun.

**Çatılar.** $0 \le k \le n$ için $V_k(F^n)$ **Stiefel manifoldu** (Stiefel manifold), $F^n$ içindeki ortonormal vektörlerin $k$-lilerinin kümesidir. Onu $A^*A = I$ olan $n \times k$ boyutlu $A$ matrislerinin bir kümesi olarak görüyoruz. $K(n)$ grubu onun üzerinde $gA$ ile etki eder ve etki geçişlidir, çünkü bir $k$-liyi bir ortonormal tabana tamamlayabiliriz. $(e_1, \dots, e_k)$'nin sabitleyeni, $B \in K(n - k)$ olmak üzere $\operatorname{diag}(I, B)$ matrislerinden oluşur. @prop:gsub-orbit gereğince Stiefel manifoldu matrislerin uzayına gömülüdür ve
$$ V_k(\mathbb{R}^n) \cong O(n)/O(n - k) , \qquad V_k(\mathbb{C}^n) \cong U(n)/U(n - k) . $$ {#eq:gsub-stiefel}
Boyutlar $k(2n - k - 1)/2$ ve $k(2n - k)$'dir. $k = 1$ için bu bir küredir. $k < n$ için $SO(n)$ ve $SU(n)$ grupları da geçişlidir, çünkü tabanın son vektörünün işaretini ya da fazını değiştirebiliriz. Demek ki $n \ge 2$ için $S^{n-1} \cong SO(n)/SO(n - 1)$ ve $n \ge 2$ için $S^{2n-1} \cong SU(n)/SU(n - 1)$'dir. Aynı biçimde $n \ge 1$ için $S^{4n-1} \cong Sp(n)/Sp(n - 1)$'dir.

**Alt uzaylar.** $\mathrm{Gr}(k, n)$ [[grassmannian|Grassmann manifoldu]], $F^n$ içindeki $k$-düzlemlerin kümesidir. $e_1, \dots, e_k$'nin düzleminin $K(n)$ içindeki sabitleyeni $K(k) \times K(n - k)$'dir. G4'ün gösterdiği gibi $\mathbb{R}$ üzerinde boyut $k(n - k)$'dir, $\mathbb{C}$ üzerinde ise $2k(n - k)$'dir. Demek ki gerçek $\mathrm{Gr}(2, 4)$'ün boyutu $4$'tür.

**Bayraklar.** $F^n$ içinde bir [[flag|tam bayrak]], $\dim E_i = i$ olmak üzere alt uzayların bir $E_1 \subset E_2 \subset \dots \subset E_{n-1}$ zinciridir. Bütün tam bayrakların kümesine **bayrak manifoldu** (flag manifold) denir. Her bayrağın, $E_i$'nin $v_1, \dots, v_i$ ile gerildiği bir $v_1, \dots, v_n$ ortonormal tabanı vardır ve $v_i$, mutlak değeri $1$ olan bir çarpan farkıyla biriciktir. Demek ki $K(n)$ geçişli olarak etki eder ve bayrak manifoldunun pürüzsüz yapısı, $K(n)$'nin bir sabitleyene göre bölüm uzayının yapısıdır. Karmaşık Grassmann manifoldunun yapısı da aynı biçimde elde edilir. $U(n)$ içinde standart bayrağın sabitleyeni, köşegen matrislerin $T^n$ grubudur. $O(n)$ içinde ise sonlu $\{\pm 1\}^n$ grubudur. Boyutlar $n^2 - n = n(n - 1)$ ve $n(n - 1)/2$'dir.

::: example ex:gsub-flags (İki kez boyut 6)
$\mathbb{C}^3$ içindeki bayraklar, boyutu $9 - 3 = 6$ olan bir manifold oluşturur. $\mathbb{R}^4$ içindeki bayraklar, boyutu $6 - 0 = 6$ olan bir manifold oluşturur. $\mathbb{R}^3$ içinde boyut $3$'tür. Projektif düzlemde böyle bir bayrak, bir $\ell$ doğrusu üzerindeki bir $p$ noktasıdır (@fig:gsub-flag). İki sayı $p$'yi belirler, bir sayı daha $\ell$'nin yönünü belirler.
:::

::: figure fig:gsub-flag {fig=g12-gsub-flag width=0.95}
$\mathbb{R}^3$ içinde bir tam bayrak. (a) Bir $E_2$ düzlemi içinde bir $E_1$ doğrusu. (b) $z = 1$ düzlemiyle kesit, projektif düzlemin bir $\ell$ doğrusu üzerinde bir $p$ noktası verir.
:::

::: proposition prop:gsub-flag (İki grup, tek bir bayrak manifoldu) {lean="none: the proof needs the smooth structure on the quotient G/H, which Mathlib does not have"}
$B$, $GL(n, \mathbb{C})$ içindeki tersinir üst üçgen matrislerin grubu olsun. $U(n)/T^n \to GL(n, \mathbb{C})/B$, $gT^n \mapsto gB$ dönüşümü bir difeomorfizmadır.
:::

::: proof
Standart bayrağın $GL(n, \mathbb{C})$ içindeki sabitleyeni $B$'dir. Bu kapalıdır, dolayısıyla $GL(n, \mathbb{C})/B$ bir manifolddur ve $U(n)$ onun üzerinde pürüzsüz olarak etki eder. Bu etki geçişlidir, çünkü $U(n)$ bayraklar üzerinde geçişlidir. $eB$ noktasının sabitleyeni $U(n) \cap B$'dir. Üniter bir üst üçgen matrisin tersi üst üçgendir; bu ters, matrisin eşlenik devriğidir, dolayısıyla alt üçgendir. Demek ki matris köşegendir ve $U(n) \cap B = T^n$'dir. İddiayı @prop:gsub-orbit önermesinin 3. maddesi verir.
:::

Bölüm 9 ve 11, bayrak manifoldunun bu iki yüzüne geri döner. $n_1 + \dots + n_r = n$ olmak üzere boyutları $n_1$, $n_1 + n_2, \dots$ olan alt uzayların bir zinciri için aynı argüman $U(n)/(U(n_1) \times \dots \times U(n_r))$ verir. $r = 2$ için bu, Grassmann manifoldudur.

::: check chk:gsub-orbits
1. $GL(2, \mathbb{R})$ içinde $e_1$'in ve $\mathbb{R}e_1$ doğrusunun sabitleyenlerini ve bu iki yörüngenin boyutlarını bulun.
2. $V_n(\mathbb{R}^n)$ nedir? Kaç bileşeni vardır?
3. $U(4)/(U(2) \times U(1) \times U(1))$'in boyutunu hesaplayın.
:::
