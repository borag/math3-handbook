---
title: "Maksimal dallanmamış genişleme"
source: content/T5-local-fields/06-unramified-ramified/04-lunr-maximal.md
source_hash: "8ae855e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$'nin bütün dallanmamış genişlemelerini tek bir cismin içine koyabilir miyiz? Bunun için, dallanmamış genişlemelerin bir bileşik cisminin dallanmamış olması gerekir.

::: proposition prop:lunr-composite (Kuleler ve bileşik cisimler) {lean="none: this library has not stated the parts on the composite of two extensions yet"}
$K$ ayrık bir değerlemeyle tam olsun ve bütün cisimler $K$'nin $\bar K$'deki sonlu genişlemeleri olsun.

1. $K \subseteq L \subseteq M$ olsun. O zaman $M/K$ ancak ve ancak $L/K$ ve $M/L$ dallanmamış ise dallanmamıştır.
2. $L/K$ dallanmamış ise her $M$ için $LM/M$ dallanmamıştır.
3. $L/K$ ve $L'/K$ dallanmamış ise $LL'/K$ dallanmamıştır.
:::

::: proof
1. @prop:lext-tower gereğince $e(M/K) = e(M/L)e(L/K)$'dir, dolayısıyla sol taraf ancak ve ancak iki çarpan da $1$ ise $1$'dir. $M/K$'nin kalan sınıfı cismi genişlemesi ancak ve ancak $M/L$ ve $L/K$'ninkiler ayrılabilir ise ayrılabilirdir (@cor:sepn-separable-tower).
2. $L = K(a)$ ve $g(x)$, @thm:lunr-unramified teoremindeki gibi olsun, dolayısıyla $\bar g(x)$ ayrılabilirdir. O zaman $LM = M(a)$'dır. $h(x)$, $a$'nın $M$ üzerindeki minimal polinomu olsun. $g(x)$'i böler ve katsayıları $\mathcal{O}_M$'dedir. Demek ki $\bar h(x)$, $\bar g(x)$'i böler ve ayrılabilirdir. $\bar h(x)$, pozitif dereceli iki çarpanın bir çarpımı olsaydı bunlar aralarında asal olurdu ve @thm:lhen-factorization, $h(x)$'in bir çarpanlara ayrılışını verirdi. Demek ki $\bar h(x)$ indirgenemezdir. $a$'nın sınıfının, $M$'nin $m$ kalan sınıfı cismi üzerindeki derecesi $\deg h = [LM : M]$'dir. Dolayısıyla $f(LM/M) = [LM : M]$, $e(LM/M) = 1$'dir ve $m(\bar a)$ kalan sınıfı cismi $m$ üzerinde ayrılabilirdir.
3. 2\. madde gereğince $LL'/L'$ genişlemesi dallanmamıştır. Şimdi 1. maddeyi kullanın.
:::

Demek ki verilmiş bir cisimdeki dallanmamış genişlemelerin bir en büyüğü vardır.

::: corollary cor:lunr-inertia-field (En büyük dallanmamış parça) {lean="none: Mathlib has the inertia group of a prime, but not the largest unramified subfield of an extension of complete fields"}
$L/K$, $\ell/k$ kalan sınıfı cismi genişlemesi ayrılabilir olan sonlu bir genişleme olsun. $K$ üzerinde dallanmamış olan ve $K$'nin $L$'deki her dallanmamış genişlemesini içeren, $K \subseteq L_0 \subseteq L$ olan bir $L_0$ cismi vardır. Kalan sınıfı cismi $\ell$'dir ve şu geçerlidir:
$$ [L_0 : K] = f(L/K) , \qquad [L : L_0] = e(L/K) = e(L/L_0) , \qquad f(L/L_0) = 1 . $$ {#eq:lunr-two-steps}
:::

::: proof
@thm:lunr-unramified teoreminin 1. maddesi gereğince, $k$ üzerinde bir $\ell' \to \ell$ izomorfizması olan dallanmamış bir $L'$ genişlemesi vardır. 3\. madde gereğince bu izomorfizma bir $L' \to L$ homomorfizmasından gelir. $L_0$ onun görüntüsü olsun. $L_0$, kalan sınıfı cismi $\ell$ olmak üzere dallanmamıştır, dolayısıyla derecesi $f(L/K)$'dir. Öteki eşitlikler $n = ef$ ve @prop:lext-tower ile çıkar.

$E \subseteq L$, $K$ üzerinde dallanmamış olsun. O zaman önerme gereğince $EL_0$ dallanmamıştır ve kalan sınıfı cismi $\ell$'nin içindedir. Demek ki $[EL_0 : K] \leq [\ell : k] = [L_0 : K]$'dir. Dolayısıyla $E \subseteq L_0$'dır.
:::

::: example ex:lunr-two-parts (Aynı cisim iki biçimde)
$L = \mathbb{Q}_2(\sqrt2, \sqrt{10})$ olsun. $\sqrt5$'i içerir, dolayısıyla $e = f = 2$ ile $L_0 = \mathbb{Q}_2(\sqrt5)$'tir. $\mathbb{Q}_2(\sqrt2)$ ve $\mathbb{Q}_2(\sqrt{10})$ cisimleri için $e = 2$ ve $f = 1$'dir, ama yine de bileşik cisimleri için $f = 2$'dir. Demek ki önermenin 3. maddesinin $f = 1$ için bir benzeri yoktur. $f = 1$ olan en büyük bir alt cisim de yoktur ve $L$, $L_0$ ile bu ikisinin her birinin bileşik cismidir.
:::

::: definition def:lunr-maximal (Maksimal dallanmamış genişleme) {lean="none: the definition uses the unramified extensions of a complete field inside an algebraic closure, which this library has not stated yet"}
$K$'nin $\bar K$'deki bütün sonlu dallanmamış genişlemelerinin birleşimi olan $K^{ur}$ cismine, $K$ için **maksimal dallanmamış genişleme** (maximal unramified extension) denir.
:::

Önermenin 3. maddesi gereğince $K^{ur}$'nin herhangi iki elemanı ortak bir sonlu dallanmamış genişlemededir. Demek ki $K^{ur}$ bir cisimdir ve $K$'nin $\bar K$'deki bir genişlemesi ancak ve ancak $K^{ur}$'nin içindeyse dallanmamıştır.

::: theorem thm:lunr-maximal (Kalan sınıfı cismi ve Galois grubu) {lean="none: the statement uses the maximal unramified extension, which this library has not stated yet"}
$K$ ayrık bir değerlemeyle tam olsun. $\bar k$, $\bar K$'nin kalan sınıfı cismi ve $k_s$, $\bar k$'nin $k$ üzerinde ayrılabilir olan elemanlarının kümesi olsun.

1. $K^{ur}/K$ Galois'dır. $K^{ur}$'nin değer grubu $K$'nin değer grubudur ve kalan sınıfı cismi $k_s$'dir.
2. İndirgeme, bir $\operatorname{Gal}(K^{ur}/K) \to \operatorname{Gal}(k_s/k)$ izomorfizmasıdır.
3. $K$, $k = \mathbb{F}_q$ olan bir yerel cisim olsun. O zaman $K^{ur}$'yi, $\bar K$'deki, mertebesi $q$ ile aralarında asal olan birim kökler üretir. Bütün bu $\zeta$'lar için $\varphi(\zeta) = \zeta^q$ olan yalnız bir $\varphi \in \operatorname{Gal}(K^{ur}/K)$ vardır ve
$$ \widehat{\mathbb{Z}} \to \operatorname{Gal}(K^{ur}/K) , \qquad 1 \mapsto \varphi , $$ {#eq:lunr-profinite}
topolojik grupların bir izomorfizmasıdır.
:::

::: proof
*Madde 1.* Her sonlu dallanmamış $L$ genişlemesi @cor:lunr-galois gereğince $K$ üzerinde ayrılabilirdir. $\bar K$'nin $K$ üzerindeki bir otomorfizması mutlak değeri korur, dolayısıyla $L$'yi dallanmamış bir genişlemeye gönderir. Demek ki $K^{ur}$'yi kendisine gönderir ve $K^{ur}/K$ normaldir. Değer grubu, $L$'lerin değer gruplarının birleşimidir ve bunların hepsi $K$'ninkine eşittir. Kalan sınıfı cismi, $L$'lerin kalan sınıfı cisimlerinin birleşimidir, dolayısıyla $k_s$'nin içindedir. Şimdi $\alpha \in k_s$'nin $k$ üzerindeki minimal polinomu $h(x)$ olsun ve $g(x) = \prod_i(x - a_i)$, $h(x)$'in monik bir yükseltmesi olsun. O zaman $h(x) = \prod_i(x - \bar a_i)$'dir, dolayısıyla bir $i$ için $\alpha = \bar a_i$'dir. @thm:lunr-unramified teoreminin 1. maddesinin ispatı gereğince $K(a_i)$ cismi dallanmamıştır.

*Madde 2.* $E$, $K$'nin $K^{ur}$'deki sonlu Galois genişlemelerini dolaşsın. @cor:lunr-galois gereğince kalan sınıfı cisimleri $k$'nin sonlu Galois genişlemelerini dolaşır ve $\operatorname{Gal}(E/K)$, kalan sınıfı cisimlerinin grubuna izomorftur. $k_s$'deki bütün sonlu $\ell = k(\alpha)$ Galois genişlemelerini elde ederiz, çünkü 1. maddedeki $K(a_i)$ cisminin kalan sınıfı cismi $\ell$'dir. İzomorfizmalar kısıtlamayla uyumludur. Demek ki ters limitlerin bir izomorfizmasını verirler ve bunlar iki Galois grubudur (@thm:igal-galois-limit).

*Madde 3.* @cor:lunr-each-degree gereğince $K^{ur}$, $K_n$ cisimlerinin birleşimidir ve onu bu birim kökler üretir. $K_n$'lerin Frobenius otomorfizmaları @eq:lunr-frobenius gereğince uyumludur ve $\varphi$'yi verirler. Grup, üreteçleri $\varphi$ olan $\operatorname{Gal}(K_n/K) \cong \mathbb{Z}/n$ devirli gruplarının ters limitidir. Bu limit $\widehat{\mathbb{Z}}$'dir.
:::

Demek ki bir yerel cismin ve kalan sınıfı cisminin dallanmamış teorisi aynıdır. 3\. maddedeki grup, $\mathbb{F}_q$ üzerinde $\bar{\mathbb{F}}_q$'nun grubudur. $q = p$ için A5'te hesaplanmıştı (@thm:igal-galois-fp).

::: example ex:lunr-maximal-laurent (Başka iki kalan sınıfı cismi)
$K = \mathbb{R}((t))$ için yalnızca $K$ ve $\mathbb{C}((t))$ dallanmamış genişlemelerdir, dolayısıyla $K^{ur} = \mathbb{C}((t))$'dir ve grubun iki elemanı vardır. $K = \mathbb{Q}((t))$ için grup $\mathbb{Q}$'nun mutlak Galois grubudur. Bu durumda $K^{ur}$, $\bar{\mathbb{Q}}((t))$ değildir: $\sum_{n \geq 1} \sqrt[n]2\,t^n$ serisinin katsayılarının dereceleri sınırsızdır, dolayısıyla seri hiçbir sonlu $\ell((t))$ genişlemesinde değildir. Bir yerel cisim için de $K^{ur}$ tam değildir (@exr:lunr-not-complete).
:::

@fig:lunr-maximal, $K^{ur}$'yi $\bar K$'nin altındaki yerine koyar. $K^{ur}$'nin üstündeki bütün adımlar dallanmıştır. Sıradaki iki kısım onları inceler.

::: figure fig:lunr-maximal {fig=t5-lunr-maximal width=0.95}
Karakteristiği $0$ olan bir $K$ yerel cismi üzerindeki kule. Birinci adım, mertebesi $p$ ile aralarında asal olan birim kökleri ekler. İkinci adım $p \nmid m$ olan $\sqrt[m]{\pi}$ köklerini ekler ve bu cisimlerin birleşimi, @sec:lunr-tame kısmındaki maksimal uysal genişlemedir. Son adımın sonlu parçalarının hepsinin derecesi $p$'nin bir kuvvetidir. Sağda değer grupları ve kalan sınıfı cisimleri vardır.
:::

::: check chk:lunr-maximal
1. $L = \mathbb{Q}_3(\sqrt3, \sqrt{-3})$ için $L_0$'ı bulun.
2. $L/K$ dallanmamış ve $M/K$ sonlu olsun. $K$ bir yerel cisim ise $[LM : M]$'nin $[L : K]$'yi böldüğünü gösterin.
3. $\varphi$ elemanı $\operatorname{Gal}(K^{ur}/K)$'de $\mathbb{Z}$'ye izomorf bir alt grup üretir. Bu alt grupta olmayan bir eleman söyleyin.
:::
