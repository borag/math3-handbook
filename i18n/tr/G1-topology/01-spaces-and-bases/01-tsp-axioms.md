---
title: Aksiyom olarak açık kümeler
source: content/G1-topology/01-spaces-and-bases/01-tsp-axioms.md
source_hash: "39aa6452"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: definition def:tsp-topology (Topoloji)
$X$ bir küme olsun. $X$ üzerinde bir **topoloji** (topology), $X$'in alt kümelerinden oluşan ve üç özelliği sağlayan bir $\mathcal{T}$ ailesidir.

1. $\varnothing \in \mathcal{T}$ ve $X \in \mathcal{T}$.
2. $\mathcal{T}$'nin üyelerinden oluşan herhangi bir ailenin birleşimi $\mathcal{T}$ içindedir.
3. $\mathcal{T}$'nin iki üyesinin kesişimi $\mathcal{T}$ içindedir.

Bir $(X, \mathcal{T})$ ikilisine **topolojik uzay** (topological space), $\mathcal{T}$'nin üyelerine de uzayın **açık küme**leri (open sets) denir.
:::

::: lean def:tsp-topology
:::

Tümevarımla, madde 3 sonlu sayıda açık kümenin kesişimini de verir. Topoloji belli olduğunda uzay için $X$ yazarız. @thm:mtop-open-set-algebra gereğince bir metrik uzayın açık kümeleri bir topoloji oluşturur: metriğin topolojisi. $\mathbb{R}$ üzerinde bu, standart topolojidir. Madde 3 sonsuz ailelere genişlemez: $\mathbb{R}$'de $(-1/n, 1/n)$ açık aralıklarının kesişimi $\{0\}$'dır ve bu küme açık değildir.

::: example ex:tsp-five (Beş topoloji)
$X$ bir küme olsun.

1. $X$'in kuvvet kümesi bir topolojidir, buna **ayrık topoloji** (discrete topology) denir. Her küme açıktır.
2. $\{\varnothing, X\}$ ailesi bir topolojidir, buna **aşikâr topoloji** (indiscrete topology) denir.
3. **Sonlu tümleyenler topolojisi**nin (cofinite topology) açık kümeleri $\varnothing$ ve $X \setminus U$ sonlu olan $U$ kümeleridir.
4. **Sayılabilir tümleyenler topolojisi**nin (cocountable topology) açık kümeleri $\varnothing$ ve $X \setminus U$ sayılabilir olan $U$ kümeleridir.
5. $X = \{0, 1\}$ üzerinde $\{\varnothing, \{1\}, X\}$ ailesi bir topolojidir. Bu uzay **Sierpiński uzayı**dır (Sierpiński space).
:::

Madde 1, 2 ve 5 doğrudan kontrol edilir. Madde 3 için $U_i$ kümeleri açık, tümleyenleri de $F_i$ olsun. De Morgan ile (@prop:sets-de-morgan-families), $U_i$'lerin birleşiminin tümleyeni $F_i$'lerin kesişimidir. $U_i$ kümelerinden en az biri boş değilse bu kesişim sonlu $F_i$ kümesinin içinde kalır. $U_1 \cap U_2$'nin tümleyeni $F_1 \cup F_2$'dir ve bu küme sonludur. Madde 4'ün ispatı aynıdır, çünkü iki sayılabilir kümenin birleşimi sayılabilirdir.

Sonlu bir küme üzerinde sonlu tümleyenler topolojisi ayrıktır. Sonsuz bir küme üzerinde, sonlu tümleyenler topolojisinin boş olmayan iki açık kümesi $U$ ve $V$ her zaman kesişir: $U \cap V$'nin tümleyeni sonludur, bu yüzden kesişim sonsuzdur.

$\{a, b, c\}$ kümesi üzerinde alt kümelerden oluşan $2^8 = 256$ aile vardır ve bunların 29'u topolojidir. @fig:tsp-opening içindeki resim bunları, adların değiştirilmesiyle birbirine dönüşenleri bir sayarak gösterir. @sec:tsp-bases kısmı daha büyük sonlu kümeler üzerindeki topolojileri bir programla sayar.

## Metriklenebilir uzaylar

Bir $(X, \mathcal{T})$ topolojik uzayı, $X$ üzerinde açık kümeler ailesi $\mathcal{T}$ olan bir metrik varsa metriklenebilirdir. Ayrık topoloji metriklenebilirdir: ayrık metrikte her $B(x, 1)$ yuvarı $\{x\}$'tir, bu yüzden her küme yuvarların birleşimidir. Pek çok topoloji metriklenebilir değildir.

::: example ex:tsp-not-metrizable (Hiçbir metrikten gelmeyen bir topoloji)
$X = \{a, b\}$ aşikâr topolojiyle verilsin. $d$, $X$ üzerinde bir metrik ve $r = d(a, b) > 0$ olsun. O zaman $B(a, r) = \{a\}$ kümesi $d$ için açıktır, ama $\{a\}$ aşikâr topolojide açık değildir. Bu yüzden hiçbir metrik bu topolojiyi vermez.
:::

Aynı fikir, iki nokta ayrık açık kümelere konamadığında her zaman işe yarar. Bir metrik uzayda $r = d(x, y)$ olmak üzere $B(x, r/2)$ ve $B(y, r/2)$ yuvarları ayrıktır. Bu yüzden Sierpiński uzayı ve sonsuz bir küme üzerindeki sonlu tümleyenler topolojisi metriklenebilir değildir. Bölüm 6 bu ayırma özelliğini inceler.

::: check chk:tsp-axioms
1. $\{\varnothing, \{a\}, \{b\}, \{a, b, c\}\}$ ailesi $\{a, b, c\}$ üzerinde bir topoloji midir?
2. $\mathbb{N}$ üzerindeki sonlu tümleyenler topolojisinde çift sayılar kümesi açık mıdır?
3. Sierpiński uzayının metriklenebilir olmadığını gösterin.
:::
