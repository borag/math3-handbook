---
title: "Fitting alt grubu ve genelleştirilmiş Fitting alt grubu"
source: content/A15-finite-group-theory/07-fitting-subgroups/index.md
source_hash: "a263732a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_4$'ün, $V_4$'ün her yan kümesinden birer tane alınan altı elemanı, $V_4$ üzerinde eşlemeyle altı farklı biçimde etki eder. Bunun nedeni, $V_4$'ün bütün elemanlarıyla yalnızca $V_4$'ün elemanlarının değişmeli olmasıdır. $S_5$'te hiçbir nilpotent normal alt grup aynısını yapamaz, çünkü böyle tek alt grup $1$'dir. Orada onun yerini $A_5$ basit grubu alır: $A_5$'in bütün elemanlarıyla yalnızca $1$ değişmelidir. @fig:gfit-opening iki grubu karşılaştırır. Her sonlu grupta böyle bir normal alt grup var mıdır ve bu alt grup neye benzer?

::: figure fig:gfit-opening {fig=a15-gfit-opening width=0.9}
Noktalar solda $S_4$'ün, sağda $S_5$'in elemanlarıdır. Her blok $V_4$'ün ya da $A_5$'in bir yan kümesidir ve boyalı blok bu normal alt grubun kendisidir. Büyük noktalar, onun bütün elemanlarıyla değişmeli olan elemanlardır.
:::

Bölümün cevabı evettir. Çözülebilir bir grupta en büyük nilpotent normal alt grup $F(G)$, kendi merkezleyenini içerir. Genel durumda $G$'nin bileşenlerini de eklemeliyiz; bunlar basit gruplar ya da basit grupların mükemmel merkezî genişlemeleridir. Çarpım, genelleştirilmiş Fitting alt grubu $F^*(G)$'dir. Bu grup bir nilpotent gruba ya da basit grupların bir çarpımına yakındır ve yine de verilen bir $F^*(G)$ için yalnızca sonlu sayıda $G$ grubu vardır. Bu, sonlu basit grupların ve otomorfizmalarının bütün sonlu gruplar için neden bu kadar önemli olduğunu açıklar.

Kısım 7.1, nilpotent bir alt grubun yetmediği iki gruba bakar. Kısım 7.2, $F(G)$'yi tanımlar ve çözülebilir grupları ele alır. Kısım 7.3 altnormal alt gruplar üzerinedir ve Baer teoremini içerir. Bileşenler Kısım 7.4'te gelir ve Kısım 7.5, $F^*(G)$ üzerine ana teoremi ispatlar. Kısım 7.6 bir $p$ asalını sabitler ve Hall ile Higman'ın lemmasını ispatlar. Kısım 7.7'de, ana örnek $S_6$ olmak üzere, bir basit grup ile onun otomorfizma grubu arasındaki grupları inceliyoruz. Kısım 7.8 sonlu bir grubu dört katmana ayırır ve programlar Kısım 7.9'dadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $F(G)$'yi $G$'nin $p$-özlerinden hesaplamak ve çözülebilir bir grubun Fitting serisini bulmak;
- bir elemanın $F(G)$'de olup olmadığına her seferinde iki üreteçle karar vermek;
- bir grubun bileşenlerini ve $E(G)$ ile $F^*(G)$ gruplarını bulmak;
- $p$-çözülebilir bir grupta Hall ile Higman'ın lemmasını kullanmak;
- $S_6$'nın iç olmayan bir otomorfizması olduğunu göstermek ve başka hiçbir $S_n$'nin neden böyle bir otomorfizması olmadığını açıklamak;
- sonlu bir grubu radikaliyle, onun üzerindeki basit gruplarla ve bunların permütasyonlarıyla betimlemek.

## Ön koşullar

A3'ten Sylow teoremleri (@thm:syl-second), Frattini argümanı (@prop:syl-frattini), nilpotent ve çözülebilir gruplar (@thm:solv-finite-nilpotent, @prop:solv-normalizers-grow, @thm:solv-closure) ve bir grubun içindeki direkt çarpımlar (@lem:sdp-commute, @thm:sdp-internal-direct) gerekir. Simetrik gruplar için normal alt gruplar (@cor:alt-normal-sn), sınıfların büyüklükleri (@prop:alt-class-size, @prop:alt-class-split) ve transpozisyonların $S_n$'yi ürettiği olgusu (@prop:alt-transpositions-generate) gerekir. Kısım 7.7 çelenk çarpımları (@def:sdp-wreath, @eq:sdp-shuffle) kullanır. Çözümlerden biri devirli bir grubun otomorfizmalarını (@prop:hom-aut-cyclic) kullanır. Kısım 7.8, mertebesi 60'tan küçük bir bileşik sayı olan hiçbir grubun basit olmadığını (@prop:syl-not-simple) kullanır.

Bölüm 1'den karakteristik alt gruplar (@lem:prim-characteristic), minimal normal alt gruplar ve kaide (@thm:prim-minimal-normal, @def:prim-socle) gerekir. Bölüm 2'den üç alt grup lemması (@lem:pgrp-three-subgroups) ve Frattini alt grubu (@thm:pgrp-frattini-nilpotent) gelir. Kısım 7.2 baş serileri (@def:schz-chief) kullanır. Kısım 7.6, Schur-Zassenhaus teoremini değişmeli bir normal alt grup için (@thm:schz-abelian) ve aralarında asal etkiyi (@thm:schz-coprime-action, @cor:schz-trivial-series) kullanır. Mükemmel gruplar ve $\mathrm{SL}_2(5)$ grubu Kısım 4.8'den gelir (@def:tnsf-perfect, @prop:tnsf-a5-cover).
