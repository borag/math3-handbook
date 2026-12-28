---
title: "Evrensel örtü ve sınıflandırma"
source: content/G5-algebraic-topology/04-covering-spaces/05-covr-classification.md
source_hash: "bbf49923"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, $\pi_1(X, x_0)$'ın her alt grubunun bir örtü uzayına ait olduğunu gösterir. Ana adım $1$ alt grubudur: $X$ üzerindeki yerel bir koşul altında yol sınıflarından kurulan, basit bağlantılı bir örtü uzayı.

## Yerel bir koşul

::: definition def:covr-slsc (Yarı yerel basit bağlantılı uzay)
Her $x \in X$ noktasının, $U$ içinde $x$'teki her ilmek $X$'te sıfıra homotop olacak biçimde bir $U$ komşuluğu varsa, $X$ uzayına **yarı yerel basit bağlantılı** (semilocally simply connected) denir. Başka bir deyişle, içerme dönüşümünün indüklediği $\pi_1(U, x) \to \pi_1(X, x)$ dönüşümü aşikârdır.
:::

::: lean def:covr-slsc
:::

İlmeklerin $U$ içinde sıfıra homotop olması gerekmez. Basit bağlantılı bir uzay, bir manifold ve bir çizge yarı yerel basit bağlantılıdır.

::: lemma lem:covr-slsc-necessary (Basit bağlantılı bir örtü bu koşulu gerektirir) {lean="none: this library has not stated it yet"}
$X$ bağlantılı olsun. $X$'in basit bağlantılı bir örtü uzayı varsa $X$ yarı yerel basit bağlantılıdır.
:::

::: proof
$p \colon \tilde{X} \to X$, $\tilde{X}$ basit bağlantılı olmak üzere bir örtü dönüşümü ve $x \in X$ olsun. $U$, $x$'in düzgün örtülen bir komşuluğu ve $V$, $U$'nun üzerinde bir yaprak olsun. @lem:covr-sheets-constant gereğince $x$'in üzerindeki lif boş değildir, bu yüzden $V$, $x$'in üzerinde bir $\tilde{x}$ noktası içerir. $f$, $U$ içinde $x$'te bir ilmek olsun. O zaman $(p|_V)^{-1} \circ f$, $\tilde{X}$ içinde $\tilde{x}$'te bir ilmektir. $\tilde{X}$ basit bağlantılı olduğundan bu ilmek, sabit ilmeğe $\partial I$'ya göre giden bir $F$ homotopisiyle sıfıra homotoptur. O zaman $p \circ F$, $f$'den $x$'teki sabit ilmeğe $\partial I$'ya göre bir homotopidir.
:::

::: proposition prop:covr-hawaiian (Hawaii küpesi) {lean="none: Mathlib has no Hawaiian earring"}
$n \ge 1$ için $C_n \subseteq \mathbb{R}^2$, yarıçapı $1/n$ ve merkezi $(1/n, 0)$ olan çember olsun ve $W = \bigcup_{n \ge 1} C_n$, $\mathbb{R}^2$'nin alt uzayı olarak aldığı topolojiyle verilsin. O zaman $W$ yol bağlantılı ve yerel yol bağlantılıdır, ama yarı yerel basit bağlantılı değildir. Dolayısıyla $W$'nin basit bağlantılı bir örtü uzayı yoktur.
:::

::: proof
Her $C_n$ çemberi $0$'dan geçer, bu yüzden $W$ yol bağlantılıdır. $C_n$'nin $0$'dan farklı bir noktasının $W$ içindeki bir komşuluğu, $C_n$'nin küçük bir yayıdır. $0$'ın çevresindeki küçük bir açık disk $W$ ile, $0$'dan geçen yayların ve $0$'dan geçen bütün çemberlerin bir birleşiminde kesişir ve bu birleşim yol bağlantılıdır. Demek ki $W$ yerel yol bağlantılıdır.

$n$'yi sabitleyin ve $r_n \colon W \to C_n$, $C_n$ üzerinde birim dönüşüm, $m \ne n$ olan $C_m$ çemberlerinin $E_n$ birleşimi üzerinde ise $0$ sabit dönüşümü olsun. $E_n$ kümesi $\mathbb{R}^2$ içinde kapalıdır, çünkü $C_m$ çemberleri $E_n$'nin içindeki $0$ noktasına büzülür. $C_n$ ve $E_n$ kümeleri kapalıdır, $W$'yi örterler ve yalnızca $0$'da kesişirler, bu yüzden @thm:tmap-pasting gereğince $r_n$ süreklidir. Böylece $r_n$, $W$'nin $C_n$ üzerine bir retraksiyonudur. $f_n$, $0$'da, $C_n$'nin çevresinde bir kez dolanan ilmek olsun. $f_n$, $W$'de sıfıra homotop olsaydı $r_n \circ f_n = f_n$ de $C_n$'de sıfıra homotop olurdu. Bu yanlıştır, çünkü $C_n$ bir çemberdir ve $f_n$'nin derecesi $\pm 1$'dir (@thm:fgrp-circle).

$0$'ın her $U$ komşuluğu, bir $\varepsilon > 0$ için $0$'ın çevresinde $\varepsilon$ yarıçaplı bir disk içerir. $C_n$ çemberi, $0$'ın çevresindeki $2/n$ yarıçaplı diskin içindedir, bu yüzden $U$, $n > 2 / \varepsilon$ için $C_n$'yi içerir. O zaman $f_n$, $U$ içinde $0$'da, $W$'de sıfıra homotop olmayan bir ilmektir. Demek ki $W$, $0$'da yarı yerel basit bağlantılı değildir ve @lem:covr-slsc-necessary, basit bağlantılı bir örtü uzayı olmadığını gösterir.
:::

## Evrensel örtü

::: theorem thm:covr-universal (Evrensel örtü) {lean="none: Mathlib has no universal cover"}
$X$ yol bağlantılı, yerel yol bağlantılı ve yarı yerel basit bağlantılı olsun ve $x_0 \in X$ olsun. O zaman $X$'in basit bağlantılı bir $p \colon \tilde{X} \to X$ örtü uzayı vardır. $X$'in basit bağlantılı bir örtü uzayı izomorfizma farkıyla tektir ve $X$'in yol bağlantılı her örtü uzayını örter.
:::

::: proof
*Küme.* $\tilde{X}$, $X$'te $x_0$'da başlayan $\gamma$ yollarının $\partial I$'ya göre $[\gamma]$ sınıflarının kümesi olsun ve $p[\gamma] = \gamma(1)$ olsun. $\partial I$'ya göre bir homotopi yolun bitiş noktasını hareket ettirmez, bu yüzden $p$ iyi tanımlıdır. $X$ yol bağlantılı olduğundan $p$ örtendir.

*$X$'in bir tabanı.* $\mathcal{U}$, $U$ içindeki her ilmek $X$'te sıfıra homotop olacak biçimdeki yol bağlantılı $U \subseteq X$ açık kümelerinin kümesi olsun. $\mathcal{U}$'daki bir kümenin yol bağlantılı açık bir alt kümesi $\mathcal{U}$'dadır. $A$ açık ve $x \in A$ olsun. $U$, $x$'in @def:covr-slsc içindeki gibi bir komşuluğu olsun. $X$ yerel yol bağlantılı olduğundan $x \in V \subseteq U \cap A$ olan yol bağlantılı bir $V$ açık kümesi vardır. $V$ içinde $x$'teki her ilmek $X$'te sıfıra homotoptur; $V$ içindeki bir yolla @thm:fgrp-basepoint gereğince, $V$'nin başka her noktasında $V$ içindeki her ilmek de öyledir. Demek ki $V \in \mathcal{U}$ olur ve $\mathcal{U}$, $X$'in topolojisinin bir tabanıdır.

*$\tilde{X}$'in bir tabanı.* $U \in \mathcal{U}$ ve $x_0$'dan başlayan, $\gamma(1) \in U$ olan bir $\gamma$ yolu için şunu tanımlayın:
$$ U_{[\gamma]} = \{ [\gamma \cdot \eta] : \eta \text{, } U \text{ içinde şu koşulu sağlayan bir yoldur: } \eta(0) = \gamma(1) \} . $$ {#eq:covr-basic-set}
Bundan üç olgu çıkar.

1. $p$ dönüşümü $U_{[\gamma]}$'dan $U$ üzerine birebir örten bir dönüşümdür. $U$ yol bağlantılı olduğundan örtendir. $\eta$ ve $\eta'$, $U$ içinde $\gamma(1)$'den başlayan ve aynı noktada biten yollar olsun. $\eta \cdot \bar{\eta}'$ ilmeği $U$ içindedir, bu yüzden $X$'te sıfıra homotoptur ve $\partial I$'ya göre $\eta \simeq \eta'$ olur. Böylece $[\gamma \cdot \eta] = [\gamma \cdot \eta']$ olur.
2. $[\gamma'] \in U_{[\gamma]}$ ise $U_{[\gamma']} = U_{[\gamma]}$ olur. Gerçekten de $\eta$, $U$ içinde olmak üzere $\gamma' \simeq \gamma \cdot \eta$ olsun. O zaman $U$ içindeki $\mu$ ve $\nu$ yolları için $[\gamma' \cdot \mu] = [\gamma \cdot (\eta \cdot \mu)]$ ve $[\gamma \cdot \nu] = [\gamma' \cdot (\bar{\eta} \cdot \nu)]$ olur.
3. $[\gamma''] \in U_{[\gamma]} \cap V_{[\gamma']}$ olsun. $\gamma''(1) \in O \subseteq U \cap V$ olan bir $O \in \mathcal{U}$ alın. Olgu 2 gereğince $O_{[\gamma'']} \subseteq U_{[\gamma'']} = U_{[\gamma]}$ ve aynı biçimde $O_{[\gamma'']} \subseteq V_{[\gamma']}$ olur.

Olgu 3 gereğince $U_{[\gamma]}$ kümeleri $\tilde{X}$ üzerinde bir topolojinin tabanını oluşturur ve $\tilde{X}$'e bu topolojiyi veririz.

*$p$ dönüşümü bir örtü dönüşümüdür.* $U \in \mathcal{U}$ olsun. $V \subseteq U$ olan $V \in \mathcal{U}$ kümeleri $U$'nun bir tabanını oluşturur. Böyle $V$'ler ve $[\gamma'] \in U_{[\gamma]}$ için $V_{[\gamma']}$ kümeleri olgu 2 gereğince $U_{[\gamma]}$ içindedir ve olgu 3 gereğince $U_{[\gamma]}$'nın bir tabanını oluşturur. Olgu 1'deki $U_{[\gamma]} \to U$ birebir örten dönüşümü $V_{[\gamma']}$'yü $V$ üzerine gönderir ve $V$'nin ters görüntüsü, $[\gamma'] \in U_{[\gamma]}$ ve $\gamma'(1) \in V$ olan $V_{[\gamma']}$ kümelerinin birleşimidir. Demek ki birebir örten dönüşüm ve tersi açık kümeleri açık kümelere gönderir ve bu dönüşüm bir homeomorfizmadır. $p^{-1}(U)$ ters görüntüsü, $\gamma(1) \in U$ olan $U_{[\gamma]}$ kümelerinin birleşimidir. Bunlardan herhangi ikisi ya eşittir ya ayrıktır: ortak bir $[\gamma'']$ noktası, olgu 2 gereğince $U_{[\gamma]} = U_{[\gamma'']} = U_{[\gamma']}$ verir. Demek ki $U$ düzgün örtülür ve $\mathcal{U}$, $X$'i örttüğünden $p$ bir örtü dönüşümüdür.

*$\tilde{X}$ uzayı basit bağlantılıdır.* $\tilde{x}_0 = [c]$, $x_0$'daki sabit yolun sınıfı olsun. $x_0$'dan başlayan bir $\gamma$ yolu ve $t \in I$ için $\gamma_t(s) = \gamma(t s)$ olsun. $\tilde{X}$'teki $\tilde{\gamma}(t) = [\gamma_t]$ yolu süreklidir: $\gamma$, $t_0$'ın çevresindeki bir $J$ aralığını bir $U \in \mathcal{U}$ kümesinin içine gönderiyorsa, $t \in J$ için $[\gamma_t]$, $U_{[\gamma_{t_0}]}$ içindedir ve orada $\tilde{\gamma} = (p|_{U_{[\gamma_{t_0}]}})^{-1} \circ \gamma$ olur. Demek ki $\tilde{\gamma}$, $\gamma$'nın $\tilde{x}_0$'dan başlayan yükseltmesidir ve $[\gamma]$'da biter. Bu, $\tilde{X}$'in yol bağlantılı olduğunu gösterir. $\gamma$ bir ilmek ve $\tilde{\gamma}$ yükseltmesi de bir ilmek ise $[\gamma] = \tilde{\gamma}(1) = [c]$ olur. @prop:covr-injective gereğince $p_* \pi_1(\tilde{X}, \tilde{x}_0)$ aşikârdır ve $p_*$ birebir olduğundan $\tilde{X}$ basit bağlantılıdır.

*Teklik.* Basit bağlantılı iki örtü uzayının alt grubu aynı $1$ alt grubudur, bu yüzden @prop:covr-isomorphic gereğince izomorfturlar. $p' \colon (\tilde{X}', \tilde{x}_0') \to (X, x_0)$ yol bağlantılı bir örtü dönüşümü olsun. $\tilde{X}$ uzayı basit bağlantılı ve yerel yol bağlantılıdır, bu yüzden @cor:covr-simply-connected-lift gereğince $p$'nin $p'$ boyunca bir $r \colon (\tilde{X}, \tilde{x}_0) \to (\tilde{X}', \tilde{x}_0')$ yükseltmesi vardır. $r$ dönüşümü örtendir: $x' \in \tilde{X}'$ için $\tilde{x}_0'$'dan $x'$'ye bir $\gamma$ yolu alın ve $\tilde{\gamma}$, $p' \circ \gamma$'nın $\tilde{X}$'e $\tilde{x}_0$'dan başlayan yükseltmesi olsun. O zaman $r \circ \tilde{\gamma}$ ve $\gamma$, $p' \circ \gamma$'nın $p'$ boyunca $\tilde{x}_0'$'dan başlayan yükseltmeleridir. Bu yüzden eşittirler (@prop:covr-unique-lift) ve $x' = r(\tilde{\gamma}(1))$ olur.

$r$ dönüşümü bir örtü dönüşümüdür. $x' \in \tilde{X}'$ olsun. $X$ yerel yol bağlantılı olduğundan $p'(x')$'nün hem $p$ hem $p'$ tarafından düzgün örtülen yol bağlantılı bir $U$ açık komşuluğu vardır. $V'$, $p'$'nün $U$ üzerinde $x'$'yü içeren yaprağı olsun. $p$'nin $U$ üzerindeki her $V$ yaprağı yol bağlantılıdır, bu yüzden $r(V)$, $p'$'nün $U$ üzerindeki tek bir yaprağının içindedir. Bu yaprak $V'$ ise $p' \circ r = p$ eşitliği $r|_V = (p'|_{V'})^{-1} \circ p|_V$ verir ve bu, $V$'den $V'$ üzerine bir homeomorfizmadır. Demek ki $r^{-1}(V')$ bu $V$ yapraklarının birleşimidir ve $V'$, $r$ tarafından düzgün örtülür.
:::

Teoremdeki örtü uzayına $X$'in **evrensel örtü**sü (universal cover) denir. Çember için doğru, simit için düzlem, $n \ge 2$ olan $\mathbb{R}P^n$ için $S^n$ küresi ve sekiz şekli için $\Gamma$ ağacıdır. @thm:covr-deck-group gereğince $\pi_1(X, x_0)$, evrensel örtünün güverte grubudur. Bu yüzden $\tilde{X}$ üzerinde etki eder ve teoremin ispatı gereğince $\varphi_g [\gamma] = [g \cdot \gamma]$ ile etki eder.

## Sınıflandırma

::: theorem thm:covr-classification (Örtü uzaylarının sınıflandırılması) {lean="none: Mathlib has no classification of covering spaces"}
$X$ yol bağlantılı, yerel yol bağlantılı ve yarı yerel basit bağlantılı olsun ve $x_0 \in X$ olsun.

1. $\pi_1(X, x_0)$'ın her $H$ alt grubu için, $X_H$ yol bağlantılı ve $p_{H*} \pi_1(X_H, \tilde{x}_H) = H$ olan bir $p_H \colon (X_H, \tilde{x}_H) \to (X, x_0)$ örtü dönüşümü vardır.
2. $p \mapsto p_* \pi_1(\tilde{X}, \tilde{x}_0)$ kuralı, yol bağlantılı $p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ örtü uzaylarının, taban noktasını koruyan izomorfizmalar farkıyla sınıflarından $\pi_1(X, x_0)$'ın alt gruplarına birebir örten bir dönüşümdür.
3. Taban noktaları olmadan bu kural, yol bağlantılı örtü uzaylarının izomorfizma farkıyla sınıflarından $\pi_1(X, x_0)$'ın alt gruplarının eşlenik sınıflarına birebir örten bir dönüşümdür.

$X_H$'nin yaprak sayısı $H$'nin indeksidir ve $X_H$, ancak ve ancak $H$ normal ise normaldir.
:::

::: proof
Madde 2 ve 3, madde 1 ile @prop:covr-isomorphic önermesinden, son iddialar ise @prop:covr-sheets ve @thm:covr-deck-group sonuçlarından çıkar. Madde 1'i ispatlayalım.

$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ evrensel örtü olsun ve $[g] \in \pi_1(X, x_0)$ için $\varphi_g$, @thm:covr-deck-group içindeki gibi, $\varphi_g(\tilde{x}_0) = \tilde{x}_0 \cdot [g]$ olan güverte dönüşümü olsun. $D_H = \{ \varphi_h : [h] \in H \}$ kümesi güverte dönüşümlerinden oluşan bir gruptur. $\tilde{X}$ üzerindeki etkisi bir örtü uzayı etkisidir. Bunu görmek için $U$, düzgün örtülen yol bağlantılı bir açık küme ve $V$, $U$'nun üzerinde bir yaprak olsun. $U$'nun üzerindeki yapraklar $p^{-1}(U)$'nun yol bileşenleridir ve bir $\varphi$ güverte dönüşümü yol bağlantılı $V$ kümesini bunlardan birinin, diyelim ki $V'$'nün içine gönderir. $p \circ \varphi = p$ olduğundan $\varphi(V)$ kümesi $U$ üzerine gider; $p$ de $V'$ üzerinde birebirdir, bu yüzden $\varphi(V) = V'$ olur. $\varphi(V) = V$ ise $v \in V$ için $\varphi(v)$ ve $v$ noktaları $V$ içindedir ve görüntüleri aynıdır, bu yüzden $\varphi(v) = v$ ve $\varphi = \mathrm{id}$ olur. Demek ki $\varphi \in D_H$ için $\varphi(V)$ yaprakları ikişer ikişer ayrıktır.

$X_H = \tilde{X} / D_H$ olsun; $q$ bölüm dönüşümü @thm:covr-orbit gereğince bir örtü dönüşümüdür. $\tilde{x}_H = q(\tilde{x}_0)$ olsun. $p \circ \varphi = p$ olduğundan $p$ dönüşümü, bir $p_H \colon X_H \to X$ dönüşümü için $p = p_H \circ q$ biçiminde çarpanlarına ayrılır ve $p_H$, @thm:spq-quotient-universal gereğince süreklidir. $p_H$ bir örtü dönüşümüdür: yukarıdaki gibi $U$ ve $V$ için $p_H^{-1}(U)$, $U$'nun üzerindeki $V'$ yaprakları için $q(V')$ kümelerinin birleşimidir. Bu kümelerden herhangi ikisi ya eşittir ya ayrıktır, çünkü $q(V') = q(V'')$ ancak ve ancak bir $\varphi \in D_H$ için $V'' = \varphi(V')$ ise geçerlidir. $q$ dönüşümü $V'$ üzerinde birebir, sürekli ve açıktır ve $p_H \circ q = p$, $V'$'yü homeomorfizmayla $U$ üzerine gönderir, bu yüzden $p_H$, $q(V')$'yü homeomorfizmayla $U$ üzerine gönderir.

$f$, $x_0$'da bir ilmek ve $\tilde{f}$, $\tilde{X}$'e $\tilde{x}_0$'dan başlayan yükseltmesi olsun. O zaman $q \circ \tilde{f}$, $f$'nin $X_H$'ye $\tilde{x}_H$'den başlayan yükseltmesidir. Bu yükseltme, ancak ve ancak $\tilde{x}_0 \cdot [f] = \tilde{f}(1)$ noktası $\tilde{x}_0$'ın $D_H$ altındaki yörüngesindeyse, yani bir $[h] \in H$ için $\tilde{x}_0 \cdot [f] = \tilde{x}_0 \cdot [h]$ ise bir ilmektir. $\tilde{X}$ basit bağlantılı olduğundan $\tilde{x}_0$'ın sabitleyeni aşikârdır, bu yüzden bu, $[f] \in H$ demektir. @prop:covr-injective gereğince $p_{H*} \pi_1(X_H, \tilde{x}_H) = H$ olur.
:::

Bu karşılık gelme sıralamayı tersine çevirir. $H_1 \subseteq H_2$ ise yükseltme ölçütü, $X$ üzerinde bir $X_{H_1} \to X_{H_2}$ dönüşümü verir ve büyük olan alt grup küçük olan örtü uzayına aittir. $1$ alt grubu evrensel örtüye, bütün grup ise $X$'in kendisine aittir. Bu, cisimlerin Galois eşlemesindeki örüntüdür ve iki teoride de normal alt gruplar simetrisi en çok olan nesneleri verir. @fig:covr-galois bu örüntüyü çember için gösterir.

::: figure fig:covr-galois {fig=g5-covr-galois width=0.9}
Çember için sınıflandırma. (a) $\pi_1(S^1) = \mathbb{Z}$'nin bazı alt grupları; $0$ en üstte, $\mathbb{Z}$ en alttadır ve arada listedeki başka bir alt grup bulunmayan her içerme için bir çizgi vardır. (b) Karşılık gelen örtü uzayları: $0$ için $\mathbb{R}$ doğrusu, $n \mathbb{Z}$ için $z \mapsto z^n$ ile çember ve $\mathbb{Z}$ için $S^1$'in kendisi. $n$'yi bölen $d$ için $n \mathbb{Z}$'den aşağıya $d \mathbb{Z}$'ye giden çizgi $z \mapsto z^{n/d}$ dönüşümüdür.
:::

::: example ex:covr-classification-examples (Tanıdık uzayların örtü uzayları)
$\pi_1(S^1) = \mathbb{Z}$'nin alt grupları $0$ ve $n \ge 1$ için $n \mathbb{Z}$'dir. Demek ki çemberin yol bağlantılı her örtü uzayı $\mathbb{R} \to S^1$'e ya da $z \mapsto z^n$'ye izomorftur. $n \ge 2$ için $\pi_1(\mathbb{R}P^n) = \mathbb{Z}/2$ grubunun iki alt grubu vardır, bu yüzden $\mathbb{R}P^n$'nin yol bağlantılı iki örtü uzayı vardır: kendisi ve $S^n$. $\pi_1(T^2) = \mathbb{Z}^2$ içindeki $k$ indeksli alt gruplar $k$ indeksli alt kafeslerdir ve her biri, $T^2$'ye $k$ yapraklı bir örtü dönüşümü olan bir simit verir. Örneğin $(2, 0)$ ve $(0, 3)$'ün gerdiği kafes, düzlemin $\mathbb{R}^2 / \mathbb{Z}^2$ üzerinde okunan $(x, y) \mapsto (2 x, 3 y)$ dönüşümünü verir ve bunun $6$ yaprağı vardır (@exr:covr-torus-six).
:::

::: check chk:covr-classification
1. Düzlemin $\{ (x, \sin(1/x)) : 0 < x \le 1 \} \cup (\{ 0 \} \times [-1, 1])$ alt uzayı yarı yerel basit bağlantılı mıdır? Yerel yol bağlantılı mıdır?
2. $L(6, 1)$ mercek uzayının izomorfizma farkıyla kaç tane yol bağlantılı örtü uzayı vardır ve her birinin kaç yaprağı vardır?
3. @fig:covr-galois içinde doğru ile $z \mapsto z^2$ dönüşümü arasında hangi örtü uzayı durur ve bunun $z \mapsto z^2$'nin çemberine dönüşümü nedir?
:::
