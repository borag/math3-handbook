---
title: Alıştırmalar
source: content/G1-topology/06-countability-separation/exercises.md
source_hash: "76c03025"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sax-finite-five {level=1}
$X = \{ a, b, c \}$ kümesinde, açık kümeleriyle verilen şu beş topolojiyi alın:

1. bütün alt kümeler;
2. $\varnothing$ ve $X$;
3. $\varnothing$, $\{ a \}$ ve $X$;
4. $\varnothing$, $\{ a \}$, $\{ a, b \}$ ve $X$;
5. $\varnothing$, $\{ a \}$, $\{ b, c \}$ ve $X$.

Her biri için şunları söyleyin: $T_0$ uzayı mıdır, $T_1$ uzayı mıdır, noktalar ve kapalı kümeler ayrık açık kümelerde yer alır mı, ayrık kapalı kümeler ayrık açık kümelerde yer alır mı?
:::

::: exercise exr:sax-cofinite-meet {level=1}
$X$, sonlu tümleyenler topolojili sonsuz bir küme olsun. $X$'in boş olmayan herhangi iki açık kümesinin kesiştiğini gösterin. Buradan, $X$'in bir $T_1$ uzayı olduğunu ama Hausdorff uzayı olmadığını çıkarın.
:::

::: exercise exr:sax-sorgenfrey-sequences {level=1}
Sorgenfrey doğrusunda ancak ve ancak $\mathbb{R}$'de $x_n \to x$ ise ve yeterince büyük bütün $n$ için $x_n \ge x$ ise $x_n \to x$ olduğunu gösterin. $1/n$, $-1/n$ ve $(-1)^n/n$ dizilerinden hangileri Sorgenfrey doğrusunda $0$'a yakınsar?
:::

::: exercise exr:sax-t1-closed-proof {level=2}
@prop:sax-t1-closed önermesini ispatlayın.
:::

::: exercise exr:sax-subspace-regular {level=2}
$A$, regüler bir $X$ uzayının bir alt uzayı olsun. $A$'nın regüler olduğunu gösterin. ($A$'nın kapalı kümeleri, $F$ kümesi $X$'te kapalı olmak üzere $F \cap A$ biçimindeki kümelerdir.)
:::

::: exercise exr:sax-second-countable-proof {level=2}
@thm:sax-second-countable teoreminin 1. maddesini ispatlayın. Lindelöf özelliği için $\mathcal{U}$ bir açık örtü olsun ve $\mathcal{U}$'nun bir kümesinde yer alan her taban kümesi için böyle bir küme seçin.
:::

::: exercise exr:sax-rr-not-first {level=2}
$\mathbb{R}^{\mathbb{R}}$, her gerçek sayı için bir tane olmak üzere $\mathbb{R}$'nin kopyalarının çarpım topolojisiyle donatılmış çarpımı olsun. Bu uzayın sıfır fonksiyonunda birinci sayılabilir olmadığını gösterin. Buradan metriklenebilir olmadığını çıkarın.
:::

::: exercise exr:sax-closed-subspace-normal {level=2}
Normal bir uzayın kapalı bir alt uzayının normal olduğunu gösterin. Sonra, Moore düzleminin $y > 0$ olan noktalarından oluşan açık alt uzayının, Moore düzlemi normal olmadığı hâlde normal olduğunu gösterin.
:::

::: exercise exr:sax-k-line-row {level=2}
@ex:sax-k-line örneğindeki uzay için @fig:sax-table tablosunun satırını bulun.
:::

::: exercise exr:sax-classify-compute {level=2 compute=true}
@alg:sax-classify algoritmasının programını kullanın.

1. Programı dört nokta için çalıştırın ve @fig:sax-finite içindeki resimdeki $355$, $219$, $1$, $15$ ve $255$ sayılarını kontrol edin.
2. Sonlu bir uzayın, ancak ve ancak $U_x$ kümeleri uzayın bir bölüntüsünün blokları ise noktaları kapalı kümelerden ayırdığını gösterin. ($y \in U_x$ ve $x \notin U_y$ ise $y$'yi $\{ x \}$'in kapanışından ayırın.) Buradan sayıların $1, 2, 5, 15, 52$ Bell sayıları olduğunu çıkarın.
:::

::: exercise exr:sax-lean {level=2 lean=true}
Mathlib ile Lean'de, bir $T_1$ uzayının her sonlu kümesinin kapalı olduğunu ve normal bir uzaya kapalı bir gömmesi olan bir uzayın normal olduğunu ispatlayın. İfadeler, `[T1Space X]` altında `s.Finite → IsClosed s` ve `[NormalSpace Y]` altında `f : X → Y` için `Topology.IsClosedEmbedding f → NormalSpace X` biçimindedir. Mathlib'deki `NormalSpace`, $T_1$ koşulunu içermez.
:::

::: lean exr:sax-lean
:::

::: exercise exr:sax-well-ordered-1c {level=3}
$[0, \omega_1)$ uzayının birinci sayılabilir olduğunu ve $[0, \omega_1]$ uzayının $\omega_1$ noktasında birinci sayılabilir olmadığını gösterin.
:::

::: exercise exr:sax-moore-regular {level=3}
Moore düzleminin regüler olduğunu gösterin. (Eksen üzerindeki bir noktada, yarıçapı $r/2$ olan taban kümesinin kapanışının yarıçapı $r$ olan taban kümesinde yer aldığını gösterin.)
:::

::: exercise exr:sax-lindelof-compact-product {level=3}
$X$ bir Lindelöf uzayı ve $K$ kompakt bir uzay olsun. $X \times K$ uzayının bir Lindelöf uzayı olduğunu gösterin. (Tüp lemmasını kullanın, @thm:tcpt-tube.) Bu, @prop:sax-sorgenfrey-plane önermesiyle neden çelişmez?
:::

::: exercise exr:sax-jones {level=4 source=jones1937}
Jones, lemmasını ayrılabilir ve normal uzaylar için ifade etti. İfadeyi onun makalesinden okuyun. $2^{\aleph_1} > 2^{\aleph_0}$ olduğunu varsayın; bu, küme teorisinin aksiyomlarının karara bağlamadığı bir önermedir. O zaman ayrılabilir normal bir uzayın her kapalı ayrık alt kümesinin sayılabilir olduğunu gösterin. @thm:sax-jones ispatının hangi adımı $D$'nin kapalı olmasını kullanır?
:::

::: exercise exr:sax-sorgenfrey {level=4 source=sorgenfrey1947}
Sorgenfrey doğrusunu, çarpımlar üzerine yazdığı kısa bir notta tanımladı. Notu okuyun. Sonra Sorgenfrey düzleminin normal olmadığını Jones lemması olmadan ispatlayın. $A$, $x$ rasyonel olmak üzere $(x, -x)$ noktalarının kümesi, $B$ ise $x$ irrasyonel olan noktaların kümesi olsun. $U \supseteq A$ ve $V \supseteq B$ ayrık açık kümeler olsun. Her irrasyonel $x$ için $[x, x + 1/n) \times [-x, -x + 1/n) \subseteq V$ olacak şekilde bir $n$ seçin ve $K_n$, bu $n$ değerinin seçildiği $x$'lerin kümesi olsun. @thm:baire-category teoremini kullanarak $K_n$'nin yoğun olduğu bir $n$ ve bir aralık bulun ve bir çelişkiye ulaşın.
:::
