---
title: "Kök verisi"
source: content/G12-lie-groups/10-compact-classification/05-ccls-root-datum.md
source_hash: "8820fc17"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 10.1'de $SO(4)$ ile $SO(3) \times SU(2)$'nin eş kökleri aynı vektörlerdi, ama kafesteki konumları farklıydı. Şimdi kafesleri, kökleri ve eş kökleri tek bir nesnede toplarız. Bu nesne yalnızca tam sayılarla ve sonlu kümelerle tanımlanır.

::: definition def:ccls-root-datum (Kök verisi)
$X$ ve $X^\vee$ sonlu ranklı serbest Abel grupları olsun. $\langle\ , \ \rangle \colon X \times X^\vee \to \mathbb{Z}$, her birini ötekinin duali yapan çift doğrusal bir dönüşüm olsun. $\Phi \subseteq X$ ve $\Phi^\vee \subseteq X^\vee$, birebir örten bir $\alpha \mapsto \alpha^\vee$ dönüşümüyle sonlu kümeler olsun. O zaman her $\alpha \in \Phi$ için şunlar geçerliyse $(X, \Phi, X^\vee, \Phi^\vee)$ bir kök verisidir:

1. $\langle\alpha, \alpha^\vee\rangle = 2$'dir;
2. $x \mapsto x - \langle x, \alpha^\vee\rangle\alpha$, $\Phi$'yi $\Phi$'ye ve $y \mapsto y - \langle\alpha, y\rangle\alpha^\vee$, $\Phi^\vee$'yi $\Phi^\vee$'ye götürür;
3. $\alpha$'nın $\Phi$'deki rasyonel katları yalnızca $\pm\alpha$'dır.

$T$, bir $G$ kompakt bağlantılı Lie grubunun maksimal simidi olsun. $G$ için, $T$'ye göre **kompakt grubun kök verisi** (root datum of a compact group), $\Phi^\vee$ eş köklerin kümesi olmak üzere $(X^*(T), \Phi, X_*(T), \Phi^\vee)$'dir.
:::

::: lean def:ccls-root-datum
:::

$(X, \Phi, X^\vee, \Phi^\vee)$'den $(X_1, \Phi_1, X_1^\vee, \Phi_1^\vee)$'ye bir izomorfizma, şu özelliği taşıyan bir $f \colon X^\vee \to X_1^\vee$ grup izomorfizmasıdır. $f_* \colon X \to X_1$, $\langle f_*\lambda, f(y)\rangle = \langle\lambda, y\rangle$ olan dönüşüm olsun. O zaman $f_*\Phi = \Phi_1$'dir ve her $\alpha \in \Phi$ için $f(\alpha^\vee) = (f_*\alpha)^\vee$'dir.

::: proposition prop:ccls-datum-of-group (Bir grubun verisi) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
$G$ ve $G_1$, maksimal simitleri $T$ ve $T_1$ olan kompakt bağlantılı Lie grupları olsun.

1. $(X^*(T), \Phi, X_*(T), \Phi^\vee)$ bir kök verisidir.
2. $\phi \colon G \to G_1$, $\phi(T) = T_1$ olan bir izomorfizma olsun. O zaman $i\mathfrak{t}$ üzerindeki türevi, kök verilerinin bir izomorfizmasını verir. Özel olarak veri, izomorfizma farkıyla, $T$'ye bağlı değildir.
:::

::: proof
*Madde 1.* İki kafes @eq:mtor-lattices gereğince birbirinin dualidir. Eş kökler eş karakterlerdir, $\alpha(\alpha^\vee) = 2$'dir ve 2. koşuldaki yansımalar $s_\alpha \in W$'nin $i\mathfrak{t}^*$ ve $i\mathfrak{t}$ üzerindeki etkileridir (@thm:mtor-su2-root). $W$'nin bir elemanı kökleri, dolayısıyla eş kökleri de permüte eder. 3. koşul @prop:mtor-roots-a9 önermesidir ve $\alpha \ne \beta$ için $\alpha^\vee \ne \beta^\vee$ verir.

*Madde 2.* $d\phi$ dönüşümü $H \mapsto \exp(2\pi iH)$'nin çekirdeğini $T_1$ için olan çekirdeğe, kök uzaylarını kök uzaylarına götürür. $\alpha^\vee$ eş kökü, $[\mathfrak{g}_\alpha, \mathfrak{g}_{-\alpha}]$'nın $\alpha(\alpha^\vee) = 2$ olan elemanıdır. Demek ki $d\phi$ eş kökleri de korur. $G$'nin iki maksimal simidi eşleniktir (@thm:mtor-conjugacy) ve bir eşleme bir izomorfizmadır.
:::

Soyut kök verileri hakkında tek bir olguya ihtiyacımız vardır.

::: lemma lem:ccls-datum-space (Bir kök verisindeki kökler) {lean="none: the proof is long and is left to a later pass"}
$(X, \Phi, X^\vee, \Phi^\vee)$, $\Phi \ne \emptyset$ olan bir kök verisi olsun. O zaman $\Phi$, kendi gerçek germesi olan $E$'de bir kök sistemidir ve $\langle\beta, \alpha^\vee\rangle$'ler onun tam sayılarıdır. $V = X^\vee \otimes \mathbb{R}$ uzayı, $V_0 = \{v : \langle\alpha, v\rangle = 0 \text{ şunların her biri için: } \alpha \in \Phi\}$ ile $\Phi^\vee$'nin germesi olan $V_1$'in direkt toplamıdır.
:::

::: proof
$s_\alpha$ yansımaları $E$'yi kendisine götürür ve $E$'yi geren sonlu $\Phi$ kümesini permüte eder. Demek ki sonlu bir grup üretirler. Bir iç çarpımın bu grup üzerinden ortalaması, $E$ üzerinde bütün $s_\alpha$'ların koruduğu bir iç çarpımdır. $s_\alpha\alpha = -\alpha$ olduğundan ve $s_\alpha$ bir hiperdüzlem üzerinde birim dönüşüm olduğundan $s_\alpha$ ortogonal yansımadır. Demek ki $\langle\beta, \alpha^\vee\rangle = 2(\beta, \alpha)/(\alpha, \alpha)$'dır ve $\Phi$ bir kök sistemidir (@def:rsys-root-system).

Bir $\{\alpha_1, \dots, \alpha_\ell\}$ tabanı için $(\langle\alpha_i, \alpha_j^\vee\rangle)$ matrisinin determinantı $\ne 0$'dır (@prop:dynk-det). Demek ki $\dim V_1 \ge \dim E$'dir. $E$ üzerinde $\langle\,\cdot\,, \alpha^\vee\rangle$ fonksiyonu $\alpha$'yı belirler, dolayısıyla $\Phi^\vee$ de 3. koşulu sağlar. Bu nedenle $\Phi$ ile $\Phi^\vee$'nin yerlerini değiştirebilir ve $\dim V_1 = \dim E$ elde ederiz. Demek ki $\alpha_1^\vee, \dots, \alpha_\ell^\vee$, $V_1$'in bir tabanıdır. $V_0 \cap V_1$'in bir elemanı aynı determinanttan dolayı $0$'dır. $\dim V_0 = \dim V - \dim E$'dir.
:::

::: pitfall pit:ccls-coroots-needed (Kökler eş kökleri belirlemez)
Yarı basit bir grup için $X$ kafesi köklerle birlikte veriyi belirler. Genel durumda belirlemez. $U(2)$'nin kökü $\alpha = (1, -1) \in \mathbb{Z}^2$'dir ve $SO(3) \times U(1)$'in kökü $(1, 0) \in \mathbb{Z}^2$'dir. İki durumda da $\alpha$, $X$'in bir tabanının parçasıdır, dolayısıyla kafeslerin bir izomorfizması bir $(X, \Phi)$ çiftini ötekine götürür. Ama $U(2)$'nin eş kökü, $X^\vee$'nin bir tabanının parçası olan $(1, -1)$'dir. $SO(3) \times U(1)$'in eş kökü ise böyle olmayan $(2, 0)$'dır.
:::

## Klasik gruplar ve dualite

Klasik gruplar için, $SU(n)$ dışında, kafesler $\mathbb{Z}^n$'dir. Tablo, $j < k$ ile, @prop:mtor-classical ve @ex:ccls-classical-pi1 sonuçlarından çıkar.

| Grup | $X$ | Kökler | $X^\vee$ | Eş kökler |
|---|---|---|---|---|
| $U(n)$ | $\mathbb{Z}^n$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ | $\mathbb{Z}^n$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ |
| $SU(n)$ | $\mathbb{Z}^n/\mathbb{Z}(1, \dots, 1)$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ | $\{m \in \mathbb{Z}^n : \sum m_j = 0\}$ | $\pm(\mathbf{e}_j - \mathbf{e}_k)$ |
| $SO(2n + 1)$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm\mathbf{e}_j$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm2\mathbf{e}_j$ |
| $Sp(n)$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm2\mathbf{e}_j$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$, $\pm\mathbf{e}_j$ |
| $SO(2n)$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$ | $\mathbb{Z}^n$ | $\pm\mathbf{e}_j \pm \mathbf{e}_k$ |

$SO(2n + 1)$ ile $Sp(n)$'nin satırları, iki yarının yer değiştirmesiyle birbirinden ayrılır. Bir kök verisinin tanımı bu yer değiştirmeye genel olarak izin verir.

::: definition def:ccls-dual-datum (Dual kök verisi)
Kök verisi $(X, \Phi, X^\vee, \Phi^\vee)$ olan bir **kompakt grubun dual verisi** (dual datum of a compact group) $(X^\vee, \Phi^\vee, X, \Phi)$'dir.
:::

::: lean def:ccls-dual-datum
:::

Demek ki $Sp(n)$'nin verisi $SO(2n + 1)$'in verisinin dualidir. $U(n)$ ve $SO(2n)$'nin verileri kendi duallerine eşittir. @fig:ccls-dual $n = 2$ durumunu gösterir.

::: figure fig:ccls-dual {fig=g12-ccls-dual width=1.0}
$\mathbb{Z}^2$'nin bütün kafes noktalarıyla, düzlemde kök verileri. Solda: $SO(5)$'in kökleri ve eş kökleri. Sağda: $Sp(2)$'nin kökleri ve eş kökleri. Bir grubun kökleri ötekinin eş kökleridir.
:::

::: proposition prop:ccls-dual-invariants (Dualite merkez ile temel grubun yerlerini değiştirir) {lean="none: the proof needs the center and the fundamental group from the roots, which this library has not stated yet"}
$G$ ve $G^\vee$, kök verileri birbirinin duali olan kompakt bağlantılı Lie grupları olsun. O zaman $Z(G^\vee) \cong \operatorname{Hom}(\pi_1(G), U(1))$ ve $Z(G) \cong \operatorname{Hom}(\pi_1(G^\vee), U(1))$'dir. Demek ki $G$ ancak ve ancak $G^\vee$'nin merkezi aşikâr ise basit bağlantılıdır.
:::

::: proof
@thm:ccls-center gereğince $Z(G^\vee) \cong \operatorname{Hom}(X^\vee/\mathbb{Z}\Phi^\vee, U(1))$'dir ve @thm:ccls-fundamental-group gereğince $X^\vee/\mathbb{Z}\Phi^\vee \cong \pi_1(G)$'dir. İkinci iddia, $G^\vee$ için birinci iddiadır. Sonlu üreteçli değişmeli bir $A \ne 0$ grubunun $U(1)$'e aşikâr olmayan bir homomorfizması vardır, çünkü bu grup devirli grupların bir toplamıdır.
:::

Örneğin $Sp(n)$ basit bağlantılıdır ve dual eşi olan $SO(2n + 1)$'in merkezi aşikârdır. $Sp(2) \cong \mathrm{Spin}(5)$ grubunun ve eşi $SO(5)$'in Lie cebiri aynıdır. $n \ge 3$ için eşlerin Lie cebirleri farklıdır.

::: check chk:ccls-root-datum
1. $SU(2)$'nin ve $SO(3)$'ün kök verisini $X = X^\vee = \mathbb{Z}$ ile yazın. Birbirlerinin duali midirler?
2. Boyutu $r$ olan bir simidin kök verisi nedir?
3. @def:ccls-root-datum tanımının hangi koşulu $\{\pm1, \pm2\} \subset \mathbb{Z}$ kök kümesini dışarıda bırakır?
4. Hangi kompakt grubun kök verisi $SO(3) \times SO(3)$'ünkine dualdir?
:::
