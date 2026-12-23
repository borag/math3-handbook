---
title: "Hilbert dönüşümünü özel yapan nedir?"
source: content/N13-harmonic-analysis/03-hilbert-transform/07-hht-characterization.md
source_hash: "dbdfe612"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H$, ötelemelerle ve $r > 0$ olmak üzere $f \mapsto f(r \, \cdot)$ genleşmeleriyle değişmelidir, $f \mapsto f(- \, \cdot)$ yansımasıyla ise ters değişmelidir. Bu üç olgu $H$'yi sabit bir çarpan farkıyla belirler.

::: proposition prop:hht-characterization (Simetrilerle nitelendirme) {lean="none: Mathlib has no Hilbert transform"}
$T$, karmaşık $L^2(\mathbb{R})$ uzayı üzerinde, bütün ötelemelerle ve $r > 0$ ile bütün genleşmelerle değişmeli olan sınırlı doğrusal bir operatör olsun.

1. $T = aI + bH$ olan $a, b \in \mathbb{C}$ vardır.
2. Bütün $f$ için $T(f(- \, \cdot)) = -(Tf)(- \, \cdot)$ ise $T = bH$'dir.
:::

İspat @exr:hht-characterization alıştırmasıdır. Ötelemelerle değişmeli olan sınırlı bir operatör, $\hat f$'yi sınırlı bir $m$ fonksiyonuyla çarpmadır. Genleşmeler $r > 0$ için $m(r \xi) = m(\xi)$ olmasını zorlar. Demek ki $m$ her yarı doğru üzerinde sabittir ve yalnızca iki sabit serbesttir.

::: example ex:hht-half-line (Pozitif frekanslara izdüşüm)
Sembolü $1_{(0, \infty)}$ olan $P$ operatörü ötelemelerle ve genleşmelerle değişmelidir. Demek ki $aI + bH$ biçimindedir. Sembolün iki yarı doğru üzerindeki değerleri $a - ib = 1$ ve $a + ib = 0$ verir. Demek ki $a = \frac12$, $b = \frac i2$ ve $P = \frac12 (I + iH)$'dir. Buna göre $P$, $1 < p < \infty$ için $L^p(\mathbb{R})$ üzerinde sınırlıdır. $L^1$ normunda sınırsızdır, çünkü $H$ öyledir.
:::

$n \ge 2$ olmak üzere $\mathbb{R}^n$'de yansımanın yerini ortogonal dönüşümler alır. $L^2(\mathbb{R}^n)$ üzerinde, ötelemelerle ve genleşmelerle değişmeli olan ve ortogonal dönüşümler altında bir vektörün koordinatları gibi davranan $n$ sınırlı operatör alın. Bunlar Riesz dönüşümleri ailesinin bir katıdır. Bölüm 4 onları inceler.

::: check chk:hht-characterization
1. Hangi operatörler ötelemelerle, $r > 0$ ile genleşmelerle ve yansımayla değişmelidir?
2. $f \mapsto f(\cdot - 1)$ ötelemesi bütün ötelemelerle değişmelidir. @prop:hht-characterization önermesinin hangi varsayımı sağlanmaz?
:::
