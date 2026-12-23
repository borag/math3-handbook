---
title: "Derece"
source: content/G6-riemann-surfaces/02-branched-coverings/02-brc-degree.md
source_hash: "fd6dd464"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 2.1'in dört dönüşümü hemen hemen her değeri aynı sayıda kez alır. Bu kısım, ters görüntüler katlılıklarıyla sayıldığında, bunun kompakt yüzeylerin sabit olmayan her holomorf dönüşümü için geçerli olduğunu gösterir.

## Katlılık

Bu kısımda $X$ ve $Y$ Riemann yüzeyleridir ve $f \colon X \to Y$ sabit olmayan bir holomorf dönüşümdür. @thm:rsurf-local-normal-form gereğince her $p \in X$ noktasının $z(p) = 0$ olan bir $z$ haritası ve $f(p)$'nin $w(f(p)) = 0$ olan bir $w$ haritası vardır; öyle ki bir $k \ge 1$ tam sayısı için $p$ yakınında $w \circ f = z^k$ olur.

::: definition def:brc-multiplicity (Katlılık)
$p \in X$ olsun ve $z$ ile $w$, $p$'de ve $f(p)$'de, orada sıfır olan haritalar olsun. $w \circ f$'nin, $z$ haritasında yazıldığında, $p$'deki sıfırının $k \ge 1$ mertebesi $f$'nin $p$'deki katlılığıdır. $e_p$ ya da $e_p(f)$ diye yazılır ve buna $f$'nin $p$'deki **dallanma indeksi** (ramification index) de denir.
:::

::: lean def:brc-multiplicity
:::

Mertebe haritalara bağlı değildir. $p$'deki başka bir harita, $\varphi(0) = 0$ ve $\varphi'(0) \ne 0$ olan $\varphi(z)$'dir; $f(p)$'deki başka bir harita da $\psi(0) = 0$ ve $\psi'(0) \ne 0$ olan $\psi(w)$'dir. İki değişiklik de bir sıfırın mertebesini değiştirmez. $f$, @prop:rsurf-meromorphic-maps içindeki gibi $\mathbb{P}^1$'e giden bir dönüşüm olarak görülen, $X$ üzerinde meromorf bir fonksiyon olsun. O zaman $e_p$, $f(p) \ne \infty$ olduğunda $f - f(p)$'nin $p$'deki sıfırının mertebesi, $f(p) = \infty$ olduğunda ise kutbun mertebesidir. $g \colon Y \to Z$ sabit olmayan başka bir holomorf dönüşümse, sıfırların mertebeleri bileşkede çarpılır, bu yüzden
$$ e_p(g \circ f) = e_{f(p)}(g) \, e_p(f) . $$ {#eq:brc-multiplicity-chain}

::: definition def:brc-branch-point (Dallanma noktaları ve dal noktaları)
$e_p \ge 2$ olan bir $p \in X$ noktasına $f$'nin bir **dallanma noktası** (ramification point), onun $f(p)$ görüntüsüne ise $f$'nin bir **dal noktası** (branch point) denir.
:::

::: lean def:brc-branch-point
:::

$w = z^k$ normal biçiminde $k z^{k-1}$ türevi $z \ne 0$ için $0$ değildir, bu yüzden $p$ yakınındaki, $p$'den başka her noktanın katlılığı $1$'dir. Demek ki dallanma noktaları kapalı ve ayrık topolojili bir küme oluşturur ve kompakt bir $X$'te bunlardan sonlu sayıda vardır.

## Derece

::: theorem thm:brc-degree (Derece) {lean="none: Mathlib has no local normal form of a holomorphic map between Riemann surfaces and no degree of such a map"}
$X$ ve $Y$ kompakt Riemann yüzeyleri ve $f \colon X \to Y$ sabit olmayan bir holomorf dönüşüm olsun.

1. Her $q \in Y$ için $f^{-1}(q)$ lifi sonludur ve
$$ d_q = \sum_{p \in f^{-1}(q)} e_p $$ {#eq:brc-fibre-sum}
sayısı $q$'ya bağlı değildir.
2. $g \colon Y \to Z$, kompakt bir $Z$ Riemann yüzeyine giden sabit olmayan bir holomorf dönüşümse, $d$, madde 1'in sayısı olmak üzere $d(g \circ f) = d(g) \, d(f)$ olur.
:::

::: proof
1. $f^{-1}(q)$ lifi kapalıdır, bu yüzden kompakttır. Normal biçim gereğince ayrık topolojilidir, çünkü $p$ yakınında $z^k = 0$ olan yalnız bir nokta vardır, o da $p$'dir. Demek ki sonludur; $e_{p_i} = k_i$ olmak üzere $\{ p_1, \dots, p_r \}$ olsun. $p_i$'lerin ikişer ikişer ayrık $U_i$ açık komşuluklarını, $q$'da $w(q) = 0$ olan tek bir $w$ haritası için, $f$'nin $z_i \mapsto z_i^{k_i}$ olduğu $z_i$ haritalarıyla alın. Küçük bir $\delta > 0$ sabitleyin ve $U_i$'yi $|z_i| < \delta^{1/k_i}$ diskine küçültün. O zaman $f$, her $U_i$'yi $|w| < \delta$ olan $V_0$ kümesi üzerine gönderir.

$q$'nun bir $V \subseteq V_0$ komşuluğu için $f^{-1}(V) \subseteq U_1 \cup \dots \cup U_r$ olduğunu öne sürüyoruz. Öyle değilse $w(f(x_m)) \to 0$ olan $x_m \notin \bigcup U_i$ noktaları vardır. $X \setminus \bigcup U_i$ kümesi kompakttır, bu yüzden $(x_m)$'nin bir alt dizisi, $\bigcup U_i$'nin dışındaki bir $x$ noktasına yakınsar ve süreklilik gereğince $f(x) = q$ olur. Bu, $f^{-1}(q) \subseteq \bigcup U_i$ ile çelişir.

$q' \ne q$ olmak üzere $q' \in V$ ve $w(q') = c \ne 0$ olsun. $U_i$ içinde $z_i^{k_i} = c$ denkleminin $k_i$ çözümü vardır ve her birinde $k_i z_i^{k_i - 1} \ne 0$'dır, bu yüzden her biri katlılığı $1$ olan bir noktadır. $f^{-1}(q') \subseteq \bigcup U_i$ olduğundan bu, $d_{q'} = k_1 + \dots + k_r = d_q$ verir. Demek ki $q \mapsto d_q$ yerel sabittir ve $Y$ bağlantılı olduğu için sabittir.

2. $f$ için madde 1 ve @eq:brc-multiplicity-chain gereğince, $g \circ f$'nin bir $s \in Z$ üzerindeki lifi şunu verir:
$$ \sum_{q \in g^{-1}(s)} \sum_{p \in f^{-1}(q)} e_q(g) \, e_p(f) = \sum_{q \in g^{-1}(s)} e_q(g) \, d(f) = d(g) \, d(f) . $$
:::

::: definition def:brc-degree (Derece)
@thm:brc-degree teoremindeki $d_q$ sayısına $f$'nin derecesi, yani **holomorf dönüşümün derecesi** (degree of a holomorphic map) denir ve $\deg f$ diye yazılır.
:::

::: lean def:brc-degree
:::

Demek ki $f$, $Y$'nin her değerini, katlılıklarıyla sayıldığında, tam $\deg f$ kez alır; dal noktası olmayan değerleri ise tam $\deg f$ kez alır (@fig:brc-fibre-count). Kompakt bir $X$ üzerindeki bir $f$ meromorf fonksiyonu için $\infty$'un üzerindeki lif, $\deg f$'yi mertebeleriyle sayılan kutupların sayısı olarak verir. $0$'ın üzerindeki lif sıfırların sayısını verir, bu yüzden kompakt bir yüzey üzerindeki sabit olmayan bir meromorf fonksiyonun sıfırlarının sayısı kutuplarının sayısına eşittir.

::: figure fig:brc-fibre-count {fig=g6-brc-fibre-count width=0.7}
$X$, $Y$'nin üstünde çizilmiş olarak, derecesi $3$ olan bir dönüşüm. $Y$'nin çoğu noktasının üzerinde lifin üç noktası vardır. $q$ dal noktasının üzerinde iki yaprak, $e_p = 2$ olan bir $p$ noktasında buluşur ve lif, $e_p + e_{p'} = 2 + 1 = 3$ olan $\{ p, p' \}$'dür.
:::

Kısım 2.1'in dönüşümlerinin dereceleri $n$, $2$, $2$ ve $d$'dir; dallanma noktaları da orada bulunanlardır.

::: corollary cor:brc-simple-pole (Tek bir basit kutup) {lean="none: the statement is about a map to the Riemann sphere, which Mathlib does not make a complex manifold"}
$X$, yalnız bir kutbu olan ve bu kutbunun mertebesi $1$ olan bir $f$ meromorf fonksiyonu taşıyan kompakt bir Riemann yüzeyi olsun. O zaman $f \colon X \to \mathbb{P}^1$ biholomorf bir dönüşümdür.
:::

::: proof
$\infty$'un üzerindeki lif $\deg f = 1$ verir. Demek ki her lif, $e_p = 1$ olan tek bir $p$ noktasıdır ve $f$ birebir örtendir. Normal biçimde $f$, her noktanın yakınında $z \mapsto z$'dir, bu yüzden ters dönüşüm holomorftur.
:::

Demek ki cinsi $g \ge 1$ olan kompakt bir yüzeyin, yalnız bir basit kutbu olan bir meromorf fonksiyonu yoktur, çünkü $\mathbb{P}^1$'in cinsi $0$'dır. Bir simit için bu, N5'in @cor:ell-no-order-one sonucudur.

## Rasyonel fonksiyonlar

@prop:rsurf-sphere-functions gereğince $\mathbb{P}^1$ üzerindeki meromorf fonksiyonlar rasyonel fonksiyonlardır. $p$ ve $q$, ortak kökü olmayan polinomlar ve $q \ne 0$ olmak üzere $f = p/q$ yazarız.

::: proposition prop:brc-rational-degree (Rasyonel bir fonksiyonun derecesi) {lean="none: a rational function is a map of the Riemann sphere to itself, and Mathlib does not make the sphere a complex manifold"}
$f = p/q$, sadeleştirilmiş biçimde, sabit olmayan bir rasyonel fonksiyon olsun. O zaman $f \colon \mathbb{P}^1 \to \mathbb{P}^1$ dönüşümünün derecesi $\max(\deg p, \deg q)$'dur.
:::

::: proof
$0$'ın üzerindeki lifi sayın. Bir $a \in \mathbb{C}$ için $p(a) = 0$ ise $q(a) \ne 0$'dır, bu yüzden $f$'nin $a$'da, mertebesi $p$'ninkiyle aynı olan bir sıfırı vardır. Bu sıfırların toplam katkısı $\deg p$'dir. $\infty$'da, $u = 1/z$ haritasında
$$ f(1/u) = u^{\deg q - \deg p} \, \frac{a_0 + a_1 u + \dots}{b_0 + b_1 u + \dots} , $$
olur; burada $a_0$ ve $b_0$, $p$ ve $q$'nun başkatsayılarıdır. Demek ki $\deg q > \deg p$ ise $f$'nin $\infty$'da $\deg q - \deg p$ mertebeli bir sıfırı vardır, öteki durumda $f(\infty) \ne 0$'dır. Toplam $\deg p + \max(0, \deg q - \deg p) = \max(\deg p, \deg q)$'dur.
:::

Möbius dönüşümleri, derecesi $1$ olan rasyonel fonksiyonlardır, bu yüzden, @thm:rsurf-automorphisms teoremindeki gibi, $\mathbb{P}^1$'in otomorfizmalarıdır.

::: check chk:brc-degree
1. $f(z) = z^2 + 1/z^2$'nin $\mathbb{P}^1$ üzerindeki dallanma noktalarını ve bunların katlılıklarını bulun ve $\infty$'un üzerindeki lifin $\deg f = 4$ verdiğini kontrol edin.
2. $z \mapsto (z^2)^3$'ün $e_0$'ını bulmak için @eq:brc-multiplicity-chain eşitliğini kullanın ve dereceyle karşılaştırın.
3. $f$, bir $\mathbb{C}/\Lambda$ simidi üzerinde sabit olmayan bir meromorf fonksiyon olsun. $f$'nin, mertebeleriyle sayıldığında, neden en az iki kutbu vardır?
:::
