---
title: "Sınırlı bir küme üzerinde dalgalar"
source: content/N9-partial-differential-equations/08-energy-methods/04-pne-waves.md
source_hash: "a6297d79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kenarı sabit bir davula vuruluyor. Aynı vuruş iki farklı harekete yol açabilir mi? Birim alana düşen kütle $1$ olduğunda bir zarın kinetik enerjisi $\frac12 \int u_t^2 \, dx$'tir. Elastik enerji, gerilime karşı yapılan $\frac12 c^2 \int |\nabla u|^2 \, dx$ işidir.

::: definition def:pne-wave-energy (Bir dalganın enerjisi)
$u$, $U$ üzerinde $u_{tt} = c^2 \Delta u$'nun bir çözümü olsun. Bir $u$ dalgası için $t$ anındaki **dalganın enerjisi** (energy of a wave) şudur:
$$ E(t) = \frac12 \int_U \big( u_t^2 + c^2 |\nabla u|^2 \big) \, dx . $$ {#eq:pne-energy}
Birinci kısım *kinetik enerji*, ikinci kısım *potansiyel enerjidir*.
:::

::: lean def:pne-wave-energy
:::

$v(x, s) = u(x, \frac sc)$'nin hızı $1$ olduğundan (@eq:pwv-scale) $c = 1$ alırız. $T > 0$ olsun. Problem şudur:
$$ u_{tt} - \Delta u = f \ \text{ şurada: } U \times (0, T] , \qquad u = b \ \text{ şurada: } \partial U \times [0, T] , \qquad u = g , \ u_t = h \ \text{ şu anda: } t = 0 . $$ {#eq:pne-wave-problem}

::: theorem thm:pne-wave-uniqueness (Sınırlı bir küme üzerinde dalgalar) {lean="none: needs the divergence theorem on a bounded domain for the energy identity, which Mathlib does not have"}
$U$ sınırlı ve sınırı pürüzsüz olsun ve $u$, $\bar U \times [0, T]$ üzerinde $C^2$ sınıfından olsun.

1. $u_{tt} = \Delta u$ olsun. $\partial U \times [0, T]$ üzerinde $u_t = 0$ ya da orada $\partial_\nu u = 0$ ise $E$ sabittir.
2. Bu sınıftan, @eq:pne-wave-problem problemini çözen en çok bir $u$ vardır. $u = b$ yerine $\partial_\nu u = b$ koşuluyla da aynısı geçerlidir.
3. $u$, $b = 0$ ile @eq:pne-wave-problem problemini çözsün. O zaman $0 \le t \le T$ için şu geçerlidir:
$$ \sqrt{2 E(t)} \le \sqrt{2 E(0)} + \int_0^t \lVert f(\cdot, s) \rVert \, ds \qquad \text{ve} \qquad \lVert u(\cdot, t) \rVert \le \lVert g \rVert + \int_0^t \sqrt{2 E(s)} \, ds . $$ {#eq:pne-wave-bound}
:::

::: proof
Plan: $E'$'nü kaynakla birlikte bir kez hesaplayın ve üç maddeyi ondan okuyun.

$\Delta u = u_{tt} - f$ ile @eq:pne-by-ut gereğince şu geçerlidir:
$$ E'(t) = \int_U u_t \, u_{tt} \, dx - \int_U u_t \, \Delta u \, dx + \int_{\partial U} u_t \, \partial_\nu u \, dS = \int_U u_t f \, dx + \int_{\partial U} u_t \, \partial_\nu u \, dS . $$ {#eq:pne-energy-rate}

*Madde 1.* Burada $f = 0$'dır ve sınır integralinin bir çarpanı $0$'dır. Demek ki $E' = 0$'dır.

*Madde 2.* İki çözümün $w$ farkı için $w_{tt} = \Delta w$ ve $t = 0$'da $w = w_t = 0$'dır. Birinci durumda bütün $t$'ler için $\partial U$ üzerinde $w = 0$'dır, dolayısıyla orada $w_t = 0$'dır. İkinci durumda $\partial_\nu w = 0$'dır. 1\. madde gereğince $w$'nin enerjisi sabittir ve $t = 0$'da $0$'dır. Demek ki $U \times [0, T]$'de $w_t = 0$ ve $w(x, t) = w(x, 0) = 0$'dır.

*Madde 3.* $b = 0$ için $\partial U$ üzerinde $u_t = 0$'dır, dolayısıyla $E' = \int_U u_t f \, dx \le \sqrt{2E} \, \lVert f \rVert$'dir. $\varepsilon > 0$ olsun. $\sqrt{2E + \varepsilon}$ fonksiyonu, $E = 0$ olan yerde de, türevlenebilirdir ve türevi $E' (2E + \varepsilon)^{-1/2} \le \lVert f \rVert$'dir. İntegral alın ve $\varepsilon \to 0$ olsun. İkinci sınır için $\sqrt{\lVert u \rVert^2 + \varepsilon}$'u, $\frac{d}{dt} \lVert u \rVert^2 = 2 \int_U u \, u_t \, dx \le 2 \lVert u \rVert \sqrt{2E}$ ile, aynı yolla ele alın.
:::

3\. madde verilere bağımlılıktır: $g$, $\nabla g$, $h$ ve $f$'nin ortalamada küçük değişiklikleri, $u$, $\nabla u$ ve $u_t$'nin ortalamada küçük değişikliklerini verir. Varlık başka bir konudur. Bu sınıftan bir çözüm, $U$'nun kenarının $t = 0$ ile buluştuğu yerde koşullar gerektirir, örneğin $\partial U$ üzerinde $g = b$ ve $h = b_t$ (@prop:pwv-reflection ile karşılaştırın). $b = f = 0$ için Bölüm 7 çözümleri özfonksiyonlardan kurar.

@eq:pne-energy-rate formülü bir dengedir. Kaynak $\int u_t f$ işini, kenar $\int u_t \, \partial_\nu u$ işini yapar. Bir ipin bir ucunu sallayan biri bu ucu hareket ettirir ($u_t \ne 0$) ve çeker ($\partial_\nu u \ne 0$), enerji de böyle girer. Sabitlenmiş bir uç çeker ama hareket etmez, dolayısıyla iş yapmaz. Bütün $\mathbb{R}^n$ üzerinde @prop:fpde-wave-energy, daha genel çözümler için, enerjinin sabit olduğunu Fourier dönüşümüyle ispatlar.

$u(x, t)$ bir çözümse $u(x, T - t)$ de çözümdür. Demek ki bir andaki $(u, u_t)$ durumu geleceği olduğu gibi geçmişi de belirler. Isı için bu çok daha zor bir sorudur (@sec:pne-backward).

::: check chk:pne-waves
1. $(0, \pi)$ üzerinde, uçları sabitlenmiş bir tel için $g = 2 \sin x$, $h = \sin 3x$ ve $c = 1$'dir. Enerjisini hesaplayın.
2. Yaylı bir uçta, $\kappa > 0$ ile $\partial_\nu u = -\kappa u$'dur. Şimdi hangi büyüklük sabittir?
3. $U$ üzerinde, $\partial U$ üzerinde $u = 0$ ve $f = 0$ olan bir dalga sonlu bir sürede durgun hâle gelebilir mi?
:::
