---
title: "Çözümler"
source: content/A7-commutative-algebra/01-prime-spectrum/solutions.md
source_hash: "f22c73ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:prsp-opening
1. $60 = 2^2 \cdot 3 \cdot 5$ olduğundan $(2)$, $(3)$ ve $(5)$'te sıfır olur. $(7)$'deki değeri $60 \bmod 7 = 4 \in \mathbb{F}_7$'dir.
2. $25 = 26 - 1$ ve $64 = 65 - 1$ olduğundan $x^2 + 1$'in $13$ modülündeki kökleri $5$ ve $8$'dir. Noktalar $(13, x - 5)$ ve $(13, x - 8)$'dir.
3. Evet. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ bir cisimdir, dolayısıyla $(x^2 + 1)$, kalan sınıfı cismi $\mathbb{C}$ olan bir kapalı noktadır. $\mathbb{C}[x]$ içinde $x^2 + 1 = (x - i)(x + i)$'dir, dolayısıyla ideal asal değildir ve bir nokta değildir.
:::

::: answer chk:prsp-radical
1. $100 = 2^2 \cdot 5^2$ olduğundan asallar $(2)$ ve $(5)$, nilradikal ise $(10)$'dur. $10$ elemanı sıfırdan farklıdır ve $10^2 = 0$'dır.
2. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ bir cisimdir, dolayısıyla $(x^2 + 1)$ asaldır ve bu yüzden radikaldir. $(x^2 - 2x + 1) = ((x - 1)^2)$ ideali radikal değildir: $(x - 1)^2$'yi içerir ama $x - 1$'i içermez. Radikali $(x - 1)$'dir.
3. $f^n = 0$ ise $f^n \in \mathfrak{p}$'dir, dolayısıyla $\mathfrak{p}$ asal olduğu için $f \in \mathfrak{p}$'dir.
:::

::: answer chk:prsp-zariski
1. $V(x^2 - 1) = \{(x - 1), (x + 1)\}$'dir ve $D(x^2 - 1)$, $\operatorname{Spec}\mathbb{C}[x]$'ten bu iki noktanın çıkarılmış hâlidir.
2. Her ikisi için de hayır. Boş olmayan bir açık küme sonsuzdur, dolayısıyla $\{(0)\}$ açık değildir. Sıfırdan farklı asalların tümleyeni $\{(0)\}$'dır ve bu kapalı değildir.
3. Bir asal ancak ve ancak $f$'yi içeriyorsa $f^2$'yi içerir.
4. $(5, x - 2) \cap \mathbb{Z} = (5)$ ve $(x^2 + 1) \cap \mathbb{Z} = (0)$'dır.
:::

::: answer chk:prsp-correspondence
1. @thm:prsp-correspondence gereğince kapanış $V(x - y)$, yani $x - y$'yi içeren asalların kümesidir. $x - y = (x - 1) - (y - 1)$ olduğundan $(x - 1, y - 1)$'i içerir.
2. $I(\{(2), (5)\}) = (2) \cap (5) = (10)$ ideali.
3. $30 = 2 \cdot 3 \cdot 5$ olduğundan halka $\mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$'tir ve $2^3 = 8$ idempotenti vardır: $0, 1, 6, 10, 15, 16, 21, 25$. Spektrumun üç kapalı noktası vardır ve ayrıktır, dolayısıyla $8$ alt kümenin hepsi hem açık hem kapalıdır.
:::

::: answer chk:prsp-irreducible
1. Hayır. $\{(2)\}$ ve $\{(3)\}$ kapalı noktalarının birleşimidir ve bunlar bileşenleridir.
2. $(x^2 y, x y^3)$'ün radikali $(xy)$'dir, dolayısıyla minimal asallar $(x)$ ve $(y)$'dir.
3. Jenerik nokta $(y - x^2)$'dir; $\mathbb{C}[x, y]/(y - x^2) \cong \mathbb{C}[x]$ olduğundan bu asaldır. Üzerindeki bir kapalı nokta $(x - 1, y - 1)$'dir.
:::

::: answer chk:prsp-noetherian
1. $x^2 y - y = y(x - 1)(x + 1)$ olduğundan bileşenler $V(y)$, $V(x - 1)$ ve $V(x + 1)$'dir. Karakteristik $2$ iken $x - 1 = x + 1$'dir ve yalnızca iki bileşen vardır.
2. $360 = 2^3 \cdot 3^2 \cdot 5$ olduğundan minimal asallar $(2)$, $(3)$ ve $(5)$'tir. Kesişimleri $(30)$'dur ve $\mathbb{Z}/360$ içinde $30^3 = 0$'dır, dolayısıyla bu nilradikaldir.
3. Evet. Sonlu bir uzayın sonlu sayıda kapalı kümesi vardır, dolayısıyla kapalı kümelerin her azalan zinciri durur.
:::

::: answer chk:prsp-dimension
1. $\mathbb{Z}/n$'nin her asalı maksimaldir, dolayısıyla $\dim\mathbb{Z}/n = 0$'dır. $\mathbb{Z} \times \mathbb{Z}$'nin spektrumu, $\operatorname{Spec}\mathbb{Z}$'nin yan yana iki kopyasıdır, dolayısıyla $\dim(\mathbb{Z} \times \mathbb{Z}) = 1$'dir.
2. $(0) \subsetneq (3) \subsetneq (3, x^2 + 1)$ zinciri orada biter, dolayısıyla yükseklik en az $2$'dir. @prop:prsp-dim-zx gereğince en çok $2$'dir, dolayısıyla $2$'dir.
3. $(0) \subsetneq (xy - z) \subsetneq (x, z) \subsetneq (x, y, z)$. Burada bölüm halkası $k[x, y]$ olduğu için $(xy - z)$ asaldır ve $xy - z \in (x, z)$'dir.
:::

::: solution exr:prsp-primes-zn
@alg:prsp-primes-zn gereğince $\mathbb{Z}/12$'nin asalları $(2)$ ve $(3)$, $\mathbb{Z}/30$'unkiler $(2)$, $(3)$ ve $(5)$'tir. Her bölüm halkası bir cisimdir, dolayısıyla hepsi maksimaldir. $\mathbb{Z}/12$ içinde $7$ elemanının değerleri $1 \in \mathbb{F}_2$ ve $1 \in \mathbb{F}_3$'tür. $\mathbb{Z}/30$ içinde değerleri $1 \in \mathbb{F}_2$, $1 \in \mathbb{F}_3$ ve $2 \in \mathbb{F}_5$'tir.
:::

::: solution exr:prsp-nilradical-examples
$72 = 2^3 \cdot 3^2$ olduğundan $\mathbb{Z}/72$'nin nilradikali, $12$ elemanı $0, 6, 12, \dots, 66$ olan $(6)$'dır. Gerçekten $6^3 = 216 = 3 \cdot 72$'dir.

$k[x]$ içinde $x^3 - x^2 = x^2(x - 1)$'dir. $k[x]$'in bunu içeren asalları $(x)$ ve $(x - 1)$'dir, dolayısıyla bölüm halkasının iki asalı $(\bar{x})$ ve $(\bar{x} - 1)$'dir. Nilradikal bunların kesişimi, yani $(x^2 - x)$'in görüntüsüdür. Gerçekten $(x^2 - x)^2$, $x^2(x - 1)$'in bir katıdır.
:::

::: solution exr:prsp-field-product
Bir cismin biricik asalı $(0)$'dır, dolayısıyla $\operatorname{Spec} k$ bir noktadır ve bu nokta kapalıdır. @eq:prsp-spec-product gereğince $k \times k$'nin asalları $k \times 0$ ve $0 \times k$'dir. Her ikisi de maksimaldir, dolayısıyla her iki nokta da kapalıdır. Her noktanın tümleyeni öteki noktadır, dolayısıyla her nokta açıktır da ve topoloji ayrıktır.
:::

::: solution exr:prsp-spec-z-topology
$\operatorname{Spec}\mathbb{Z}$'nin kapalı kümeleri $V(0)$, yani bütün uzay, ve $n \neq 0$'ın asal bölenlerinin sonlu $V(n)$ kümeleridir.

1. Ancak ve ancak $I = 0$ ise $(0) \in V(I)$'dır. Dolayısıyla boş olmayan her açık küme $(0)$'ı içerir ve bunların herhangi ikisi orada kesişir.
2. $V(n)$ sonsuz sayıda asal içeriyorsa $n$'nin sonsuz sayıda asal böleni vardır, dolayısıyla $n = 0$'dır. Dolayısıyla verilen kümeyi içeren biricik kapalı küme bütün uzaydır.
3. Alt kümenin kapalı kümeleri, onun sonlu alt kümeleri ve alt kümenin kendisidir; bu, sonlu tümleyenler topolojisidir. Kuazi kompakttır: bir açık örtüde boş olmayan bir üye sonlu sayıda noktayı dışarıda bırakır ve sonlu sayıda üye daha bunları örter. Boş olmayan iki açık küme, sonsuz bir küme içinde sonlu tümleyenlidir, dolayısıyla kesişirler ve hiçbir iki noktanın çevresinde ayrık açık kümeler yoktur.
:::

::: solution exr:prsp-closed-sets
1. Her asal $0$'ı içerir ve hiçbir asal $1$'i içermez.
2. Bir $\mathfrak{p}$ asalı ancak ve ancak her $I_j$'yi içeriyorsa $\sum_j I_j$'yi içerir, çünkü toplam, hepsini içeren en küçük idealdir.
3. $II' \subseteq I \cap I' \subseteq I$ olduğundan ve aynısı $I'$ için de geçerli olduğundan 4. kural $V(I) \cup V(I') \subseteq V(I \cap I') \subseteq V(II')$ verir. Ters kapsama, @prop:prsp-closed-sets önermesinden sonraki akıl yürütmedir.
4. $I \subseteq I' \subseteq \mathfrak{p}$ ise $I \subseteq \mathfrak{p}$'dir.
:::

::: solution exr:prsp-idempotents
$e(1 - e) = 0$ olduğundan her asal $e$ ile $1 - e$'den tam olarak birini içerir, dolayısıyla $V(1 - e) = D(e)$ hem açık hem kapalıdır.

1. $u = e(1 - e')$ elemanı $u^2 = e^2(1 - e')^2 = u$'yu sağlar. $\mathfrak{p}$ bir asal olsun. $\mathfrak{p} \in D(e) = D(e')$ ise $e' \notin \mathfrak{p}$'dir, dolayısıyla $1 - e' \in \mathfrak{p}$ ve $u \in \mathfrak{p}$'dir. Değilse $e \in \mathfrak{p}$'dir ve yine $u \in \mathfrak{p}$'dir. @thm:prsp-nilradical gereğince $u$ nilpotenttir ve $u = u^n = 0$'dır. Dolayısıyla $e = ee'$'dür. Simetri gereği $e' = e'e$'dir, dolayısıyla $e = e'$'dür.
2. $W = V(J)$, tümleyeni $V(I)$ olan hem açık hem kapalı bir küme olsun. O zaman $V(I + J) = V(I) \cap V(J) = \emptyset$'dir, dolayısıyla $I + J$ hiçbir maksimal idealin içinde değildir ve $I + J = A$'dır (A4, @prop:rquo-maximal-exists). Ayrıca $V(IJ) = V(I) \cup V(J)$ bütün uzaydır, dolayısıyla $IJ$ her asalın içindedir ve $IJ \subseteq \operatorname{nil}(A)$'dır.
3. $ab \in IJ$ olduğundan $ab$ nilpotenttir. $a^n$ ve $b^n$'yi içeren bir asal $a$ ve $b$'yi, dolayısıyla $a + b = 1$'i içerir. Demek ki $(a^n) + (b^n) = A$'dır. Çarpımları $((ab)^n) = 0$'dır, dolayısıyla Çin kalan teoremi (A4, @thm:rcrt-crt) gereğince $A \to A/(a^n) \times A/(b^n)$ dönüşümü bir izomorfizmadır. $e$'nin görüntüsü $(0, 1)$ olsun. O zaman $e^2 = e$, $e \in (a^n) \subseteq I$ ve $1 - e \in (b^n) \subseteq J$'dir. $\mathfrak{p} \in V(J)$ ise $1 - e \in J \subseteq \mathfrak{p}$'dir. $1 - e \in \mathfrak{p}$ ise $e \notin \mathfrak{p}$'dir, dolayısıyla $I \not\subseteq \mathfrak{p}$ ve $\mathfrak{p} \in V(J)$'dir. Demek ki $V(1 - e) = W$'dur.

1 ve 3. adımlar birebirliği ve örtenliği verir. $\emptyset$ ve $\operatorname{Spec} A$ kümeleri $e = 0$ ve $e = 1$'den gelir; $A \neq 0$ iken bunlar farklıdır. Dolayısıyla hem açık hem kapalı olan kümeler, ancak ve ancak idempotentler yalnızca $0$ ve $1$ ise yalnızca bunlardır.
:::

::: solution exr:prsp-dual-numbers
$k[x]$'in $x^2$'yi içeren asalları $x$'i içeren asallardır, dolayısıyla $\operatorname{Spec} k[x]/(x^2)$ tek bir noktadan, $(\bar{x})$'ten oluşur. $\operatorname{Spec} k$ de tek bir noktadan oluşur ve tek noktalı iki uzay homeomorftur. Halkalar farklıdır, çünkü yalnızca birinde sıfırdan farklı bir nilpotent vardır.

Bir $A$ halkası için @prop:prsp-functorial, $\operatorname{Spec} A/\operatorname{nil}(A)$'yı homeomorf olarak $V(\operatorname{nil}(A))$ üzerine götürür. @thm:prsp-nilradical gereğince her asal $\operatorname{nil}(A)$'yı içerir, dolayısıyla bu kapalı küme $\operatorname{Spec} A$'nın tamamıdır.
:::

::: solution exr:prsp-real-line
1. $\operatorname{ev}_z$'nin görüntüsü $z$ gerçekse $\mathbb{R}$'dir; değilse $1$ ve $z$, $\mathbb{C}$'yi gerdiğinden $\mathbb{C}$'dir. Her iki durumda da bu bir cisimdir, dolayısıyla çekirdek maksimaldir. Gerçek $z$ için çekirdek $(x - z)$'dir. $z \notin \mathbb{R}$ için $(x - z)(x - \bar{z}) = x^2 - 2\operatorname{Re}(z)\,x + \lvert z \rvert^2$ polinomunun katsayıları gerçektir ve bu polinom çekirdeğin içindedir. Gerçek kökü yoktur, dolayısıyla indirgenemezdir ve bir maksimal ideal üretir; bu ideal çekirdektir.
2. $\mathbb{R}[x]$ bir esas ideal bölgesi olduğundan bir kapalı nokta, $p$ indirgenemez olmak üzere bir $(p)$ maksimal idealidir. Cebirin temel teoremi gereğince $p$'nin bir $z \in \mathbb{C}$ kökü vardır. O zaman $(p) \subseteq \ker\operatorname{ev}_z$'dir ve çekirdek has ideal olduğundan bunlar eşittir.
3. $f \in \mathbb{R}[x]$ için $f(\bar{z}) = \overline{f(z)}$'dir, dolayısıyla $\operatorname{ev}_z$ ile $\operatorname{ev}_{\bar{z}}$'nin çekirdeği aynıdır. Tersine, çekirdekler aynıysa 1. maddedeki üreteç $w$'de sıfır olur. Bu üretecin kökleri yalnızca $z$ ve $\bar{z}$'dir.
:::

::: solution exr:prsp-nil-polynomial
$A[x]$'in nilradikali bir idealdir ve $a_i$ nilpotent olmak üzere her $a_i x^i$ terimi nilpotenttir. Dolayısıyla katsayıları nilpotent olan her polinom nilpotenttir.

Tersine, $f \in A[x]$ nilpotent olsun ve $\mathfrak{p}$, $A$'nın bir asalı olsun. $f$'nin $(A/\mathfrak{p})[x]$ içindeki görüntüsü nilpotenttir. Bu halka bir tamlık bölgesidir, dolayısıyla görüntü $0$'dır ve $f$'nin her katsayısı $\mathfrak{p}$'nin içindedir. Bu her $\mathfrak{p}$ için geçerlidir, dolayısıyla @thm:prsp-nilradical gereğince her katsayı nilpotenttir.
:::

::: solution exr:prsp-basic-open
1. $D(f) \subseteq D(g)$ olması ancak ve ancak $V(g) \subseteq V(f)$ ise, yani $g$'yi içeren her asal $f$'yi içeriyorsa doğrudur. @cor:prsp-radical-primes gereğince bu, $f \in \operatorname{rad}((g))$ demektir.
2. Temel açık kümeler bir taban oluşturur, dolayısıyla temel açık kümelerle bir $D(f) \subseteq \bigcup_j D(g_j)$ örtüsünü ele almak yeterlidir. $J$, $g_j$'lerin ürettiği ideal olsun. O zaman $V(J) \subseteq V(f)$'dir, dolayısıyla @cor:prsp-radical-primes gereğince $f \in \operatorname{rad}(J)$'dir. Dolayısıyla sonlu bir $F$ kümesi için $f^n = \sum_{j \in F} a_j g_j$'dir. 1. maddedeki gibi $D(f) \subseteq \bigcup_{j \in F} D(g_j)$'dir.
:::

::: solution exr:prsp-correspondence
Madde 2. $V(I(Y))$ kümesi kapalıdır. Her $\mathfrak{p} \in Y$, $I(Y)$'yi içerdiğinden bu küme $Y$'yi içerir. $V(J)$, $Y$'yi içeren bir kapalı küme olsun. O zaman her $\mathfrak{p} \in Y$ için $J \subseteq \mathfrak{p}$'dir, dolayısıyla $J \subseteq I(Y)$ ve $V(I(Y)) \subseteq V(J)$'dir. Demek ki $V(I(Y))$, $Y$'yi içeren en küçük kapalı kümedir.

Madde 3. $I(Y)$ ideali, @eq:prsp-ideal-of-set eşitliğinden sonraki açıklama gereğince radikaldir. Bir $I$ radikal ideali için 1. madde $I(V(I)) = \operatorname{rad}(I) = I$ verir. Kapalı bir $Y$ kümesi için 2. madde $V(I(Y)) = \overline{Y} = Y$ verir. Dolayısıyla iki dönüşüm birbirinin tersidir. Her ikisi de, @prop:prsp-closed-sets önermesinin 4. kuralı ve @eq:prsp-ideal-of-set eşitliğinden sonraki açıklama gereğince kapsamaları ters çevirir.
:::

::: solution exr:prsp-dim-zx
1. $P \cap \mathbb{Z} = 0$ olduğundan $P$'nin sıfırdan farklı her elemanının derecesi pozitiftir. $f \in P$, sıfırdan farklı ve en küçük $d \ge 1$ dereceli olsun. $c$ içerik ve $f_0$ ilkel olmak üzere (A4, @def:pring-primitive) $f = c f_0$ yazın. $c \notin P$ olduğundan $f_0 \in P$'dir, dolayısıyla $f$'yi ilkel alabiliriz. $f = gh$ ise çarpanlardan biri $P$'nin içindedir, diyelim ki $g$. O zaman $\deg g \ge d$'dir, dolayısıyla $h$, $1$ içeriğini bölen bir sabittir ve $h = \pm 1$'dir. Demek ki $f$ indirgenemezdir. Şimdi $g \in P$ olsun. $\mathbb{Q}[x]$ içinde bölün: $\deg r < d$ olmak üzere $g = qf + r$. $mq, mr \in \mathbb{Z}[x]$ olan sıfırdan farklı bir $m$ tam sayısı için $mr = mg - (mq)f \in P$'nin derecesi $d$'den küçüktür, dolayısıyla $r = 0$'dır. $q_0$ ilkel, $b > 0$ ve $\gcd(a, b) = 1$ olmak üzere $q = (a/b)q_0$ yazın. O zaman $bg = a q_0 f$'dir. Gauss lemması (A4, @thm:pring-gauss-lemma) gereğince $q_0 f$ ilkeldir. Sağ tarafın içeriği $\lvert a \rvert$'dır ve $b$ onu böler, dolayısıyla $b = 1$ ve $P = (f)$'dir.
2. $P' \supsetneq (f)$ asal olsun ve $g \notin (f)$ olan bir $g \in P'$ alın. 1. maddedeki akıl yürütme, $f$'nin $\mathbb{Q}[x]$ içinde $g$'yi bölmediğini gösterir. $f$, $\mathbb{Q}[x]$ içinde indirgenemez olduğundan (A4, @prop:pring-irreducible-over-fraction-field) orada $f$ ile $g$'nin ortak çarpanı yoktur. Dolayısıyla bazı $u, v \in \mathbb{Q}[x]$ için $uf + vg = 1$'dir. Bunu, $u$ ve $v$'nin paydalarını yok eden, sıfırdan farklı bir $d$ tam sayısıyla çarpın. O zaman $d \in P'$'dür, dolayısıyla $P' \cap \mathbb{Z}$ sıfırdan farklı bir $(p)$ asalıdır.
3. $p$'yi içeren asallar, $\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$'in asallarıyla eşleşir. Bunlar $(0)$ ve $\bar{g}$ monik ve indirgenemez olmak üzere $(\bar{g})$ idealleridir. Ters görüntüleri $(p)$ ve bir monik $g$ kaldırması için $(p, g)$'dir.
4. Bir $P$ asalı için $P \cap \mathbb{Z}$, $0$ ya da $(p)$'dir. 1 ve 3. maddeler dört türü verir. 1 ve 2. maddelerle birlikte @prop:prsp-dim-zx ispatı $\dim\mathbb{Z}[x] = 2$ olduğunu gösterir.
:::

::: solution exr:prsp-reduced-dim-zero
1. $S = \{s f^n : s \notin \mathfrak{p}, n \ge 0\}$ kümesi çarpımlar altında kapalıdır ve $1$'i içerir. $0 \notin S$ olduğunu varsayalım. @thm:prsp-nilradical ispatı, $f$'nin kuvvetleri yerine $S$ konarak, $\mathfrak{q} \cap S = \emptyset$ olan bir $\mathfrak{q}$ asalı verir. $A \setminus \mathfrak{p} \subseteq S$ olduğundan $\mathfrak{q} \subseteq \mathfrak{p}$'dir ve $f \in \mathfrak{p} \setminus \mathfrak{q}$'dur. Uzunluğu $1$ olan bu zincir $\dim A = 0$ ile çelişir. Demek ki bir $s \notin \mathfrak{p}$ için $s f^n = 0$'dır ve $s \neq 0$ olduğundan $n \ge 1$'dir. O zaman $(sf)^n = s^{n - 1} \cdot s f^n = 0$'dır. $A$ indirgenmiş olduğundan $sf = 0$'dır.
2. $\mathfrak{p} \in V(f)$ olsun ve $s$'yi 1. maddedeki gibi alın. O zaman $\mathfrak{p} \in D(s)$'dir. Her $\mathfrak{q} \in D(s)$ için $sf = 0 \in \mathfrak{q}$ ve $s \notin \mathfrak{q}$'dur, dolayısıyla $f \in \mathfrak{q}$'dur. Demek ki $D(s) \subseteq V(f)$'dir ve $V(f)$ açıktır. Dolayısıyla $D(f)$ kapalıdır.
3. @prop:prsp-idempotents gereğince bir $e$ idempotenti için $D(f) = V(1 - e) = D(e)$'dir. @exr:prsp-basic-open gereğince bir $n$ için $e = e^n \in (f)$'dir ve bazı $m$ ve $a$ için $f^m = ae$'dir. O zaman $(f(1 - e))^m = ae(1 - e)^m = 0$'dır, dolayısıyla $f(1 - e) = 0$ ve $f = fe \in (e)$'dir. Demek ki $(f) = (e)$'dir.
:::

::: solution exr:prsp-localization-image
1. $Q$, $\mathbb{Z}_{(p)}$'nin bir asalı olsun. Her $b$ paydası tersinirdir, dolayısıyla ancak ve ancak $a \in Q$ ise $a/b \in Q$'dur. Dolayısıyla $Q$, $\mathbb{Z}$'nin bir asalı olan $Q \cap \mathbb{Z}$ ile üretilir. Bir $q \neq p$ asalı $\mathbb{Z}_{(p)}$ içinde tersinirdir, dolayısıyla $Q \cap \mathbb{Z}$, $0$ ya da $(p)$'dir ve $Q$, $(0)$ ya da $p\mathbb{Z}_{(p)}$'dir. $\mathbb{Z}_{(p)} \subseteq \mathbb{Q}$ bir tamlık bölgesi olduğundan ve $p\mathbb{Z}_{(p)}$ dışındaki her eleman tersinir olduğundan her ikisi de asaldır.
2. Dönüşüm $Q$'yu $Q \cap \mathbb{Z}$'ye götürür. Dolayısıyla $(0) \mapsto (0)$'dır ve $p \mid ab$ ve $p \nmid b$ olması $p \mid a$ verdiğinden $p\mathbb{Z}_{(p)} \mapsto (p)$'dir.
3. Küme, kapanışı bütün uzay olan $(0)$'ı içerir, dolayısıyla kapalı değildir. Tümleyeni sonsuzdur ve $(0)$'ı içermez, dolayısıyla o da kapalı değildir ve küme açık değildir.
:::

::: solution exr:prsp-hochster
Uzay @prop:prsp-quasi-compact gereğince kuazi kompakttır ve Kısım 1.8 gereğince $T_0$'dır.

@exr:prsp-basic-open gereğince her $D(f)$ kuazi kompakttır ve bu kümeler bir taban oluşturur. Kuazi kompakt bir açık küme temel açık kümelerin bir birleşimidir, dolayısıyla sonlu bir $D(f_1) \cup \dots \cup D(f_m)$ birleşimidir. Böyle iki küme için @eq:prsp-basic-meet gereğince
$$ \Bigl(\bigcup_i D(f_i)\Bigr) \cap \Bigl(\bigcup_j D(g_j)\Bigr) = \bigcup_{i, j} D(f_i g_j) , $$
kuazi kompakt kümelerin sonlu bir birleşimidir, dolayısıyla kuazi kompakttır. Jenerik noktalar @thm:prsp-irreducible gereğince vardır ve biriciktir.
:::

::: solution exr:prsp-krull-transfinite
$A$'yı bir $\kappa$ ordinali için $(a_\alpha)_{\alpha < \kappa}$ olarak iyi sıralayın. $I_0 = I$ olsun. $I_\alpha + (a_\alpha)$ bir has ideal ise $I_{\alpha + 1} = I_\alpha + (a_\alpha)$, değilse $I_{\alpha + 1} = I_\alpha$ olsun. Bir $\lambda$ limit ordinali için $I_\lambda = \bigcup_{\alpha < \lambda} I_\alpha$ olsun. Tümevarımla her $I_\alpha$ bir has idealdir. Bir limitte bu, $1$'i içermeyen ideallerden oluşan bir zincirin birleşimidir. Dolayısıyla $M = I_\kappa$, $I$'yı içeren bir has idealdir.

$a \notin M$ olsun; diyelim ki $a = a_\alpha$. O zaman $a_\alpha \notin I_{\alpha + 1}$'dir, dolayısıyla kurulum gereğince $I_\alpha + (a_\alpha) = A$'dır. $I_\alpha \subseteq M$ olduğundan $M + (a) = A$'dır. Demek ki $M$'den kesin olarak büyük bir has ideal yoktur ve $M$ maksimaldir.
:::

::: solution exr:prsp-compute-65
$65$'i içeren bir $P$ asalının $\mathbb{Z}$ ile kesişimi $(5)$ ya da $(13)$'tür. Dolayısıyla $P$, $5$ ya da $13$ üzerindeki lifin içindedir ve $x^2 + 1$'i içerir. Program, `TestCompute65` testinin yaptığı gibi, `PrimesZn(65)`'i çağırır, sonra her asal için $x^2 + 1$ üzerinde `FibreZx`'i (@alg:prsp-fibre-zx) çalıştırır. $p = 5$ için $x + 2$ ve $x + 3$, $p = 13$ için $x + 5$ ve $x + 8$ çarpanlarını yazdırır. Dolayısıyla noktalar $(5, x + 2)$, $(5, x + 3)$, $(13, x + 5)$ ve $(13, x + 8)$'dir. Her bölüm halkası $\mathbb{F}_5$ ya da $\mathbb{F}_{13}$'tür, dolayısıyla dördü de maksimaldir. Çin kalan teoremi gereğince $\mathbb{Z}[x]/(65, x^2 + 1) \cong \mathbb{F}_5 \times \mathbb{F}_5 \times \mathbb{F}_{13} \times \mathbb{F}_{13}$'tür.
:::

::: solution exr:prsp-lean
```lean
import Mathlib

example (R : Type*) [CommRing R] :
    nilradical R = sInf {J : Ideal R | J.IsPrime} := by
  exact nilradical_eq_sInf R
```

`nilradical_eq_sInf R` terimi, Mathlib'deki @thm:prsp-nilradical teoremidir.
:::
