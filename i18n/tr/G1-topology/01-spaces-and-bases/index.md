---
title: Topolojik uzaylar ve tabanlar
source: content/G1-topology/01-spaces-and-bases/index.md
source_hash: "72ab5d79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3'te bir metrik uzayın bir kümesi, her noktası kümenin içinde kalan bir yuvarın merkezi olduğunda açıktır. Bu açık kümeler üç kurala uyar: boş küme ve bütün uzay açıktır, açık kümelerin her birleşimi açıktır ve açık kümelerin her sonlu kesişimi açıktır (@thm:mtop-open-set-algebra). N3, Bölüm 2'nin birçok sonucu bu kuralları kullanır ve uzaklığı hiç kullanmaz.

::: figure fig:tsp-opening {fig=g1-tsp-opening width=0.8}
Üç nokta üzerindeki topolojiler; noktaların yeniden adlandırılmasıyla birbirine dönüşenler bir sayılmıştır. Gri şekil bütün uzaydır ve renkli her çevre çizgisi, boş küme ve bütün uzay dışındaki bir açık kümedir. Her çizimin altında o biçimdeki topolojilerin sayısı yazılıdır. Dokuz sayının toplamı 29'dur.
:::

Bu bölüm üç kuralı aksiyom olarak alır. Bir küme üzerindeki bir topoloji, bu kurallara uyan bir alt kümeler ailesidir ve üyeleri açık kümelerdir. Bazı topolojiler hiçbir metrikten gelmez. Sonlu bir küme üzerindeki topolojiler, @fig:tsp-opening içindeki gibi listelenip sayılabilir. Bölüm bu çerçevede kapalı kümeleri, kapanışları, komşulukları ve dizilerin limitlerini tanımlar. Ayrıca küçük bir küme ailesinin, bir tabanın ya da bir alt tabanın, bir topolojiyi nasıl belirlediğini gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir topolojinin aksiyomlarını kontrol etmek ve ayrık, aşikâr, sonlu tümleyenler, sayılabilir tümleyenler ve sıralama topolojileriyle çalışmak;
- bir kümenin kapanışını, içini, sınırını ve yığılma noktalarını bulmak;
- bir topolojiyi kapalı kümeleriyle, kapanış operatörüyle, komşuluklarıyla ya da bir tabanla betimlemek;
- iki topolojiyi tabanlarına bakarak karşılaştırmak;
- dizilerin bir kümenin kapanışını bulamadığı bir uzay vermek;
- küçük bir sonlu küme üzerindeki topolojileri bilgisayarla saymak.

## Ön koşullar

N3, Bölüm 2'den bir metrik uzayın açık ve kapalı kümelerini, yığılma noktalarını, içi, kapanışı ve sınırı ile dizilerin limitlerini bilmeniz gerekir (@def:mtop-open-set, @thm:mtop-open-set-algebra, @def:mtop-closed-set, @def:mtop-limit-point, @def:mtop-closure, @thm:mtop-closure-limits, @def:mtop-limit, @thm:mtop-closed-sequential). F1'den tümleyenleri ve De Morgan yasalarını, sayılabilir kümeleri ve tam sıralamaları bilmeniz gerekir (@def:complement, @prop:sets-de-morgan-families, @def:countable, @def:total-order). @sec:tsp-subbases kısmı, F3, Bölüm 3'teki ordinalleri kullanır (@def:wo-ordinal, @def:wo-successor, @def:wo-limit).
