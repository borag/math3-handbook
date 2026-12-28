---
title: "Ortak seviye kümeleri"
source: content/C8-classical-mechanics/10-liouville-arnold/02-larn-level-sets.md
source_hash: "2f76d98e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F = (F_1, \dots, F_n) \colon N \to \mathbb{R}^n$, $H$'nin involüsyondaki integralleri olsun. $f \in \mathbb{R}^n$ için
$$ M_f = F^{-1}(f) = \{x \in N \mid F_1(x) = f_1, \dots, F_n(x) = f_n\} . $$ {#eq:larn-level-set}
$M_f$'de başlayan her hareket $M_f$'de kalır.

## Regüler bileşenler

Bir seviye kümesinin birkaç bağlantılı bileşeni olabilir ve bunların bazıları regüler olmayan noktalar içerebilir. Her seferinde bir bileşenle çalışırız.

::: definition def:larn-regular-component (Regüler bileşen) {lean="none: math3-lean has this definition for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$M_f$'nin bir regüler bileşeni, $\mathcal{T}$'nin her noktasında $dF_1, \dots, dF_n$ bağımsız olacak biçimde, $M_f$'nin bir $\mathcal{T}$ bağlantılı bileşenidir.
:::

::: lemma lem:larn-regular-component (Regüler bileşenler manifolddur) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$M_f$'nin bir $\mathcal{T}$ regüler bileşeni, $N$'nin $n$ boyutlu, bağlantılı, gömülü bir altmanifoldudur. $M_f$'de hem açık hem kapalıdır ve $T_x\mathcal{T} = \ker dF_x$'tir.
:::

::: proof
$V \subseteq N$ regüler noktaların açık kümesi olsun. O zaman $f$, $F|_V$'nin bir regüler değeridir. @thm:sie-regular-level-set gereğince $M_f \cap V$ kümesi, teğet uzayları $\ker dF_x$ olan, $n$ boyutlu gömülü bir altmanifolddur. Bir manifold yerel bağlantılıdır. Demek ki her $x \in \mathcal{T}$'nin $M_f \cap V$'de bağlantılı bir komşuluğu vardır ve bu komşuluk $\mathcal{T}$ bileşenindedir. Demek ki $\mathcal{T}$, $M_f$'de açıktır ve gömülüdür. Bileşenler her zaman kapalıdır.
:::

::: example ex:larn-pendulum-levels (Sarkacın düzeyleri)
$T^*S^1$ silindiri üzerinde $H = \frac12p^2 - \cos q$ olsun. $-1 < E < 1$ için seviye kümesi bir kapalı eğridir; bu bir salınımdır. $E > 1$ için iki bileşeni vardır: $p > 0$ ve $p < 0$ olan dönmeler. $E = 1$ için bağlantılıdır ve $(\pi, 0)$ kritik noktasını içerir. Demek ki bir regüler bileşen değildir.
:::

$\nu_1 = \nu_2 = 1$ olan iki osilatör için $M_f$ kümesi, $p_i^2 + (q^i)^2 = 2f_i$ iki çemberinin çarpımıdır. Bu, $\mathbb{R}^4$'te bir kürenin içinde bir tordur. @fig:larn-level-set onu $\mathbb{R}^3$'e bir izdüşümden sonra gösteriyor.

::: figure fig:larn-level-set {fig=c8-larn-level-set width=0.95}
İki osilatörün $F_1 = \frac14$, $F_2 = \frac14$ seviye kümesi, $\mathbb{R}^4$'ün birim küresinin stereografik izdüşümüyle $\mathbb{R}^3$'te görüldüğü gibi. (a) Tor ile bir noktadan geçen, $F_1$ ve $F_2$'nin iki kapalı yörüngesi. (b) $H = F_1 + 2F_2$'nin, frekansları $1$ ve $2$ olan bir hareketi. Tor üzerinde kapanır.
:::

## Değişmeli alanlar

::: proposition prop:larn-commuting (İntegrallerin alanları) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$\mathcal{T}$, $M_f$'nin bir regüler bileşeni olsun.

1. $X_{F_1}, \dots, X_{F_n}$ alanları $\mathcal{T}$'ye teğettir ve her noktada onun teğet uzayının bir tabanını oluşturur.
2. $N$ üzerinde bütün $i, j$'ler için $[X_{F_i}, X_{F_j}] = 0$'dır.
3. $\mathcal{T}$ kompaktsa alanların $\mathcal{T}$'ye kısıtlamaları tamdır ve akışları değişmelidir.
4. $\mathcal{T}$ üzerinde $a_1, \dots, a_n$ sabitleriyle $X_H = \sum_ia_iX_{F_i}$'dir.
:::

Bunu @exr:larn-commuting alıştırmasında ispatlarsınız. Üçüncü iddia, @thm:vff-commuting-flows teoreminden önce @thm:vff-compact-complete teoremini gerektirir, çünkü ikinci teorem tam alanlar hakkında bir ifadedir. $N$'nin tamamı üzerinde akışlar tam olmayabilir. $F_1 = H$ için 4. iddiadaki sabitler $1, 0, \dots, 0$'dır. $H = \sum F_i$ olan osilatörler için $1, \dots, 1$'dir.

::: pitfall pit:larn-constant-bracket (Sabit bir parantez yetmez)
$\{F_i, F_j\}$ bir $c \ne 0$ sabitiyse yine $[X_{F_i}, X_{F_j}] = -X_c = 0$'dır ve akışlar değişmelidir. Ama $F_i$, $F_j$'nin akışı boyunca sabit değildir, dolayısıyla $X_{F_j}$ seviye kümelerine teğet değildir. $\mathbb{R}^2$ üzerindeki $q$ ve $p$ fonksiyonları bir örnektir: akışları ötelemelerdir ve seviye kümeleri noktalardır.
:::

::: check chk:larn-level-sets
1. $T^*\mathbb{R}^2$ üzerinde $F_1 = p_1$, $F_2 = p_2^2$'nin seviye kümelerinin bileşenlerini betimleyin. Hangileri regülerdir?
2. $H = \frac12p^2 + \frac14(q^2 - 1)^2$ olsun. $H = E$ düzeyinin kaç bileşeni vardır? Bunlar hangi $E$'ler için regülerdir?
3. $F_1 = H$ ise kompakt olan bir regüler bileşen neden $H$'nin bir denge noktasını içeremez?
:::
