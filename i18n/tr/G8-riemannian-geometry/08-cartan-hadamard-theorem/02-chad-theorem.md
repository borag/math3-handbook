---
title: "Teorem"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/02-chad-theorem.md
source_hash: "e580e1a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: theorem thm:chad-cartan-hadamard (Cartan ve Hadamard)
$M$, $K \le 0$ olan tam ve bağlantılı bir Riemann manifoldu ve $p \in M$ olsun.

1. $\exp_p \colon T_pM \to M$ üstel dönüşümü bir örtü dönüşümüdür.
2. $M$ ayrıca basit bağlantılıysa $\exp_p$ bir difeomorfizmadır. Herhangi iki $q, r \in M$ noktasını tam olarak bir $c \colon [0, 1] \to M$ jeodeziği birleştirir. Bu, parametresi farkıyla, $q$'dan $r$'ye en kısa eğridir.
:::

Bu, **Cartan-Hadamard teoremi**dir (Cartan-Hadamard theorem). *Plan:* metriği $T_pM$'ye geri çekin. O zaman $0$'dan geçen doğrular jeodeziktir, dolayısıyla yeni metrik tamdır. Tam bir manifolddan bir yerel izometri bir örtüdür.

::: proof
1 için, $M$ tam olduğundan $\exp_p$, $T_pM$ üzerinde tanımlıdır. @eq:chad-expand gereğince türevi her $v$'de birebirdir, dolayısıyla $\exp_p$ bir yerel difeomorfizmadır. Demek ki $\hat{g} = \exp_p^* g$, $T_pM$ üzerinde bir Riemann metriğidir ve $\exp_p \colon (T_pM, \hat{g}) \to (M, g)$ bir yerel izometridir. $t \mapsto tv$ eğrileri $M$'nin jeodeziklerine gider, dolayısıyla $\hat{g}$'nin jeodezikleridir. Bütün $t$'ler için tanımlıdırlar ve $\hat{g}$'nin $0$'da başlayan jeodeziklerinin hepsi bunlardır. @thm:hori-hopf-rinow, (a)'dan (d)'ye, gereğince $\hat{g}$ tamdır. @thm:hori-covering gereğince $\exp_p$ bir örtü dönüşümüdür.

2 için, basit bağlantılı bir uzayın bağlantılı bir uzayla örtüsü bir homeomorfizmadır (@cor:covr-simply-connected-lift). Birebir örten bir yerel difeomorfizma bir difeomorfizmadır. $p$ noktası keyfîydi, dolayısıyla $p = q$ alın. $q$'dan $r$'ye $c \colon [0, 1] \to M$ jeodezikleri, $\exp_q v = r$ ile $c(t) = \exp_q(tv)$ eğrileridir ve böyle tam olarak bir $v$ vardır. @thm:hori-hopf-rinow gereğince $q$'dan $r$'ye bir en kısa eğri vardır ve bu bir jeodeziktir. Demek ki $c$'dir.
:::

İki varsayım da gereklidir. Bir noktası çıkarılmış düzlem için $K = 0$'dır, ama $\exp_p$, $T_pM$'nin tamamı üzerinde tanımlı değildir. Bir küre tamdır, ama orada $\exp_p$, $|v| = \pi$ küresinin tamamını tek bir noktaya götürür.

## Hangi manifoldların böyle bir metriği vardır?

::: corollary cor:chad-group (Topoloji)
$M$, boyutu $n \ge 1$ olan, $K \le 0$ olan tam ve bağlantılı bir manifold olsun. Evrensel örtüsü $\mathbb{R}^n$'ye difeomorftur. $M$ kompakt ise $\pi_1(M)$ sonsuzdur.
:::

::: proof
Metrik $\tilde{M}$ evrensel örtüsüne yükselir ve yükseltme, $K \le 0$ ile, tamdır (@cor:hori-covering-complete). Demek ki $\tilde{M}$, $\mathbb{R}^n$'ye difeomorftur. $\pi_1(M)$ sonluysa $\tilde{M} \to M$ örtüsünün sonlu sayıda yaprağı vardır. O zaman kompakt $M$ için $\tilde{M}$ uzayı kompakt olurdu, ama $\mathbb{R}^n$ kompakt değildir.
:::

::: example ex:chad-no-metric (Böyle bir metriği olmayan manifoldlar)
Kompakt bir manifold üzerindeki bir metrik tamdır. Demek ki bu manifoldların $K \le 0$ olan hiçbir metriği yoktur.

$n \ge 2$ için $S^n$ (@prop:fgrp-sphere) ve $n \ge 1$ için $\mathbb{C}P^n$ (@ex:cw-presentations) basit bağlantılı ve kompakttır. $\mathbb{R}P^n$'nin, $n \ge 2$, grubu iki elemanlıdır.

$S^1 \times S^2$'nin grubu sonsuz $\mathbb{Z}$ grubudur, ama evrensel örtüsü $\mathbb{R} \times S^2$'dir. Bu uzayın homotopi tipi $S^2$'ninkidir, dolayısıyla $H_2(\mathbb{R} \times S^2) \cong \mathbb{Z}$'dir (@thm:exc-spheres). Ama $H_2(\mathbb{R}^3) = 0$'dır, dolayısıyla örtü $\mathbb{R}^3$'e homeomorf değildir.
:::

::: example ex:chad-flat-manifolds (Böyle bir metriği olan manifoldlar)
$\mathbb{R}^n/\mathbb{Z}^n$ düz simidi için $K = 0$'dır ve $\exp_0$, $\mathbb{R}^n \to \mathbb{R}^n/\mathbb{Z}^n$ izdüşümüdür. $\mathbb{R}^2$'nin $\alpha(x, y) = (x + \frac{1}{2}, -y)$ ve $\beta(x, y) = (x, y + 1)$ dönüşümleri, has süreksiz ve sabit noktasız olarak etki eden bir izometri grubu üretir ve bölüm uzayı, düz bir metriği olan bir Klein şişesidir. Cinsi $g \ge 2$ olan her kapalı yönlendirilmiş yüzeyin $K = -1$ olan bir metriği vardır; Bölüm 10 onu çokgenlerden kurar. @fig:chad-cover, $g = 2$ için örtüyü gösterir.
:::

::: figure fig:chad-cover {fig=g8-chad-cover width=1.0}
(a) Disk modelinde, açıları $\frac{\pi}{4}$ olan sekizgenlere kesilmiş $\mathbb{H}^2$. (b) Karşılıklı kenarları yapıştırılmış tek bir sekizgen, cinsi $2$ olan bir yüzeydir. (b)'deki $a$ ve $b$ ilmekleri, $p$'den geçen, uzunluğu $3.057$ olan kapalı jeodeziklerdir. (a)'da $p$'den çıkan yükseltmeleri farklı $ap$ ve $bp$ noktalarında biter ve iki kez dolaşılan $a$ ilmeği $a^2p$'de biter.
:::

Teorem, grubun $M$'yi belirlediğini söylemez. Topolojiden geriye başka hiçbir şey kalmadığını söyler: $M$, $\mathbb{R}^n$'nin serbest olarak etki eden bir gruba göre bölüm uzayıdır. G10 yüksek homotopi gruplarını tanımlar. Bir örtü onları değiştirmez, dolayısıyla $K \le 0$ olan $M$ için hepsi aşikârdır.

::: check chk:chad-theorem
1. İspat, $M$'nin tam olduğunu nerede, $K \le 0$ olduğunu nerede kullanır?
2. $S^2 \times \mathbb{R}$'nin $K \le 0$ olan tam bir metriği var mıdır?
3. Teorem, $1$ boyutlu bağlantılı bir manifold için ne söyler?
:::
