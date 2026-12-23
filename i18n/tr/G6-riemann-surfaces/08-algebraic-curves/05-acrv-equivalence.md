---
title: "Yüzeyler ve fonksiyon cisimleri"
source: content/G6-riemann-surfaces/08-algebraic-curves/05-acrv-equivalence.md
source_hash: "fea8ffbc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yüzeyler arasındaki holomorf bir dönüşüm fonksiyonları geriye taşır. Bu, yüzeyler hakkındaki soruları cisimler hakkındaki sorulara dönüştürür. Bu kısımda fonksiyon cisimleri arasındaki homomorfizmalar *$\mathbb{C}$ üzerindedir*: her sabiti kendisine götürürler. Cisimlerin bütün homomorfizmaları gibi birebirdirler.

::: proposition prop:acrv-field-maps (Yüzeylerin dönüşümleri ve cisimlerin dönüşümleri) {lean="none: the proof uses that the function field is a finite extension, which rests on the degree of a holomorphic map that Mathlib does not have"}
$X$ ve $Y$ kompakt Riemann yüzeyleri olsun.

1. Sabit olmayan bir $F \colon X \to Y$ holomorf dönüşümü, $\mathbb{C}$ üzerinde, $F^* h = h \circ F$ ile verilen bir $F^* \colon \mathcal{M}(Y) \to \mathcal{M}(X)$ homomorfizması verir. $E \colon Y \to Z$ böyle başka bir dönüşümse $(E \circ F)^* = F^* E^*$'dır.
2. $\mathcal{M}(X)$'in $F^* \mathcal{M}(Y)$'nin genişlemesi olarak derecesi $\deg F$'dir.
3. $\mathbb{C}$ üzerindeki her $\alpha \colon \mathcal{M}(Y) \to \mathcal{M}(X)$ homomorfizması, sabit olmayan yalnız bir $F$ holomorf dönüşümü için $F^*$'dır.
:::

::: proof
*Madde 1.* $F$ örtendir, dolayısıyla $h \circ F$, $\infty$ sabiti değildir ve meromorftur. Toplamlar, çarpımlar ve bileşkeler için kurallar açıktır.

*Madde 2.* $f \in \mathcal{M}(Y)$'nin derecesi $m \geq 1$ olsun. O zaman $F^* f = f \circ F$'nin derecesi $m \deg F$'dir. @thm:acrv-finite-extension gereğince $\mathcal{M}(X)$'in $\mathbb{C}(F^* f)$ üzerindeki derecesi $m \deg F$'dir ve $F^* \mathcal{M}(Y)$'nin onun üzerindeki derecesi $m$'dir. Kule yasası (@thm:fld-tower) $\deg F$ bölümünü verir.

*Madde 3, varlık.* $g$, $Y$'nin cinsi olsun ve bir $q \in Y$ noktası için $D = (2g + 1) q$ olsun. $1 \in L(D)$ olduğundan $L(D)$'nin, $n \geq 1$ ile, bir $f_0 = 1, f_1, \dots, f_n$ tabanı vardır. @thm:acrv-very-ample gereğince $\varphi_D = (1 : f_1 : \dots : f_n)$, $Y$'yi, görüntüsü $C$ olacak biçimde $\mathbb{P}^n$'ye gömer. $u_j = \alpha(f_j)$ olsun. Bunlar $X$ üzerinde meromorf fonksiyonlardır ve $\psi = (1 : u_1 : \dots : u_n)$, @thm:divl-linear-system-map teoreminin 1. maddesindeki gibi, bir $X \to \mathbb{P}^n$ holomorf dönüşümüne genişler. Homojen bir $G$ polinomu $C$ üzerinde sıfırsa $\mathcal{M}(Y)$'de $G(1, f_1, \dots, f_n) = 0$'dır. $\alpha$'yı uygulayın: $\mathcal{M}(X)$'te $G(1, u_1, \dots, u_n) = 0$'dır, dolayısıyla $G$, $\psi(X)$ üzerinde sıfırdır. @thm:acrv-algebraic teoreminin 1. maddesi gereğince $\psi(X) \subseteq C$'dir. Demek ki $F = \varphi_D^{-1} \circ \psi$, her $j$ için $f_j \circ F = u_j$ olan bir $X \to Y$ holomorf dönüşümüdür. Burada $f_1$ sabit değildir, dolayısıyla, $\alpha$ birebir olduğundan ve sabitleri sabit bıraktığından, $u_1$ sabit değildir. Demek ki $F$ sabit değildir. @cor:acrv-rational-functions gereğince her $h \in \mathcal{M}(Y)$, $f_1, \dots, f_n$'nin rasyonel bir ifadesidir. $F^*$ ve $\alpha$ homomorfizmaları $f_j$'ler üzerinde ve $\mathbb{C}$ üzerinde uyuşur, dolayısıyla eşittir.

*Madde 3, biriciklik.* $F^* = E^*$ olsun ve bir $p \in X$ için $F(p) \neq E(p)$ olduğunu varsayın. @lem:acrv-values gereğince bu iki noktada farklı sonlu değerler alan bir $h \in \mathcal{M}(Y)$ vardır. O zaman $h \circ F \neq h \circ E$'dir, bu bir çelişkidir.
:::

::: example ex:acrv-subfield (Derecesi 2 olan bir dönüşüm)
Cinsi $2$ olan $X$: $y^2 = x^6 - 1$ ve cinsi $1$ olan $Y$: $v^2 = u^3 - 1$ üzerinde $\alpha(u) = x^2$ ve $\alpha(v) = y$ alın. $Y$'nin denklemi $X$'in denklemine gider, dolayısıyla $\alpha$ cisimlerin bir homomorfizmasıdır. $F(x, y) = (x^2, y)$ dönüşümüne aittir. $1, x$ elemanları $\mathcal{M}(X)$'in $\mathbb{C}(x^2, y)$ üzerindeki bir tabanını oluşturur, dolayısıyla $\deg F = 2$'dir. @eq:brc-riemann-hurwitz gereğince, $2 = 2 \cdot 0 + 2$ olduğundan, $F$'nin $2$ dallanma noktası vardır. Bunlar $(0, \pm i)$ noktalarıdır.
:::

::: theorem thm:acrv-equivalence (Yüzeyler ve cisimleri) {lean="none: the proof uses the maps of surfaces and of fields and the construction of a surface from a field of transcendence degree 1, which Mathlib does not have"}
1. $X$ ve $Y$ kompakt Riemann yüzeyleri ancak ve ancak $\mathcal{M}(X)$ ve $\mathcal{M}(Y)$, $\mathbb{C}$ üzerinde izomorfsa biholomorftur. $F \mapsto F^*$ dönüşümü, $X \to Y$ biholomorf dönüşümlerinden $\mathbb{C}$ üzerindeki $\mathcal{M}(Y) \to \mathcal{M}(X)$ izomorfizmalarına birebir ve örten bir dönüşümdür.
2. $P \in \mathbb{C}[x, y]$, indirgenemez ve $y$'ye göre derecesi $n \geq 1$ olan bir polinom olsun ve $X_P$, @thm:brc-algebraic-function teoreminin verdiği yüzeyi olsun. O zaman $\mathcal{M}(X_P) \cong \mathbb{C}(x)[y]/(P)$'dir.
3. Her kompakt Riemann yüzeyi bir $X_P$ yüzeyine biholomorftur.
:::

::: proof
*Madde 1.* $F$ biholomorfsa ve tersi $E$ ise $F^* E^* = (E \circ F)^*$ ve $E^* F^*$ birim dönüşümlerdir. Tersine, $\alpha \colon \mathcal{M}(Y) \to \mathcal{M}(X)$ bir izomorfizma olsun. @prop:acrv-field-maps gereğince $\alpha = F^*$ ve $\alpha^{-1} = E^*$'dır. O zaman $(E \circ F)^* = F^* E^*$ birim dönüşümdür, $(F \circ E)^*$ da öyledir. Biriciklik gereğince $E \circ F$ ve $F \circ E$ birim dönüşümlerdir. Demek ki $F$ biholomorftur ve $F^* = \alpha$ olan biricik dönüşümdür.

*Madde 2.* $X_P$ üzerinde $x$ fonksiyonunun derecesi $n$'dir. Sonlu sayıda $t$ dışında bütün $t$'ler için $t$'nin üzerindeki lifi, $P(t, y)$'nin $n$ farklı $y_i$ kökü için $(t, y_i)$ noktalarından oluşur. Demek ki $y$ orada $n$ farklı değer alır ve @thm:acrv-primitive, $f = x$ ve $w = y$ ile uygulanır. $(x, y)$'de sıfır olan indirgenemez polinom, bir sabit çarpan farkıyla, $P$'dir ve @eq:acrv-field-quotient iddianın kendisidir.

*Madde 3.* $X$ için $f$, $w$ ve $P$'yi @thm:acrv-primitive teoremindeki gibi alın. Sabit olmayan bir fonksiyon @thm:hodg-functions-exist gereğince vardır. O zaman $\mathcal{M}(X) \cong \mathbb{C}(x)[y]/(P) \cong \mathcal{M}(X_P)$'dir. 1\. maddeyi kullanın.
:::

Bu, Kısım 2.6'nın açık bıraktığı varlık teoreminin cebirsel biçimidir: her kompakt Riemann yüzeyi bir cebirsel fonksiyonun yüzeyidir. Karşılıklılık dönüşümlerin yönünü tersine çevirir (@fig:acrv-dictionary). Örneğin $x, y$, $z = 1$ ile Klein kuartiği üzerindeki afin koordinatlar ve $\zeta = e^{2 \pi i/7}$ olsun. @prop:brc-klein-automorphisms içindeki $\alpha$ otomorfizması, fonksiyon cisminin, $x \mapsto \zeta^{-1} x$ ve $y \mapsto \zeta^2 y$ olan $\alpha^*$ otomorfizmasını verir.

::: figure fig:acrv-dictionary {fig=g6-acrv-dictionary width=0.95}
Solda yüzeyler, sağda fonksiyon cisimleri. $X$'ten $Y$'ye giden, derecesi $n$ olan bir $F$ dönüşümü, öteki yönde bir $F^*$ homomorfizmasına karşılık gelir ve $\mathcal{M}(X)$, onun görüntüsünün derecesi $n$ olan bir genişlemesidir. $X$ üzerinde derecesi $n$ olan bir fonksiyon $\mathbb{P}^1$'e giden bir dönüşümdür ve $\mathbb{C}(f)$ cisminin içermesine karşılık gelir.
:::

Bölüm 2 ayrıca her hipereliptik yüzeyin bilinen biçimde bir denklemi olduğuna söz vermişti.

::: proposition prop:acrv-hyperelliptic-equation (Derecesi 2 olan bir fonksiyonu olan yüzeyler) {lean="none: the proof uses the function field of a compact surface and the genus, which Mathlib does not have"}
$X$, cinsi $g$ olan ve derecesi $2$ olan bir $f$ fonksiyonu bulunan kompakt bir Riemann yüzeyi olsun. O zaman $X$, kökleri birbirinden farklı ve derecesi $2g + 1$ ya da $2g + 2$ olan bir $h$ polinomu için @prop:brc-hyperelliptic-genus içindeki $y^2 = h(x)$ yüzeyine biholomorftur. Biholomorf dönüşüm $f$'yi $x$'e götürür.
:::

::: proof
@thm:acrv-finite-extension gereğince bir $w$ için $1, w$, $\mathcal{M}(X)$'in $\mathbb{C}(f)$ üzerindeki bir tabanıdır ve $w^2 + b(f) w + c(f) = 0$'dır. $w$'nin yerine $w + \frac{1}{2} b(f)$ koyun. O zaman $r \in \mathbb{C}(t)$ ile $w^2 = r(f)$'dir. $w$'yi $f$'nin bir rasyonel fonksiyonuyla çarpın: $r$'nin paydası ve doğrusal çarpanların bütün kareleri yok edilebilir. Demek ki $h$ kökleri birbirinden farklı bir polinom olmak üzere $w^2 = h(f)$'dir. $w \notin \mathbb{C}(f)$ olduğundan $h$ sabit değildir. $h$, $\mathbb{C}(x)$'te bir kare olmadığından $y^2 - h(x)$ polinomu indirgenemezdir. Demek ki $\mathcal{M}(X) \cong \mathbb{C}(x)[y]/(y^2 - h(x))$'tir. $y^2 = h(x)$'in $X_h$ yüzeyi üzerinde $x$'in derecesi $2$'dir ve $y$, genel bir lif üzerinde $\pm \sqrt{h(t)}$ iki değerini alır, dolayısıyla $\mathcal{M}(X_h)$ aynı cisimdir. İzomorfizma $f$'yi $x$'e götürür ve biholomorf bir $X_h \to X$ dönüşümünden gelir. @prop:brc-hyperelliptic-genus gereğince $X_h$'nin cinsi $\lceil \deg h/2 \rceil - 1$'dir ve bu $g$'dir.
:::

::: check chk:acrv-equivalence
1. $\mathbb{C}$ üzerindeki, $z \mapsto z^3 + 1$ olan $\mathbb{C}(z) \to \mathbb{C}(z)$ homomorfizmasına hangi $\mathbb{P}^1 \to \mathbb{P}^1$ holomorf dönüşümü aittir ve derecesi nedir?
2. $Y$ kompakt olsun ve $\mathbb{C}$ üzerinde $\mathcal{M}(Y) \cong \mathbb{C}(z)$ olsun. $Y$ nedir?
3. Katsayıların karmaşık eşleniğini almak bir $\mathbb{C}(z) \to \mathbb{C}(z)$ homomorfizmasıdır. Neden holomorf bir dönüşümden gelmez?
:::
