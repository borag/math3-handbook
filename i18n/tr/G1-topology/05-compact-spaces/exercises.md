---
title: Alıştırmalar
source: content/G1-topology/05-compact-spaces/exercises.md
source_hash: "d2fe05ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tcpt-which {level=1}
Bu uzaylardan hangileri kompakttır? Her biri için bir gerekçe verin.

1. $\{ 0, 1, 2 \}$ kümesi, herhangi bir topolojiyle.
2. Düzlemin $\{ (x, y) : x^2 + y^2 < 1 \}$ kümesi.
3. Birim küre $S^2$.
4. Sayılabilir tümleyenler topolojisiyle donatılmış sonsuz bir küme.
5. Sorgenfrey doğrusunda $[0, 1]$ kümesi.
6. Sorgenfrey doğrusunda $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ kümesi.
7. Sonlu tümleyenler topolojisiyle donatılmış $\mathbb{Z}$ kümesi.
:::

::: exercise exr:tcpt-no-subcover {level=1}
Şu uzayların her biri için sonlu alt örtüsü olmayan bir açık örtü verin: $\mathbb{R}$; düzlemin açık diski; $\mathbb{Q} \cap [0, 1]$; $[0, \omega_1)$ uzayı.
:::

::: exercise exr:tcpt-interval-circle {level=1}
$(0, 1)$ uzayının tek nokta kompaktlaştırmasının $S^1$ ile homeomorf olduğunu ve $[0, 1)$ uzayının tek nokta kompaktlaştırmasının $[0, 1]$ ile homeomorf olduğunu gösterin.
:::

::: exercise exr:tcpt-tube-proof {level=2}
@thm:tcpt-tube teoremini ispatlayın. Her $y \in Y$ için $(x, y) \in U_y \times V_y \subseteq N$ olacak şekilde bir temel açık küme $U_y \times V_y$ seçin ve $Y$'nin kompaktlığını kullanın.
:::

::: exercise exr:tcpt-two-compact {level=2}
$K$ ve $L$, bir $X$ Hausdorff uzayının ayrık kompakt alt kümeleri olsun. $U \supseteq K$ ve $V \supseteq L$ olacak şekilde ayrık açık kümelerin var olduğunu gösterin.
:::

::: exercise exr:tcpt-intersection {level=2}
1. Bir Hausdorff uzayının iki kompakt alt kümesinin kesişiminin kompakt olduğunu gösterin.
2. İki orijinli doğruda, kesişimi kompakt olmayan iki kompakt küme bulun.
:::

::: exercise exr:tcpt-order-max {level=2}
$Y$, sıralama topolojisiyle donatılmış tam sıralı bir küme, $X$ kompakt bir uzay ve $f \colon X \to Y$ sürekli bir dönüşüm olsun. $f$'nin bir en büyük değeri olduğunu gösterin. (Yoksa, $y \in f(X)$ için $f^{-1}((-\infty, y))$ kümeleri $X$'i örter.)
:::

::: exercise exr:tcpt-product-factors {level=2}
$X \times Y$ kompakt olsun ve $Y$ boş olmasın. $X$'in kompakt olduğunu gösterin. Sonra tüp lemmasını kullanarak, $Y$ kompakt olduğunda $X \times Y \to X$ izdüşümünün bir kapalı dönüşüm olduğunu gösterin ve $\mathbb{R} \times \mathbb{R}$ içinde, birinci çarpana izdüşümü kapalı olmayan bir kapalı küme bulun.
:::

::: exercise exr:tcpt-lean {level=2 lean=true}
Lean'de Mathlib ile, kompakt bir uzayın kapalı bir alt kümesinin kompakt olduğunu ve bir Hausdorff uzayının kompakt bir alt kümesinin kapalı olduğunu ispatlayın. İfadeler, `[CompactSpace X]` altında `IsClosed s → IsCompact s` ve `[T2Space X]` altında `IsCompact s → IsClosed s` biçimindedir.
:::

::: lean exr:tcpt-lean
:::

::: exercise exr:tcpt-omega-one-closed {level=3}
1. Sıralama topolojisiyle donatılmış $[0, \omega_1]$ uzayının kompakt olduğunu gösterin. ($\mathcal{U}$ bir açık örtü olsun ve $\beta$, $[\beta, \omega_1]$ kümesinin $\mathcal{U}$'nun sonlu sayıda kümesiyle örtüldüğü en küçük ordinal olsun. $\beta = 0$ olduğunu gösterin.)
2. $[0, \omega_1]$ uzayının $[0, \omega_1)$ uzayının tek nokta kompaktlaştırması olduğunu çıkarın.
3. $[0, \omega_1]$ uzayının dizisel kompakt olduğunu gösterin.
:::

::: exercise exr:tcpt-q-star {level=3}
$\mathbb{Q}$ uzayının tek nokta kompaktlaştırması $\mathbb{Q}^*$'ın kompakt olduğunu ve bir Hausdorff uzayı olmadığını gösterin. @thm:tcpt-one-point teoreminin ispatının hangi maddesi bozulur?
:::

::: exercise exr:tcpt-closed-fibres {level=3}
$f \colon X \to Y$, her $f^{-1}(y)$ lifi kompakt olan kapalı ve sürekli bir dönüşüm olsun. $f$'nin has dönüşüm olduğunu gösterin. ($K \subseteq Y$ kompakt olsun ve $\mathcal{U}$, $f^{-1}(K)$ kümesini örtsün. Her $y \in K$ için $U_y$, $\mathcal{U}$'nun $f^{-1}(y)$ kümesini içeren sonlu sayıda kümesinin birleşimi olsun. $V_y = Y \setminus f(X \setminus U_y)$ kümesi açıktır ve $y$'yi içerir.)
:::

::: exercise exr:tcpt-compact-nbhds {level=3}
$X$ yerel kompakt bir Hausdorff uzayı, $x \in X$ ve $W$, $x$ noktasını içeren bir açık küme olsun. $x$ noktasını içeren, kapanışı kompakt olan ve $\overline{V} \subseteq W$ koşulunu sağlayan açık bir $V$ kümesinin var olduğunu gösterin. (@thm:tcpt-compact-closed teoremini, $x$ noktasının bir komşuluğunu içeren kompakt bir $K$ kümesinde uygulayın.)
:::

::: exercise exr:tcpt-not-sequential {level=3}
$X = \{ 0, 1 \}^{\mathcal{P}(\mathbb{N})}$ olsun; bu, $\mathbb{N}$'nin alt kümeleriyle indislenmiş, ayrık $\{ 0, 1 \}$ uzayının kopyalarının çarpımıdır. Bölüm 9, $X$'in kompakt olduğunu ispatlar. $x_n \in X$, $n \in S$ iken $x_n(S) = 1$ ve $n \notin S$ iken $x_n(S) = 0$ olan nokta olsun. $(x_n)$ dizisinin yakınsak bir alt dizisi olmadığını gösterin. (Bir $(x_{n_k})$ alt dizisi için $S = \{ n_2, n_4, n_6, \dots \}$ koordinatına bakın.)
:::

::: exercise exr:tcpt-bicompact {level=4 source=alexandroffurysohn1924}
Fréchet, her sonsuz alt kümesinin bir yığılma noktası olduğu uzaya kompakt dedi; bu, @def:tcpt-limit-point-compact tanımındaki yığılma noktası kompaktlıktır. Alexandroff ve Urysohn, her açık örtünün sonlu bir alt örtüsü olan uzaya bikompakt dedi. Tanımları onların makalesinden okuyun. Sonra bu iki kavramın, sayılabilir tabanlı bir Hausdorff uzayında aynı olduğunu gösterin. (Sayılabilir bir taban, her açık örtüye sayılabilir bir alt örtü verir; sonra @thm:tcpt-variants teoremini kullanın.)
:::

::: exercise exr:tcpt-alexandroff {level=4 source=alexandroff1924}
Alexandroff, eklenen noktayı yerel kompakt uzayların metriklenebilirliği üzerine bir makalede tanıttı. $X$, tek nokta kompaktlaştırması $X^*$ bir $d$ metriğiyle metriklenebilir olan yerel kompakt bir Hausdorff uzayı olsun. $X$'in metriklenebilir olduğunu ve $X$'in $K_n = \{ x \in X : d(x, \infty) \ge 1/n \}$ kompakt kümelerinin birleşimi olduğunu gösterin. Tek nokta kompaktlaştırması metriklenebilir olmayan yerel kompakt bir metrik uzay bulun.
:::
