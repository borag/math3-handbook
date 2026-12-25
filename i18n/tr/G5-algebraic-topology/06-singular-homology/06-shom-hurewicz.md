---
title: "Temel grup ve H₁"
source: content/G5-algebraic-topology/06-singular-homology/06-shom-hurewicz.md
source_hash: "1b57fdc5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ilmek, uçları eşit olan bir $I \to X$ dönüşümüdür ve bir tekil $1$-simpleks bir $\Delta^1 \to X$ dönüşümüdür. Demek ki her ilmek bir $1$-çevrimdir. Bu kısım, çevrimin sınıfının yalnızca ilmeğin yol sınıfına bağlı olduğunu ve $\pi_1$'den $H_1$'e giden, böylece elde edilen dönüşümün değişmelileştirme olduğunu gösterir. Demek ki her yol bağlantılı uzayın $H_1$'i temel grubundan çıkar.

## Zincir olarak yollar

$\Delta^1$'i @sec:shom-singular kısmındaki gibi $I$ ile özdeşleştiririz; böylece her $f$ yolu, $\partial f = f(1) - f(0)$ olan bir tekil $1$-simplekstir. Bölüm 2'deki gibi, $x$'teki sabit yol için $c_x$, yolların çarpımı için $f \cdot g$ ve ters yol için $\bar{f}$ yazarız. İki $1$-zincirin farkı bir sınır olduğunda $a \sim b$ yazarız.

::: lemma lem:shom-paths (Sınırlar farkıyla yollar) {lean="none: this library has not stated it yet"}
$f$ ve $g$, $X$'te yollar olsun.

1. Her $c_x$ sabit yolu bir sınırdır.
2. $f \simeq_p g$ ise $f \sim g$ olur.
3. $f(1) = g(0)$ ise $f \cdot g \sim f + g$ olur.
4. $\bar{f} \sim -f$ olur.
:::

::: proof
Madde 1 için, değeri $x$ olan $\kappa$ sabit tekil $2$-simpleksi $\partial \kappa = c_x - c_x + c_x = c_x$ eşitliğini sağlar.

Madde 2 için $F \colon I \times I \to X$, $f$'den $g$'ye bir yol homotopisi olsun. Yani $F(s, 0) = f(s)$, $F(s, 1) = g(s)$, $F(0, t) = x$ ve $F(1, t) = y$'dir. Kareyi köşegeniyle $[(0, 0), (1, 0), (1, 1)]$ ve $[(0, 0), (0, 1), (1, 1)]$ üçgenlerine bölün ve bu afin dönüşümlerin $F$ ile bileşkesini alın. Bu, $\tau_1$ ve $\tau_2$ tekil $2$-simplekslerini verir. $d$, $F$'nin köşegen üzerindeki kısıtlaması olsun. O zaman
$$ \partial \tau_1 = c_y - d + f , \qquad \partial \tau_2 = g - d + c_x . $$
Demek ki $f - g = \partial (\tau_1 - \tau_2) + c_x - c_y$ olur ve bu, madde 1 gereğince bir sınırdır.

Madde 3 için $\tau \colon \Delta^2 \to X$'i $\tau(t_0, t_1, t_2) = (f \cdot g)(\tfrac12 t_1 + t_2)$ ile tanımlayın. $\tau \circ \delta_2$ ayrıtı $s \mapsto (f \cdot g)(\tfrac12 s) = f(s)$'tir. $\tau \circ \delta_0$ ayrıtı $s \mapsto (f \cdot g)(\tfrac12 + \tfrac12 s) = g(s)$'tir. $\tau \circ \delta_1$ ayrıtı $f \cdot g$'dir (@fig:shom-hurewicz). Demek ki $\partial \tau = g - f \cdot g + f$ olur.

Madde 4 için, madde 3 $f \cdot \bar{f} \sim f + \bar{f}$ verir. @prop:fgrp-path-laws gereğince $f \cdot \bar{f} \simeq_p c_x$ olur ve madde 1 ve 2 gereğince $c_x \sim 0$'dır. Demek ki $f + \bar{f} \sim 0$ olur.
:::

::: figure fig:shom-hurewicz {fig=g5-shom-hurewicz width=0.8}
@lem:shom-paths lemmasının 3. maddesindeki $\tau$ tekil $2$-simpleksi. Solda, üzerlerinde $\tau$'nun sabit olduğu doğrularla $\Delta^2$ üçgeni. Böyle her doğru, $e_1$'den karşı ayrıtın orta noktasına giden doğru parçasına paraleldir. Sağda görüntüsü: ayrıtlar $f$, $g$ ve $f \cdot g$'dir, dolayısıyla $\partial \tau = g - f \cdot g + f$ olur.
:::

Madde 3'teki $\tau$ dönüşümü, $f \cdot g$'nin, üçgenin $[e_0, e_2]$ ayrıtı üzerine, $e_1$'i orta noktaya gönderen bir izdüşümüyle bileşkesidir. Demek ki $\tau$, $f$, $g$, $f \cdot g$ üçgenini hiçbir yeni bilgi eklemeden doldurur. Yararı, var olmasıdır.

## Hurewicz teoremi

::: definition def:shom-hurewicz (Hurewicz homomorfizması) {lean="none: Mathlib has no Hurewicz homomorphism"}
$x_0 \in X$ olsun. Bir ilmeğin yol sınıfını, bir $1$-çevrim olarak o ilmeğin homoloji sınıfına gönderen $h \colon \pi_1(X, x_0) \to H_1(X)$, $h[f] = [f]$ dönüşümüne **Hurewicz homomorfizması** (Hurewicz homomorphism) denir.
:::

Dönüşüm @lem:shom-paths lemmasının 2. maddesi gereğince iyi tanımlıdır ve 3. maddesi gereğince bir homomorfizmadır: $h([f][g]) = [f \cdot g] = [f] + [g]$. $H_1(X)$ grubu değişmelidir. Demek ki @prop:hom-abelianization gereğince $h$, $\pi_1(X, x_0)^{\mathrm{ab}} = \pi_1(X, x_0) / [\pi_1, \pi_1]$ değişmelileştirmesi üzerinden çarpanlara ayrılır.

::: theorem thm:shom-hurewicz (Hurewicz) {lean="none: Mathlib has no theorem of Hurewicz"}
$X$ yol bağlantılı ve $x_0 \in X$ olsun. O zaman $h \colon \pi_1(X, x_0) \to H_1(X)$ örtendir ve çekirdeği komütatör alt grubudur. Demek ki $h$ şu izomorfizmayı indükler:
$$ \pi_1(X, x_0)^{\mathrm{ab}} \cong H_1(X) . $$
:::

::: proof
Her $x$ noktası için, $\gamma_{x_0} = c_{x_0}$ olmak üzere, $x_0$'dan $x$'e giden bir $\gamma_x$ yolu seçin. $x \mapsto \gamma_x$'i doğrusal olarak bir $\Gamma \colon C_0(X) \to C_1(X)$ homomorfizmasına genişletin. $x$'ten $y$'ye giden bir $\sigma$ yolu için
$$ \langle \sigma \rangle = \gamma_x \cdot \sigma \cdot \bar{\gamma}_y , $$
alın; bu, $x_0$'daki bir ilmektir. @lem:shom-paths lemmasının 3. ve 4. maddeleri gereğince $h[\langle \sigma \rangle] = [\sigma + \gamma_x - \gamma_y] = [\sigma - \Gamma(\partial \sigma)]$ olur.

$h$ dönüşümü örtendir. $z = \sum_k m_k \sigma_k$ bir $1$-çevrim olsun. O zaman
$$ h \Big( \prod_k [\langle \sigma_k \rangle]^{m_k} \Big) = \Big[ \sum_k m_k \sigma_k - \Gamma \Big( \partial \sum_k m_k \sigma_k \Big) \Big] = [z - \Gamma(\partial z)] = [z] , $$
çünkü $\partial z = 0$'dır.

Çekirdek komütatör alt grubunun içindedir. $A = \pi_1(X, x_0)^{\mathrm{ab}}$, toplamsal yazılmış olsun ve $q \colon \pi_1(X, x_0) \to A$ bölüm dönüşümü olsun. Taban üzerinde $\Phi(\sigma) = q[\langle \sigma \rangle]$ ile bir $\Phi \colon C_1(X) \to A$ homomorfizması tanımlayın. $\tau$, köşeleri $x = \tau(e_0)$, $y = \tau(e_1)$ ve $z = \tau(e_2)$, ayrıtları $\sigma_0 = \tau \circ \delta_0$, $\sigma_1 = \tau \circ \delta_1$, $\sigma_2 = \tau \circ \delta_2$ olan bir tekil $2$-simpleks olsun. O zaman
$$ \langle \sigma_2 \rangle \cdot \langle \sigma_0 \rangle \cdot \overline{\langle \sigma_1 \rangle} \simeq_p \gamma_x \cdot (\sigma_2 \cdot \sigma_0 \cdot \bar{\sigma}_1) \cdot \bar{\gamma}_x $$
@prop:fgrp-path-laws gereğince olur, çünkü $\bar{\gamma}_y \cdot \gamma_y$ ve $\bar{\gamma}_z \cdot \gamma_z$ yolları sadeleşir. $\sigma_2 \cdot \sigma_0 \cdot \bar{\sigma}_1$ ilmeği, $\Delta^2$'de sınırının çevresinde dolanan bir ilmeğe uygulanan $\tau$'dur. $\Delta^2$ dışbükey olduğundan bu ilmek @prop:htpy-convex gereğince sabit ilmeğe yol homotoptur. Demek ki $\Phi(\sigma_2) + \Phi(\sigma_0) - \Phi(\sigma_1) = 0$, yani $\Phi(\partial \tau) = 0$ olur. Demek ki $\Phi$, $B_1(X)$ üzerinde sıfırdır.

Şimdi $f$, $x_0$'daki ve $h[f] = 0$ olan bir ilmek olsun. O zaman $f$ çevrimi bir sınırdır, dolayısıyla $\Phi(f) = 0$'dır. Ama $\langle f \rangle = c_{x_0} \cdot f \cdot c_{x_0} \simeq_p f$ olduğundan $\Phi(f) = q[f]$'dir. Böylece $q[f] = 0$ olur ve $[f]$ komütatör alt grubundadır.

$H_1(X)$ değişmeli olduğundan komütatör alt grubu çekirdeğin içindedir. Demek ki çekirdek komütatör alt grubudur ve $h$, @prop:hom-abelianization gereğince bir $A \cong H_1(X)$ izomorfizması indükler. Tersi, $\Phi$'nin $H_1(X)$ üzerinde indüklediği dönüşümdür.
:::

$X$ yol bağlantılı değilse @lem:shom-components $H_1(X)$'i, yol bileşenlerinin $H_1$'lerinin direkt toplamı olarak verir ve teorem her birine uygulanır.

## Cilt boyunca geri gelen uzaylar

Hurewicz teoremi, grubunu bildiğimiz her uzayın $H_1$'ini verir. @thm:shom-h0 ile birlikte ilk iki homoloji grubunu verir.

::: corollary cor:shom-h1-examples (Geri gelen uzayların birinci homolojisi) {lean="none: the proof needs the theorem of Hurewicz, which Mathlib does not have"}
Aşağıdaki uzayların birinci homoloji grupları gösterildiği gibidir.

1. Çember: $H_1(S^1) \cong \mathbb{Z}$; $n \ge 2$ için $S^n$ küresi: $H_1(S^n) = 0$.
2. $k$ çemberin kama toplamı: $\mathbb{Z}^k$.
3. $T^2$ simidi: $\mathbb{Z}^2$; $M_g$ yüzeyi: $\mathbb{Z}^{2g}$.
4. $\mathbb{R}P^2$ projektif düzlemi: $\mathbb{Z}/2$; $N_h$ yüzeyi: $\mathbb{Z}^{h-1} \oplus \mathbb{Z}/2$; demek ki $K = N_2$ Klein şişesininki $\mathbb{Z} \oplus \mathbb{Z}/2$'dir.
5. $n \ge 2$ için $\mathbb{R}P^n$ projektif uzayı: $\mathbb{Z}/2$; $L(m, r)$ mercek uzayı: $\mathbb{Z}/m$.
:::

::: proof
Her uzay yol bağlantılıdır. Madde 1, @thm:fgrp-circle ve @prop:fgrp-sphere sonuçlarından çıkar. Madde 2 için @prop:svk-wedge, $k$ harf üzerindeki serbest grubu verir ve onun değişmelileştirmesi $\mathbb{Z}^k$'dir. Madde 3 ve 4, @prop:svk-surfaces önermesindeki grupların değişmelileştirmelerini hesaplayan @cor:svk-abelianization-distinguishes sonucudur. Klein şişesi @prop:cw-klein-rp2 gereğince $N_2$'dir. Madde 5 için @cor:covr-rpn ve @prop:covr-lens ile verilen $\mathbb{Z}/2$ ve $\mathbb{Z}/m$ grupları değişmelidir.
:::

Bu gruplar, @prop:shom-torus, @prop:shom-rp2 ve @prop:shom-klein önermelerindeki $H^\Delta_1$ simpleksel gruplarıyla aynıdır. Bu, @sec:shom-comparison kısmındaki karşılaştırmanın ilk örneğidir. Hurewicz teoremi $H_2$ hakkında hiçbir şey söylemez. Simit için @prop:shom-torus Delta kompleksinin bir $2$-çevrimini buldu ve @sec:shom-comparison kısmı bunun $H_2(T^2) \cong \mathbb{Z}$ verdiğini ifade eder.

Çember için izomorfizma, çevresinde bir kez dolanan $\omega_1$ ilmeğini $H_1(S^1)$'in bir üretecine gönderir. Bir $f \colon S^1 \to S^1$ dönüşümü $H_1(S^1) \cong \mathbb{Z}$ üzerinde bir tam sayıyla çarpma olarak etki eder; bu tam sayı $f$'nin derecesidir. $h$'nin, tanımından çıkan doğallığı gereğince, taban noktasını sabit tutan bir $f$ dönüşümü için bu tam sayı, $\pi_1(S^1)$'de $f_*[\omega_1] = [\omega_n]$ olan $n$'dir. Bölüm 7, bir $S^n \to S^n$ dönüşümünün derecesini aynı yolla, $H_n(S^n) \cong \mathbb{Z}$'den tanımlar.

Teorem, homolojinin neyi kaybettiğini de gösterir. Sekiz şeklinin grubu, rankı $2$ olan ve değişmeli olmayan bir serbest gruptur ve $H_1$ yalnızca $\mathbb{Z}^2$'yi tutar. Temel grubu mükemmel, yani komütatör alt grubuna eşit olan bir uzay için $H_1 = 0$'dır. Poincaré 1904'te bu özelliği olan kapalı bir $3$-manifold kurdu. Grubunun $120$ elemanı vardır ve homolojisi $S^3$'ünkidir.

::: check chk:shom-hurewicz
1. @lem:shom-paths lemmasını kullanarak, uçları uyan $f$, $g$, $k$ yolları için $(f \cdot g) \cdot k \sim f + g + k$ olduğunu gösterin.
2. $a$ ve $b$ sekiz şeklinin iki ilmeği olsun. $h(a b a^{-1} b^{-1})$ ve $h(a^2 b^{-1})$'i bulun.
3. @cor:shom-h1-examples sonucundaki hangi uzay için $H_1 \cong \mathbb{Z}/7$'dir?
:::
