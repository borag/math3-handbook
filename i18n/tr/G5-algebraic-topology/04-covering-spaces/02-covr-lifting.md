---
title: "Örtü dönüşümleri ve yükseltme"
source: content/G5-algebraic-topology/04-covering-spaces/02-covr-lifting.md
source_hash: "07e67400"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, beş örneğin ortak özelliğine bir ad verir ve Kısım 2.5'teki yükseltme teoremlerini bu özellik için ispatlar.

## Örtü dönüşümleri

::: definition def:covr-covering (Örtü dönüşümü)
$p \colon \tilde{X} \to X$ bir dönüşüm olsun. $U \subseteq X$ açık kümesi için $p^{-1}(U)$, ayrık $V_\alpha$ açık kümelerinin bir birleşimiyse ve $p$ her $V_\alpha$'yı homeomorfizmayla $U$ üzerine gönderiyorsa, $U$'ya $p$ tarafından **düzgün örtülen** (evenly covered) küme denir. $V_\alpha$ kümeleri $U$'nun üzerindeki yapraklardır. $X$'in her noktasının düzgün örtülen bir açık komşuluğu varsa $p$'ye **örtü dönüşümü** (covering map) denir. O zaman $\tilde{X}$'e, $p$ dönüşümüyle birlikte, $X$'in bir **örtü uzayı** (covering space) denir. $x \in X$ için $p^{-1}(x)$ kümesi $x$'in üzerindeki liftir.
:::

::: lean def:covr-covering
:::

@fig:covr-evenly-covered düzgün örtülen bir kümeyi gösterir. Düzgün örtülen bir kümenin açık bir alt kümesi de düzgün örtülür. $p$'nin örten olmasını şart koşmuyoruz ve bir noktanın üzerindeki lif boş olabilir. Bir örtü dönüşümü yerel bir homeomorfizmadır: her $\tilde{x}$ noktası bir $V$ yaprağındadır ve $p$, $V$'yi homeomorfizmayla açık bir küme üzerine gönderir. Demek ki $p$ açık bir dönüşümdür ve lifler $\tilde{X}$'in ayrık topolojili alt uzaylarıdır.

::: figure fig:covr-evenly-covered {fig=g5-covr-evenly-covered width=0.8}
Düzgün örtülen bir küme. $X$ tabanı, bir $U$ açık kümesiyle birlikte alttadır. Onun üstünde $p^{-1}(U)$, üç ayrık açık kümenin, $V_1$, $V_2$ ve $V_3$'ün birleşimidir ve oklar, $p$'nin bunların her birini $U$ üzerine gönderdiğini gösterir. $U$'nun $x$ noktasının her yaprakta bir ters görüntüsü vardır.
:::

::: lemma lem:covr-sheets-constant (Yaprak sayısı) {lean="none: this library has not stated it yet"}
$p \colon \tilde{X} \to X$ bir örtü dönüşümü olsun. $p^{-1}(x)$ lifinin nokta sayısı $x$'e göre yerel sabittir. $X$ bağlantılıysa bu sayı her $x \in X$ için aynıdır; ayrıca $\tilde{X}$ de boş değilse $p$ örtendir.
:::

::: proof
$U$, düzgün örtülen bir açık küme olsun. $U$'nun üzerindeki her yaprak, bir $x \in U$ noktasının üzerindeki lifle tek bir noktada kesişir ve yapraklar ayrıktır. Bu yüzden her $x \in U$ için lifin nokta sayısı, $U$'nun üzerindeki yaprak sayısına eşittir. Böylece her $\kappa$ kardinali için, lifi $\kappa$ noktalı olan $x$ noktalarının kümesi açıktır. Bu kümeler ayrıktır ve $X$'i örter. $X$ bağlantılıysa bunlardan biri $X$'tir (@prop:tcon-clopen). $\tilde{X}$ boş değilse bir lif boş değildir, o zaman da hiçbir lif boş değildir.
:::

Bağlantılı $X$ için bu sayı $p$'nin yaprak sayısıdır; sayı $n$ olduğunda $p$, $n$ yapraklı bir örtüdür. $D$ ayrık topolojili bir uzay olmak üzere $X \times D \to X$, $(x, d) \mapsto x$ aşikâr örtüsünün $|D|$ yaprağı vardır ve $X$'in kendisi düzgün örtülür. Her homeomorfizma $1$ yapraklı bir örtü dönüşümüdür.

@eq:fgrp-p içindeki $p$ dönüşümünün $(0, 3)$ açık aralığına kısıtlaması, $S^1$ üzerine yerel bir homeomorfizmadır ama bir örtü dönüşümü değildir. $p(\frac12)$'nin üzerindeki lifin $\frac12$, $\frac32$ ve $\frac52$ olmak üzere üç noktası vardır, ama $(1, 0)$'ın üzerindeki lifin yalnızca $1$ ve $2$ olmak üzere iki noktası vardır. Bu, @lem:covr-sheets-constant ile çelişir.

## Yükseltme

::: definition def:covr-lift (Bir dönüşümün yükseltmesi)
$p \colon \tilde{X} \to X$ bir örtü dönüşümü ve $f \colon Y \to X$ bir dönüşüm olsun. $p \circ \tilde{f} = f$ olan bir $\tilde{f} \colon Y \to \tilde{X}$ dönüşümüne $f$'nin bir **yükseltme**si (lift) denir.
:::

::: lean def:covr-lift
:::

::: proposition prop:covr-unique-lift (Yükseltmelerin tekliği)
$p \colon \tilde{X} \to X$ bir örtü dönüşümü, $Y$ bağlantılı bir uzay ve $\tilde{f}_1, \tilde{f}_2 \colon Y \to \tilde{X}$, aynı $f \colon Y \to X$ dönüşümünün iki yükseltmesi olsun. $\tilde{f}_1$ ile $\tilde{f}_2$ bir noktada aynı değeri alıyorsa $\tilde{f}_1 = \tilde{f}_2$ olur.
:::

::: proof
$A$, $\tilde{f}_1(y) = \tilde{f}_2(y)$ olan $y \in Y$ noktalarının kümesi olsun. $y \in Y$ olsun, $U$, $f(y)$'nin düzgün örtülen bir komşuluğu olsun, $V_1$ ve $V_2$ de $U$'nun üzerinde, sırasıyla $\tilde{f}_1(y)$ ve $\tilde{f}_2(y)$ noktalarını içeren yapraklar olsun. $N = \tilde{f}_1^{-1}(V_1) \cap \tilde{f}_2^{-1}(V_2)$ kümesi $y$'nin açık bir komşuluğudur.

$y \in A$ ise $V_1 = V_2$ olur. $z \in N$ için $\tilde{f}_1(z)$ ve $\tilde{f}_2(z)$ noktaları $V_1$ içindedir ve aynı $f(z)$ görüntüsüne sahiptir; $p$ de $V_1$ üzerinde birebirdir, bu yüzden bu noktalar eşittir. Böylece $N \subseteq A$ olur. $y \notin A$ ise $V_1 \ne V_2$ olur, çünkü $p$ bir yaprak üzerinde birebirdir ve iki noktanın görüntüsü aynıdır. Yapraklar ayrıktır, bu yüzden her $z \in N$ için $\tilde{f}_1(z) \ne \tilde{f}_2(z)$ olur. Böylece $N$, $A$ ile kesişmez. Demek ki $A$ hem açık hem kapalıdır. Boş değildir ve $Y$ bağlantılıdır, dolayısıyla $A = Y$ olur.
:::

::: lean prop:covr-unique-lift
:::

Bu kısmın ana teoremi, @prop:fgrp-homotopy-lifting önermesinin genel hâlidir ve ispatı aynıdır.

::: theorem thm:covr-homotopy-lifting (Homotopi yükseltme)
$p \colon \tilde{X} \to X$ bir örtü dönüşümü, $F \colon Y \times I \to X$ bir dönüşüm ve $\tilde{f} \colon Y \to \tilde{X}$, $y \mapsto F(y, 0)$ dönüşümünün bir yükseltmesi olsun. $F$'nin öyle tek bir $\tilde{F} \colon Y \times I \to \tilde{X}$ yükseltmesi vardır ki her $y \in Y$ için $\tilde{F}(y, 0) = \tilde{f}(y)$ olur.
:::

::: proof
*Bir noktanın yakınında yükseltmeler.* $y_0 \in Y$ noktasını sabitleyin. Her $(y_0, t)$ noktasının, $J_t$, $I$'nın bir açık aralığı olmak üzere, $F$'nin düzgün örtülen bir kümenin içine gönderdiği bir $N_t \times J_t$ açık komşuluğu vardır. $J_t$ kümeleri kompakt $I$ aralığını örter, bu yüzden bunlardan sonlu tanesi, diyelim ki sonlu bir $S$ kümesindeki $t$'ler için olanlar, $I$'yı örter. $N$, $t \in S$ için $N_t$ kümelerinin kesişimi olsun. @thm:cpt-lebesgue-number gereğince öyle $0 = t_0 < t_1 < \dots < t_m = 1$ noktaları vardır ki her $[t_{i-1}, t_i]$, $t \in S$ için $J_t$ aralıklarından birinin içindedir. O zaman $F$, $N \times [t_{i-1}, t_i]$ kümesini düzgün örtülen bir $U_i$ kümesinin içine gönderir.

$\tilde{F}$'yi sırayla $i = 0, 1, \dots, m$ için $N \times [0, t_i]$ üzerinde tanımlıyoruz ve her adımda $N$'yi küçültüyoruz. $i = 0$ için $\tilde{F}(y, 0) = \tilde{f}(y)$ alırız. $i \ge 1$ olsun ve $\tilde{F}$, $F$'nin $N \times [0, t_{i-1}]$ üzerinde bir yükseltmesi olsun. $V_i$, $U_i$'nin üzerinde $\tilde{F}(y_0, t_{i-1})$ noktasını içeren yaprak olsun. $y \mapsto \tilde{F}(y, t_{i-1})$ dönüşümü $N$ üzerinde süreklidir, bu yüzden $N$'nin yerine, $y_0$'ın, bu dönüşümün değerlerinin $V_i$ içinde kaldığı daha küçük açık komşuluğunu alabiliriz. $N \times [t_{i-1}, t_i]$ üzerinde şunu alırız:
$$ \tilde{F}(y, t) = (p|_{V_i})^{-1} (F(y, t)) . $$ {#eq:covr-sheet-inverse}
$t = t_{i-1}$'de iki tanım da $V_i$'nin $F(y, t_{i-1})$ üzerindeki tek noktasını verir, yani uyuşurlar. İki parça $N \times [0, t_i]$ içinde kapalıdır, bu yüzden @thm:tmap-pasting gereğince $\tilde{F}$ orada süreklidir. $m$ adım sonra $y_0$'ın bir $N_{y_0}$ açık komşuluğunu ve $F$'nin $N_{y_0} \times I$ üzerinde $\tilde{F}_{y_0}(y, 0) = \tilde{f}(y)$ olan bir $\tilde{F}_{y_0}$ yükseltmesini elde ederiz.

*Doğru parçaları üzerinde teklik.* Her $y$ için, $X$'teki $t \mapsto F(y, t)$ yolunun $\tilde{f}(y)$'de başlayan en çok bir yükseltmesi vardır. Bu, $I$ bağlantılı olduğundan @prop:covr-unique-lift gereğince böyledir. Demek ki $F$'nin $Y \times \{0\}$ üzerinde uyuşan iki yükseltmesi her $\{y\} \times I$ doğru parçası üzerinde uyuşur. Bu, $\tilde{F}$'nin tek olduğunu ispatlar.

*Yapıştırma.* Doğru parçaları üzerindeki teklik gereğince $\tilde{F}_{y_0}$ ve $\tilde{F}_{y_1}$ yükseltmeleri $(N_{y_0} \cap N_{y_1}) \times I$ üzerinde uyuşur. Bu yüzden $Y \times I$ üzerinde tek bir $\tilde{F}$ fonksiyonu tanımlarlar. Bu fonksiyon süreklidir, çünkü her $N_{y_0} \times I$ açık kümesi üzerinde süreklidir ve bu kümeler $Y \times I$'yı örter.
:::

::: lean thm:covr-homotopy-lifting
:::

Teorem, her örtü dönüşümünün **homotopi yükseltme özelliği** (homotopy lifting property) olduğunu söyler. $Y$'nin bir nokta olduğu durum yolların yükseltilmesini, $Y = I$ durumu ise yol homotopilerinin yükseltilmesini verir.

::: corollary cor:covr-path-lifting (Yol yükseltme)
$p \colon \tilde{X} \to X$ bir örtü dönüşümü, $f$, $X$'te bir yol ve $\tilde{x} \in p^{-1}(f(0))$ olsun. $f$'nin $\tilde{f}(0) = \tilde{x}$ olan tek bir $\tilde{f}$ yükseltmesi vardır.
:::

::: proof
@thm:covr-homotopy-lifting teoremini, $Y$ bir nokta ve $F(y, t) = f(t)$ olmak üzere uygulayın.
:::

::: lean cor:covr-path-lifting
:::

Bu, örtü dönüşümlerinin **yol yükseltme özelliği**dir (path lifting property).

::: corollary cor:covr-path-homotopy (Homotop yolların yükseltmeleri)
$p \colon \tilde{X} \to X$ bir örtü dönüşümü olsun ve $f$ ile $g$, $X$'te $\partial I$'ya göre $f \simeq g$ olan yollar olsun. $\tilde{f}$ ve $\tilde{g}$ bunların aynı $\tilde{x}$ noktasından başlayan yükseltmeleri olsun. O zaman $\tilde{f}(1) = \tilde{g}(1)$ ve $\partial I$'ya göre $\tilde{f} \simeq \tilde{g}$ olur.
:::

::: proof
$F \colon I \times I \to X$, $F(s, 0) = f(s)$ ve $F(s, 1) = g(s)$ olmak üzere, $f$'den $g$'ye $\partial I$'ya göre bir homotopi olsun. $Y = I$ için @thm:covr-homotopy-lifting gereğince $F$'nin $\tilde{F}(s, 0) = \tilde{f}(s)$ olan bir $\tilde{F}$ yükseltmesi vardır. $t \mapsto \tilde{F}(0, t)$ yolu, $f(0)$'daki sabit yolu yükseltir ve $\tilde{x}$'te başlar. $\tilde{x}$'teki sabit yol da böyle bir yükseltmedir, bu yüzden @prop:covr-unique-lift gereğince her $t$ için $\tilde{F}(0, t) = \tilde{x}$ olur. Aynı biçimde her $t$ için $\tilde{F}(1, t) = \tilde{f}(1)$ olur. $s \mapsto \tilde{F}(s, 1)$ yolu $g$'yi yükseltir ve $\tilde{x}$'te başlar, yani $\tilde{g}$'dir. Böylece $\tilde{g}(1) = \tilde{F}(1, 1) = \tilde{f}(1)$ olur ve $\tilde{F}$, $\tilde{f}$'den $\tilde{g}$'ye $\partial I$'ya göre bir homotopidir.
:::

::: lean cor:covr-path-homotopy
:::

## Bir lif üzerindeki etki

Bundan sonra bir $x_0 \in X$ taban noktasını ve $p^{-1}(x_0)$ lifinin bir $\tilde{x}_0$ noktasını sabitliyoruz. $\tilde{x} \in p^{-1}(x_0)$ ve $f$, $x_0$'da bir ilmek olsun. Şunu tanımlarız:
$$ \tilde{x} \cdot [f] = \tilde{f}(1) , \quad \text{burada } \tilde{f} \text{, } f \text{'nin şu koşulu sağlayan yükseltmesidir: } \tilde{f}(0) = \tilde{x} . $$ {#eq:covr-fiber-action}
$\tilde{f}(1)$ noktası $f(1) = x_0$'ın üzerindedir. @cor:covr-path-homotopy gereğince yalnızca $[f]$ sınıfına bağlıdır. Bir $f \cdot g$ çarpımının $\tilde{x}$'ten başlayan yükseltmesi, $f$'nin $\tilde{x}$'ten başlayan yükseltmesi ve ardından $g$'nin $\tilde{x} \cdot [f]$'den başlayan yükseltmesidir. Demek ki $\tilde{x} \cdot ([f] [g]) = (\tilde{x} \cdot [f]) \cdot [g]$ olur ve sabit ilmek birim dönüşüm olarak etki eder. Bu, $\pi_1(X, x_0)$'ın lif üzerinde bir sağ etkisidir, çünkü $f \cdot g$'de önce $f$ ilmeği gidilir. Çemberin üzerindeki doğru için $\tilde{x} \cdot [f] = \tilde{x} + \deg f$ olur.

::: proposition prop:covr-injective (İndüklenmiş homomorfizma birebirdir)
$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ bir örtü dönüşümü olsun. O zaman $p_* \colon \pi_1(\tilde{X}, \tilde{x}_0) \to \pi_1(X, x_0)$ birebirdir. $H$ görüntüsü, $x_0$'daki, $\tilde{x}_0$'dan başlayan yükseltmesi bir ilmek olan $f$ ilmeklerinin $[f]$ sınıflarından oluşur; yani $H$, @eq:covr-fiber-action etkisi için $\tilde{x}_0$'ın sabitleyenidir.
:::

::: proof
$\tilde{f}$, $\tilde{x}_0$'da $p_* [\tilde{f}] = 1$ olan bir ilmek olsun. O zaman $p \circ \tilde{f}$, $x_0$'daki $c$ sabit ilmeğine $\partial I$'ya göre homotoptur. $p \circ \tilde{f}$'nin $\tilde{x}_0$'dan başlayan yükseltmesi $\tilde{f}$, $c$'nin $\tilde{x}_0$'dan başlayan yükseltmesi ise sabit ilmektir. @cor:covr-path-homotopy gereğince bunlar $\partial I$'ya göre homotoptur, dolayısıyla $[\tilde{f}] = 1$ olur.

$f$'nin $\tilde{x}_0$'dan başlayan $\tilde{f}$ yükseltmesi bir ilmek ise $[f] = p_* [\tilde{f}]$, $H$ içindedir. Tersine, $\tilde{x}_0$'daki bir $\tilde{g}$ ilmeği için $[f] = p_* [\tilde{g}]$ olsun. $p \circ \tilde{g}$'nin $\tilde{x}_0$'dan başlayan yükseltmesi $\tilde{g}$'dir ve bu bir ilmektir. $\partial I$'ya göre $f \simeq p \circ \tilde{g}$ olduğundan, @cor:covr-path-homotopy gereğince $f$'nin $\tilde{x}_0$'dan başlayan yükseltmesi aynı $\tilde{x}_0$ noktasında biter.
:::

::: lean prop:covr-injective
:::

::: proposition prop:covr-sheets (Yaprak sayısı) {lean="none: this library has not stated it yet"}
$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$, $\tilde{X}$ ve $X$ yol bağlantılı olmak üzere bir örtü dönüşümü olsun ve $H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$ olsun. $H [f] \mapsto \tilde{x}_0 \cdot [f]$ dönüşümü, $H$'nin $\pi_1(X, x_0)$ içindeki sağ yan kümelerinin kümesinden $p^{-1}(x_0)$ lifine birebir örten bir dönüşümdür. Demek ki $p$'nin yaprak sayısı $[\pi_1(X, x_0) : H]$ indeksidir.
:::

::: proof
$x_0$'daki $f$ ve $g$ ilmekleri için, sağ etkinin kurallarına göre, $\tilde{x}_0 \cdot [f] = \tilde{x}_0 \cdot [g]$ eşitliği ancak ve ancak $\tilde{x}_0 \cdot [f] [g]^{-1} = \tilde{x}_0$ ise geçerlidir. @prop:covr-injective gereğince bu, ancak ve ancak $[f] [g]^{-1} \in H$ ise, yani $H [f] = H [g]$ ise geçerlidir. Demek ki dönüşüm iyi tanımlıdır ve birebirdir. $\tilde{x} \in p^{-1}(x_0)$ olsun. $\tilde{X}$ yol bağlantılı olduğundan $\tilde{x}_0$'dan $\tilde{x}$'e giden bir $\tilde{f}$ yolu vardır. O zaman $f = p \circ \tilde{f}$, $x_0$'da bir ilmektir ve $\tilde{x}_0$'dan başlayan yükseltmesi $\tilde{f}$'dir; dolayısıyla $\tilde{x}_0 \cdot [f] = \tilde{x}$ olur. Böylece dönüşüm örtendir. $g H \mapsto H g^{-1}$ dönüşümü sol yan kümelerden sağ yan kümelere birebir örten bir dönüşümdür, bu yüzden bunların sayısı @def:cos-index içindeki indekstir.
:::

Bu, lif üzerindeki geçişli sağ etki için yörünge-sabitleyen teoremidir (@thm:act-orbit-stabilizer).

::: example ex:covr-sheets-examples (Yapraklar ve alt gruplar)
@ex:covr-power içindeki $p_n(z) = z^n$ kuvvet dönüşümü için $p_n \circ \omega_1 = \omega_n$ olur. Bu yüzden $(p_n)_*$, $\pi_1(S^1) \cong \mathbb{Z}$'nin $[\omega_1]$ üretecini $[\omega_n] = n$'ye gönderir (@thm:fgrp-circle). Böylece $H = n \mathbb{Z}$ olur, indeksi $n$'dir ve $p_n$'nin $n$ yaprağı vardır. Çemberin üzerindeki doğru için $\mathbb{R}$ büzülebilirdir, bu yüzden $H = 0$ olur ve $\mathbb{Z}$ lifi $\pi_1(S^1)$ ile birebir eşlenir. Bu birebir eşleme @def:fgrp-loop-degree içindeki derecedir.

Sekiz şeklinin üzerindeki ağaç için $\Gamma$ kendi maksimal ağacıdır, bu yüzden @thm:svk-graph-free gereğince $\pi_1(\Gamma)$ aşikârdır, $H$ de öyledir. Etki $1$ köşesini $1 \cdot [w] = w$ köşesine gönderir, dolayısıyla @prop:covr-sheets, $F_2$ ile köşeler arasındaki birebir eşlemeyi verir.
:::

$H$ alt grubu, lifteki $\tilde{x}_0$ noktasının seçimine bağlıdır, ama bu bağlılık yalnızca eşleniklik farkıyladır.

::: lemma lem:covr-conjugate (Lifteki noktayı değiştirmek) {lean="none: this library has not stated it yet"}
$p \colon \tilde{X} \to X$ bir örtü dönüşümü, $\tilde{x}_0, \tilde{x}_1 \in p^{-1}(x_0)$ ve $\tilde{x}_1 = \tilde{x}_0 \cdot [g]$ olsun. O zaman
$$ p_* \pi_1(\tilde{X}, \tilde{x}_1) = [g]^{-1} \, p_* \pi_1(\tilde{X}, \tilde{x}_0) \, [g] . $$ {#eq:covr-conjugate}
$\tilde{X}$ yol bağlantılıysa, lifin $\tilde{x}$ noktaları için $p_* \pi_1(\tilde{X}, \tilde{x})$ alt grupları, $\pi_1(X, x_0)$'ın alt gruplarının tam bir eşlenik sınıfını oluşturur.
:::

::: proof
$\tilde{g}$, $g$'nin $\tilde{x}_0$'dan başlayan yükseltmesi, yani $\tilde{x}_1$'e giden bir yol olsun. @thm:fgrp-basepoint gereğince $\tilde{x}_1$'deki her ilmek sınıfı, $\tilde{x}_0$'daki bir $\tilde{f}$ ilmeği için $\beta_{\tilde{g}} [\tilde{f}] = [\bar{\tilde{g}} \cdot \tilde{f} \cdot \tilde{g}]$ biçimindedir. $p_*$ altındaki görüntüsü $[g]^{-1} \, p_* [\tilde{f}] \, [g]$'dir. Bu, @eq:covr-conjugate eşitliğini ispatlar. $\tilde{X}$ yol bağlantılıysa her $[g]$ ortaya çıkar: $\tilde{x}_0 \cdot [g]$ lifin bir noktasıdır ve @prop:covr-sheets önermesinin ispatı gereğince lifin her noktası bu biçimdedir.
:::

::: check chk:covr-lifting
1. $p \colon \tilde{X} \to X$ bir örtü dönüşümü ve $A \subseteq X$ bir alt uzay olsun. $p^{-1}(A) \to A$ kısıtlaması bir örtü dönüşümü müdür?
2. $z \mapsto z^3$ dönüşümü için @eq:covr-fiber-action etkisiyle $1 \cdot [\omega_1]$, $1 \cdot [\omega_2]$ ve $1 \cdot [\omega_3]$'ü hesaplayın.
3. Yol bağlantılı uzayların, $X$ basit bağlantılı olmak üzere, bir $p \colon \tilde{X} \to X$ örtü dönüşümünün tek bir yaprağı olduğunu göstermek için @prop:covr-sheets önermesini kullanın.
:::
