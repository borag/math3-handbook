---
title: "Dalga cepheleri ve ışınlar"
source: content/C8-classical-mechanics/09-hamilton-jacobi/07-hjac-fronts.md
source_hash: "70717faf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Optik, ışığı ışınlarla ya da dalga cepheleriyle betimler. Hamilton-Jacobi denklemi mekaniğe aynı iki resmi verir [@arnold1989, §46].

## Işın olarak hareketler

$H = \frac12\lvert p \rvert^2 + U(q)$ bir doğal sistemin Hamilton fonksiyonu olsun. Burada $\langle v, w \rangle$, $\frac12\langle v, v \rangle$'yi kinetik enerji yapan ve Bölüm 3'te $g$ denen [[riemannian-metric|Riemann metriği]], $\lvert p \rvert$ ise bir kovektörün onun içindeki uzunluğudur. $\operatorname{grad}$ onun gradyanı olsun (@def:tlie-gradient). O zaman $p = dS$'ye ait hız vektörü $\operatorname{grad}S$'dir.

::: proposition prop:hjac-fronts (Cepheler ve ışınlar) {lean="none: math3-lean proves this for a set that is an open set of a vector space, not yet for an open set of every manifold"}
$S$, $U < E$ olan bir $V$ açık kümesi üzerinde $\frac12\lvert dS \rvert^2 + U = E$'nin pürüzsüz bir çözümü olsun.

1. $q' = \operatorname{grad}S(q)$'nun her çözümü, enerjisi $E$ olan bir harekettir ve momentumu $dS$'dir. Bu hareketlere $S$'nin ışınları deriz.
2. $S$'nin düzeyleri, yani cepheler, hiperyüzeylerdir. Işınlar onları $\langle\cdot, \cdot\rangle$ metriğinde dik açıyla keser.
3. $g_E$ Jacobi metriği olsun (@def:varp-jacobi-metric). $V$'de $q_0$'dan $q_1$'e giden her eğrinin $g_E$ uzunluğu en az $S(q_1) - S(q_0)$'dır. Regüler bir eğrinin uzunluğu ancak ve ancak, parametresi farkıyla, bir ışınsa tam olarak budur.
:::

::: proof
1. Koordinatlarda $p_i(t) = \partial_iS(q(t))$ ve $q'^j = \partial H/\partial p_j$'dir. $H(q, dS(q)) = E$'nin $q^i$'ye göre türevini alın:
$$ \frac{\partial H}{\partial q^i} + \sum_j\frac{\partial H}{\partial p_j}\,\partial_i\partial_jS = 0 , \qquad \text{dolayısıyla} \qquad p_i' = \sum_j\partial_i\partial_jS\;q'^j = -\frac{\partial H}{\partial q^i} . $$
2. $\lvert\operatorname{grad}S\rvert^2 = 2(E - U) > 0$'dır, dolayısıyla $dS \ne 0$'dır ve düzeyler hiperyüzeylerdir. $v$ bir düzeye teğetse $\langle\operatorname{grad}S, v\rangle = dS(v) = 0$'dır.
3. Her $v$ teğet vektörü için Cauchy-Schwarz eşitsizliği şunu verir:
$$ dS(v) = \langle\operatorname{grad}S, v\rangle \le \sqrt{2(E - U)}\,\lvert v \rvert = \lvert v \rvert_{g_E} . $$ {#eq:hjac-calibration}
Eğri boyunca integral alın. $v \ne 0$ için eşitlik ancak ve ancak $v$, $\operatorname{grad}S$'nin pozitif bir katıysa geçerlidir.
:::

3\. madde Maupertuis ile bağlantıdır. @thm:varp-jacobi-metric gereğince $E$ enerjili hareketler, $g_E$ uzunluğu, yani indirgenmiş etki için durağandır. Burada bir ışın, üstelik, $V$'de uçları arasındaki en kısa eğridir. Bu, $V$'nin tamamı üzerinde pürüzsüz bir tek $S$ gerektirir. Işınların kesiştiği yerde böyle bir $S$ yoktur ve bir hareket en kısa olmayabilir.

::: pitfall pit:hjac-normal (Hangi metrikte normal?)
$dS$ momentumu bir kovektör, hız ise bir vektördür. Uzayda, bir kütlesi olan bir nokta için ikisinin yönü aynıdır ve ışınlar cephelere alışılmış anlamda normaldir. $H = \frac12(p_1^2 + \frac14p_2^2)$, yani bir doğru üzerindeki, kütleleri $1$ ve $4$ olan iki cisim için $S = q^1 + 2q^2$ alın. Cepheler, $q^1$, $q^2$ düzleminde, normali $(1, 2)$ olan $q^1 + 2q^2 = \text{sabit}$ doğrularıdır. Ama hız vektörü $(1, \frac12)$'dir.
:::

## Huygens ilkesi

$S = s + \delta$ cephesini $S = s$ cephesinden nasıl buluruz? Birinci cephenin bir $q_0$ noktasını alın. 3\. madde gereğince, $V$'deki eğriler boyunca $q_0$'a $g_E$ uzaklığı $\delta$'dan küçük olan her noktada $S < s + \delta$'dır. $q_0$'dan çıkan ışın yeni cepheye tam $\delta$ uzaklığında ulaşır. Demek ki $q_0$ etrafındaki $\delta$ yarıçaplı küçük küre, yeni cepheye bu ışının ucunda değer ve onu kesmez.

Bu, enerjisi sabit tutulan bir hareket için Huygens ilkesidir: yeni cephe, eski cephenin noktaları etrafındaki kürelerin zarfıdır. Bu, küçük bir $\delta$ ve eski cephenin kompakt bir parçasını gerektirir; öyle ki hepsi $V$'nin içinde kalsın. $\langle\cdot, \cdot\rangle$ metriğinde kürelerin yarıçapı yaklaşık $\delta/\sqrt{2(E - U)}$'dur ve yerden yere değişir. @fig:hjac-fronts onları düzgün bir alanda gösteriyor.

::: figure fig:hjac-fronts {fig=c8-hjac-fronts width=0.8}
$E = 1$ ile $U = y$ içindeki bir birim kütle için Huygens çizimi. $S = 0$ cephesinin (alttaki siyah eğri) noktalarından $g_E$ uzaklığı $0.3$ olan eğriler başlar. Bunlar $S = 0.3$ cephesine (vurgulu) değer. Daha yukarıda cisim daha yavaş, eğriler daha büyüktür.
:::

$S - Et$ fonksiyonu zamanlı denklemi çözer ve düzeyleri hareket eder. $E > 0$ ise bir düzey bir cepheden sonrakine $\delta/E$ sürede geçer. Demek ki düzeyler $E/\sqrt{2(E - U)}$ hızıyla, cismin yavaş olduğu yerde hızlı hareket eder.

::: check chk:hjac-fronts
1. $0$'ı çıkarılmış düzlemdeki serbest bir birim kütle için $S = \sqrt{2E}\,\lvert q \rvert$'nun cephelerini ve ışınlarını bulun.
2. Düzlemdeki bir birim kütle için $E = 1$ ve $U = y$ olsun. $(0, 0)$ ve $(0, \frac12)$ etrafındaki, $g_E$ yarıçapı $0.1$ olan küçük bir $g_E$ çemberinin birinci mertebeden alışılmış yarıçapı nedir?
3. Bir küre üzerinde kuzey kutbundan çıkan büyük çemberler, $S =$ kutba uzaklık fonksiyonunun ışınlarıdır. $S$ hangi $V$ kümesi üzerinde pürüzsüzdür ve @prop:hjac-fronts önermesinin 3. maddesi orada ne der?
:::
