---
title: "İlişkili asallar"
source: content/A7-commutative-algebra/04-primary-decomposition/04-pdec-associated.md
source_hash: "84c12818"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birinci teklik teoremi radikalleri $\operatorname{rad}(I : x)$ idealleri aracılığıyla bulur. Bir Noether halkası üzerinde radikali bırakabiliriz: asallar, $A/I$'nın tek tek elemanlarının sıfırlayanlarıdır. Bu bakış her modül için işler.

## Elemanların sıfırlayanları

Bir $M$ $A$-modülünün bir $x$ elemanı için sıfırlayanı $\operatorname{Ann}(x) = \{a \in A : ax = 0\}$ bir idealdir. Bu, $Ax$ alt modülünün sıfırlayanıdır ve $Ax \cong A/\operatorname{Ann}(x)$ olur.

::: definition def:pdec-associated-prime (İlişkili asal)
$M$ bir $A$-modülü olsun. $A$'nın bir $\mathfrak{p}$ asalına, bir $x \in M$ için $\mathfrak{p} = \operatorname{Ann}(x)$ ise $M$'nin bir **ilişkili asal**ı (associated prime) denir. İlişkili asalların kümesi $\operatorname{Ass} M$'dir; halkanın adını belirtmek gerektiğinde $\operatorname{Ass}_A M$ yazılır.
:::

::: lean def:pdec-associated-prime
:::

Demek ki ancak ve ancak $M$'nin $A/\mathfrak{p}$'ye izomorf bir alt modülü varsa $\mathfrak{p} \in \operatorname{Ass} M$ olur. $M = A/I$ ve $x \in A$ için $\bar x$ sınıfının sıfırlayanı $(I : x)$'tir. Demek ki $A/I$'nın ilişkili asalları, $(I : x)$ idealleri arasındaki asallardır. Bazı yazarlar bunlara $I$'nın ilişkili asalları der.

::: example ex:pdec-ass-z12 ($\mathbb{Z}/12$'nin ilişkili asalları)
$M = \mathbb{Z}/12$ içinde $x$'in sınıfının sıfırlayanı $(12 : x) = (12 / \gcd(12, x))$'tir. Bu, $x = 6$ için $(2)$ ve $x = 4$ için $(3)$'tür; $x = 2$ ve $x = 3$ ise asal olmayan $(6)$ ve $(4)$ ideallerini verir. Demek ki $\operatorname{Ass} \mathbb{Z}/12 = \{(2), (3)\}$ olur; bunlar $(12) = (4) \cap (3)$'ün radikalleridir.
:::

::: example ex:pdec-ass-xy ($k[x, y]/(x^2, xy)$'nin ilişkili asalları)
$I = (x^2, xy)$ olmak üzere $M = k[x, y]/I$ olsun. @ex:pdec-colon-xy gereğince $y$'nin sınıfının sıfırlayanı $(I : y) = (x)$'tir, $x$'in sınıfınınki ise $(I : x) = (x, y)$'dir. İkisi de asaldır, dolayısıyla $\operatorname{Ass} M$'nin içindedirler. Aşağıdaki @prop:pdec-ass-decomposition başkalarının olmadığını gösterir.
:::

## Varlık ve sıfır bölenler

::: proposition prop:pdec-ass-nonempty (İlişkili asallar vardır)
$A$ Noether halkası ve $M$ bir $A$-modülü olsun. $x \neq 0$ olan $\operatorname{Ann}(x)$ ideallerinin kümesinin her maksimal elemanı asaldır. Demek ki $M \neq 0$ ise $\operatorname{Ass} M$ boş değildir ve $x \neq 0$ olan her $\operatorname{Ann}(x)$ bir ilişkili asalın içindedir.
:::

::: proof
$\operatorname{Ann}(x)$ bu kümede maksimal olsun. $x \neq 0$ olduğundan $A$ değildir. $b \notin \operatorname{Ann}(x)$ olmak üzere $ab \in \operatorname{Ann}(x)$ olsun. O zaman $bx \neq 0$ olur ve $\operatorname{Ann}(bx)$, $\operatorname{Ann}(x)$'i ve $a$'yı içerir. Maksimallik gereğince $\operatorname{Ann}(bx) = \operatorname{Ann}(x)$, dolayısıyla $a \in \operatorname{Ann}(x)$ olur. Geri kalanı için, $M \neq 0$ olduğunda küme boş değildir. $A$ Noether halkası olduğundan kümenin her elemanı maksimal bir elemanın içindedir.
:::

::: lean prop:pdec-ass-nonempty
:::

Bir $a \in A$ elemanı, $M$ içindeki bir $x \neq 0$ için $ax = 0$ ise $M$ üzerinde bir sıfır bölendir. $M = A \neq 0$ için bunlar $0$ ve A4, @def:rng-zero-divisor tanımındaki sıfır bölenlerdir.

::: theorem thm:pdec-zero-divisors (Sıfır bölenler ve ilişkili asallar)
$A$ Noether halkası ve $M$ bir $A$-modülü olsun. $M$ üzerindeki sıfır bölenlerin kümesi, $M$'nin ilişkili asallarının birleşimidir.
:::

::: proof
$\mathfrak{p} = \operatorname{Ann}(x) \in \operatorname{Ass} M$'nin her elemanı $x \neq 0$'ı sıfırlar, dolayısıyla bir sıfır bölendir. Tersine, $x \neq 0$ olmak üzere $ax = 0$ ise $a \in \operatorname{Ann}(x)$ olur ve $\operatorname{Ann}(x)$, @prop:pdec-ass-nonempty gereğince bir ilişkili asalın içindedir.
:::

::: lean thm:pdec-zero-divisors
:::

@exr:pdec-zero-divisors, zincir koşulunun sağlanmadığı bir örnek verir. $\mathbb{Z}/12$ için sıfır bölenler $(2) \cup (3)$ içindeki sınıflardır (@fig:pdec-zero-divisors). Aşağıdaki @prop:pdec-ass-decomposition ile, $a$ ancak ve ancak minimal bir ayrışımın radikallerinin birleşiminde ise $I$ modülünde bir sıfır bölendir.

::: figure fig:pdec-zero-divisors {fig=a7-pdec-zero-divisors width=0.6}
Bir çember üzerinde $\mathbb{Z}/12$'nin on iki sınıfı. $(2)$ içindeki sınıflar $0, 2, 4, 6, 8, 10$, $(3)$ içindekiler ise $0, 3, 6, 9$'dur. Birlikte, $\mathbb{Z}/12$ üzerindeki sekiz sıfır bölendir ve $0$ da bunların arasındadır. Öteki dört sınıf olan $1, 5, 7, 11$ tersinir elemanlardır.
:::

## Tam diziler ve yerelleştirme

::: proposition prop:pdec-ass-exact (Tam dizilerde ve yerelleştirmelerde ilişkili asallar)
$M$ bir $A$-modülü olsun.

1. Bir $0 \to M' \to M \to M'' \to 0$ tam dizisi için $\operatorname{Ass} M' \subseteq \operatorname{Ass} M \subseteq \operatorname{Ass} M' \cup \operatorname{Ass} M''$ olur.
2. Bir $\mathfrak{p}$ asalı için $\operatorname{Ass}(A/\mathfrak{p}) = \{\mathfrak{p}\}$ olur.
3. $A$ Noether halkası ve $S$ çarpımsal bir küme olsun. O zaman $\operatorname{Ass}_{S^{-1}A} S^{-1}M$, $S$ ile kesişmeyen $\mathfrak{p} \in \operatorname{Ass} M$'ler için $S^{-1}\mathfrak{p}$'lerden oluşur.
:::

::: proof
2\. madde için, $A/\mathfrak{p}$ tamlık bölgesinin bir $\bar x \neq 0$ elemanı ancak ve ancak $a \in \mathfrak{p}$ ise $a \bar x = 0$ eşitliğini sağlar. Demek ki sıfırdan farklı her elemanın sıfırlayanı $\mathfrak{p}$'dir, $0$'ın sıfırlayanı ise $A$'dır.

1\. madde için $M'$'yü $M$'nin bir alt modülü olarak görün. $M'$'nün bir elemanının $M$ içindeki sıfırlayanı aynıdır; bu, birinci kapsamayı verir. $x \in M$ olmak üzere $\mathfrak{p} = \operatorname{Ann}(x)$, dolayısıyla $Ax \cong A/\mathfrak{p}$ olsun. $Ax \cap M' \neq 0$ ise içinde bir $y \neq 0$ vardır ve 2. madde gereğince $\operatorname{Ann}(y) = \mathfrak{p}$, dolayısıyla $\mathfrak{p} \in \operatorname{Ass} M'$ olur. $Ax \cap M' = 0$ ise $Ax$, $M''$ içindeki görüntüsüne izomorf olarak gider; dolayısıyla $x$'in görüntüsünün sıfırlayanı $\mathfrak{p}$'dir ve $\mathfrak{p} \in \operatorname{Ass} M''$ olur.

3\. madde için $\mathfrak{p} \cap S = \emptyset$ olmak üzere $\mathfrak{p} = \operatorname{Ann}(x)$ olsun. $(a/s)(x/1) = 0$ ise bir $t \in S$ için $tax = 0$, dolayısıyla $ta \in \mathfrak{p}$ ve $a \in \mathfrak{p}$ olur. Demek ki $\operatorname{Ann}(x/1) = S^{-1}\mathfrak{p}$ olur; bu, @thm:lclz-prime-correspondence gereğince bir asaldır. Tersine, $\operatorname{Ann}(x/s)$, $S^{-1}A$'nın bir asalı olsun. Aynı teorem gereğince bu, $S$ ile kesişmeyen bir $\mathfrak{p}$ asalı için $S^{-1}\mathfrak{p}$'dir; bu $\mathfrak{p}$, onun daraltılmışıdır. $A$ Noether halkası olduğundan $\mathfrak{p} = (a_1, \dots, a_n)$ olur. $(a_i/1)(x/s) = 0$ eşitliğinden, $t_i a_i x = 0$ olan $t_i \in S$ elde ederiz. $t = t_1 \cdots t_n$ koyun. O zaman $\mathfrak{p} \subseteq \operatorname{Ann}(tx)$ olur. $b tx = 0$ ise $(b/1)(x/s) = 0$, dolayısıyla $b \in \mathfrak{p}$ olur. Demek ki $\operatorname{Ann}(tx) = \mathfrak{p}$ ve $\mathfrak{p} \in \operatorname{Ass} M$ olur.
:::

::: lean prop:pdec-ass-exact
:::

::: proposition prop:pdec-ass-finite (Sonlu sayıda ilişkili asal)
$A$ Noether halkası ve $M$ sonlu üreteçli bir $A$-modülü olsun. O zaman $M$'nin, $\mathfrak{p}_i$ asalları için $M_i / M_{i - 1} \cong A/\mathfrak{p}_i$ olan bir $0 = M_0 \subsetneq M_1 \subsetneq \dots \subsetneq M_n = M$ alt modül zinciri vardır. Böyle her zincir için $\operatorname{Ass} M \subseteq \{\mathfrak{p}_1, \dots, \mathfrak{p}_n\}$ olur. Özel olarak $\operatorname{Ass} M$ sonludur.
:::

::: proof
$M$ modülü A4, @prop:noeth-fg-module gereğince Noether'dir. $M \neq 0$ ise @prop:pdec-ass-nonempty, $\operatorname{Ann}(x_1) = \mathfrak{p}_1$'i asal olan bir $x_1$ verir ve $M_1 = A x_1 \cong A/\mathfrak{p}_1$ koyarız. $M_1 \neq M$ ise $M/M_1$ içinde aynı adım, $M_2/M_1 \cong A/\mathfrak{p}_2$ olan bir $M_2 \supsetneq M_1$ verir ve böyle sürer. Zincir kesin olarak artar, dolayısıyla $M$'ye ulaşır. Kapsama için, @prop:pdec-ass-exact önermesinin 1. maddesini $0 \to M_{i - 1} \to M_i \to A/\mathfrak{p}_i \to 0$ dizisine uygulamak, 2. madde gereğince $\operatorname{Ass} M_i \subseteq \operatorname{Ass} M_{i - 1} \cup \{\mathfrak{p}_i\}$ verir. $i$ üzerinde tümevarım ispatı bitirir.
:::

::: lean prop:pdec-ass-finite
:::

Kapsama kesin olabilir. $M = \mathbb{Z}$ için $0 \subsetneq 2\mathbb{Z} \subsetneq \mathbb{Z}$ zincirinin çarpanları $\mathbb{Z}$ ve $\mathbb{Z}/2$, dolayısıyla asalları $(0)$ ve $(2)$'dir. Ama sıfırdan farklı her tam sayının sıfırlayanı $(0)$ olduğundan $\operatorname{Ass} \mathbb{Z} = \{(0)\}$ olur.

## İlişkili asallar ve destekler

::: theorem thm:pdec-ass-supp (İlişkili asallar ve destek)
$A$ Noether halkası ve $M$ sonlu üreteçli bir $A$-modülü olsun. O zaman $\operatorname{Ass} M \subseteq \operatorname{Supp} M$ olur ve $\operatorname{Ass} M$'nin minimal elemanları ile $\operatorname{Supp} M$'nin minimal elemanları aynıdır. Bunlar $\operatorname{Ann}(M)$ üzerindeki minimal asallardır.
:::

::: proof
$\mathfrak{p} = \operatorname{Ann}(x)$ olsun. Hiçbir $s \notin \mathfrak{p}$, $x$'i sıfırlamaz, dolayısıyla $M_{\mathfrak{p}}$ içinde $x/1 \neq 0$ ve $\mathfrak{p} \in \operatorname{Supp} M$ olur.

$\mathfrak{p}$, $\operatorname{Supp} M$'nin minimal bir elemanı olsun. O zaman $M_{\mathfrak{p}} \neq 0$ olur ve $A_{\mathfrak{p}}$, @prop:nart-stability gereğince Noether halkasıdır. Demek ki @prop:pdec-ass-nonempty gereğince $M_{\mathfrak{p}}$'nin bir ilişkili asalı vardır. Bu, @prop:pdec-ass-exact önermesinin 3. maddesi gereğince, $\mathfrak{p}' \subseteq \mathfrak{p}$ olan bir $\mathfrak{p}' \in \operatorname{Ass} M$ için $\mathfrak{p}' A_{\mathfrak{p}}$'dir. Şimdi ispatın birinci adımı gereğince $\mathfrak{p}' \in \operatorname{Supp} M$, dolayısıyla minimallik gereğince $\mathfrak{p}' = \mathfrak{p}$ olur. Demek ki $\operatorname{Supp} M$'nin minimal elemanları $\operatorname{Ass} M$'nin içindedir. $\operatorname{Ass} M \subseteq \operatorname{Supp} M$ olduğundan orada da minimaldirler.

@thm:lclz-support gereğince $\operatorname{Supp} M = V(\operatorname{Ann}(M))$ olur, dolayısıyla minimal elemanları $\operatorname{Ann}(M)$ üzerindeki minimal asallardır. @prop:prsp-minimal-exist gereğince $\operatorname{Supp} M$'nin her elemanı bunlardan birini içerir. $\mathfrak{p}$, $\operatorname{Ass} M$ içinde minimal olsun. $\operatorname{Supp} M$'nin, $\operatorname{Ass} M$ içinde bulunan bir $\mathfrak{p}_0$ minimal elemanını içerir. Demek ki $\mathfrak{p} = \mathfrak{p}_0$ olur.
:::

::: lean thm:pdec-ass-supp
:::

$M = A/I$ için teorem, $I$'nın minimal asallarının $A/I$'nın ilişkili asalları olduğunu ve her ilişkili asalın bunlardan birini içerdiğini söyler. @eq:lclz-supp-cyclic ile $\operatorname{Supp}(A/I) = V(I)$ olur. @fig:pdec-ass-supp, $I = (x^2, xy)$ için iki kümeyi de çizer.

::: figure fig:pdec-ass-supp {fig=a7-pdec-ass-supp width=0.85}
Solda, $\operatorname{Spec} k[x, y]$ içinde $k[x, y]/(x^2, xy)$'nin desteği: $(x)$'i içeren bütün asallar, yani $x = 0$ doğrusunun jenerik noktası ve kapalı noktaları. Sağda, iki ilişkili asalı: doğrunun jenerik noktası $(x)$ ve gömülü olan orijin $(x, y)$.
:::

## Bir ayrışımın asalları

::: proposition prop:pdec-ass-decomposition (Radikaller ilişkili asallardır)
$A$ Noether halkası ve $I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$, $\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$ olan bir minimal primer ayrışım olsun. O zaman $\operatorname{Ass}(A/I) = \{\mathfrak{p}_1, \dots, \mathfrak{p}_r\}$ olur.
:::

::: proof
$(I : x)$ asal ise radikaline eşittir, dolayısıyla @thm:pdec-first-uniqueness gereğince bir $\mathfrak{p}_i$'dir. Tersine, $i$'yi sabit tutun ve $x_i \notin \mathfrak{q}_i$ olan bir $x_i \in \bigcap_{j \neq i} \mathfrak{q}_j$ seçin. O zaman $(I : x_i) = (\mathfrak{q}_i : x_i)$, @lem:pdec-colon-primary gereğince $\mathfrak{p}_i$-primerdir. @prop:nart-radical-power gereğince bir $n \ge 1$ için $\mathfrak{p}_i^n$'yi içerir, dolayısıyla $\mathfrak{p}_i^n x_i \subseteq I$ olur. $\mathfrak{p}_i^0 = A$ olmak üzere böyle en küçük $n$'yi ve $y \notin I$ olan bir $y \in \mathfrak{p}_i^{n - 1} x_i$ alın. O zaman $\mathfrak{p}_i y \subseteq I$ olur ve $y$ öteki her $\mathfrak{q}_j$'nin içinde olduğundan $y \notin \mathfrak{q}_i$ olur. Demek ki $(I : y) = (\mathfrak{q}_i : y)$, $\mathfrak{p}_i$-primerdir ve $\mathfrak{p}_i$'yi içerir. Dolayısıyla $(I : y) = \mathfrak{p}_i$ olur.
:::

::: lean prop:pdec-ass-decomposition
:::

Demek ki $I = (x^2, xy)$ için, @ex:pdec-ass-xy örneğinin beklediği gibi, $\operatorname{Ass}(A/I) = \{(x), (x, y)\}$ olur. $\mathbb{Z}/12$'de önerme @ex:pdec-ass-z12 örneğini yeniden verir.

::: check chk:pdec-associated
1. $\operatorname{Ass} \mathbb{Z}/8$ ve $\operatorname{Ass} (\mathbb{Z} \oplus \mathbb{Z}/6)$'yı bulun.
2. $k[x, y]/(x^2, xy)$ içindeki hangi sınıfların sıfırlayanı $(x, y)$'dir?
3. $1 + x$, $k[x, y]/(x^2, xy)$ içinde bir sıfır bölen midir?
:::
