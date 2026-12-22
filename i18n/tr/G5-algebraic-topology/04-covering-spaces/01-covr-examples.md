---
title: "Açmak"
source: content/G5-algebraic-topology/04-covering-spaces/01-covr-examples.md
source_hash: "1f48b9b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, Bölüm 2'deki çemberin üzerindeki doğru gibi başka dönüşümleri bir araya getirir. Her biri bir uzayı açıp daha basit bir uzaya dönüştürür ve ilmekler yol olur.

## Beş resim

Aşağıdaki her örnek, bir $X$ uzayı üzerine giden ve şu özelliği olan bir $p \colon \tilde{X} \to X$ dönüşümüdür. $X$'in her noktasının, $p^{-1}(U)$ ters görüntüsü açık kümelerin ayrık bir birleşimi olan bir $U$ açık komşuluğu vardır ve $p$ bu kümelerin her birini homeomorfizmayla $U$ üzerine gönderir. Kısım 4.2 bu özelliğe bir ad verir.

::: example ex:covr-line-circle (Çemberin üzerindeki doğru)
@eq:fgrp-p içindeki $p \colon \mathbb{R} \to S^1$ dönüşümü ilk örnektir. $U_+ = S^1 \setminus \{ (-1, 0) \}$ açık yayının ters görüntüsü, $k \in \mathbb{Z}$ için $(k - \frac12, k + \frac12)$ aralıklarının birleşimidir ve @prop:fgrp-homotopy-lifting önermesinin ispatı, $p$'nin bunların her biri üzerindeki tersini verir. $U_-$ yayı da aynı biçimde işler. $S^1$'in her noktasının ters görüntüsü $\mathbb{Z}$'nin bir kopyasıdır, bu yüzden $p$'nin sonsuz sayıda yaprağı vardır. @fig:covr-opening doğruyu, $x_0 = (1, 0)$'ın üzerindeki noktaları işaretlenmiş bir helis olarak çizer.
:::

::: example ex:covr-power (Çemberin kuvvet dönüşümleri)
$n \ge 1$ olsun ve çemberi birim karmaşık sayılar olarak yazın. $p_n \colon S^1 \to S^1$, $p_n(z) = z^n$ dönüşümü, çemberi kendi çevresine $n$ kez sarar (@fig:covr-zn). $U$, bir $w$ noktası çıkarılmış çember olsun. Ters görüntüsü, $z^n = w$ olan $n$ tane $z$ noktası çıkarılmış çemberdir. Bu, $n$ açık yayın ayrık birleşimidir ve $p_n$ her yayı homeomorfizmayla $U$ üzerine gönderir. Her noktanın $n$ ters görüntüsü vardır. @sec:fgrp-examples kısmındaki $\omega_1$ ilmeği, çemberin yalnızca $1/n$'lik kısmını bir kez kateden $s \mapsto e^{2\pi i s / n}$ yoluna yükselir. $\omega_n$ ilmeği $\omega_1$ ilmeğine yükselir.
:::

::: figure fig:covr-zn {fig=g5-covr-zn width=0.8}
Bir örtü olarak $z \mapsto z^3$ dönüşümü. (a) Taban çemberinin üzerinde, üç kez dolanan bir sarmal olarak çizilmiş çember. $1$'in üzerindeki üç nokta, $\zeta = e^{2 \pi i / 3}$ olmak üzere $1$, $\zeta$ ve $\zeta^2$'dir ve $U$ yayının üzerindeki açık yaylar kalın çizilmiştir. (b) Aynı dönüşüm, yukarıdan görülen üstteki çember üzerinde: çemberin her üçte biri, taban çemberinin çevresine bir kez sarılır.
:::

::: example ex:covr-plane-torus (Simidin üzerindeki düzlem)
$q \colon \mathbb{R}^2 \to T^2 = S^1 \times S^1$, $q(x, y) = (p(x), p(y))$ olsun. İki noktanın görüntüsü, ancak ve ancak noktalar $\mathbb{Z}^2$ kafesinin bir vektörü kadar ayrılıyorsa aynıdır. $U$, kenarı $1$ olan bir açık karenin, örneğin $(x_1 - \frac12, x_1 + \frac12) \times (y_1 - \frac12, y_1 + \frac12)$ karesinin görüntüsü olsun. Ters görüntüsü, karenin $\mathbb{Z}^2$ ile ötelenmişlerinin birleşimidir. Bunlar ayrıktır ve $q$ her ötelenmişi homeomorfizmayla $U$ üzerine gönderir. $q(0, 0)$'daki bir ilmek, $(0, 0)$'dan bir $(m, n)$ kafes noktasına giden bir yola yükselir ve @cor:fgrp-torus gereğince ilmeğin $\pi_1(T^2) \cong \mathbb{Z}^2$ içindeki sınıfı $(m, n)$'dir (@fig:covr-torus-plane).
:::

::: figure fig:covr-torus-plane {fig=g5-covr-torus-plane width=0.9}
Simidin üzerindeki düzlem. (a) $\mathbb{Z}^2$ kafesi ve kenarı $1$ olan karelerle düzlem. Kalın yol, simitteki bir ilmeğin $(0, 0)$'dan başlayan yükseltmesidir ve $(2, 1)$ kafes noktasında biter. (b) Aynı ilmek simitte, @fig:fgrp-torus-loops içindeki kare üzerinde çizilmiş. Köşede başlar ve biter, yol boyunca düşey kenarı bir kez geçer, bu yüzden kare onu iki parçaya keser.
:::

::: example ex:covr-sphere-projective (Projektif düzlemin üzerindeki küre)
$n \ge 1$ olsun. $\mathbb{R}P^n$ projektif uzayı, $x \mapsto -x$ ile etki eden $\{ 1, -1 \}$ grubu altında $S^n$'nin yörünge uzayıdır (@sec:spq-groups). $p \colon S^n \to \mathbb{R}P^n$ bölüm dönüşümü ve $x \in S^n$ olsun. $V = \{ y \in S^n : y \cdot x > 0 \}$ açık kümesi bir yarım küredir ve $-V$, $V$'den ayrık olan karşıt yarım küredir. $U = p(V)$ kümesi açıktır, çünkü $p$ açıktır (@prop:spq-orbit-open), ve $p^{-1}(U) = V \cup (-V)$ olur. $V$ üzerinde $p$ dönüşümü birebir, sürekli ve açıktır, bu yüzden $U$ üzerine bir homeomorfizmadır. Aynısı $-V$ üzerinde de geçerlidir. $\mathbb{R}P^n$'nin her noktasının iki ters görüntüsü vardır; bunlar bir antipodal nokta çiftidir (@fig:covr-sphere-rp2). $n = 1$ için $\mathbb{R}P^1$ bir çemberdir ve $p$, @ex:covr-power içindeki $z \mapsto z^2$ dönüşümüdür.
:::

::: figure fig:covr-sphere-rp2 {fig=g5-covr-sphere-rp2 width=0.85}
Projektif düzlemin üzerindeki küre. (a) Üç antipodal nokta çiftiyle $S^2$ küresi; her çift, merkezden geçen kesikli bir doğru parçasıyla birleştirilmiştir. Her çift $\mathbb{R}P^2$'nin tek bir noktasıdır. Kuzey kutbunun çevresindeki küçük bir $V$ kalotu ile karşıt $-V$ kalotu boyalıdır ve $p$ her birini homeomorfizmayla $\mathbb{R}P^2$'nin aynı açık kümesi üzerine gönderir. (b) Kuzey kutbundan güney kutbuna giden yarım büyük çember. Bu, $S^2$'de bir yoldur ve $\mathbb{R}P^2$'deki görüntüsü, bir ilmeğe yükselmeyen bir ilmektir.
:::

::: example ex:covr-tree (Sekiz şeklinin üzerindeki ağaç)
$\Gamma$, $F_2$'nin Cayley çizgesi ve $S^1 \vee S^1$, @ex:svk-figure-eight içindeki, $x_0$'da $a$ ve $b$ ilmekleri olan sekiz şekli olsun. @sec:svk-graphs kısmındaki $p \colon \Gamma \to S^1 \vee S^1$ dönüşümü her köşeyi $x_0$'a gönderir, $a$ etiketli her ayrıtı $a$ çemberinin çevresinde bir kez, $b$ etiketli her ayrıtı $b$ çemberinin çevresinde bir kez dolandırır. $U$, $S^1 \vee S^1$'in, çemberler boyunca $x_0$'a uzaklığı $\frac12$'den küçük olan noktalarının açık kümesi, yani $x_0$'ın açık yıldızı olsun. Bu, dört kollu bir artı işaretidir. Ters görüntüsü, $\Gamma$'nın köşelerinin açık yıldızlarının birleşimidir. Bunlar ayrık artı işaretleridir ve $p$ her birini homeomorfizmayla $U$ üzerine gönderir. $a$ ve $b$ ile yazılmış bir kelime, $1$'den başlayıp onu okuyan yürüyüşe yükselir ve yürüyüş, ancak ve ancak kelime $1$'e indirgeniyorsa kapalıdır (@fig:covr-tree).
:::

::: figure fig:covr-tree {fig=g5-covr-tree width=0.95}
Sekiz şeklinin üzerindeki ağaç. (a) $F_2$'nin $\Gamma$ Cayley çizgesi, $4$ derinliğine kadar; yatay ayrıtlar $a$, düşey ayrıtlar $b$ etiketlidir. $1$'den başlayan kalın yürüyüş $a b a^{-1} b^{-1}$ kelimesini okur ve $1$'de değil, $a b a^{-1} b^{-1}$ köşesinde biter. (b) $x_0$'da $a$ ve $b$ ilmekleriyle sekiz şekli ve $x_0$'ın kalın çizilmiş $U$ açık yıldızı: $x_0$'ın karşısındaki iki noktası çıkarılmış sekiz şekli.
:::

## Yörünge uzayları

Örneklerin her birinde bir grup bir uzay üzerinde etki eder ve $p$, yörünge uzayı üzerine giden dönüşümdür. G1'den hatırlayın: bir $G$ grubu bir $Y$ uzayı üzerinde homeomorfizmalarla etki ettiğinde $Y / G$ yörünge uzayı, bölüm topolojisiyle birlikte yörüngelerin kümesidir (@def:spq-orbit-space).

- $\mathbb{Z}$ grubu $\mathbb{R}$ üzerinde $n \cdot x = x + n$ ile etki eder ve $\mathbb{R} / \mathbb{Z}$ çemberdir (@ex:spq-r-mod-z).
- $\mathbb{Z}^2$ grubu $\mathbb{R}^2$ üzerinde ötelemelerle etki eder ve $\mathbb{R}^2 / \mathbb{Z}^2$ simittir.
- $\{ 1, -1 \}$ grubu $S^n$ üzerinde etki eder ve $S^n / \{ \pm 1 \}$, $\mathbb{R}P^n$'dir.

$z \mapsto z^n$ kuvvet dönüşümü, çarpmayla etki eden $n$. dereceden birim köklerin yörünge dönüşümüdür. Ağaç ise $\Gamma$ üzerinde soldan çarpmayla etki eden $F_2$'nin yörünge dönüşümüdür (@sec:covr-deck).

Her durumda her $y$ noktasının, $g V$ görüntüleri ikişer ikişer ayrık olan bir $V$ komşuluğu vardır; düzlemde kenarı $1$ olan bir açık kare böyledir. O zaman $g V$ görüntüleri, $p(V)$'nin üzerindeki yapraklardır.

::: check chk:covr-examples
1. $z \mapsto z^3$ dönüşümü altında $-1$'in üç ters görüntüsünü ve $\omega_2$ ilmeğinin bu dönüşüm altında $1$'den başlayan yükseltmesini yazın. Yükseltme bir ilmek midir?
2. @ex:covr-plane-torus içinde, simidin $s \mapsto (\omega_3(s), \omega_{-1}(s))$ ilmeğinin $(0, 0)$'dan başlayan yükseltmesinin bitiş noktasını bulun.
3. @ex:covr-tree içindeki ağaçta hangi indirgenmiş kelimenin yürüyüşü, $a b b^{-1} a b$ yürüyüşünün ulaştığı köşede biter?
:::
