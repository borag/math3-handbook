---
title: "Çember"
source: content/G5-algebraic-topology/02-fundamental-group/05-fgrp-circle.md
source_hash: "d327a0f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım $\pi_1(S^1) \cong \mathbb{Z}$ olduğunu ispatlar. Çemberdeki bir ilmeği, gerçek doğru üzerinde hareket eden bir nokta izler. İlmek, bu noktanın yer değiştirmesi kadar kez dolanmıştır. Araç, yolların ve homotopilerin doğruya yükseltilmesidir. Çember tamamlanınca çarpım kuralı simidi verir. Kısım, bir çokgen ilmeğin derecesini hesaplayan iki programla biter.

## Gerçek doğruya yükseltmeler

Şu dönüşümü alın:
$$ p \colon \mathbb{R} \to S^1 , \qquad p(x) = (\cos 2\pi x, \sin 2\pi x) . $$ {#eq:fgrp-p}
$I$ üzerinde bu, @sec:fgrp-examples kısmındaki $\omega_1$ ilmeğidir. $p(x) = p(y)$ ancak ve ancak $x - y$ bir tam sayı ise geçerlidir. @fig:fgrp-helix, $\mathbb{R}$'yi $\mathbb{R}^3$'teki $x \mapsto (\cos 2\pi x, \sin 2\pi x, x)$ helisi olarak, $p$'yi de çemberin düzlemine izdüşüm olarak çizer. Bir $f \colon Z \to S^1$ dönüşümünün yükseltmesi, $p \circ \tilde{f} = f$ olan bir $\tilde{f} \colon Z \to \mathbb{R}$ dönüşümüdür.

::: figure fig:fgrp-helix {fig=g5-fgrp-helix width=0.85}
Çemberin üzerinde bir helis olarak çizilen gerçek doğru; $p$ dümdüz aşağı izdüşümdür. $S^1$'de $(1, 0)$ noktasında, iki kez dolanan bir $f$ ilmeği ve onun helisin $0$ noktasından başlayan $\tilde{f}$ yükseltmesi. Yükseltme, iki tur yukarıdaki $2$ noktasında biter. Bu yüzden $f$'nin derecesi $2$'dir.
:::

::: lemma lem:fgrp-unique-lift (Yükseltmelerin tekliği)
$Z$ bağlantılı bir uzay olsun ve $u, v \colon Z \to \mathbb{R}$ aynı $f \colon Z \to S^1$ dönüşümünün iki yükseltmesi olsun. O zaman $u - v$ sabit bir tam sayıdır. $u$ ile $v$ bir noktada aynı değeri alırsa $u = v$ olur.
:::

::: proof
Her $z$ için $p(u(z)) = p(v(z))$ olur, dolayısıyla $u(z) - v(z)$ bir tam sayıdır. $n$, bunun bir $z_0$ noktasındaki değeri olsun. $u - v = n$ olan küme, $(n - \frac12, n + \frac12)$ açık aralığının sürekli $u - v$ dönüşümü altındaki ters görüntüsüdür, bu yüzden açıktır. Aynı zamanda $[n - \frac12, n + \frac12]$ kapalı aralığının ters görüntüsüdür, bu yüzden kapalıdır. Boş değildir, dolayısıyla @prop:tcon-clopen gereğince $Z$'dir.
:::

::: lean lem:fgrp-unique-lift
:::

Önce karenin dönüşümlerini, küçük karelerden oluşan bir ızgara üzerinde yükseltiriz. Yollar bu durumda özel bir hâldir.

::: proposition prop:fgrp-homotopy-lifting (Homotopi yükseltme)
$F \colon I \times I \to S^1$ bir dönüşüm olsun ve $\tilde{x}_0 \in \mathbb{R}$, $p(\tilde{x}_0) = F(0, 0)$ koşulunu sağlasın. $F$'nin $\tilde{F}(0, 0) = \tilde{x}_0$ olan tek bir $\tilde{F} \colon I \times I \to \mathbb{R}$ yükseltmesi vardır.
:::

::: proof
$I \times I$ bağlantılı olduğundan teklik @lem:fgrp-unique-lift sonucudur. Varlık için: $U_+ = S^1 \setminus \{ (-1, 0) \}$ ve $U_- = S^1 \setminus \{ (1, 0) \}$ açık yayları çemberi örter. $p^{-1}(U_+)$ ters görüntüsü, $k \in \mathbb{Z}$ için $(k - \frac12, k + \frac12)$ ayrık açık aralıklarının birleşimidir. Bunların her birinde $p$, $U_+$ üzerine birebir örten bir dönüşümdür ve sürekli tersi $(x, y) \mapsto k + \operatorname{atan2}(y, x) / 2\pi$'dir. Aynısı $U_-$ için $(k, k + 1)$ aralıkları ve $(x, y) \mapsto k + \frac12 + \operatorname{atan2}(-y, -x) / 2\pi$ tersiyle geçerlidir.

$F^{-1}(U_+)$ ve $F^{-1}(U_-)$ kümeleri kompakt karenin bir açık örtüsünü oluşturur. @thm:cpt-lebesgue-number gereğince, $F$'nin her $S_{ij} = [\frac{i}{N}, \frac{i+1}{N}] \times [\frac{j}{N}, \frac{j+1}{N}]$ küçük karesini $U_+$ içine ya da $U_-$ içine gönderdiği bir $N$ vardır. Küçük kareleri birer birer, satır satır yükseltiriz: önce $i = 0, 1, \dots, N - 1$ ile $j = 0$, sonra $j = 1$, ve böyle devam eder (@fig:fgrp-lifting-square).

$A$, tamamlanmış karelerin birleşimi olsun; $A$ üzerinde sürekli olan ve $\tilde{F}(0, 0) = \tilde{x}_0$ koşulunu sağlayan bir $\tilde{F}$ yükseltmesi bulunsun. $S = S_{ij}$ sıradaki kare olsun ve $F(S) \subseteq U$ olsun; burada $U$, $U_+$ ya da $U_-$'dir. $S \cap A$ kümesi $S$'nin alt kenarı, sol kenarı ya da bu ikisinin birleşimidir, dolayısıyla bağlantılıdır. $\tilde{F}$ altındaki görüntüsü bağlantılıdır ve $p^{-1}(U)$ içindedir, bu yüzden ayrık açık aralıklardan birinin içindedir; bu aralığa $J$ deyin. İlk kare için $A$ boştur ve $J$, $\tilde{x}_0$'ı içeren aralıktır. $\ell_J \colon U \to J$, $p$'nin $J$ üzerindeki tersi olsun ve $S$ üzerinde $\tilde{F} = \ell_J \circ F$ alın. $S \cap A$ üzerinde eski ve yeni değerler, aynı noktanın $J$ içindeki yükseltmeleridir ve $p$, $J$ üzerinde birebirdir. Bu yüzden değerler aynıdır. Hem $A$ hem $S$ kapalıdır, dolayısıyla @thm:tmap-pasting gereğince $\tilde{F}$, $A \cup S$ üzerinde süreklidir. $N^2$ adım sonra $\tilde{F}$ bütün kare üzerinde tanımlıdır.
:::

::: lean prop:fgrp-homotopy-lifting
:::

::: figure fig:fgrp-lifting-square {fig=g5-fgrp-lifting-square width=0.9}
Bir ızgara üzerinde homotopi yükseltme. (a) $4 \times 4$ küçük kareye bölünmüş ve yükseltme sırasıyla numaralanmış $I \times I$ karesi. Gölgeli kareler tamamlanmıştır. Sırada $7$ numaralı kare, yani $S_{21}$ vardır; alt ve sol kenarları zaten yükseltilmiştir. (b) $F$, $S_{21}$'i $U_+$ yayına gönderir. $U_+$ üzerinde doğru ayrık aralıklara ayrılır ve karenin yükseltmesi, alt ve sol kenarlarının yükseltmesini içeren aralığa gider.
:::

::: proposition prop:fgrp-path-lifting (Yol yükseltme)
$f \colon I \to S^1$ bir yol olsun ve $\tilde{x}_0 \in \mathbb{R}$, $p(\tilde{x}_0) = f(0)$ koşulunu sağlasın. $f$'nin $\tilde{f}(0) = \tilde{x}_0$ olan tek bir $\tilde{f} \colon I \to \mathbb{R}$ yükseltmesi vardır.
:::

::: proof
$F(s, t) = f(s)$ alın; bu, $F(0, 0) = p(\tilde{x}_0)$ olan bir $I \times I \to S^1$ dönüşümüdür. @prop:fgrp-homotopy-lifting gereğince $\tilde{F}(0, 0) = \tilde{x}_0$ olan bir $\tilde{F}$ yükseltmesi vardır. O zaman $\tilde{f}(s) = \tilde{F}(s, 0)$, $f$'nin $\tilde{f}(0) = \tilde{x}_0$ olan bir yükseltmesidir. $I$ bağlantılı olduğundan @lem:fgrp-unique-lift gereğince başka yükseltme yoktur.
:::

::: lean prop:fgrp-path-lifting
:::

## Derece

::: definition def:fgrp-loop-degree (Çemberdeki bir ilmeğin derecesi)
$f$, $S^1$'de bir ilmek ve $\tilde{f}$, $f$'nin bir yükseltmesi olsun. $\deg f = \tilde{f}(1) - \tilde{f}(0)$ sayısına, çemberdeki $f$ için **ilmeğin derecesi** (degree of a loop) denir.
:::

::: lean def:fgrp-loop-degree
:::

$p(\tilde{f}(1)) = f(1) = f(0) = p(\tilde{f}(0))$ olduğundan $\deg f$ sayısı bir tam sayıdır. İki yükseltme bir sabitle ayrıldığından (@lem:fgrp-unique-lift) yükseltmeye bağlı değildir. @eq:fgrp-omega içindeki ilmekler için $s \mapsto n s$, $\omega_n$'nin bir yükseltmesidir, bu yüzden $\deg \omega_n = n$ olur. @fig:fgrp-helix içindeki ilmeğin derecesi $2$'dir.

::: lemma lem:fgrp-degree-homotopy (İlmekler üzerinden homotopi) {lean="none: this library has not stated it yet"}
$F \colon I \times I \to S^1$, her $t$ için $F(0, t) = F(1, t)$ olan bir dönüşüm olsun. O zaman $F(\cdot, 0)$ ve $F(\cdot, 1)$ ilmeklerinin derecesi aynıdır.
:::

::: proof
$\tilde{F}$, $F$'nin @prop:fgrp-homotopy-lifting ile elde edilen bir yükseltmesi olsun. Her $t$ için $s \mapsto \tilde{F}(s, t)$ yolu $F(\cdot, t)$ ilmeğini yükseltir, bu yüzden bu ilmeğin derecesi $\tilde{F}(1, t) - \tilde{F}(0, t)$'dir. Bu, $t$'ye sürekli bağlı bir tam sayıdır. Dolayısıyla @lem:fgrp-unique-lift ispatındaki argüman gereğince bağlantılı $I$ uzayı üzerinde sabittir.
:::

Lemmada taban noktası hareket edebilir. Bu yüzden homotop iki $S^1 \to S^1$ dönüşümü aynı dereceli ilmekler verir ve bir $g \colon S^1 \to S^1$ dönüşümünün derecesinden söz ederiz: bu, $g \circ \omega_1$ ilmeğinin derecesidir.

::: theorem thm:fgrp-circle (Çemberin temel grubu)
$[f] \mapsto \deg f$ kuralı bir $\deg \colon \pi_1(S^1, (1, 0)) \to \mathbb{Z}$ izomorfizmasıdır. $[\omega_n]$'yi $n$'ye gönderir.
:::

::: proof
$(1, 0)$'daki ilmekler arasındaki bir yol homotopisi @lem:fgrp-degree-homotopy lemmasının koşulunu sağlar. Bu yüzden $\deg$, sınıflar üzerinde iyi tanımlıdır. $f$ ve $g$, $(1, 0)$'da ilmekler olsun ve $\tilde{f}$ ile $\tilde{g}$, bunların $0$'dan başlayan yükseltmeleri olsun. O zaman $\tilde{f}(1) = \deg f$ bir tam sayıdır. $s \le \frac12$ için $\tilde{f}(2s)$'ye, $s \ge \frac12$ için $\deg f + \tilde{g}(2s - 1)$'e eşit olan yol süreklidir ve $p(\deg f + x) = p(x)$ olduğundan $f \cdot g$'yi yükseltir. Bu yol $\deg f + \deg g$'de biter, dolayısıyla $\deg$ bir homomorfizmadır. $\deg \omega_n = n$ olduğundan örtendir. $\deg f = 0$ olsun. O zaman $\tilde{f}$, $\mathbb{R}$'de $0$'daki bir ilmektir ve $H(s, t) = (1 - t) \tilde{f}(s)$, $\tilde{f}$'den sabit ilmeğe bir yol homotopisidir. Demek ki $p \circ H$, $f$'den $c_{(1, 0)}$'a bir yol homotopisidir ve çekirdek aşikârdır.
:::

::: lean thm:fgrp-circle
:::

@thm:fgrp-basepoint gereğince çemberin her noktasındaki grup $\mathbb{Z}$'dir, dolayısıyla $S^1$ basit bağlantılı değildir. @cor:fgrp-contractible gereğince büzülebilir de değildir ve bu, Bölüm 1'in bir iddiasını karara bağlar. Demek ki @ex:htpy-letters örneğindeki, O gibi çember harfleri büzülebilir değildir ve $S^1$'in birim dönüşümü sıfıra homotop değildir. $x \mapsto x / |x|$ radyal retraksiyonu, $\mathbb{R}^2 \setminus \{ 0 \}$'dan $S^1$'e bir homotopi denkliğidir (@prop:htpy-punctured-space), bu yüzden $\pi_1(\mathbb{R}^2 \setminus \{ 0 \}) \cong \mathbb{Z}$ olur. $\mathbb{R}^2 \setminus \{ 0 \}$'daki bir $\gamma$ ilmeği için $\deg(\gamma / |\gamma|)$ sayısına $\gamma$'nın $0$ etrafındaki derecesi deriz ve bunu $\deg \gamma$ ile yazarız.

## Çemberin dönüşümleri

::: example ex:fgrp-semicircles (İki yarım çember)
$u(s) = (\cos \pi s, \sin \pi s)$ ve $l(s) = (\cos \pi s, -\sin \pi s)$, $S^1$'in üst ve alt yarısı olsun; ikisi de $(1, 0)$'dan $(-1, 0)$'a gider. $\mathbb{R}^2$'de doğru homotopisiyle yol homotopturlar. $S^1$'de ise değildirler. $u \simeq_p l$ olsaydı, @lem:fgrp-product-classes ve @prop:fgrp-path-laws gereğince $u \cdot \bar{l} \simeq_p l \cdot \bar{l} \simeq_p c_{(1, 0)}$ olurdu. Ama $u \cdot \bar{l}$, $(1, 0)$'da, yükseltmesi $s \mapsto s$ olan bir ilmektir: $[0, \frac12]$ üzerinde $p(s)$'dir ve $[\frac12, 1]$ üzerinde $\bar{l}(2s - 1) = l(2 - 2s) = (\cos 2\pi s, \sin 2\pi s) = p(s)$'dir. Demek ki $\deg(u \cdot \bar{l}) = 1 \ne 0$ olur. Aynısı $\mathbb{R}^2 \setminus \{ 0 \}$'da da geçerlidir, çünkü radyal retraksiyon bu uzayı $S^1$ üzerine gönderir ve $u$ ile $l$'yi sabit tutar. Doğru homotopisi $s = \frac12$, $t = \frac12$'de $0$'dan geçer ve $u$'dan $l$'ye giden hiçbir yol homotopisi $0$'dan kaçınamaz.
:::

::: example ex:fgrp-circle-maps (Dönmeler ve yansıma)
$\tau(x, y) = (x, -y)$, $S^1$'in $x$ eksenine göre yansıması olsun. $(1, 0)$'ı sabit tutar ve $\tau \circ \omega_n = \omega_{-n}$ olur, dolayısıyla $\tau_*$, $\pi_1(S^1, (1, 0)) \cong \mathbb{Z}$ üzerinde $-1$ ile çarpmadır. $\alpha$ açısıyla $\mathrm{rot}_\alpha$ dönmesi, $(z, t) \mapsto \mathrm{rot}_{t\alpha}(z)$ homotopisiyle $\mathrm{id}_{S^1}$'e homotoptur. $(1, 0)$'ın izlediği yol bir $h$ yayıdır ve @thm:fgrp-homotopy-invariance teoreminin 1. maddesi $(\mathrm{rot}_\alpha)_* = \beta_h$ verir. $d$, $h$ yolunun bir yükseltmesinin değişimi olsun. $\bar{h} \cdot f \cdot h$'nin bir yükseltmesi önce $-d$, sonra $\deg f$, sonra $d$ kadar ilerler. Bu yüzden $\beta_h[f]$'nin derecesi $[f]$'nin derecesidir. Demek ki her dönmenin derecesi $1$, $\tau$'nun derecesi $-1$'dir. Böylece $\tau$ bir dönmeye homotop değildir. $z \mapsto -z$ antipodal dönüşümü $\pi$ açısıyla dönmedir, bu yüzden $S^1$ üzerinde birim dönüşüme homotoptur.
:::

::: proposition prop:fgrp-circle-classes (Homotopi farkıyla çemberin dönüşümleri) {lean="none: Mathlib has the winding number of a loop, but not the degree of a map of the circle"}
İki $S^1 \to S^1$ dönüşümü ancak ve ancak dereceleri aynıysa homotoptur. Demek ki derece, homotopi sınıflarının $[S^1, S^1]$ kümesinden $\mathbb{Z}$ üzerine birebir örten bir dönüşümdür ve $n$ dereceli sınıf $z \mapsto z^n$ dönüşümünü içerir.
:::

::: proof
@lem:fgrp-degree-homotopy ve ondan sonraki açıklama gereğince homotop dönüşümlerin derecesi aynıdır. Tersine, $g$'nin derecesi $n$ olsun ve $\tilde{f}$, $g \circ \omega_1$'in bir yükseltmesi olsun; $\tilde{f}(0) = x_0$ ve dolayısıyla $\tilde{f}(1) = x_0 + n$ olsun. Şunu tanımlayın:
$$ H(s, t) = p \bigl( (1 - t) \tilde{f}(s) + t (x_0 + n s) \bigr) . $$
O zaman $H(0, t) = p(x_0)$ ve $H(1, t) = p(x_0 + n) = p(x_0)$ olur, dolayısıyla her $H(\cdot, t)$ bir ilmektir. $\omega_1 \times \mathrm{id}_I \colon I \times I \to S^1 \times I$ dönüşümü süreklidir, örtendir ve kompakt bir uzaydan Hausdorff bir uzaya gider. Bu yüzden kapalıdır (@thm:tcpt-homeomorphism) ve bir bölüm dönüşümüdür (@prop:spq-closed-surjection). Yalnızca $(0, t)$'yi $(1, t)$'ye yapıştırır ve $H$ bu noktalarda aynı değeri alır. Böylece @thm:spq-quotient-universal gereğince $H$, $S^1 \times I$ üzerinde bir homotopi verir. Bu homotopi $g$'den $z \mapsto \mathrm{rot}_{2\pi x_0}(z^n)$ dönüşümüne gider; bu dönüşüm de dönmeyi geri çevirerek $z \mapsto z^n$'ye homotoptur. Demek ki $n$ dereceli her dönüşüm, derecesi $n$ olan $z \mapsto z^n$'ye homotoptur (@exr:fgrp-power-degree).
:::

Bu, Bölüm 1'deki $[S^1, S^1]$ kümesini hesaplar. Her $S^1 \to S^1$ dönüşümü, $z \mapsto z^n$ dönüşümlerinden tek birine homotoptur. Derece, bileşkeyi çarpmaya çevirir. $f$'nin derecesi $m$ ve $g$'nin derecesi $n$ olsun. O zaman $f$, $z \mapsto z^m$'ye ve $g$, $z \mapsto z^n$'ye homotoptur. Bu yüzden @prop:htpy-composition gereğince $g \circ f$, $z \mapsto (z^m)^n = z^{mn}$'ye homotoptur ve $\deg(g \circ f) = m n$ olur. Bir $f$ homeomorfizması için bu, $\deg f \cdot \deg f^{-1} = \deg \mathrm{id} = 1$ verir, dolayısıyla $f$'nin derecesi $1$ ya da $-1$'dir.

## Simit

::: corollary cor:fgrp-torus (Simidin temel grubu) {lean="none: the proof needs the fundamental group of a product, which this library has not stated yet"}
$x_0 = ((1, 0), (1, 0))$ olsun. O zaman $\pi_1(T^2, x_0) \cong \mathbb{Z}^2$ olur ve $(\omega_m, \omega_n)$ ilmeğinin sınıfı $(m, n)$'ye karşılık gelir. @ex:fgrp-torus-loops örneğindeki $a$ ve $b$ ilmekleri $(1, 0)$ ve $(0, 1)$ üreteçlerini verir.
:::

::: proof
G1 gereğince $T^2 \cong S^1 \times S^1$ olur. @prop:fgrp-product önermesini ve her çarpanda @thm:fgrp-circle teoremini uygulayın.
:::

Bu, @fig:fgrp-opening ile sorulan soruyu yanıtlar. $[a] \ne 1$ olduğundan $a$ meridyeni bir noktaya büzülmez ve $[a] \ne [b]$ olduğundan, taban noktası sabitken $b$ boylamına deforme olmaz. $x_0$'daki bir ilmek, ancak ve ancak iki koordinatının dereceleri $1$ ve $0$ ise $a$'ya yol homotoptur.

Grup değişmelidir, bu yüzden $a \cdot b \simeq_p b \cdot a$ olur. @fig:fgrp-torus-loops bir yol homotopisini gösteriyor. $q \colon I^2 \to T^2$, $q(s, t) = (p(s), p(t))$, karenin bölüm dönüşümü olsun. Alt ve üst kenarları $a$'ya, sol ve sağ kenarları $b$'ye gönderir. Demek ki $a \cdot b$, $q$'nun alt kenar boyunca ve sağ kenardan yukarı giden yola uygulanmasıdır. $b \cdot a$ ise $q$'nun sol kenardan yukarı ve üst kenar boyunca giden yola uygulanmasıdır. İki yol da dışbükey karede $(0, 0)$'dan $(1, 1)$'e gider. Bu yüzden orada yol homotopturlar ve $q$ bu homotopiyi $T^2$'ye taşır.

::: figure fig:fgrp-torus-loops {fig=g5-fgrp-torus-loops width=0.85}
Simitte $a b = b a$ bağıntısı. (a) $a b a^{-1} b^{-1}$ kelimesiyle simidin karesi ve alt kenar boyunca, sonra sağ kenardan yukarı giden yol; bu, $a \cdot b$'dir. (b) Sol kenardan yukarı, sonra üst kenar boyunca giden yol; bu, $b \cdot a$'dır. (c) Aralarındaki doğru homotopisinin yolları; bunlar köşegenden geçerek kareyi süpürür.
:::

::: example ex:fgrp-solid-torus (Dolu simit)
Dolu simit $D^2 \times S^1$'dir, yani @fig:fgrp-opening içindeki çöreğin içiyle birlikte kendisidir. @prop:fgrp-product, @ex:fgrp-convex ve @thm:fgrp-circle gereğince $x_0 = ((1, 0), (1, 0))$'daki grubu $\{ 0 \} \times \mathbb{Z} \cong \mathbb{Z}$'ye izomorftur. $S^1 \times S^1$ simidi onun sınırıdır ve içerme dönüşümü $i = j \times \mathrm{id}$'dir; burada $j \colon S^1 \to D^2$ içerme dönüşümüdür. $j_*$ aşikâr olduğundan @prop:fgrp-product önermesindeki izomorfizmalar $i_*$'ı $\mathbb{Z}^2$'den $\mathbb{Z}$'ye giden $(m, n) \mapsto n$ homomorfizmasına çevirir. Demek ki $a$ meridyeni, $D^2 \times \{ (1, 0) \}$ diskini sınırladığı için dolu simitte bir noktaya büzülür, ama $b$ boylamı büzülmez. Simidin bir ilmeği, ancak ve ancak ikinci koordinatının derecesi $0$ ise dolu simitte büzülür. $i_*$ birebir olmadığından, @sec:fgrp-functor kısmındaki retraktlarla ilgili açıklama gereğince sınır simidi, dolu simidin bir retraktı değildir.
:::

::: example ex:fgrp-figure-eight (Sekiz şekli basit bağlantılı değildir)
$X = S^1 \vee S^1$, @def:spq-wedge tanımındaki sekiz şekli ve $x_0$ kama noktası olsun. $a$ ve $b$, $x_0$'da, birinci ve ikinci çemberin çevresinde bir kez dolanan ilmekler olsun. $r_1 \colon X \to S^1$, $x_0 = (1, 0)$ olacak biçimde $S^1$ olarak okunan birinci çember üzerinde birim dönüşüm, ikincisi üzerinde sabit $x_0$ dönüşümü olsun. İki çember $X$'te kapalıdır ve $r_1$ her birinin üzerinde süreklidir. Bu yüzden $r_1$, @thm:tmap-pasting gereğince süreklidir. $r_2$'yi aynı biçimde tanımlayın. $\pi_1(X, x_0)$'dan $\mathbb{Z}^2$'ye giden $\gamma \mapsto ((r_1)_* \gamma, (r_2)_* \gamma)$ homomorfizması $[a]$'yı $(1, 0)$'a ve $[b]$'yi $(0, 1)$'e gönderir, dolayısıyla örtendir. Böylece $\pi_1(X, x_0)$ aşikâr değildir. $\mathbb{Z}$'ye izomorf da değildir, çünkü devirli bir grubun görüntüsü devirlidir ve $\mathbb{Z}^2$ devirli değildir. @thm:fgrp-homotopy-invariance gereğince, ikisi de büzülebilir olmayan sekiz şekli ile çemberin homotopi tipleri farklıdır. Demek ki nokta, çember ve sekiz şekli üç farklı sınıftadır ve @ex:htpy-letters örneğindeki harfler tam üç homotopi tipine ayrılır. Bölüm 3, $[a][b] \ne [b][a]$ olduğunu gösterir, dolayısıyla bu homomorfizma birebir değildir.
:::

## Çokgen ilmekler

Bir çokgen ilmek, $\mathbb{R}^2$'deki $v_0, v_1, \dots, v_{m-1}$ köşeleriyle verilir. $v_m = v_0$ olmak üzere $v_k$'dan $v_{k+1}$'e giden kenarlar boyunca, her kenarı eşit sürede gider. Hiçbir kenarın $0$'dan geçmediğini varsayarız. $u = (u_1, u_2)$ ve $v = (v_1, v_2)$ noktaları için şunu tanımlayın:
$$ \sigma(u, v) = \operatorname{atan2}(u_1 v_2 - u_2 v_1, \ u_1 v_1 + u_2 v_2) \in (-\pi, \pi) , $$ {#eq:fgrp-step}
yani $u$'nun yönünden $v$'nin yönüne işaretli açıyı. Burada $\operatorname{atan2}(y, x)$, $(x, y)$ noktasının $(-\pi, \pi]$ içindeki açısıdır. $\pi$ değeri ortaya çıkmaz, çünkü bu durumda $0$ kenarın üzerinde olurdu.

$u$'dan $v$'ye giden bir kenar boyunca hareket eden noktanın açısı tam olarak $\sigma(u, v)$ kadar değişir. $u$ ve $v$'den geçen doğru $0$'dan geçmiyorsa kenar, $0$'dan geçen bir doğrunun sınırladığı bir açık yarı düzlemdedir. O zaman kenarın yönleri açık bir yarım çemberdedir ve bir yükseltme, $u$'dan $v$'ye işaretli açı kadar ilerler; bu açının büyüklüğü $\pi$'den küçüktür. Doğru $0$'dan geçiyorsa $u$ ile $v$ aynı yönü gösterir ve hem değişim hem de $\sigma(u, v)$ $0$'dır. Kenarlar üzerinden toplamak şunu verir:
$$ \deg = \frac{1}{2\pi} \sum_{k=0}^{m-1} \sigma(v_k, v_{k+1}) . $$ {#eq:fgrp-angle-sum}

::: algorithm alg:fgrp-winding (Açı adımlarıyla derece)
1. girdi: hiçbir kenarı $0$'dan geçmeyen bir çokgen ilmeğin $v_0, \dots, v_{m-1}$ köşeleri
2. $S \leftarrow 0$
3. $k = 0, 1, \dots, m - 1$ için: $v_m = v_0$ olmak üzere $S \leftarrow S + \sigma(v_k, v_{k+1})$
4. $S / 2\pi$'ye en yakın tam sayıyı döndürün
:::

`examples/G5/winding/winding.go` dosyasındaki `Steps` fonksiyonu bu algoritmayı izler. Kayan noktalı hesapta $S$ toplamı $2\pi$'nin bir katına yakındır ve 4. adım yuvarlar. Testler, $S$ ile $2\pi \deg$ arasındaki farkın en çok $10^{-9}$ olduğunu kontrol eder.

İkinci bir yöntem, bir ışının kesişmelerini sayar. İlmeğin bir yükseltmesi bir $\tilde{x}_0$ sayısından $\tilde{x}_0 + \deg$'e gider. Bu yüzden tam sayılardan yukarı doğru geçişlerinin sayısı, aşağı doğru geçişlerinin sayısından $\deg$ fazladır. Yükseltme, ancak ve ancak hareket eden nokta pozitif $x$ eksenini kestiğinde bir tam sayıdan geçer; nokta ekseni saat yönünün tersine keserse geçiş yukarı doğrudur. Eksen üzerindeki bir köşe eksenin üstünde sayılır, böylece her geçiş bir kez sayılır.

::: algorithm alg:fgrp-crossing (İşaretli kesişmelerle derece)
1. girdi: hiçbir kenarı $0$'dan geçmeyen bir çokgen ilmeğin $v_0, \dots, v_{m-1}$ köşeleri
2. $D \leftarrow 0$
3. $u$'dan $v$'ye giden her kenar için: $u_2 < 0 \le v_2$ ya da $v_2 < 0 \le u_2$ ise $x = u_1 - u_2 (v_1 - u_1) / (v_2 - u_2)$ olsun; bu, kenarın $x$ ekseniyle kesiştiği noktadır
4. $x > 0$ ise, $D$'ye $u_2 < 0 \le v_2$ olduğunda $+1$, $v_2 < 0 \le u_2$ olduğunda $-1$ ekleyin
5. $D$'yi döndürün
:::

Aynı dosyadaki `Crossings` fonksiyonu bunu izler ve `Signs` iki sayıyı döndürür. İki yöntem de $m$ ile orantılı süre alır. İkincisi açı ve yuvarlama kullanmaz; her kenar için yalnızca karşılaştırmalar, bir çarpma ve bir bölme kullanır.

::: example ex:fgrp-pentagram (Beş köşeli yıldız)
$k = 0, \dots, 4$ için $\phi_k = \frac{\pi}{2} + \frac{4\pi}{5} k$ olmak üzere beş $(\cos \phi_k, \sin \phi_k)$ noktasını alın ve bu sırayla birleştirin (@fig:fgrp-winding). Her adım $\sigma = \frac{4\pi}{5}$ kadar döner, bu yüzden toplam $4\pi$ ve derece $2$'dir. Pozitif $x$ ekseni yukarı doğru iki kez kesilir, aşağı doğru hiç kesilmez, dolayısıyla sayım da $2$'dir. Paketin testleri bu sayıları kontrol eder. $0$'ı çevreleyen bir kareyi (derece $1$), iki kez dolaşılan aynı kareyi (derece $2$) ve $0$'ı içermeyen bir kareyi (derece $0$) de kontrol ederler. $\omega_3$ ve $\omega_{-2}$ ilmeklerinin çokgenleri $3$ ve $-2$ derecelerini verir. $1000$ rastgele çokgende iki yöntem uyuşur. $0$'daki bir köşe hata olarak bildirilir. İlmeğin pozitif eksene değip geri döndüğü bir köşe ya bir yukarı ve bir aşağı kesişme verir ya da hiç kesişme vermez.
:::

::: figure fig:fgrp-winding {fig=g5-fgrp-winding width=0.6}
Orijinin etrafında bir çokgen ilmek olarak beş köşeli yıldız. Gri yaylar, her biri $\frac{4\pi}{5}$ olan ve toplamı $4\pi$ eden beş açı adımını gösterir. Pozitif $x$ ekseni boyunca giden kesikli ışın iki kez, ikisinde de yukarı doğru kesilir. Derece $2$'dir.
:::

Sayım ışına bağlı değildir. Düzlemin bir dönmesi, hareket eden noktanın açısına bir sabit ekler. Bu yüzden dereceyi değiştirmez ve $0$'dan çıkan herhangi bir ışını pozitif $x$ eksenine çevirir.

::: example ex:fgrp-convex-polygon (Dışbükey çokgenler)
$v_0, \dots, v_{m-1}$, dışbükey bir $Q$ çokgeninin saat yönünün tersine sıralanmış köşeleri olsun. Önce $0$, $Q$'nun içinde olsun. O zaman $0$ her kenarın solundadır. Bu yüzden $u$'dan $v$'ye giden her kenar için $u_1 v_2 - u_2 v_1 > 0$ olur ve her $\sigma(u, v)$ adımı $(0, \pi)$ içindedir. $0$'dan çıkan bir ışın $Q$'nun sınırıyla tek bir noktada kesişir. Sınırla $b$'de ve daha uzaktaki bir $b'$ noktasında kesişseydi, $b'$ ile $0$ çevresindeki küçük bir diskin dışbükey örtüsü, $b$ çevresinde bir disk içerirdi. Demek ki ışın ilmeği bir kez keser; adımlar pozitif olduğundan bu kesişme yukarı doğrudur ve derece $1$'dir. Şimdi $0$, $Q$'nun dışında olsun ve $y$, $Q$'nun $0$'a en yakın bir noktası olsun; $Q$ kompakt olduğundan böyle bir nokta vardır. $k \in Q$ ve $t \in (0, 1]$ için $y + t (k - y)$ noktası $Q$'dadır, bu yüzden $|y + t (k - y)|^2 \ge |y|^2$ olur. Bu, $2 y \cdot (k - y) + t |k - y|^2 \ge 0$ verir ve $t \to 0$ iken $y \cdot (k - y) \ge 0$ elde edilir. Demek ki $Q$, $y \cdot x \ge |y|^2 > 0$ yarı düzlemindedir, $0$'dan $-y$ yönünde çıkan ışın $Q$ ile kesişmez ve derece $0$'dır.
:::

::: check chk:fgrp-circle
1. $f(s) = (\cos 2\pi s^2, \sin 2\pi s^2)$ ilmeğinin $3$'ten başlayan bir yükseltmesini bulun ve $\deg f$'yi hesaplayın.
2. $f$, $S^1$'de $(-1, 0)$ noktasından geçmeyen bir ilmek olsun. Neden $\deg f = 0$ olur?
3. $\pi_1(T^2, x_0)$'da $a \cdot b \cdot \bar{a}$'nın sınıfı $\mathbb{Z}^2$'nin hangi elemanıdır?
4. @eq:fgrp-angle-sum, köşeleri $(1, 0)$, $(0, 1)$ ve $(-1, -1)$ olan üçgen için ne verir?
5. @alg:fgrp-crossing neden eksen üzerindeki bir köşenin eksenin üstünde sayılması kuralına ihtiyaç duyar? Köşeleri $(1, 0)$, $(0, 1)$, $(-1, 0)$ ve $(0, -1)$ olan kareyi deneyin.
:::
