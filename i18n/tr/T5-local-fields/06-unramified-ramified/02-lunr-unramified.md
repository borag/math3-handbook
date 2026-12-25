---
title: "Dallanmamış genişlemeler"
source: content/T5-local-fields/06-unramified-ramified/02-lunr-unramified.md
source_hash: "178ce5ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:lunr-unramified (Dallanmamış genişleme)
$e(L/K) = 1$ ise ve $\ell/k$ kalan sınıfı cismi genişlemesi ayrılabilir ise sonlu bir $L/K$ genişlemesine **dallanmamış genişleme** (unramified extension) denir. $K$'nin cebirsel bir genişlemesi, içindeki, $K$'nin her sonlu genişlemesi dallanmamış ise dallanmamıştır.
:::

::: lean def:lunr-unramified
:::

$k$ mükemmel ise, örneğin sonlu ise, ikinci koşul her zaman geçerlidir. @thm:lext-ef gereğince, kalan sınıfı cismi genişlemesi ayrılabilir olan $n$ dereceli sonlu bir genişleme ancak ve ancak $f = n$ ise dallanmamıştır.

Böyle bir genişlemeyi kurmak kolaydır. $k$ üzerinde ayrılabilir indirgenemez bir polinom alın ve katsayılarını $\mathcal{O}_K$'ye herhangi bir biçimde yükseltin. Şaşırtıcı olan, yükseltmenin seçiminin cisim üzerinde hiçbir etkisinin olmamasıdır.

::: theorem thm:lunr-unramified (Dallanmamış genişlemeler ve kalan sınıfı cisimleri) {lean="none: Mathlib has unramified algebras, but not the lift of a residue extension to an unramified extension"}
$K$ ayrık bir değerlemeyle tam ve kalan sınıfı cismi $k$ olsun.

1. Her sonlu ayrılabilir $\ell/k$ genişlemesi için, kalan sınıfı cismi $k$ üzerinde $\ell$'ye izomorf olan dallanmamış bir $L/K$ genişlemesi vardır.
2. $L/K$, kalan sınıfı cismi $\ell = k(\alpha)$ olan sonlu dallanmamış bir genişleme olsun ve $a \in \mathcal{O}_L$, $\alpha$ sınıfının herhangi bir elemanı olsun. O zaman $L = K(a)$ ve $\mathcal{O}_L = \mathcal{O}_K[a]$'dır.
3. $L/K$ sonlu ve dallanmamış olsun ve $M \subseteq \bar K$, $K$'nin, kalan sınıfı cismi $m$ olan herhangi bir cebirsel genişlemesi olsun. $K$ üzerindeki her $L \to M$ homomorfizması, $k$ üzerinde bir $\ell \to m$ homomorfizması verir. Bu
$$ \operatorname{Hom}_K(L, M) \to \operatorname{Hom}_k(\ell, m) $$ {#eq:lunr-reduction}
dönüşümü birebir örtendir.
:::

::: proof
*Madde 1.* İlkel eleman teoremi (@thm:sepn-primitive-element) gereğince $\ell = k(\alpha)$'dır. $h \in k[x]$, $\alpha$'nın $n$ dereceli minimal polinomu olsun. $g \in \mathcal{O}_K[x]$, $\bar g = h$ olan $n$ dereceli monik bir polinom olsun. $g(x)$'in $\bar K$'de bir $a$ kökünü ve $L = K(a)$'yı alın. O zaman $a$, $\mathcal{O}_K$ üzerinde tamdır, dolayısıyla $a \in \mathcal{O}_L$'dir ve sınıfı $h(x)$'in bir köküdür. Demek ki $L$'nin kalan sınıfı cismi $\ell$'nin bir kopyasını içerir ve $f(L/K) \geq n$'dir. Ama $f(L/K) \leq [L : K] \leq n$'dir. Dolayısıyla $[L : K] = f(L/K) = n$'dir, kalan sınıfı cismi bu kopyadır ve $e(L/K) = 1$'dir.

*Madde 2.* $n = [L : K] = [\ell : k]$ olsun. $1, a, \dots, a^{n - 1}$'in sınıfları $\ell$'nin $k$ üzerindeki bir tabanıdır ve $\pi$, $L$'nin bir yerel üretecidir. @thm:lext-ef gereğince bu elemanlar $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerindeki ve $L$'nin $K$ üzerindeki bir tabanıdır.

*Madde 3.* $a$ 2. maddedeki gibi olsun ve $K$ üzerindeki minimal polinomu $g(x)$ olsun. Derecesi $n$'dir ve katsayıları $\mathcal{O}_K$'dedir. $\bar g(\alpha) = 0$ olduğundan ve $\alpha$'nın $k$ üzerindeki derecesi $n$ olduğundan $\bar g(x)$ indirgemesi $\alpha$'nın minimal polinomudur. Bu ayrılabilirdir.

$K$ üzerindeki bir $\sigma \colon L \to M$ homomorfizmasını $g(x)$'in $M$'deki bir $b = \sigma(a)$ kökü verir. $\sigma$ mutlak değeri korur, dolayısıyla $\mathcal{O}_L$'yi $\mathcal{O}_M$'ye ve $\mathfrak{m}_L$'yi $\mathfrak{m}_M$'ye gönderir. Kalan sınıfı cisimlerinin $\bar\sigma$ homomorfizmasını $\bar g(x)$'in $m$'deki $\bar\sigma(\alpha) = \bar b$ kökü verir. Demek ki $\bar g(x)$'in her $\beta \in m$ kökünün, $g(x)$'in $M$'deki tek bir kökünün sınıfı olduğunu göstermemiz gerekir. $b_0 \in \mathcal{O}_M$, $\beta$ sınıfında olsun. $K(b_0)$ cismi $K$ üzerinde sonludur, dolayısıyla tamdır. $\beta$ basit bir kök olduğundan $\lvert g(b_0) \rvert < 1 = \lvert g'(b_0) \rvert$'dir. @prop:lhen-newton gereğince $g(x)$'in $K(b_0)$'da, $\beta$ sınıfında bir kökü vardır. Aynı sınıfta iki farklı kök $\bar g(x)$'in çift katlı bir kökünü verirdi, çünkü $\bar g(x)$, bütün $b \in \bar K$ kökleri üzerinden $x - \bar b$'lerin çarpımıdır. Bu olanaksızdır.
:::

Teorem, $K$'nin dallanmamış genişlemeleri ile $k$'nin ayrılabilir genişlemelerinin, bütün homomorfizmalarıyla birlikte, aynı olduğunu söyler. En çok kullandığımız sonuçlar şunlardır.

::: corollary cor:lunr-galois (Biriciklik ve otomorfizmalar) {lean="none: the proof needs the correspondence between unramified extensions and residue extensions, which Mathlib does not have"}
$L$ ve $L'$, $K$'nin, kalan sınıfı cisimleri $\ell$ ve $\ell'$ olan sonlu dallanmamış genişlemeleri olsun.

1. $L$ ve $L'$ ancak ve ancak $\ell$ ve $\ell'$, $k$ üzerinde izomorf ise $K$ üzerinde izomorftur.
2. $L/K$ ayrılabilirdir.
3. $L/K$ ancak ve ancak $\ell/k$ Galois ise Galois'dır. Bu durumda indirgeme, bir $\operatorname{Gal}(L/K) \to \operatorname{Gal}(\ell/k)$ izomorfizmasıdır.
:::

::: proof
1. @eq:lunr-reduction ile verilen birebir örten dönüşümler bileşkeyle uyumludur ve birim dönüşümü birim dönüşüme gönderir. Demek ki, iki yönde de, birbirinin tersi olan izomorfizmaları birbirinin tersi olan izomorfizmalara gönderirler.
2. Teoremin 3. maddesinde $\bar g(x)$ ayrılabilirdir, dolayısıyla $g(x)$ ayrılabilirdir ve $L = K(a)$'dır.
3. Teoremin 3. maddesi gereğince, $M = L$ ile, $L$'nin $K$ üzerindeki otomorfizmalarının sayısı $\ell$'nin $k$ üzerindeki otomorfizmalarının sayısıdır. İki genişlemenin de derecesi aynı $n$'dir ve ikisi de ayrılabilirdir; her biri ancak ve ancak bu sayı $n$ ise Galois'dır. İndirgeme bileşkeyle uyumludur, dolayısıyla bir grup izomorfizmasıdır.
:::

::: example ex:lunr-two-roots (Bir cismin iki adı)
$3$ ve $5$ sayıları $7$ modülünde kare değildir. Demek ki $\mathbb{Q}_7(\sqrt3)$ ve $\mathbb{Q}_7(\sqrt5)$ dallanmamıştır, dereceleri $2$'dir ve ikisinin de kalan sınıfı cismi $\mathbb{F}_{49}$'dur. Sonuç gereğince izomorfturlar ve $\bar{\mathbb{Q}}_7$'nin alt cisimleri olarak eşittirler, çünkü Galois'dırlar. Bunu doğrudan görebiliriz. $\frac53 \equiv 4 \pmod 7$ oranı $7$ modülünde bir karedir, dolayısıyla $c \in \mathbb{Z}_7$ ile $\frac53 = c^2$ ve $\sqrt5 = \pm c\sqrt3$'tür.
:::

::: example ex:lunr-laurent (Kuvvet serileri)
Herhangi bir $k$ cismi için $K = k((t))$ olsun ve $\ell/k$ sonlu ayrılabilir bir genişleme olsun. $\ell((t))$ cisminin kalan sınıfı cismi $\ell$ ve yerel üreteci $t$'dir ve $K$ üzerindeki derecesi $[\ell : k]$'dir: $\ell$'nin $k$ üzerindeki bir tabanı $\ell((t))$'nin $k((t))$ üzerindeki bir tabanıdır. Demek ki bu, kalan sınıfı cismi $\ell$ olan dallanmamış genişlemedir. $k = \mathbb{Q}$ için her $\ell$ sayı cismi bir tane verir. $k = \mathbb{C}$ için $K$ dışında dallanmamış genişleme yoktur.
:::

::: pitfall pit:lunr-inseparable ($e = 1$ indeksi yetmez)
$k = \mathbb{F}_2(s)$ ve $K = k((t))$ olsun. $K(\sqrt s)$ ve $K(\sqrt{s + t})$ cisimlerinin $K$ üzerindeki derecesi $2$'dir, $e = 1$'dir ve kalan sınıfı cisimleri aynı $\ell = k(\sqrt s)$'dir. Bunlar izomorf değildir: $K(\sqrt s) = \ell((t))$'dir ve $\ell((t))$'deki bir karede $t$'nin bütün üsleri çift sayıdır, dolayısıyla $s + t$ orada bir kare değildir. Kalan sınıfı cismi genişlemesi ayrılabilir değildir ve orada yükseltme önem taşır. Tanımın ayrılabilir bir $\ell/k$ genişlemesi istemesinin nedeni budur.
:::

::: check chk:lunr-unramified
1. Derecesi en çok $2$ olan $h \in \mathbb{Z}_2[x]$ ile $g(x) = x^3 + x + 1 + 2h(x)$ olsun. Bütün bu polinomların $\mathbb{Q}_2$'nin aynı genişlemesini verdiğini gösterin. Derecesi ve tam sayılar halkası nedir?
2. 3\. maddenin ispatının hangi adımı $\ell/k$'nin ayrılabilir olduğunu kullanır?
3. $\mathbb{Q}_7(\sqrt[3]2)/\mathbb{Q}_7$ dallanmamış mıdır? Galois mıdır?
:::
