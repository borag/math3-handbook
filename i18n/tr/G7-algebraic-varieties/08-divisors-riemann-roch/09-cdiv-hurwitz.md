---
title: "Örtüler"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/09-cdiv-hurwitz.md
source_hash: "18177296"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir diferansiyeli geri çekmek

$\varphi : C \to C'$, eğrilerin sabit olmayan bir morfizması olsun. İki cinsi karşılaştırmak için $C'$ üzerinde bir diferansiyel alır, onu $C$'ye geri çeker ve sıfırlarını ve kutuplarını sayarız.

Bu kısımda $\operatorname{char} k = 0$'dır. $\omega = f \, ds$, $C'$ üzerinde bir rasyonel diferansiyel olsun. $\varphi^*\omega = \varphi^*f \cdot d(\varphi^*s)$ koyarız. Bu, $f$ ve $s$'ye bağlı değildir. Bunu görmek için $k(C')$'yi $k(C)$'nin bir alt cismi olarak ele alın. $s \in k(C')$ sabit değilse ve $g \in k(C')$ ise $g$, $k(s)$ üzerinde cebirseldir. $g$'nin minimal polinomu, $h \in k(C')$ olmak üzere $dg = h \, ds$ verir ve bu, $C'$ üzerinde de $C$ üzerinde de aynı hesaptır.

::: lemma lem:cdiv-pullback-order (Bir geri çekmenin mertebesi) {lean="none: Mathlib has no pullbacks of rational differentials along morphisms of curves, so this formula for the order has no statement there"}
$\operatorname{char} k = 0$ olsun ve $\varphi : C \to C'$, eğrilerin sabit olmayan bir morfizması olsun. $p \in C$, $q = \varphi(p)$ olsun ve $\omega \ne 0$, $C'$ üzerinde bir rasyonel diferansiyel olsun. O zaman
$$ \operatorname{ord}_p(\varphi^*\omega) = e_p \cdot \operatorname{ord}_q\omega + e_p - 1 . $$ {#eq:cdiv-pullback-order}
:::

::: proof
$s$, $q$'da bir yerel üreteç ve $\omega = f \, ds$ olsun. $t$, $p$'de bir yerel üreteç ve $e = e_p$ olsun. O zaman $c \ne 0$ ile $\varphi^*s = ct^e + \dots$'dır ve @lem:cdiv-uniformizer-differential gereğince $d(\varphi^*s) = (ect^{e - 1} + \dots)dt$'dir. $k$'de $e \ne 0$ olduğundan bu diferansiyelin mertebesi $e - 1$'dir. @eq:cdiv-order-pullback gereğince de $\operatorname{ord}_p\varphi^*f = e \operatorname{ord}_qf$'dir.
:::

::: theorem thm:cdiv-hurwitz (Hurwitz formülü) {lean="none: Mathlib has no ramification of morphisms of smooth projective curves and no degree of canonical divisors, so the Hurwitz formula has no statement there"}
$\operatorname{char} k = 0$ olsun ve $\varphi : C \to C'$, pürüzsüz projektif eğrilerin, derecesi $n$ olan, sabit olmayan bir morfizması olsun. O zaman $\varphi$ yalnızca sonlu sayıda noktada dallanmıştır ve
$$ 2g(C) - 2 = n \, (2g(C') - 2) + \sum_{p \in C}(e_p - 1) . $$ {#eq:cdiv-hurwitz}
:::

::: proof
$\omega \ne 0$, $C'$ üzerinde bir rasyonel diferansiyel olsun. @lem:cdiv-pullback-order gereğince
$$ \operatorname{div}(\varphi^*\omega) = \varphi^*(\operatorname{div}\omega) + \sum_{p \in C}(e_p - 1) \, p . $$ {#eq:cdiv-ramification-divisor}
Diferansiyellerin iki böleninin sonlu sayıda terimi vardır, dolayısıyla son toplam da sonludur. Dereceleri alırız. @prop:cdiv-canonical ve @cor:cdiv-canonical-degree gereğince sol tarafın derecesi $2g(C) - 2$, $\operatorname{div}\omega$'nın derecesi $2g(C') - 2$'dir. Geri çekme dereceyi $n$ ile çarpar (@eq:cdiv-pullback).
:::

$2g(C) - 2$ ve $2g(C') - 2$ çift sayı olduğundan $e_p - 1$'lerin toplamı her zaman çift sayıdır.

## Doğrunun çift katlı örtüleri

::: example ex:cdiv-double-covering (Yine $y^2 = h(x)$ eğrileri)
$h$'nin derecesi $2m + 1$ ya da $2m + 2$ ve bütün kökleri basit olsun ve $C$, $y^2 = h(x)$'in pürüzsüz modeli olsun. $x : C \to \mathbb{P}^1$ fonksiyonunun derecesi $2$'dir. Bir lifin ya $e_p = 1$ olan iki noktası ya da $e_p = 2$ olan tek bir noktası vardır. $a \in k$'nin üzerinde ancak ve ancak $h(a) = 0$ ise tek bir nokta vardır. @ex:cdiv-hyperelliptic-model gereğince $\infty$'un üzerinde $\deg h = 2m + 1$ ise tek bir nokta, $\deg h = 2m + 2$ ise iki nokta vardır. Demek ki iki durumda da $2m + 2$ dal noktası vardır (@fig:cdiv-hurwitz) ve
$$ 2g - 2 = 2 \cdot (-2) + (2m + 2) , \qquad g = m . $$ {#eq:cdiv-double-genus}
Derecenin tek sayı olduğu durumda bu sayıyı Kısım 8.5'te tek terimlileri sayarak bulmuştuk.
:::

::: figure fig:cdiv-hurwitz {fig=g7-cdiv-hurwitz width=0.9}
$y^2 = x(x^2 - 1)(x^2 - 4)$'ün doğru üzerindeki gerçek noktaları. Altı lifin tek bir noktası vardır: beş kökün üzerindekiler ve $\infty$'un üzerindeki. Bazı aralıkların üzerinde gerçek nokta yoktur. $k$ üzerinde öteki her lifin tam olarak iki noktası vardır.
:::

::: example ex:cdiv-fermat-covering (Fermat eğrileri)
$d \ge 1$ ve $C : x^d + y^d + z^d = 0$ olsun. $[0 : 0 : 1]$ noktası $C$ üzerinde değildir, dolayısıyla $\varphi = [x : y]$, $\mathbb{P}^1$'e giden bir morfizmadır. Verilen bir $[x : y]$ için, $x^d + y^d \ne 0$ ise $z^d = -(x^d + y^d)$ denkleminin $d$ çözümü vardır. $x^d + y^d = 0$ olan $d$ tane $[x : y]$ noktası vardır. Bunların her birinin üzerinde, $e_p = d$ olan tek bir nokta vardır. Demek ki $\deg\varphi = d$'dir ve
$$ 2g - 2 = -2d + d(d - 1) = d(d - 3) , \qquad g = \frac{(d - 1)(d - 2)}{2} . $$ {#eq:cdiv-fermat-genus}
Bu, @thm:cdiv-plane-genus ile uyuşur.
:::

İkinci örnekte dereceyi ve dallanma indeksini liflerden bulduk. $\varphi$ yalnızca sonlu sayıda noktada dallanmış olduğundan genel bir lifin $n = \deg\varphi$ noktası vardır. Tek bir noktası olan bir lifte $e_p = n$'dir (@thm:cdiv-degree).

## Karakteristik p

Formül, karakteristik $p > 0$'da ek bir koşul olmadan yanlıştır. İspat $e_p$'ye böler ya da daha kesin söylersek $k$'de $e_p \ne 0$ olmasını kullanır.

- $\mathbb{P}^1$ üzerindeki $t \mapsto t^p$ Frobenius dönüşümü için her nokta $e = p$ ile dallanmıştır (@ex:cdiv-frobenius). Formüldeki toplam sonlu değildir. Nedeni $d(t^p) = 0$ olmasıdır.
- $\mathbb{P}^1$ üzerinde $\varphi(t) = t^p - t$ için $d\varphi = -dt \ne 0$'dır. $a \in k$'de $\varphi - \varphi(a) = (t - a)^p - (t - a)$ fonksiyonunun mertebesi $1$'dir. Demek ki yalnızca $\infty$, $e = p$ ile, dallanmıştır. Formül $-2 = -2p + p - 1$ derdi ve bu yanlıştır. Burada $u = 1/t$ yerel üretecinin $\varphi^*$ altındaki görüntüsü $u^p/(1 - u^{p - 1})$'dir. Taylor serisi $u^p + u^{2p - 1} + \dots$ ile başlar ve diferansiyelin mertebesi $p - 1$ değil, $2p - 2$'dir.

$k(C)/k(C')$ genişlemesi ayrılabilirse ve hiçbir dallanma indeksi $p$'ye bölünmüyorsa, @prop:cdiv-canonical karakteristik $p$'de bilindikten sonra, aynı ispat işler.

::: check chk:cdiv-hurwitz
1. $\varphi : C \to C'$'nin derecesi $2$, $C'$'nin cinsi $1$ olsun ve $\varphi$'nin $4$ dallanma noktası olsun, $\operatorname{char} k = 0$. $C$'nin cinsi nedir?
2. $\operatorname{char} k = 0$ olsun. Dallanma noktası olmayan bir $C \to \mathbb{P}^1$ morfizmasının derecesinin $1$ olduğunu gösterin.
3. Formülü, @fig:cdiv-fibres içindeki $t \mapsto t^3 - 3t$ için kontrol edin.
:::
