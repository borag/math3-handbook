---
title: "Asallar nasıl parçalanır"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/03-cyfd-splitting.md
source_hash: "c9b6936e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$'yi bölmeyen bir $p$ asalının parçalanışını @thm:ramk-cyclotomic teoreminden biliyoruz. Kalan sınıfı derecesi, $p$'nin $n$ modülündeki mertebesidir. Bu kısımda $n$'yi bölen asalları ekliyoruz, sonra alt cisimlere bakıyoruz.

## Bütün asallar

::: proposition prop:cyfd-splitting (Bir siklotomik cisimde parçalanış)
$p$ bir asal, $a \geq 0$ ve $p \nmid m$ olmak üzere $n = p^a m$ olsun. $f$, $p$'nin $m$ modülündeki mertebesi ve $g = \varphi(m)/f$ olsun. O zaman $\mathbb{Q}(\zeta_n)$'de
$$ (p) = (\mathfrak{P}_1 \cdots \mathfrak{P}_g)^e \quad \text{ve burada} \quad e = \varphi(p^a) , $$
olur ve bütün $\mathfrak{P}_i$'ler birbirinden farklıdır, kalan sınıfı dereceleri $f$'dir.
:::

::: proof
$L = \mathbb{Q}(\zeta_n)$ cismi $\mathbb{Q}$ üzerinde Galois'dır, dolayısıyla $p$'nin üstündeki bütün asalların $e$'si aynı, $f$'si de aynıdır. Bunlara $e_L$ ve $f_L$ diyoruz, $g_L$ ise bu asalların sayısıdır, dolayısıyla $e_L f_L g_L = \varphi(n) = \varphi(p^a)\varphi(m)$ olur. Cisim $\mathbb{Q}(\zeta_{p^a})$'yı içerir ve orada $p$'nin dallanma indeksi @lem:cyfd-lambda gereğince $\varphi(p^a)$'dır ($p^a \leq 2$ için bu indeks $1$'dir). $\mathbb{Q}(\zeta_m)$'yi de içerir ve orada @thm:ramk-cyclotomic gereğince $p$'nin kalan sınıfı derecesi $f$'dir ve üstünde $g$ asal vardır. $e$ ve $f$ sayıları kulelerde çarpımsaldır (@eq:ramk-tower-ef) ve küçük cismin her asalının üstünde büyük cismin bir asalı vardır. Dolayısıyla $e_L \geq \varphi(p^a)$, $f_L \geq f$ ve $g_L \geq g$ olur. Üç alt sınırın çarpımı $\varphi(p^a)fg = \varphi(n)$'dir. Demek ki üçü de eşitliktir.
:::

::: lean prop:cyfd-splitting
:::

::: example ex:cyfd-splitting ($n$'yi bölen asallar)
- $\mathbb{Q}(\zeta_{12})$'de $2$ asalı için $n = 2^2 \cdot 3$'tür. Demek ki $e = \varphi(4) = 2$'dir, $f = 2$, $2$'nin $3$ modülündeki mertebesidir ve $g = 1$'dir. $3$ asalı için $e = \varphi(3) = 2$, $f = 2$ ve $g = 1$'dir. $5$ asalı dallanmamıştır, $f = 2$ ve $g = 2$'dir, çünkü $5^2 = 25 \equiv 1 \pmod{12}$ olur.
- $\mathbb{Q}(\zeta_{15})$'te $p = 3$ için $e = 2$, $f = 4$, $g = 1$ değerleri, $p = 5$ için $e = 4$, $f = 2$, $g = 1$ değerleri vardır.
- $\mathbb{Q}(\zeta_{28})$'de $2$ asalı için $e = 2$'dir. $2$'nin $7$ modülündeki mertebesi $3$'tür, dolayısıyla $f = 3$ ve $g = 2$ olur.
:::

@fig:cyfd-splitting, $50$'den küçük asalları üç cisim için gösterir. $n = 23$ için $f$'nin az sayıda olanaklı değeri görülür, çünkü mertebe $22$'yi böler.

::: figure fig:cyfd-splitting {fig=t2-cyfd-splitting width=0.95}
$n = 5$, $7$ ve $23$ için $\mathbb{Q}(\zeta_n)$'de $50$'den küçük $p$ asalları. Kutudaki sayı $f$ kalan sınıfı derecesidir. Koyu bir kutu tam parçalanan bir asaldır, $R$ harfi ise dallanan asaldır.
:::

::: corollary cor:cyfd-norms (Asalların normları)
$\mathfrak{P}$, $\mathbb{Q}(\zeta_n)$'nin $n$'yi içermeyen bir asalı olsun. O zaman $\operatorname{N}\mathfrak{P} \equiv 1 \pmod n$ olur.
:::

::: proof
$f$, $p$'nin $n$ modülündeki mertebesi olmak üzere, norm $p^f$'dir.
:::

::: lean cor:cyfd-norms
:::

Demek ki $\mathbb{Z}[\zeta_5]$'ten gelen bir normun asal çarpanları $5$, $p \equiv 1 \pmod 5$ asalları ve üssü en az $2$ olan öteki asallardır. Örneğin $3 + \zeta_5$'in normu $\frac{3^5 + 1}{4} = 61$'dir, $4 + \zeta_5$'in normu $\frac{4^5 + 1}{5} = 205 = 5 \cdot 41$'dir ve $61$ ile $41$, $5$ modülünde $1$'dir.

## Alt cisimler

$G = (\mathbb{Z}/n\mathbb{Z})^\times$ olsun. Galois eşlemesi gereğince $\mathbb{Q}(\zeta_n)$'nin her $E$ alt cismi $G$'nin bir $H$ alt grubuna aittir ve $\operatorname{Gal}(E/\mathbb{Q}) = G/H$ olur. $p \nmid n$ asalının $E$'deki parçalanışı bu bölüm grubunda bir hesaptır.

::: proposition prop:cyfd-subfield (Bir alt cisimde parçalanış) {lean="none: the residue degrees in the subfield fixed by a subgroup need the decomposition group in the cyclotomic field, which Mathlib does not have"}
$E$, $\mathbb{Q}(\zeta_n)$'nin $H$ tarafından sabit bırakılan alt cismi olsun ve $p \nmid n$ olsun. O zaman $p$'nin $E$'deki kalan sınıfı derecesi $p^j \in H$ olan en küçük $j \geq 1$'dir; burada $p$, $n$ modülündeki sınıfının yerine geçer.
:::

::: proof
$p$'nin $E$'deki Frobenius elemanı $\sigma_p$'nin $E$'ye kısıtlamasıdır (@sec:ramk-frobenius) ve bu, $p$'nin $G/H$'deki sınıfıdır. Kalan sınıfı derecesi onun mertebesidir.
:::

@fig:cyfd-subfields, $n = 7$ ve $n = 15$ için alt cisimleri gösterir. $n = 7$ için grup, mertebesi $6$ olan bir devirli gruptur. Derecesi $3$ olan cisim $\zeta_7 + \zeta_7^{-1} = 2\cos\frac{2\pi}{7}$ ile üretilir, derecesi $2$ olan cisim ise $\mathbb{Q}(\sqrt{-7})$'dir. $n = 15$ için grup, mertebeleri $2$ ve $4$ olan devirli grupların çarpımıdır. Üç kuadratik alt cisim ve derecesi $4$ olan üç alt cisim vardır. $\mathbb{Q}(\sqrt{-15})$ cismi $H = \{1, 2, 4, 8\}$'e aittir. $x^2 - x + 4$'ün bir kökü olan $\zeta_{15} + \zeta_{15}^2 + \zeta_{15}^4 + \zeta_{15}^8$ ile üretilir.

::: figure fig:cyfd-subfields {fig=t2-cyfd-subfields width=0.95}
$\mathbb{Q}(\zeta_7)$'nin ve $\mathbb{Q}(\zeta_{15})$'in alt cisimleri, yanlarında dereceleriyle. Bir çizgi, bir cisimden yukarıya, onu içeren bir cisme gider. Burada $\theta_n = \zeta_n + \zeta_n^{-1}$'dir ve bu gerçek bir sayıdır.
:::

::: example ex:cyfd-subfield (Alt cisimlerde $2$ asalı)
$\mathbb{Q}(\zeta_{15})$'te $2$ asalı için $f = 4$ ve $g = 2$'dir. $2$'nin sınıfı $H = \{1, 2, 4, 8\}$'in içindedir, dolayısıyla $2$, $\mathbb{Q}(\sqrt{-15})$'te tam parçalanır. $\mathbb{Q}(\sqrt5)$'in alt grubu olan $\{1, 4, 11, 14\}$'ün içinde değildir, $\mathbb{Q}(\sqrt{-3})$'ün alt grubu olan $\{1, 4, 7, 13\}$'ün içinde de değildir. Bu iki cisimde $2$ atıldır. Bu, @prop:ramk-quadratic ile uyuşur, çünkü $-15 \equiv 1$ ve $5 \equiv -3 \equiv 5 \pmod 8$ olur.
:::

## Kuadratik alt cisim ve Gauss periyotları

$p$ tek sayı olsun. $(\mathbb{Z}/p\mathbb{Z})^\times$ grubu devirlidir, dolayısıyla $\mathbb{Q}(\zeta_p)$'nin her $d \mid p - 1$ derecesinden tek bir alt cismi vardır. Kuadratik alt cisim, Gauss toplamı için $\tau^2 = p^*$ formülü gereğince, $p^* = (-1)^{(p-1)/2}p$ olmak üzere $\mathbb{Q}(\sqrt{p^*})$'dır (A5, @prop:cycl-quadratic-subfield). Bu, Gauss toplamı olmadan da görülebilir. Alt cisimde yalnızca $p$ dallanabilir, dolayısıyla diskriminantı $p$ ya da $-p$'dir ve bunlardan yalnızca biri $4$ modülünde $1$'dir. @exr:cyfd-quadratic-subfield ayrıntıları ister.

$d \mid p - 1$ için $H$, mertebesi $f = (p-1)/d$ olan alt grup olsun. $\eta = \sum_{h \in H}\zeta_p^h$ Gauss periyodu, derecesi $d$ olan alt cismi üretir ve eşlenikleri $H$'nin yan kümeleri üzerinden toplamlardır (A5, @prop:cycl-periods-fixed). Kummer bunları, ideal asal çarpanlarını tanımlamak için, şu nedenle kullandı.

::: proposition prop:cyfd-periods (Bir asal modülünde periyotlar) {lean="none: Mathlib does not have the congruence of Kummer for Gauss periods, and the proof is a long computation"}
$\ell \neq p$ bir asal sayı, $f$ onun $p$ modülündeki mertebesi ve $\eta$, $f$ terimli bir Gauss periyodu olsun. $\mathbb{Q}(\zeta_p)$'nin $\ell$'nin üstündeki her $\mathfrak{P}$ asalı için $\eta \equiv u \pmod{\mathfrak{P}}$ olan bir $u$ tam sayısı vardır.
:::

::: proof
Devirli grubun mertebesi $f$ olan $H$ alt grubu $\ell$'nin sınıfıyla üretilir. Demek ki $\sigma_\ell(\eta) = \eta$ olur. Frobenius elemanının tanımı gereğince $\eta = \sigma_\ell(\eta) \equiv \eta^\ell \pmod{\mathfrak{P}}$ olur. Demek ki $\eta$'nın sınıfı, kalan sınıfı cisminde $x^\ell - x$'in bir köküdür ve bu kökler tam sayıların sınıflarıdır.
:::

::: example ex:cyfd-periods ($p = 7$ ve $p = 23$ için $2$ asalı)
$p = 7$ iken $2$ asalı için $f = 3$'tür ve $\eta = \zeta_7 + \zeta_7^2 + \zeta_7^4$, $x^2 + x + 2$'nin bir köküdür. $2$ modülünde bu $x(x + 1)$'dir. Demek ki $\eta$, $2$'nin üstündeki iki asaldan biri modülünde $0$, öteki modülünde $1$'dir. Ayrıca $\eta\bar\eta = 2$'dir. Demek ki $(2) = (\eta)(\bar\eta)$ olur ve $2$'nin üstündeki iki asal da esastır.

$p = 23$ iken $2$ asalı için $f = 11$'dir. $11$ terimli $\eta$ periyodu $x^2 + x + 6$'nın bir köküdür, çünkü $2\eta + 1 = \pm\sqrt{-23}$ olur. $2$ modülünde bu yine $x(x + 1)$'dir. Ama şimdi $\eta\bar\eta = 6$'dır, dolayısıyla $\eta$, $2$'nin üstündeki bir asalı üretmez. $2$'nin üstündeki iki asal $(2, \eta)$ ve $(2, \eta + 1)$'dir. Kısım 5'te bunların esas olmadığını ispatlıyoruz.
:::

::: check chk:cyfd-splitting
1. $\mathbb{Q}(\zeta_{20})$'de $p = 2, 3, 5, 7$ için $e$, $f$ ve $g$'yi bulun.
2. Hangi $p \neq 7$ asalları $\mathbb{Q}(\cos\frac{2\pi}{7})$'de tam parçalanır?
3. $\mathbb{Z}[\zeta_5]$'in neden normu $7$ olan bir elemanı yoktur?
:::
