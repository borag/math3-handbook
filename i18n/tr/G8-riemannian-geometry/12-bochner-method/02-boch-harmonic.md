---
title: "Harmonik formlar"
source: content/G8-riemannian-geometry/12-bochner-method/02-boch-harmonic.md
source_hash: "358580cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Denklem

::: definition def:boch-harmonic (Harmonik form)
$\Delta_H\omega = 0$ olan bir $\omega$ formuna **Riemann manifoldu üzerinde harmonik form** (harmonic form on a Riemannian manifold) denir. $M$'nin harmonik $k$-formlarının uzayı $\mathcal{H}^k(M)$'dir.
:::

Bu anlamda harmonik bir fonksiyon, $\Delta f = 0$ olan bir fonksiyondur.

::: proposition prop:boch-closed-coclosed (Kapalı ve kokapalı)
$M$ kompakt olsun. O zaman $\Delta_H\omega = 0$, ancak ve ancak $d\omega = 0$ ve $\delta\omega = 0$ ise geçerlidir.
:::

::: proof
$\Delta_H\omega = 0$ ise @eq:boch-energy içindeki iki terim de $0$'dır. Karşıtı açıktır.
:::

Özel olarak, kompakt ve bağlantılı bir $M$ üzerinde harmonik bir fonksiyon sabittir. $\mathbb{R}$ üzerinde $x$ fonksiyonu harmoniktir, ama $dx \ne 0$'dır. Demek ki $M$ burada kompakt olmalıdır.

::: proposition prop:boch-shortest (Bir sınıfın en kısa formu)
$M$ kompakt ve $\omega$ kapalı bir $k$-form olsun.

1. $\omega$ harmonikse her $\alpha \in \Omega^{k-1}(M)$ için $\|\omega + d\alpha\|^2 = \|\omega\|^2 + \|d\alpha\|^2$'dir. Demek ki $\omega$, sınıfının $\|\cdot\|$ normu en küçük olan biricik formudur ve sınıfın başka harmonik formu yoktur.
2. Sınıfının hiçbir formunun normu daha küçük değilse $\omega$ harmoniktir.
:::

::: proof
1. $(\omega, d\alpha) = (\delta\omega, \alpha) = 0$'dır. Bu, formülü verir ve $d\alpha \ne 0$ ise $\|\omega + d\alpha\| > \|\omega\|$'dır. Sınıfın ikinci bir harmonik formu da biricik en kısa form olurdu.

2. $\alpha = \delta\omega$ olsun. $\|\omega + t \, d\alpha\|^2$'nin, $t$'nin fonksiyonu olarak, $t = 0$'da bir minimumu vardır. Oradaki türevi $2(\omega, d\alpha) = 2\|\delta\omega\|^2$'dir. Demek ki $\delta\omega = 0$'dır.
:::

Formların uzayında bir sınıf bir afin alt uzaydır ve harmonik form, $0$'dan inen dikmenin ayağıdır (@fig:boch-shortest). “En kısa”, integral için söylenmiştir. Tek tek noktalarda sınıfın başka bir formu daha kısa olabilir.

::: figure fig:boch-shortest {fig=g8-boch-shortest width=1.0}
Düz metrikli $\mathbb{R}^2/\mathbb{Z}^2$ simidi üzerinde $dx$'in sınıfı. (a) Ortonormal $dx$ ve $\eta$ formlarının düzleminde, $\eta = d\big( \frac{\sqrt2}{2\pi} \sin 2\pi x \big)$ ile $\omega_t = dx + t\eta$ formları. Burada $\|\omega_t\|^2 = 1 + t^2$'dir. (b) $t = 0$ ve $t = 0.6$ için $(x, y)$ noktalarındaki $|\omega_t|$ uzunluğu. $t = 0.6$ için $0.151$'e kadar iner, ama $\|\omega_t\| = 1.166$'dır.
:::

## Hodge teoremi

::: theorem thm:boch-hodge (Hodge)
$M$ kompakt bir Riemann manifoldu olsun. $H^k(M)$'deki her sınıf tek bir harmonik form içerir. Demek ki $\mathcal{H}^k(M) \cong H^k(M)$ ve $\dim \mathcal{H}^k(M) = b_k(M)$'dir.
:::

::: proof
*En çok bir.* Bu, @prop:boch-shortest önermesidir.

*En az bir.* $M$'nin her bileşenini ayrı ayrı ele alabiliriz. Yönlendirilmiş $M$ için bu kısmı ispatsız ifade ediyoruz [@demailly2012, Bölüm VI, Teorem 3.17]. Güçlük, normun, pürüzsüz bir form olan bir minimumunu bulmaktır.

Şimdi $M$ bağlantılı olsun ve yönlendirilebilir olmasın. $\pi \colon \tilde{M} \to M$, @prop:rmet-covering-metric metriğiyle yönlendirme çift örtüsü (@prop:stk-double-cover) olsun. $\sigma$, $\tilde{M}$'nin, iki yaprağın yerlerini değiştiren izometrisi olsun. $M$ üzerinde kapalı bir $\eta$ formu için $\tilde{\omega}$, $\pi^*\eta$'nın sınıfındaki harmonik form olsun. $\sigma^*\pi^*\eta = \pi^*\eta$ olduğundan harmonik $\sigma^*\tilde{\omega}$ formu aynı sınıftadır. Demek ki $\sigma^*\tilde{\omega} = \tilde{\omega}$'dır ve $M$ üzerindeki bir $\omega$ formu için $\tilde{\omega} = \pi^*\omega$'dır. $\pi$ bir yerel izometri olduğundan bu form harmoniktir. $\pi^*(\omega - \eta) = d\beta$ olsun. O zaman $\pi^*(\omega - \eta) = d\big( \frac12 (\beta + \sigma^*\beta) \big)$ de geçerlidir ve bu ortalama, $M$ üzerindeki bir $\gamma$ formu için $\pi^*\gamma$'dır. Demek ki $\omega - \eta = d\gamma$'dır.
:::

Planlanan G15 cildi, ispatsız ifade edilen kısmı ispatlar. Onu kullanıp kullanmadığımızı her durumda söylüyoruz. $\dim \mathcal{H}^k = b_k$ eşitliğinin sol tarafı metriği içerir, sağ tarafı içermez. Bu bölümdeki, $b_k$ üzerine bütün teoremlerin kaynağı budur.

## Elle üç durum

::: example ex:boch-torus (Düz simitler)
$T = \mathbb{R}^n/\Lambda$ bir düz simit ve $x^i$, $\mathbb{R}^n$'nin koordinatları olsun. $dx^I = dx^{i_1} \wedge \dots \wedge dx^{i_k}$ formları paraleldir, dolayısıyla bütün türevler katsayılara düşer. @lem:boch-d, @eq:boch-codifferential ve $i_{e_j}(dx^i \wedge \alpha) + dx^i \wedge i_{e_j}\alpha = \delta_{ij} \alpha$ kuralı gereğince
$$ \Delta_H \Big( \sum_I f_I \, dx^I \Big) = -\sum_I (\Delta f_I) \, dx^I . $$ {#eq:boch-flat}
Dolayısıyla $\omega$, ancak ve ancak her $f_I$ sabitse harmoniktir. Demek ki $\dim \mathcal{H}^k(T) = \binom{n}{k}$'dir. Hodge teoremini iki durumda kontrol edebiliriz. $n = 2$ için bu sayı, @prop:drc-torus gereğince $b_k(T)$'dir. $k = 1$ için bu sayı $n$'dir ve @prop:coh-h1-hom ile @thm:drc-de-rham gereğince $b_1(T) = \dim \operatorname{Hom}(\mathbb{Z}^n, \mathbb{R}) = n$'dir.
:::

::: example ex:boch-spheres (Küreler)
$0 < k < n$ olsun. @thm:drc-spheres gereğince $S^n$ üzerindeki her kapalı $k$-form tamdır. Demek ki harmonik bir $k$-form $0$'ın sınıfındadır ve @prop:boch-shortest gereğince $0$'dır. Bu, $S^n$ üzerindeki her metrik için geçerlidir. $k = 0$ ve $k = n$ için harmonik formlar, sabitler ve onların hacim formuyla çarpımlarıdır.
:::

::: example ex:boch-groups (Kompakt gruplar)
$G$, [[bi-invariant-metric|iki yanlı değişmez metriği]] olan kompakt bir Lie grubu ve $\omega$ sol değişmez bir $1$-form olsun. Sol değişmez alanlar için $\nabla_X Y = \frac12 [X, Y]$'dir (@prop:lcc-biinvariant). Demek ki $(\nabla_X \omega)(Y) = -\frac12 \omega([X, Y])$'dir ve
$$ \delta\omega = \tfrac12 \sum_i \omega([e_i, e_i]) = 0 , \qquad d\omega(X, Y) = -\omega([X, Y]) . $$ {#eq:boch-left-invariant}
Dolayısıyla $\omega$, ancak ve ancak bütün parantezler üzerinde $0$ ise harmoniktir. $S^3 = SU(2)$ birim küresi üzerinde, $[e_1, e_2] = 2e_3$'ü ve bunun devirli değişimlerini sağlayan, sol değişmez bir ortonormal çatı alın. Her vektör bir parantezdir. Demek ki $S^3$ üzerinde $0$ dışında hiçbir sol değişmez $1$-form kapalı değildir. Örneğin $de^3 = -2 \, e^1 \wedge e^2$ ve $\delta(e^1 \wedge e^2) = -2 \, e^3$'tür, dolayısıyla $\Delta_H e^3 = 4 \, e^3$'tür. Bu formlar, özdeğeri $4$ olan özformlardır (@exr:boch-einstein-three).
:::

::: check chk:boch-harmonic
1. $a > 0$ ile $a(x)^2 dx^2$ metriği verilmiş $\mathbb{R}/\mathbb{Z}$ üzerinde, $dx$'in sınıfındaki harmonik $1$-formu bulun.
2. $\varphi$, kompakt ve bağlantılı bir $M$'nin bir izometrisi ve $\omega$ harmonik bir form olsun. $\varphi^*\omega$ harmonik midir? $\varphi$, izometrilerin pürüzsüz bir ailesiyle birim dönüşüme birleştirilebiliyorsa $\varphi^*\omega = \omega$ ne zaman geçerlidir?
3. @thm:boch-hodge ispatı biricikliği nerede kullanır?
:::
