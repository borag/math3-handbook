---
title: "Tersler ve toplamlar"
source: content/N12-spectral-theory/01-unbounded-operators/07-ubd-algebra.md
source_hash: "289f8242"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{H}$ üzerindeki sınırlı operatörler bir cebir oluşturur. Sınırsız operatörler oluşturmaz: toplamlar ve çarpımlar, @eq:ubd-sum-product gereğince, tanım kümelerinin kesişimleri ve ters görüntüleri üzerinde tanımlıdır ve bunlar küçük olabilir. Bu kısım nelerin ayakta kaldığını toplar.

## Tersler

::: proposition prop:ubd-closed-inverse (Kapalı bir operatörün tersi)
$A$ kapalı ve birebir olsun. O zaman $A^{-1}$ kapalıdır. Ayrıca $\operatorname{ran} A = \mathcal{H}$ ise $A^{-1}$ sınırlıdır.
:::

İspat @exr:ubd-closed-inverse alıştırmasıdır. Tersine, tersi $\mathcal{H}$'nin tamamında sınırlı olan bir operatör kapalıdır. @eq:ubd-volterra-resolvent gereğince $A_0$, kompakt $f \mapsto \int_0^x f$ Volterra operatörünün tersidir.

## Toplamlar

::: proposition prop:ubd-closed-sum (Kapalı bir operatör artı sınırlı bir operatör)
$A$ kapalı ve $T$, $\mathcal{H}$ üzerinde sınırlı bir operatör olsun. O zaman $D(A)$ tanım kümesiyle $A + T$ kapalıdır. $A$ kapatılabilirse $A + T$ de kapatılabilirdir ve kapanışı $\overline{A} + T$'dir.
:::

İspat @exr:ubd-closed-sum alıştırmasıdır. İşin özü, $A$ ile $A + T$'nin grafik normlarının $D(A)$ üzerinde denk olmasıdır.

İkisi de sınırsız olan iki kapalı operatörün toplamının kapalı, hatta kapatılabilir olması gerekmez (@exr:ubd-sum-not-closable). Güçlük, $D(A) \cap D(B)$'nin küçük olabilmesi ve $\lVert A x \rVert$ ile $\lVert B x \rVert$ büyükken $\lVert A x + B x \rVert$'in küçük olabilmesidir.

## Çarpımlar

Çarpımlar toplamlardan daha kötü davranır ve sıra önemlidir.

::: example ex:ubd-product-closed
$A$ kapalı ve $T$, $\mathcal{H}$ üzerinde sınırlı olsun. $D(A T) = \{ x : T x \in D(A) \}$ ile $A T$ çarpımı kapalıdır. $x_n \in D(A T)$ olsun ve $x_n \to x$ ve $A T x_n \to y$ olsun. O zaman $T x_n \to T x$'tir ve $A$ kapalıdır, dolayısıyla $T x \in D(A)$ ve $A T x = y$ olur.
:::

::: example ex:ubd-product-not-closed
Öteki sıradaki çarpımın kapalı olması gerekmez. $T = 0$ olsun. O zaman $T A$, $D(A)$ üzerindeki sıfır operatörüdür ve $D(A) \ne \mathcal{H}$ yoğun olduğunda kapalı değildir. $T A$'nın kapatılabilir olması bile gerekmez. $A$, $L^2(\mathbb{R})$ üzerindeki $M_x$ olsun, $e(x) = 1/(1 + |x|)$ olsun, bir $h \ne 0$'ı sabit tutalım ve $T f = \langle e, f \rangle h$ olsun. O zaman $T A f = \big( \int e(x) \, x f(x) \, dx \big) h$, yani bir fonksiyonel çarpı $h$ olur. $x e(x)$, $L^2$'de olmadığından fonksiyonel $D(M_x)$ üzerinde sınırlı değildir, dolayısıyla @ex:ubd-not-closable örneğinden sonra olduğu gibi $T A$ kapatılabilir değildir.
:::

Tanım kümeleri çökebilir. $B$ birebirse ve görüntüsü $D(A)$ ile yalnızca $0$'da kesişiyorsa, $A$ ve $B$ yoğun tanımlı olsa bile $D(A B) = \{ 0 \}$'dır. @exr:ubd-square-domain, $D(A^2) = \{ 0 \}$ olan yoğun tanımlı bir $A$ kurar. Von Neumann'ın daha derin bir örneği (@exr:ubd-von-neumann), $T^*$ Bölüm 2'nin eşleniği olmak üzere, $D(T) \cap D(T^*) = \{ 0 \}$ olan kapalı, yoğun tanımlı bir $T$ operatörü verir.

::: remark rem:ubd-algebra-rules
Geriye kalan kurallar şunlardır. Toplamlar ve çarpımlar birleşme özelliğini taşır: iki yanda aynı tanım kümeleriyle $(A + B) + C = A + (B + C)$ ve $(A B) C = A (B C)$ olur. Toplamlar değişmelidir. Dağılma özelliği yalnızca $A (B + C) \supset A B + A C$ ve $(B + C) A = B A + C A$ olarak geçerlidir. $\mathcal{H}$ üzerinde sınırlı bir $T$ ve $z \in \mathbb{C}$ için $A + T$, $A + z$ ve $z A$ operatörlerinin tanım kümesi $D(A)$'dır.
:::

::: pitfall
Sadeleştirmeyin. $A A^{-1} = I$ yalnızca $\operatorname{ran} A$ üzerinde geçerlidir ve $A - A$, $\mathcal{H}$ üzerinde değil, $D(A)$ üzerindeki sıfır operatörüdür. $R(z) (z - A) = I$ özdeşliği yalnızca $D(A)$ üzerinde geçerlidir, oysa $(z - A) R(z) = I$, $\mathcal{H}$'nin tamamında geçerlidir.
:::

::: check chk:ubd-algebra
1. $A$ kapalı olsun. @prop:ubd-closed-sum önermesini kullanmadan $A + 3i$'nin kapalı olduğunu gösterin.
2. $A_{max}$ ve $A_{per}$ birebir midir?
3. $T = 0$ için $D(A_0 T)$ ve $A_0 T$'yi bulun.
:::
