---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/04-covering-spaces/exercises.md
source_hash: "4bb21b32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:covr-square-map {level=1}
$S^1 \subseteq \mathbb{C}$ birim çemberi üzerinde $p_2(z) = z^2$ olsun. $w \in S^1$ için $U = S^1 \setminus \{ -w \}$ kümesinin düzgün örtüldüğünü gösterin ve iki yaprağını ve $p_2$'nin her biri üzerindeki tersini yazın. Sonra $\omega_1$ ve $\omega_2$ ilmeklerinin $1$'den başlayan yükseltmelerini bulun ve hangisinin ilmek olduğunu söyleyin.
:::

::: exercise exr:covr-deck-line {level=1}
$\varphi$, $p \colon \mathbb{R} \to S^1$'in bir güverte dönüşümü olsun. Her $x$ için $\varphi(x) - x$'in bir tam sayı olduğunu ve $x$'e bağlı olmadığını gösterin. $\operatorname{Deck}(\mathbb{R}) \cong \mathbb{Z}$ sonucunu çıkarın ve @thm:covr-deck-group teoremindeki izomorfizmanın, derecesi $n$ olan sınıfı $n$ kadar ötelemeye gönderdiğini kontrol edin.
:::

::: exercise exr:covr-torus-six {level=1}
$f \colon T^2 \to T^2$, $T^2 = \mathbb{R}^2 / \mathbb{Z}^2$ üzerinde $(x, y) \mapsto (2 x, 3 y)$'nin indüklediği dönüşüm olsun. $f$'nin iyi tanımlı olduğunu gösterin ve $(0, 0)$'ın sınıfının üzerindeki lifin noktalarını listeleyin. $f$'nin $6$ yapraklı bir örtü dönüşümü olduğunu gösterin. $f_* \colon \mathbb{Z}^2 \to \mathbb{Z}^2$'yi hesaplayın ve @prop:covr-sheets önermesini kontrol edin.
:::

::: exercise exr:covr-lean-line {level=1 lean=true}
$\mathbb{R} \to \mathbb{R} / \mathbb{Z}$ dönüşümünün bir örtü dönüşümü olduğunu Lean'de ispatlayın. Mathlib'de `AddCircle (1 : ℝ)`, $\mathbb{R}$'nin $\mathbb{Z}$ alt grubuna göre bölüm grubudur, `(↑)` zorlaması bölüm dönüşümüdür ve `IsCoveringMap`, @def:covr-covering tanımıdır.

```lean
import Mathlib.Topology.Covering.AddCircle
import Mathlib.Topology.Instances.AddCircle.Real

example : IsCoveringMap ((↑) : ℝ → AddCircle (1 : ℝ)) := by
  sorry
```
:::

::: lean exr:covr-lean-line
:::

::: exercise exr:covr-simply-connected-trivial {level=2}
$X$ basit bağlantılı ve yerel yol bağlantılı olsun ve $p \colon \tilde{X} \to X$ bir örtü dönüşümü olsun. $\tilde{X}$'in her yol bileşeninin açık olduğunu ve $p$'nin onu homeomorfizmayla $X$ üzerine gönderdiğini gösterin. $\tilde{X}$'in, $D$ ayrık topolojili olmak üzere bir $X \times D \to X$ aşikâr örtüsüne izomorf olduğu sonucunu çıkarın.
:::

::: exercise exr:covr-rpn-torus {level=2}
$n \ge 2$ olsun. Her $\mathbb{R}P^n \to S^1 \times S^1$ dönüşümünün sıfıra homotop olduğunu gösterin. Sonra sıfıra homotop olmayan bir $S^1 \times S^1 \to \mathbb{R}P^2$ dönüşümü bulun ve sıfıra homotop olmadığını ispatlayın.
:::

::: exercise exr:covr-seven-covers {level=2}
@cor:covr-permutations sonucunu kullanarak, sekiz şeklinin izomorfizma farkıyla bağlantılı $3$ yapraklı örtü uzaylarını, $\{ 1, 2, 3 \}$ kümesinin permütasyonlarından oluşan $(\sigma, \tau)$ çiftleriyle listeleyin. Bunlardan yedi tane olduğunu gösterin. Hangileri normaldir? Her biri için, eşlenik sınıfındaki $F_2$ alt gruplarının sayısını verin ve bu sayıların toplamının $13$ olduğunu kontrol edin.
:::

::: exercise exr:covr-lens-higher {level=2}
$n \ge 2$, $m \ge 2$ olsun ve $r_1, \dots, r_n$, $m$ ile aralarında asal tam sayılar olsun. $\zeta = e^{2 \pi i / m}$ olmak üzere $\mathbb{Z}/m$, $S^{2n - 1} \subseteq \mathbb{C}^n$ üzerinde $k \cdot (z_1, \dots, z_n) = (\zeta^{k r_1} z_1, \dots, \zeta^{k r_n} z_n)$ ile etki etsin. Yörünge uzayının temel grubunun $\mathbb{Z}/m$ olduğunu gösterin. Bu uzayın izomorfizma farkıyla kaç tane yol bağlantılı örtü uzayı vardır?
:::

::: exercise exr:covr-torus-klein {level=2}
$G$, @ex:covr-klein örneğindeki grup olsun. $a^m b^{2 k}$ dönüşümlerinin $(m, 2 k)$ vektörleri kadar ötelemeler olduğunu ve $G$ içinde $2$ indeksli normal bir $G_0$ alt grubu oluşturduklarını gösterin. $\mathbb{R}^2 / G_0$'ın bir simit olduğunu ve indüklenen $\mathbb{R}^2 / G_0 \to \mathbb{R}^2 / G$ dönüşümünün $2$ yapraklı bir örtü dönüşümü olduğunu gösterin. Buna $\pi_1(K)$'nin hangi alt grubu aittir?
:::

::: exercise exr:covr-sheets-divide {level=2}
$X$ yol bağlantılı ve yerel yol bağlantılı olsun. $p \colon \tilde{X} \to X$ ve $p' \colon \tilde{X}' \to X$, $\tilde{X}$ ve $\tilde{X}'$ yol bağlantılı olmak üzere örtü dönüşümleri olsun ve $r \colon \tilde{X} \to \tilde{X}'$, $p' \circ r = p$ olan bir dönüşüm olsun. @thm:covr-universal teoreminin ispatının sonu, $r$'nin örten bir örtü dönüşümü olduğunu gösterir. $p$'nin $n$ yaprağı olsun, $n$ sonlu olsun. $p'$'nün yaprak sayısının sonlu bir $m$ sayısı olduğunu ve $r$'nin $n / m$ yaprağı olduğunu gösterin. Sonra çember üzerinde $p(z) = z^6$ ve $p'(z) = z^2$ için böyle bütün $r$ dönüşümlerini bulun.
:::

::: exercise exr:covr-warsaw {level=3}
$Y \subseteq \mathbb{R}^2$ Varşova çemberi olsun: topoloğun kapalı sinüs eğrisi $\{ (x, \sin(1/x)) : 0 < x \le 1 \} \cup (\{ 0 \} \times [-1, 1])$ ve onun dışında $(1, \sin 1)$'den $(0, -1)$'e giden bir yay.

1. $Y$'nin yol bağlantılı olduğunu ama yerel yol bağlantılı olmadığını gösterin.
2. $\pi_1(Y)$'nin aşikâr olduğunu gösterin.
3. $\mathbb{R}$'ye yükseltmesi olmayan bir $f \colon Y \to S^1$ dönüşümü bulun ve @thm:covr-lifting-criterion teoreminin ispatının hangi adımının geçersiz olduğunu açıklayın.
:::

::: exercise exr:covr-orbit-plane {level=3}
$\mathbb{Z}$, $Y = \mathbb{R}^2 \setminus \{ 0 \}$ üzerinde $n \cdot (x, y) = (2^n x, 2^{-n} y)$ ile etki etsin. Bunun bir örtü uzayı etkisi olduğunu gösterin. $(1, 0)$ ve $(0, 1)$'in görüntülerini kullanarak $Y / \mathbb{Z}$ yörünge uzayının Hausdorff olmadığını gösterin. $\pi_1(Y / \mathbb{Z}) / q_* \pi_1(Y)$'yi bulun.
:::

::: exercise exr:covr-earring-bouquet {level=3}
$B = \bigvee_{n \ge 1} S^1$, @def:svk-bouquet içindeki, bir çizgenin topolojisini taşıyan sayılabilir sonsuz çemberlik buket ve $W$ Hawaii küpesi olsun. $B$'nin yarı yerel basit bağlantılı olduğunu ve kompakt olmadığını gösterin. $n$-inci çemberi $C_n$ üzerine gönderen $B \to W$ dönüşümünün sürekli ve birebir örten olduğunu ama bir homeomorfizma olmadığını gösterin.
:::

::: exercise exr:covr-rank-covers {level=3}
$X$, $V$ köşeli ve $E$ ayrıtlı bağlantılı bir sonlu çizge ve $p \colon \tilde{X} \to X$ bağlantılı $n$ yapraklı bir örtü uzayı olsun. $\tilde{X}$'in, ayrıtları $X$'in ayrıtlarının yükseltmeleri olan, $n V$ köşeli ve $n E$ ayrıtlı bir çizge olduğunu gösterin. @cor:svk-graph-rank sonucundan, rankı $r$ olan serbest bir grupta $n$ indeksli bir alt grubun $n (r - 1) + 1$ rankında serbest olduğunu çıkarın. Hangi $s$ değerleri için $F_3$'ün, $s$ rankında serbest olan sonlu indeksli bir alt grubu vardır?
:::

::: exercise exr:covr-hall-general {level=4 source=hall1949}
$s_n(F_k)$, rankı $k \ge 1$ olan $F_k$ serbest grubundaki $n$ indeksli alt grupların sayısı olsun.

1. $s_n(F_k) = n (n!)^{k - 1} - \sum_{j = 1}^{n - 1} ((n - j)!)^{k - 1} s_j(F_k)$ olduğunu gösterin ve bunun $s_n(F_1) = 1$ verdiğini kontrol edin.
2. $k \ge 2$ için $n \to \infty$ iken $s_n(F_k) / (n (n!)^{k - 1}) \to 1$ olduğunu gösterin.
:::

::: exercise exr:covr-stallings-howson {level=4 source=stallings1983}
$H$ ve $J$, $F_k$'nin, @alg:covr-fold algoritmasından elde edilen katlanmış çizgeleri $\Gamma_H$ ve $\Gamma_J$ olan sonlu üreteçli alt grupları olsun. $\Gamma$, köşeleri, $u$, $\Gamma_H$'nin ve $v$, $\Gamma_J$'nin bir köşesi olmak üzere $(u, v)$ çiftleri olan etiketli çizge olsun. $\Gamma_H$'de $u$'dan $u'$'ye $x$ etiketli bir ok ve $\Gamma_J$'de $v$'den $v'$'ye $x$ etiketli bir ok varsa, $\Gamma$'da $(u, v)$'den $(u', v')$'ye $x$ etiketli bir ok vardır.

1. $\Gamma$'nın katlanmış olduğunu ve indirgenmiş bir kelimenin $\Gamma$'da taban çiftinden başlayan kapalı bir yürüyüşü, ancak ve ancak $H \cap J$'de ise okuduğunu gösterin.
2. $H \cap J$'nin sonlu üreteçli olduğunu çıkarın (Howson teoremi).
3. $\Gamma_H$'ye, bir örtü çizgesi oluncaya kadar oklar ekleyerek, $H$'nin, $F_k$'deki sonlu indeksli bir alt grubun serbest çarpanı olduğunu gösterin (Marshall Hall teoremi).
:::

::: exercise exr:covr-hall-compute {level=2 compute=true}
Go paketi `covers` içindeki `HallCounts`, `TransitivePairs` ve `CoverClasses` fonksiyonlarını kullanın. $n \le 10$ için $s_n$'yi, $n \le 5$ için $t_n$ ve $c_n$'yi hesaplayın. $t_n = (n - 1)! \, s_n$ eşitliğini kontrol edin. $n = 2, 3, 4$ için $c_n$'yi $n$ indeksli alt grupların sayısıyla karşılaştırın ve neden $c_n \le s_n$ olduğunu açıklayın.
:::

::: exercise exr:covr-fold-compute {level=2 compute=true}
Go paketi `covers` içindeki `Fold` fonksiyonunu, $a^{-1}$ ve $b^{-1}$ için `A` ve `B` yazarak kullanın. $F_2$'nin $\langle a^2, b^2, a b \rangle$, $\langle a b a^{-1}, b \rangle$ ve $\langle a^3, b, a b a^{-1}, a^2 b a^{-2} \rangle$ alt gruplarını katlayın. Her biri için indeksin sonlu olup olmadığına karar verin, sonluysa indeksi verin ve $a b a b$'nin alt grupta olup olmadığını test edin.
:::
