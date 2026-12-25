---
title: "Sabit nokta teoremi"
source: content/G5-algebraic-topology/12-lefschetz/04-lef-theorem.md
source_hash: "0de83635"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, $L(f) \neq 0$ olan bir dönüşümün bir sabit noktası olduğunu ispatlar. Fikir, Hopf iz formülünün fikridir: her noktayı uzağa taşıyan bir dönüşüm her küçük hücreyi kendisinin dışına taşır, dolayısıyla hücresel matrislerinin bütün köşegen elemanları $0$'dır.

## Teorem

Sonlu simpleksel kompleksler CW kompleksleridir. $|\mathcal{L}|$'nin hücreleri açık simpleksleridir ve bir $s$ simpleksinin karakteristik dönüşümü, standart bir simpleksten, aynı boyutlu bir disk olan $|s|$ üzerine afin dönüşümdür. Teorem bu uzayların retraktları için geçerlidir: sonlu bir $\mathcal{K}$ simpleksel kompleksi için $r i = \mathrm{id}_X$ olan $i \colon X \to |\mathcal{K}|$ ve $r \colon |\mathcal{K}| \to X$ dönüşümleri varsa, $X$ uzayı böyle bir retrakttır (@def:htpy-retraction).

::: theorem thm:lef-lefschetz (Lefschetz sabit nokta teoremi) {lean="none: Mathlib has no Lefschetz fixed point theorem"}
$X$, sonlu bir simpleksel kompleksin bir retraktı ve $f \colon X \to X$, $L(f) \neq 0$ olan bir dönüşüm olsun. O zaman $f$'nin bir sabit noktası vardır.
:::

Buna **Lefschetz sabit nokta teoremi** (Lefschetz fixed point theorem) deriz. İspat önce $X = |\mathcal{K}|$ olduğunu varsayar.

1. $f$ her noktayı $\varepsilon$'dan fazla yerinden oynatıyorsa, simplekslerin çapı $\frac{\varepsilon}{2}$'den küçük olana kadar altbölüntü alın.
2. Bir $g$ simpleksel yaklaşımı $f$'den en çok $\frac{\varepsilon}{2}$ uzakta kalır, dolayısıyla $g$ her simpleksi kendisinin dışına taşır.
3. O zaman Hopf iz formülü $L(g) = 0$ verir ve $L(f) = L(g)$'dir.
4. Bir retrakt, @prop:lef-homotopy-invariance önermesinin 4. kuralıyla $|\mathcal{K}|$'ye indirgenir.

::: proof
Adım 1'den 3'e kadar. $X = |\mathcal{K}|$ olsun ve bütün $x$'ler için $f(x) \neq x$ olduğunu varsayın. $x \mapsto |x - f(x)|$ fonksiyonu kompakt $X$ uzayı üzerinde sürekli ve pozitiftir, dolayısıyla bir $\varepsilon > 0$ en küçük değeri vardır. $\operatorname{mesh} \operatorname{Sd}^s \mathcal{K} < \frac{\varepsilon}{2}$ olan bir $s$ seçin ve $X$'in bir üçgenlemesi olan $\mathcal{K}' = \operatorname{Sd}^s \mathcal{K}$'yi alın. @thm:lef-simplicial-approximation gereğince $f$ için, $f$'ye homotop olan bir $g \colon \operatorname{Sd}^r \mathcal{K}' \to \mathcal{K}'$ simpleksel yaklaşımı vardır. O teoremin ispatından sonraki açıklama gereğince $|f(x) - g(x)| < \frac{\varepsilon}{2}$'dir, dolayısıyla bütün $x$'ler için $|x - g(x)| > \frac{\varepsilon}{2}$'dir.

$X$'e, hücreleri $\mathcal{K}'$'nin açık simpleksleri olan CW yapısını verin. $k$-iskeleti, $\operatorname{Sd}^r \mathcal{K}'$'nin, boyutu en çok $k$ olan simplekslerinin bir birleşimidir ve $g$ bunları $k$-iskeletin içine gönderir. Demek ki $g$ hücreseldir. $\sigma$, $\mathcal{K}'$'nin bir $k$-simpleksi olsun. $x \in |\sigma|$ için $|x - g(x)| > \frac{\varepsilon}{2} > \operatorname{diam} |\sigma|$'dır, dolayısıyla $g(x) \notin |\sigma|$'dır. $g_k$'nin $\sigma$'daki köşegen elemanı, $|\sigma|$ üzerindeki $g$'nin, $X^k / X^{k-1}$'in $|\sigma| / \partial |\sigma|$ küresi üzerine bölüm dönüşümüyle bileşkesinin derecesidir. $g(|\sigma|)$ açık simpleksle kesişmediğinden bu bileşke sabittir. Demek ki her köşegen eleman $0$'dır ve @thm:lef-hopf-trace $L(g) = 0$ verir. @prop:lef-homotopy-invariance gereğince $L(f) = L(g) = 0$'dır.

Adım 4. $i \colon X \to |\mathcal{K}|$ ile $r i = \mathrm{id}_X$ olsun ve $F = i f r \colon |\mathcal{K}| \to |\mathcal{K}|$ olsun. @prop:lef-homotopy-invariance önermesinin 4. kuralı gereğince $L(F) = L((i f) r) = L(r (i f)) = L(f) \neq 0$'dır. İlk üç adım gereğince bir $y$ için $F(y) = y$'dir. O zaman $y \in i(X)$'tir; $x = r(y)$ olmak üzere $y = i(x)$ diyelim. $i(f(x)) = i f r (y) = y = i(x)$'tir. $r i = \mathrm{id}$ olduğundan $i$ dönüşümü birebirdir, dolayısıyla $f(x) = x$'tir.
:::

Teorem yalnızca rasyonel homolojiyi gerektirir, ama $L(f) = 0$ olduğunda hiçbir şey söylemez. Kısım 12.1'deki $S^2$ yansıması için $L = 0$'dır ve sabit noktaları bir çember oluşturur.

Her kompakt manifold ve her sonlu CW kompleksi, sonlu bir simpleksel kompleksin bir retraktıdır [@hatcher2002, Kısım 2.C]. Bu olguyu ispatsız kullanıyoruz. Küreleri, projektif uzayları ve yüzeyleri kapsar.

## Sabit nokta özelliği olan uzaylar

Her $X \to X$ dönüşümünün bir sabit noktası varsa, $X$ uzayının **sabit nokta özelliği** (fixed point property) vardır.

::: proposition prop:lef-brouwer (Yine Brouwer teoremi) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
$X$, $H_0(X; \mathbb{Q}) \cong \mathbb{Q}$ ve $k > 0$ için $H_k(X; \mathbb{Q}) = 0$ olan, sonlu bir simpleksel kompleksin bir retraktı olsun. O zaman $X$'in sabit nokta özelliği vardır. Özel olarak bu, $X$, $D^n$ diski gibi büzülebilir olduğunda geçerlidir.
:::

::: proof
$X$ uzayı yol bağlantılıdır, dolayısıyla $f_*$ bir noktanın sınıfını bir noktanın sınıfına, yani $H_0(X; \mathbb{Q})$'nun aynı üretecine gönderir. Demek ki $L(f) = 1$'dir ve @thm:lef-lefschetz uygulanır. Büzülebilir bir uzayın homolojisi bir noktanınkidir (@def:htpy-contractible, @thm:shom-homotopy-invariance). $D^n$ diski, sonlu bir simpleksel kompleks olan kapalı bir simplekse homeomorftur.
:::

Bu, @thm:fgrp-brouwer ve @cor:exc-brouwer sonuçlarından sonra, Brouwer teoreminin bu kitaptaki üçüncü ispatıdır. Sonlu bir simpleksel kompleks üzerindeki koni ya da sonlu bir ağaç gibi uzaylara da uygulanır.

Kompaktlıktan vazgeçilemez. $\mathbb{R}$ doğrusu ve $(0, 1)$ açık aralığı büzülebilirdir, ama $x \mapsto x + 1$ ve $x \mapsto x^2$ onların her noktasını yerinden oynatır. Sonlu bir simpleksel kompleksin bir retraktı, kompakt bir uzayın retraksiyon altındaki görüntüsü olarak kompakttır, dolayısıyla @prop:lef-brouwer onlara uygulanmaz.

Sabit nokta özelliği retraktlara geçer. $r \colon X \to A$, bir $A$ alt uzayı üzerine bir retraksiyon (@def:htpy-retraction) ve $f \colon A \to A$ bir dönüşüm olsun. $X$'in sabit nokta özelliği varsa $f r \colon X \to X$ bir $x$'i sabit bırakır. Bu $x = f(r(x))$, $A$'dadır, dolayısıyla $r(x) = x$ ve $f(x) = x$'tir. $z \mapsto -z$ her noktayı yerinden oynattığından çemberin bu özelliği yoktur. Demek ki $S^1$, $D^2$'nin bir retraktı değildir; bu, bir kez daha @cor:fgrp-no-retraction sonucudur.

::: proposition prop:lef-even-projective (Boyutu çift olan projektif uzaylar) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
$n \ge 1$ olsun. $\mathbb{R}P^{2n}$ ve $\mathbb{C}P^{2n}$ uzaylarının sabit nokta özelliği vardır. $\mathbb{R}P^{2n-1}$ ve $\mathbb{C}P^{2n-1}$ uzaylarının yoktur.
:::

::: proof
@prop:cell-rpn gereğince $k > 0$ olan $H_k(\mathbb{R}P^{2n})$ grupları sonludur. Demek ki $k > 0$ için $H_k(\mathbb{R}P^{2n}; \mathbb{Q}) = 0$'dır ve @prop:lef-brouwer uygulanır.

$f$, $\mathbb{C}P^{2n}$'nin bir dönüşümü ve $\alpha$, $H^2(\mathbb{C}P^{2n})$'nin bir üreteci olsun. O zaman bir $d$ tam sayısı için $f^* \alpha = d \alpha$'dır ve $f^*$ bir halka homomorfizması olduğundan $f^*(\alpha^k) = d^k \alpha^k$'dir. @thm:cup-projective gereğince $\alpha^k$, $H^{2k}$'yi üretir. @prop:coh-free-case gereğince $H^{2k} \cong \operatorname{Hom}(H_{2k}, \mathbb{Z})$'dir ve $f^*$, $f_*$'ın dualidir. Demek ki $f_*$ da $H_{2k} \cong \mathbb{Z}$'yi $d^k$ ile çarpar ve
$$ L(f) = 1 + d + d^2 + \cdots + d^{2n} . $$
$d = 1$ için bu $2n + 1$'dir. Öteki durumlarda $(d^{2n+1} - 1)/(d - 1)$'dir ve bir $d \neq 1$ tam sayısı için $d^{2n+1} \neq 1$'dir. Demek ki $L(f) \neq 0$'dır.

Boyutu tek sayı olan uzaylar için, $\mathbb{R}^{2n}$'nin $(x_1, x_2, \ldots, x_{2n-1}, x_{2n}) \mapsto (-x_2, x_1, \ldots, -x_{2n}, x_{2n-1})$ doğrusal dönüşümünün gerçek özvektörü yoktur, dolayısıyla $\mathbb{R}P^{2n-1}$ üzerinde indüklediği dönüşüm hiçbir doğruyu sabit bırakmaz. $\mathbb{C}P^{2n-1}$ üzerinde, her ikili için aynı kuralla, $[z_1 : z_2 : \cdots] \mapsto [-\bar{z}_2 : \bar{z}_1 : \cdots]$ dönüşümünü kullanın. Bir sabit nokta, bir $\lambda \in \mathbb{C}$ için $-\bar{z}_2 = \lambda z_1$ ve $\bar{z}_1 = \lambda z_2$ verirdi. O zaman $-\bar{z}_2 = \lambda \bar{\lambda} \bar{z}_2$ olur, dolayısıyla her ikili için $z_2 = 0$ ve $z_1 = 0$'dır.
:::

$\mathbb{R}P^2$ üzerinde, $\mathbb{R}^3$'ün tek bir gerçek özdoğrusu olan tersinir bir doğrusal dönüşümü, tek bir sabit noktası olan bir dönüşüm indükler (@fig:lef-rp2). Bir matristen gelmeyen bir dönüşüm için de sabit nokta vardır, ama onun için bir formül yoktur.

::: figure fig:lef-rp2 {fig=g5-lef-rp2 width=0.55}
$x^2 + y^2 \le 1$ diski olarak projektif düzlem; bir $(x, y)$ noktası $(x, y, \sqrt{1 - x^2 - y^2})$'den geçen doğruyu gösterir ve sınırın karşıt noktaları özdeşleştirilmiştir. Oklar, $\theta = \frac{\pi}{6}$ olmak üzere $M = \begin{pmatrix} \cos \theta & -\sin \theta & 0 \\ \sin \theta & \cos \theta & 0 \\ 0 & 0 & 2 \end{pmatrix}$ matrisinin indüklediği dönüşümü gösterir. Tek sabit noktası merkezdir, yani $e_3$ özvektörünün doğrusudur.
:::

## Kürelerin dönüşümleri

::: proposition prop:lef-sphere-degree (Kürelerin dönüşümleri) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
$n \ge 1$ ve $f \colon S^n \to S^n$, $\deg f \neq (-1)^{n+1}$ olan bir dönüşüm olsun. O zaman $f$'nin bir sabit noktası vardır. $n$ çift ise $S^n$'nin her $f$ dönüşümü için, $f(x) = x$ ya da $f(x) = -x$ olan bir $x$ noktası vardır.
:::

::: proof
@eq:lef-sphere gereğince $L(f) = 1 + (-1)^n \deg f$'dir ve bu yalnızca $\deg f = (-1)^{n+1}$ için $0$'dır. Küre bir simpleksin sınırıdır, dolayısıyla @thm:lef-lefschetz uygulanır. Çift $n$ için koşul $\deg f \neq -1$'dir. $\deg f = -1$ ise @prop:cell-antipodal ve @thm:cell-degree-properties gereğince $a f$'nin derecesi $(-1)(-1) = 1$'dir. Demek ki $a f$'nin bir $x$ sabit noktası vardır ve $f(x) = -x$'tir.
:::

@prop:cell-antipodal önermesinin 2. maddesi birinci ifadeyi başka bir yoldan ispatlamıştı: sabit noktası olmayan bir dönüşüm antipodal dönüşüme homotoptur. İkinci ifade, $S^{2n}$ üzerindeki bir teğet alanın bir yerde sıfır olması gerektiğini söyler. Gerçekten, her yerde $v(x) \perp x$ ve $v(x) \neq 0$ ise $f(x) = v(x) / |v(x)|$, $f(x) \neq \pm x$'i sağlar. Bu, yine @prop:cell-hairy-ball önermesidir.

::: check chk:lef-theorem
1. Çemberin sabit nokta özelliği olmadığını gösterin ve bir dönmenin $L$'sini hesaplayın.
2. $X$, iki çemberin kama toplamı olsun. Sabit noktası olmayan bir $X \to X$ dönüşümü bulun ve Lefschetz sayısını hesaplayın.
3. Hangi $f \colon S^3 \to S^3$ dönüşümleri @prop:lef-sphere-degree önermesinin kapsamında değildir? Bunlardan sabit noktası olmayan birini verin.
:::
