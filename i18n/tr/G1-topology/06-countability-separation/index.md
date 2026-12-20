---
title: Sayılabilirlik ve ayırma aksiyomları
source: content/G1-topology/06-countability-separation/index.md
source_hash: "d354ba50"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayın, topolojik bir uzayın kaybedebileceği iki tür iyi davranışı vardır. Her noktanın çevresinde $1/n$ yarıçaplı sayılabilir çoklukta yuvar vardır ve ayrık iki kapalı küme ayrık açık kümelerin içinde yer alır. @fig:sax-opening ikinci türün üç adımını gösteriyor: iki nokta, bir nokta ile bir kapalı küme ve iki kapalı küme; her ikili, ayrık açık kümelerin içindedir.

::: figure fig:sax-opening {fig=g1-sax-opening width=0.95}
Üç ayırma özelliği. Solda: $x$ ve $y$ noktaları, Hausdorff uzayında olduğu gibi ayrık açık kümelerin içindedir. Ortada: $x$ noktası ve $F$ kapalı kümesi, regüler uzayda olduğu gibi ayrık açık kümelerin içindedir. Sağda: ayrık $F$ ve $G$ kapalı kümeleri, normal uzayda olduğu gibi ayrık açık kümelerin içindedir.
:::

Bu bölüm bu özellikleri adlandırır ve karşılaştırır. Sayılabilirlik aksiyomları, açık kümelerin sayılabilir ailelerini ister: her noktanın çevresinde, bütün topoloji için ya da her açık örtünün içinde. Ayırma aksiyomları, noktaları ve kapalı kümeleri birbirinden uzak tutan açık kümeler ister. Metrik uzayların ayırma aksiyomlarının hepsi vardır ve onlar için sayılabilirlik aksiyomları neredeyse aynıdır. Genel durumda bunlar birbirinden ayrılır. Sorgenfrey doğrusu, Sorgenfrey düzlemi ve Moore düzlemi bunun nasıl olduğunu gösterir. Bölüm, on beş uzayı on özelliğe karşı gösteren bir tabloyla biter. Bu tabloyu cildin örneklerinin haritası olarak kullanabilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir uzayı birinci ve ikinci sayılabilirlik aksiyomları, ayrılabilirlik ve Lindelöf özelliği için test etmek ve birinci sayılabilir bir uzayda dizileri kullanmak;
- $T_0$, $T_1$, Hausdorff, regüler ve normal aksiyomlarını ifade etmek ve onları güçlerine göre sıralamak;
- kompakt Hausdorff uzaylarının, regüler Lindelöf uzaylarının, metrik uzayların ve iyi sıralı kümelerin normal olduğunu ispatlamak;
- hangi aksiyomların alt uzaylara ve çarpımlara geçtiğini söylemek;
- Sorgenfrey düzleminin ve Moore düzleminin normal olmadığını ispatlamak için Jones lemmasını kullanmak;
- @sec:sax-table tablosunda, özellikleri verilen bir listeye uyan bir uzay bulmak.

## Ön koşullar

N3'ten ayrılabilir metrik uzaylara ve bir metrik uzayda kapalı kümelerin ayrılmasına ihtiyacınız var (@def:mtop-separable, @exr:mtop-countable-base, @cor:mcont-closed-sets). F1 ve F3'ten Cantor teoremine ve $\mathfrak{c} = 2^{\aleph_0}$ kardinaline (@thm:cantor-power-set, @prop:crd-continuum) ve ilk sayılamaz ordinale (@sec:wo-countable) ihtiyacınız var. Bölüm 1 ile 5 arasından tabanlara, kapanışlara, yakınsamaya, sıralama topolojisine, alt uzaylara, çarpımlara, kompakt uzaylara ve Hausdorff uzaylarına ihtiyacınız var (@def:tsp-basis, @def:tsp-closure, @def:tsp-convergence, @def:tsp-order-topology, @def:spq-subspace, @def:spq-product, @def:tcpt-compact, @def:tcpt-hausdorff).
