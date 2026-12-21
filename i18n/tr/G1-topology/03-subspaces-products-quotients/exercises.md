---
title: Alıştırmalar
source: content/G1-topology/03-subspaces-products-quotients/exercises.md
source_hash: "09762733"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:spq-subspace-examples {level=1}
1. $\mathbb{R}$'nin alt uzayı olarak $\mathbb{Z}$'nin ayrık topolojiye sahip olduğunu gösterin.
2. $A = [0, 1] \cup \{ 2 \}$, $\mathbb{R}$'nin bir alt uzayı olsun. $\{ 2 \}$ ve $[0, 1]$ kümelerinin $A$ içinde hem açık hem kapalı olduğunu gösterin. $\{ 1 \}$ kümesi $A$ içinde açık mıdır?
:::

::: exercise exr:spq-open-subspace {level=1}
$B \subseteq A \subseteq X$ olsun ve $A$, $X$ içinde açık olsun. $B$'nin, ancak ve ancak $X$ içinde açık ise $A$ içinde açık olduğunu gösterin. $A$ açık olmadığında bunun bozulduğunu gösteren bir örnek verin.
:::

::: exercise exr:spq-three-factors {level=1}
1. Üç uzayın $X \times Y \times Z$ çarpımının temel açık kümelerini betimleyin.
2. $(x, y, z) \mapsto ((x, y), z)$ dönüşümünün $X \times Y \times Z$ uzayından $(X \times Y) \times Z$ uzayına bir homeomorfizma olduğunu gösterin.
:::

::: exercise exr:spq-edge-words {level=1}
Kenar kelimesi verilmiş bir kare için $V - E + F$ sayısı, köşe sınıflarının sayısı $V$'yi, yapıştırılmış kenar çiftlerinin ve serbest kenarların sayısı $E$'yi ve bir yüzü, $F = 1$'i sayar.

1. @fig:spq-gluing-words içindeki dört kare için $V$ ve $V - E + F$ değerlerini bulun.
2. $a a^{-1} b b^{-1}$ kelimesine sahip kareyi çizin ve $V - E + F$ değerini bulun. Önce $a$ kenarlarını, bir fermuarı kapatır gibi yapıştırın, sonra $b$ kenarlarını. Hangi yüzeyi elde edersiniz?
:::

::: exercise exr:spq-product-closure {level=2}
@prop:spq-product-closure sonucunu ispatlayın. Önce bir $x$ noktasının, ancak ve ancak $x$ çevresindeki her temel açık küme $S$ ile kesişiyorsa bir $S$ kümesinin kapanışında olduğunu gösterin.
:::

::: exercise exr:spq-subspace-of-subspace {level=2}
$B \subseteq A \subseteq X$ olsun. $B$'nin $A$ alt uzayının alt uzayı olarak topolojisinin, $B$'nin $X$'in alt uzayı olarak topolojisiyle aynı olduğunu gösterin. @thm:spq-subspace-universal içindeki evrensel özelliği ya da açık kümelerin izlerini kullanın.
:::

::: exercise exr:spq-hausdorff-product {level=2}
Herhangi iki farklı noktasının ayrık açık komşulukları olduğunda bir uzaya Hausdorff deyin. Bölüm 5 bu uzayları inceler.

1. Bir Hausdorff uzayının alt uzayının Hausdorff olduğunu gösterin.
2. Hausdorff uzaylarının çarpımının Hausdorff olduğunu gösterin.
3. $X$'in, ancak ve ancak $\{ (x, x) : x \in X \}$ köşegeni $X \times X$ içinde kapalı ise Hausdorff olduğunu gösterin.
:::

::: exercise exr:spq-r-mod-q {level=2}
$\mathbb{Q}$ grubu $\mathbb{R}$ üzerinde ötelemelerle etki eder ve $\mathbb{R}/\mathbb{Q}$, $x + \mathbb{Q}$ yan kümelerinin kümesidir. $\mathbb{R}/\mathbb{Q}$ uzayının tek açık kümelerinin $\varnothing$ ve bütün uzay olduğunu gösterin. $\mathbb{Q}$'nun $\mathbb{R}$ içinde yoğun olduğunu kullanın.
:::

::: exercise exr:spq-cone-suspension {level=2}
1. $C S^1$ konisinin, $(p, t) \mapsto (1 - t) p$ dönüşümüyle $D^2$ kapalı dairesine homeomorf olduğunu gösterin.
2. $S S^1$ süspansiyonunun $S^2$ küresine homeomorf olduğunu gösterin.
:::

::: exercise exr:spq-translations {level=2}
$G$ bir topolojik grup olsun.

1. $x \mapsto x g$ sağ ötelemelerinin ve $x \mapsto x^{-1}$ tersinin $G$'nin homeomorfizmaları olduğunu gösterin.
2. Bir $H$ alt grubunun kapanışının bir alt grup olduğunu gösterin. $(x, y) \mapsto x y^{-1}$ dönüşümünü ve @prop:spq-product-closure sonucunu kullanın.
:::

::: exercise exr:spq-lean {level=2 lean=true}
Mathlib ile Lean'de, `X : ι → Type*` uzay ailesinin çarpımı, çarpım topolojisine sahip `∀ i, X i` tipidir. Bir tipin `r` bağıntısına göre bölümü, bölüm topolojisine sahip `Quot r` tipidir. Her evrensel özellik için bir tane olmak üzere şu iki olguyu ispatlayın:

1. `f : Z → ∀ i, X i` dönüşümü, ancak ve ancak her `fun z => f z i` dönüşümü sürekli olduğunda süreklidir.
2. `Quot.mk r : X → Quot r` dönüşümü süreklidir.
:::

::: lean exr:spq-lean
:::

::: exercise exr:spq-quotient-universal {level=3}
@thm:spq-quotient-universal sonucunu ispatlayın. Son kısım için ilk kısmı iki kez uygulayın: bir kez $f$ ve $g$ için, bir kez de $g$ ve $f$ için.
:::

::: exercise exr:spq-box-fails {level=3}
$\mathbb{R}^\omega$ içinde $x_k = (1/k, 1/k, 1/k, \dots)$ olsun.

1. Çarpım topolojisinde $x_k \to 0$ olduğunu gösterin. Daha genel olarak, bir dizinin, ancak ve ancak her koordinatta yakınsıyorsa çarpım topolojisinde yakınsadığını gösterin.
2. $(x_k)$ dizisinin kutu topolojisinde $0$'a yakınsamadığını ve orada hiçbir limitinin olmadığını gösterin.
:::

::: exercise exr:spq-projective-plane {level=3}
$D^2$ kapalı birim daire olsun; sınır çemberi üzerindeki $x$ için $x \sim -x$ olsun ve başka yapıştırma olmasın. $D^2/{\sim}$ uzayının $\mathbb{R}P^2$'ye homeomorf olduğunu gösterin. $D^2$'den $S^2$'nin üst yarısına giden $(u, v) \mapsto (u, v, \sqrt{1 - u^2 - v^2})$ dönüşümünü kullanın. Sonra $D^2/{\sim}$ uzayının neden $a b a b$ kelimesine sahip kare olduğunu açıklayın.
:::

::: exercise exr:spq-closed-subgroup {level=3}
$H$, bir $G$ topolojik grubunun alt grubu olsun.

1. $H$ kapalı olduğunda $R = \{ (x, y) \in G \times G : x^{-1} y \in H \}$ kümesinin kapalı olduğunu gösterin.
2. $q \colon G \to G/H$ bölüm dönüşümü olsun. $q \times q \colon G \times G \to G/H \times G/H$ dönüşümünün açık olduğunu gösterin.
3. $H$ kapalı olduğunda $G/H$'nin iki farklı noktasının ayrık açık komşuluklarının olduğunu çıkarın.
:::

::: exercise exr:spq-two-origins {level=4 source=munkres2000}
Her noktasının $\mathbb{R}^n$'ye homeomorf bir açık komşuluğu varsa uzaya $n$ boyutlu yerel Öklidyen denir. Manifoldlar, yerel Öklidyen olan ve sayılabilir tabana sahip Hausdorff uzayları olarak tanımlanır.

1. İki orijinli $L$ doğrusunun $1$ boyutlu yerel Öklidyen olduğunu ve sayılabilir bir tabana sahip olduğunu gösterin.
2. $L$'nin Hausdorff olmadığını, dolayısıyla bir manifold olmadığını gösterin.
3. $x$'i $q(x, 1)$'e ve $q(x, 2)$'ye gönderen $\mathbb{R} \to L$ dönüşümlerinin sürekli olduğunu, $\mathbb{R} \setminus \{ 0 \}$ yoğun kümesinde birbirine eşit olduğunu ve $0$'da farklı olduğunu gösterin. Bu, Hausdorff bir uzaya giden dönüşümler için neden olamaz?
:::

::: exercise exr:spq-tychonoff {level=4 source=tychonoff1930}
1930'da Tychonoff, bir $S$ kümesinin her elemanı için bir tane olmak üzere $I = [0, 1]$ kopyalarının $I^S$ çarpımlarını, temel açık kümenin sonlu sayıda koordinatı kısıtladığı topolojiyle inceledi. Bu, çarpım topolojisidir.

1. $I^S$'nin noktalarından, yani $S \to I$ dönüşümlerinden oluşan bir $(f_k)$ dizisinin, ancak ve ancak her $s \in S$ için $f_k(s) \to f(s)$ ise çarpım topolojisinde $f$'ye yakınsadığını gösterin.
2. $S = I$ olsun. $I \to I$ sürekli dönüşümlerinin kümesinin $I^I$ içinde kapalı olmadığını gösterin: her noktada, sürekli olmayan bir dönüşüme yakınsayan $f_k$ sürekli dönüşümleri bulun.
3. $I^{\mathbb{N}}$ üzerinde kutu topolojisiyle $f_k(n) = 1/k$ dizisinin, her noktada yakınsamasına rağmen hiçbir limitinin olmadığını gösterin. Bu, çarpım topolojisini neden her noktada yakınsama topolojisi yapar?
:::
