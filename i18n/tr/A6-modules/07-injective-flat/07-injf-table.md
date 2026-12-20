---
title: Değişmeli grupların bir tablosu
source: content/A6-modules/07-injective-flat/07-injf-table.md
source_hash: "2c7cf4e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Üç tür modül

@fig:injf-dual-triangles, bu bölümün ve Bölüm 3'ün üç özelliğini yan yana koyuyor. Bir projektif modül, dönüşümleri örten dönüşümler boyunca kaldırır. Bir injektif modül, dönüşümleri bire bir dönüşümler boyunca genişletir. Bir düz modül ise tensörlemeden sonra bire bir dönüşümleri bire bir tutar. Her tür için $\operatorname{Hom}_R(P, -)$, $\operatorname{Hom}_R(-, E)$ ve $- \otimes_R N$ funktörlerinden biri tam olur.

::: figure fig:injf-dual-triangles {fig=a6-injf-dual-triangles width=0.95}
Bir modülün üç özelliği. (a) $P$ projektiftir: her $P \to C$ dönüşümü, her örten $B \to C$ dönüşümü boyunca kaldırılır. (b) $E$ injektiftir: her $A \to E$ dönüşümü, her bire bir $A \to B$ dönüşümü boyunca genişler. (c) $N$ düzdür: her bire bir $A \to B$ dönüşümü, $- \otimes N$ işleminden sonra da bire bir kalır.
:::

Her projektif modül düzdür (@prop:injf-projective-flat). Değişmeli bir halka üzerinde $N$, ancak ve ancak $N^+$ injektif ise düzdür (@prop:injf-lambek). Bir esas ideal bölgesi üzerinde bu üç özelliği test etmek kolaydır. Sonlu üreteçli bir modül, ancak ve ancak serbest ise projektiftir (@thm:proj-pid-free). Bir modül, ancak ve ancak burulması yoksa düzdür (@thm:injf-flat-torsion-free), ancak ve ancak bölünebilir ise injektiftir (@thm:injf-pid-divisible). $\mathbb{Z}$ üzerinde her projektif modül serbesttir, çünkü serbest bir grubun alt grubudur ve serbest bir Abel grubunun alt grubu serbesttir [@rotman1995, Bölüm 10].

## Tablo

@fig:injf-table sekiz $\mathbb{Z}$-modülünü işaretliyor. Burada $\mathbb{Z}^{(\mathbb{N})}$, sayılabilir sonsuzlukta $\mathbb{Z}$ kopyasının direkt toplamıdır, $\mathbb{Z}^{\mathbb{N}}$ ise onların çarpımıdır.

::: figure fig:injf-table {fig=a6-injf-table width=0.9}
Sekiz $\mathbb{Z}$-modülü ve beş özellik: sonlu üreteçli, serbest, projektif, düz ve injektif. Dolu nokta modülün sahip olduğu bir özelliği, boş daire sahip olmadığı bir özelliği gösterir. $\mathbb{Z}$ üzerinde düz, burulmasız demektir. İnjektif ise bölünebilir demektir.
:::

İşaretlerin nedenleri şunlardır.

- $\mathbb{Z}$ ve $\mathbb{Z}^{(\mathbb{N})}$ serbesttir, dolayısıyla projektif ve düzdür. Bölünebilir değildirler.
- $n \geq 2$ olmak üzere $\mathbb{Z}/n$ burulmaya sahiptir, bu yüzden düz değildir. Sonlu olduğu için de bölünebilir değildir.
- $\mathbb{Z}^{\mathbb{N}}$ burulmasızdır, bu yüzden düzdür. Serbest değildir (@thm:pidm-baer-specker), bu yüzden projektif değildir. Bölünebilir de değildir.
- $\mathbb{Z}_{(p)}$ ve $\mathbb{Q}$, @prop:injf-localization-exact gereğince düzdür. Sonlu üreteçli değildirler, çünkü $\mathbb{Q}$'nün sonlu üreteçli bir alt grubunun bir ortak paydası vardır. Sıfırdan farklı bir projektif grubun $\mathbb{Z}$'ye giden sıfırdan farklı bir dönüşümü vardır (@prop:injf-q-not-projective ispatına bakın). Bu iki grubun böyle bir dönüşümü yoktur (@exr:injf-zp-not-projective). $\mathbb{Q}$ bölünebilirdir. $\mathbb{Z}_{(p)}$ ise değildir, çünkü $1 \notin p\mathbb{Z}_{(p)}$.
- $\mathbb{Q}/\mathbb{Z}$ ve $\mathbb{Z}(p^\infty)$ bölünebilirdir, dolayısıyla injektiftir. Burulma gruplarıdır, bu yüzden düz değildirler. Sonlu üreteçli de değildirler.

Sıfırdan farklı sonlu üreteçli bir $A$ grubu hiçbir zaman bölünebilir değildir. @cor:snf-abelian-groups gereğince $T$ sonlu olmak üzere $A \cong \mathbb{Z}^r \oplus T$ olur. $r > 0$ ise $A$'dan $\mathbb{Z}$'ye örten bir dönüşüm vardır ve bölünebilir bir grubun bölümü bölünebilirdir (@exr:injf-quotient-divisible). $r = 0$ ise $A$ sonludur. Bu yüzden sıfırdan farklı hiçbir sonlu üreteçli değişmeli grup injektif değildir.
