---
title: "Güverte dönüşümleri ve grup etkileri"
source: content/G5-algebraic-topology/04-covering-spaces/04-covr-deck.md
source_hash: "5d26814e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bir örtü uzayının simetrilerini, örneğin $S^1$'in üzerinde $\mathbb{R}$'nin ötelemelerini inceler. Sonra, basit bağlantılı bir uzay üzerinde iyi etki eden bir grubun, yörünge uzayının temel grubu olduğunu gösterir.

## Güverte grubu

Bu kısımda $p \colon \tilde{X} \to X$ bir örtü dönüşümüdür, $X$ yol bağlantılı ve yerel yol bağlantılıdır, $\tilde{X}$ de yol bağlantılıdır. $x_0 \in X$ ve $\tilde{x}_0 \in p^{-1}(x_0)$ noktalarını sabitliyor ve $H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$ yazıyoruz.

::: definition def:covr-deck (Güverte dönüşümü)
$p \circ \varphi = p$ olan bir $\varphi \colon \tilde{X} \to \tilde{X}$ homeomorfizmasına $p$'nin bir **güverte dönüşümü** (deck transformation) denir. Güverte dönüşümleri bileşke altında bir grup, yani $\operatorname{Deck}(\tilde{X})$ güverte grubunu oluşturur.
:::

::: lean def:covr-deck
:::

Bir güverte dönüşümü, $p$'nin $p$ boyunca bir yükseltmesidir. Bu yüzden @prop:covr-unique-lift gereğince bir güverte dönüşümü tek bir noktanın görüntüsüyle belirlenir ve sabit noktası olan tek güverte dönüşümü birim dönüşümdür. $\tilde{f}$, $f$'yi yükseltiyorsa $\varphi \circ \tilde{f}$ de yükseltir. Dolayısıyla @eq:covr-fiber-action etkisiyle yazarsak
$$ \varphi(\tilde{x} \cdot [f]) = \varphi(\tilde{x}) \cdot [f] \quad \text{şu değerler için: } \tilde{x} \in p^{-1}(x_0), \ [f] \in \pi_1(X, x_0) . $$ {#eq:covr-deck-commutes}

::: example ex:covr-deck-examples (Güverte grupları)
Çemberin üzerindeki doğru için $x \mapsto x + n$ ötelemeleri güverte dönüşümleridir. Her güverte dönüşümü $0$'ı bir $n$ tam sayısına gönderir, dolayısıyla $n$ kadar ötelemedir ve $\operatorname{Deck}(\mathbb{R}) \cong \mathbb{Z}$ olur. $z \mapsto z^n$ için güverte grubu, $\zeta^n = 1$ olan $z \mapsto \zeta z$ dönmelerinin grubudur; bu, mertebesi $n$ olan devirli bir gruptur. Simidin üzerindeki düzlem için tam sayı ötelemelerinin $\mathbb{Z}^2$ grubu, $S^n \to \mathbb{R}P^n$ için ise $\{ \mathrm{id}, -\mathrm{id} \}$ grubudur. Sekiz şeklinin üzerindeki ağaç için her $g \in F_2$ bir güverte dönüşümü verir. Bu dönüşüm, $w$'den $w a$'ya giden ayrıtı $g w$'den $g w a$'ya giden ayrıta gönderir, $b$ için de aynısı geçerlidir ve güverte grubu $F_2$'dir.
:::

Bu örneklerin her birinde güverte grubu her lif üzerinde geçişli etki eder. Bu her zaman böyle değildir.

::: definition def:covr-normal (Normal örtü uzayı)
$\operatorname{Deck}(\tilde{X})$, $p$'nin her lifi üzerinde geçişli etki ediyorsa $\tilde{X}$ örtü uzayına $X$'in bir **normal örtü uzayı** (normal covering space) denir.
:::

::: lean def:covr-normal
:::

Bazı kitaplar düzenli örtü der. Güverte dönüşümleri yolların yükseltmelerini yolların yükseltmelerine gönderdiğinden, güverte grubunun tek bir lif üzerinde geçişli etki etmesi yeterlidir. A3'ten, bir $H$ alt grubunun $N(H) = \{ g : g H g^{-1} = H \}$ normalleyenini hatırlayın (@def:act-centralizer). Bu, $\pi_1(X, x_0)$'ın, içinde $H$'nin normal olduğu en büyük alt grubudur.

::: theorem thm:covr-deck-group (Güverte grubu) {lean="none: Mathlib has the deck group, but not its description by the normalizer"}
$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$, $H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$ olmak üzere yukarıdaki gibi olsun ve $N(H)$, $H$'nin $\pi_1(X, x_0)$ içindeki normalleyeni olsun.

1. Örtü uzayı, ancak ve ancak $H$, $\pi_1(X, x_0)$'ın normal bir alt grubu ise normaldir.
2. $[g] \in N(H)$ için $\varphi_g$, $\varphi_g(\tilde{x}_0) = \tilde{x}_0 \cdot [g]$ olan güverte dönüşümü olsun. $[g] \mapsto \varphi_g$ dönüşümü, çekirdeği $H$ olan örten bir $N(H) \to \operatorname{Deck}(\tilde{X})$ homomorfizmasıdır. Dolayısıyla
$$ \operatorname{Deck}(\tilde{X}) \cong N(H) / H . $$ {#eq:covr-deck-group}

$\tilde{X}$ normal ise $\operatorname{Deck}(\tilde{X}) \cong \pi_1(X, x_0) / H$ olur. $\tilde{X}$ basit bağlantılı ise $\operatorname{Deck}(\tilde{X}) \cong \pi_1(X, x_0)$ olur.
:::

::: proof
@prop:covr-sheets önermesinin ispatı gereğince $x_0$'ın üzerindeki lifin her noktası, bir $g$ ilmeği için $\tilde{x}_1 = \tilde{x}_0 \cdot [g]$ biçimindedir. $\tilde{x}_0 \mapsto \tilde{x}_1$ olan bir güverte dönüşümü, örtü uzayının kendisiyle, $\tilde{x}_0$ taban noktasını $\tilde{x}_1$'e taşıyan bir izomorfizmasıdır. @prop:covr-isomorphic gereğince bu, ancak ve ancak $p_* \pi_1(\tilde{X}, \tilde{x}_1) = H$ ise vardır. @lem:covr-conjugate gereğince bu, $[g]^{-1} H [g] = H$, yani $[g] \in N(H)$ demektir. Demek ki $\varphi_g$ ancak ve ancak $[g] \in N(H)$ ise vardır ve tektir.

1. Örtü uzayı, ancak ve ancak $\varphi_g$ her $[g]$ için varsa, yani $N(H) = \pi_1(X, x_0)$ ise normaldir. Bu, $H$'nin normal olduğu anlamına gelir.

2. $[g], [h] \in N(H)$ için @eq:covr-deck-commutes gereğince
$$ \varphi_g \varphi_h (\tilde{x}_0) = \varphi_g(\tilde{x}_0 \cdot [h]) = \varphi_g(\tilde{x}_0) \cdot [h] = \tilde{x}_0 \cdot [g] [h] . $$
Demek ki $\varphi_g \varphi_h$ ile $\varphi_{gh}$, $\tilde{x}_0$'da aynı değeri alır, dolayısıyla eşittir. Dönüşüm örtendir: bir $\varphi$ güverte dönüşümü $\tilde{x}_0$'ı bir $\tilde{x}_0 \cdot [g]$ noktasına gönderir, o zaman $[g] \in N(H)$ ve $\varphi = \varphi_g$ olur. Çekirdeği, $\tilde{x}_0 \cdot [g] = \tilde{x}_0$ olan $[g]$'lerin kümesidir ve bu, @prop:covr-injective gereğince $H$'dir. @eq:covr-deck-group izomorfizması birinci izomorfizma teoreminden (@thm:hom-first-isomorphism) çıkar. $H$ normal ise $N(H)$ bütün gruptur, $\tilde{X}$ basit bağlantılı ise $H$ aşikârdır.
:::

Temel grup lif üzerinde sağdan, güverte grubu ise soldan etki eder. Teoremdeki izomorfizma bir etkiyi ötekine çevirir: $\varphi_g(\tilde{x}_0) = \tilde{x}_0 \cdot [g]$.

## Örtü uzayı etkileri

Şimdi bir $Y$ uzayı üzerinde homeomorfizmalarla etki eden bir $G$ grubundan (@def:act-action), @def:spq-orbit-space içindeki $q \colon Y \to Y / G$ bölüm dönüşümüyle başlıyoruz.

::: definition def:covr-action (Örtü uzayı etkisi)
Bir $G$ grubu bir $Y$ uzayı üzerinde homeomorfizmalarla etki etsin. Her $y \in Y$ noktasının, $g \in G$ için $g V$ kümeleri ikişer ikişer ayrık olan bir $V$ açık komşuluğu varsa bu etkiye **örtü uzayı etkisi** (covering space action) denir.
:::

::: lean def:covr-action
:::

$g V \cap h V = g (V \cap g^{-1} h V)$ olduğundan, her $g \ne 1$ için $V \cap g V$'nin boş olması yeterlidir. Bir örtü uzayı etkisi serbesttir: $g y = y$, $g = 1$ olmasını gerektirir. Bazı kitaplar has süreksiz etki der, ama bu adın başka anlamları da vardır.

::: lemma lem:covr-finite-free (Sonlu grupların serbest etkileri) {lean="none: this library has not stated it yet"}
Sonlu bir $G$ grubunun Hausdorff bir $Y$ uzayı üzerindeki serbest etkisi bir örtü uzayı etkisidir.
:::

::: proof
$y \in Y$ ve $G = \{ g_1, \dots, g_k \}$ olsun. Etki serbest olduğundan $g_1 y, \dots, g_k y$ noktaları farklıdır. $Y$ Hausdorff olduğundan $g_i y \in W_i$ olan ikişer ikişer ayrık $W_i$ açık kümeleri vardır: her çifti ayırın ve $W_i$ olarak, $g_i y$'nin çevresindeki $k - 1$ kümenin kesişimini alın. $V = g_1^{-1} W_1 \cap \dots \cap g_k^{-1} W_k$ olsun. Bu, $y$'nin açık bir komşuluğudur ve $g_i V \subseteq W_i$ olur, dolayısıyla $g_i V$ kümeleri ikişer ikişer ayrıktır.
:::

::: theorem thm:covr-orbit (Örtü uzayı etkilerinin yörünge uzayları) {lean="none: this library has the covering map of part 1 and part 3, but not the normality and the deck group of part 1, and not part 2"}
Bir $G$ grubu bir $Y$ uzayı üzerinde örtü uzayı etkisiyle etki etsin ve $q \colon Y \to Y / G$ bölüm dönüşümü olsun.

1. $q$ dönüşümü bir örtü dönüşümüdür. $Y$ yol bağlantılıysa $q$ normal bir örtü dönüşümüdür ve güverte grubu $G$'dir.
2. $Y$ yol bağlantılı ve yerel yol bağlantılı ise $G \cong \pi_1(Y / G) / q_* \pi_1(Y)$ olur.
3. $Y$ basit bağlantılı ve yerel yol bağlantılı ise $\pi_1(Y / G) \cong G$ olur.
:::

::: proof
1. $q$ dönüşümü sürekli ve açıktır (@prop:spq-orbit-open). $y \in Y$ olsun, $V$, @def:covr-action içindeki gibi olsun ve $U = q(V)$ olsun; bu bir açık kümedir. $q^{-1}(U)$ ters görüntüsü, açık ve ikişer ikişer ayrık olan $g V$ kümelerinin birleşimidir. $q$ dönüşümü $g V$ üzerinde sürekli ve açıktır ve $g V$'yi $U$ üzerine gönderir. $g V$ üzerinde birebirdir: $v, v' \in V$ için $q(g v) = q(g v')$ ise bir $h \in G$ için $g v' = h g v$ olur; bu yüzden $g v'$, $g V \cap h g V$ içindedir ve böylece $h g = g$ ve $v = v'$ olur. Demek ki $q$ her $g V$'yi homeomorfizmayla $U$ üzerine gönderir ve $U$ düzgün örtülür.

Her $g \in G$, $Y$'nin $q \circ g = q$ olan bir homeomorfizmasıdır, yani bir güverte dönüşümüdür. $q$'nun lifleri yörüngelerdir, bu yüzden $G$ her lif üzerinde geçişli etki eder ve $q$ normaldir. $Y$ yol bağlantılı ve $\varphi$ bir güverte dönüşümü olsun. $y_0 \in Y$ noktasını sabitleyin. O zaman $\varphi(y_0)$, $y_0$'ın yörüngesindedir, dolayısıyla bir $g$ için $\varphi(y_0) = g y_0$ olur. $\varphi$ ve $g$ güverte dönüşümleri $y_0$'da aynı değeri alır, bu yüzden $\varphi = g$ olur. Etki serbesttir, dolayısıyla $G$'nin farklı elemanları farklı güverte dönüşümleri verir ve $G = \operatorname{Deck}(Y)$ olur.

2. Yörünge uzayı, $Y$'nin görüntüsü olarak yol bağlantılıdır. $q$ yerel bir homeomorfizma ve açık olduğundan yörünge uzayı yerel yol bağlantılıdır. 1. madde ve @thm:covr-deck-group gereğince $G = \operatorname{Deck}(Y) \cong \pi_1(Y / G) / q_* \pi_1(Y)$ olur.

3. $Y$ basit bağlantılı ise $q_* \pi_1(Y)$ aşikârdır.
:::

Madde 3'teki izomorfizma, $q(y_0)$'daki bir $f$ ilmeğinin sınıfını $g y_0 = \tilde{f}(1)$ olan $g$ elemanına gönderir; burada $\tilde{f}$, $f$'nin $y_0$'dan başlayan yükseltmesidir.

::: corollary cor:covr-rpn (Projektif uzayın grubu) {lean="none: the proof needs that the spheres are simply connected, which this library has not stated yet"}
$n \ge 2$ için $\pi_1(\mathbb{R}P^n) \cong \mathbb{Z}/2$ olur. Üreteç, $S^n$'de bir noktadan antipodal noktasına giden bir yolun görüntüsünün sınıfıdır.
:::

::: proof
$\{ 1, -1 \}$ grubu Hausdorff uzayı $S^n$ üzerinde serbest etki eder, bu yüzden @lem:covr-finite-free gereğince bu bir örtü uzayı etkisidir. $S^n$ küresi $n \ge 2$ için basit bağlantılıdır (@prop:fgrp-sphere) ve yerel yol bağlantılıdır. @thm:covr-orbit gereğince $\pi_1(\mathbb{R}P^n) \cong \{ 1, -1 \} \cong \mathbb{Z}/2$ olur. $x$'ten $-x$'e giden bir yolun görüntüsü, $x$'ten başlayan yükseltmesi $-x$'te biten bir ilmektir, dolayısıyla $-1$'e gider.
:::

Bu, G2'nin $\pi_1(\mathbb{R}P^2)$'nin mertebesinin $2$ olduğu iddiasını ispatlar ve @prop:svk-surfaces ile uyumludur. $n = 1$ için geçersizdir, çünkü $S^1$ basit bağlantılı değildir.

## Klein şişesi ve mercek uzayları

::: example ex:covr-klein (Bir yörünge uzayı olarak Klein şişesi)
$a$ ve $b$, düzlemin şu dönüşümleri olsun:
$$ a(x, y) = (x + 1, y) , \qquad b(x, y) = (-x, y + 1) , $$ {#eq:covr-klein-maps}
ve $G$, bunların ürettiği homeomorfizmalar grubu olsun. Kısa bir hesap $b a b^{-1} = a^{-1}$ ve şunu verir:
$$ a^m b^n (x, y) = ((-1)^n x + m, y + n) \quad \text{şu değerler için: } m, n \in \mathbb{Z} . $$
Bağıntı, bir kelimedeki her $b^{\pm 1}$'i her $a^{\pm 1}$'in sağına taşımamızı sağlar. Bu yüzden $G$'nin her elemanı bir $a^m b^n$'dir ve bu dönüşümler farklıdır. $G$'deki her $g \ne 1$, her noktayı en az $1$ kadar uzağa taşır: $n \ne 0$ ise $y$'yi $n$ kadar, $n = 0$ ise $x$'i $m \ne 0$ kadar değiştirir. Demek ki yarıçapı $\frac12$ olan bir $V$ açık diski için $g V$ diski $V$ ile kesişmez ve etki bir örtü uzayı etkisidir.

$[0, 1]^2$ birim karesi her yörüngeyle kesişir ve bir yörüngeyle birden çok kez yalnızca kenarlarında kesişir. $a$ dönüşümü $(0, y)$'yi $(1, y)$'ye, $a b$ ise $(x, 0)$'ı $(1 - x, 1)$'e yapıştırır. Bunlar $K$ Klein şişesinin yapıştırmalarıdır, bu yüzden $\mathbb{R}^2 / G \cong K$ olur ve @thm:covr-orbit, $\pi_1(K) \cong G$ verir. $b a b^{-1} = a^{-1}$ bağıntısı, @prop:svk-surfaces içindeki $a b a b^{-1} = 1$ bağıntısıdır.
:::

$m \ge 2$ olsun ve $r$, $m$ ile aralarında asal bir tam sayı olsun. $\zeta = e^{2 \pi i / m}$ alın ve $S^3$'e, $|z_1|^2 + |z_2|^2 = 1$ olan $(z_1, z_2) \in \mathbb{C}^2$ çiftlerinin kümesi olarak bakın. $\mathbb{Z}/m$ devirli grubu $S^3$ üzerinde şöyle etki eder:
$$ k \cdot (z_1, z_2) = (\zeta^k z_1, \zeta^{k r} z_2) . $$ {#eq:covr-lens-action}
$L(m, r) = S^3 / (\mathbb{Z}/m)$ yörünge uzayına **mercek uzayı** (lens space) denir. $m = 2$ ve $r = 1$ için etki $x \mapsto -x$'tir ve $L(2, 1) = \mathbb{R}P^3$ olur.

::: proposition prop:covr-lens (Bir mercek uzayının grubu) {lean="none: the proof needs that the spheres are simply connected, which this library has not stated yet"}
@eq:covr-lens-action etkisi bir örtü uzayı etkisidir ve $\pi_1(L(m, r)) \cong \mathbb{Z}/m$ olur.
:::

::: proof
$k \cdot (z_1, z_2) = (z_1, z_2)$ olsun. $z_1$ ve $z_2$'den biri $0$ değildir. $z_1 \ne 0$ ise $\zeta^k = 1$ olur, yani $m$, $k$'yi böler. $z_2 \ne 0$ ise $\zeta^{k r} = 1$ olur, yani $m$, $k r$'yi böler ve $r$, $m$ ile aralarında asal olduğundan $m$, $k$'yi böler. Demek ki etki serbesttir. Grup sonludur ve $S^3$ Hausdorff'tur, bu yüzden etki bir örtü uzayı etkisidir (@lem:covr-finite-free). $S^3$ küresi basit bağlantılı ve yerel yol bağlantılıdır; @thm:covr-orbit, $\pi_1(L(m, r)) \cong \mathbb{Z}/m$ verir.
:::

Sabit bir $m$ için $L(m, r)$ mercek uzaylarının temel grubu aynıdır, ama bu uzaylar homeomorf olmak zorunda değildir. Örneğin $L(7, 1)$ ile $L(7, 2)$ homotopi denktir ama homeomorf değildir [@reidemeister1935].

::: check chk:covr-deck
1. $\pi_1(T^2) \cong \mathbb{Z}^2$ içindeki $g = (2, -1)$ sınıfı için simidin üzerindeki düzlemin $\varphi_g$ güverte dönüşümünü bulun.
2. $G = \mathbb{Z}$, $\mathbb{R}$ üzerinde $n \cdot x = 2^n x$ ile etki etsin. Bu bir örtü uzayı etkisi midir? $(0, \infty)$ üzerindeki aynı etki için ne söylenebilir?
3. $L(m, r)$ içinde okunan $t \mapsto (e^{2 \pi i t / m}, 0)$ ilmeği, @prop:covr-lens önermesindeki izomorfizma altında $\mathbb{Z}/m$'nin hangi elemanını verir?
:::
