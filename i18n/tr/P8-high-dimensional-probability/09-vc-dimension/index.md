---
title: VC boyutu ve düzgün yasalar
source: content/P8-high-dimensional-probability/09-vc-dimension/index.md
source_hash: "ac16d63a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir örneklemin sabit bir kümedeki payı, kümenin olasılığına yakındır. Veriden öğrenen bir program buna bir sınıfın bütün kümeleri için aynı anda ihtiyaç duyar, çünkü kümeyi örneklemi gördükten sonra seçer. Bazı sınıflar için en büyük hata, bütün dağılımlar için aynı olan bir hızla $0$'a yakınsar. Başka sınıflar için böyle bir hız yoktur ve hata $1$'de kalabilir. @fig:vcu-opening her türden bir sınıf gösteriyor.

::: figure fig:vcu-opening {fig=p8-vcu-opening width=1.0 panels=2}
$[0, 1]$ üzerinde düzgün dağılımlı noktalar. (a) $N = 20$ noktanın (eksen üzerindeki işaretler) $(-\infty, t]$ yarı doğrusundaki payı $F_N(t)$ ve bu yarı doğrunun olasılığı $t$ (ince çizgi). Hata, kalın düşey çizgide en büyüktür. (b) Uzun bir örneklemin ilk $N$ noktası için bütün yarı doğrular üzerinden en büyük hata (noktalar), $1/\sqrt N$ doğrusu (kesikli) ve bütün sonlu kümeler üzerinden en büyük hata ($1$'deki düz çizgi). Her iki eksen de logaritmiktir.
:::

Bu iki durumu bir doğal sayı ayırır. Bir sınıfın VC boyutu, içinden her alt kümeyi sınıfın kesip çıkarabildiği en büyük sonlu kümenin eleman sayısıdır. Yarı düzlemler için $3$'tür, bütün çokgenler için sonsuzdur. İspatın iki adımı vardır: rastgele işaretler bilinmeyen dağılımı ortadan kaldırır, sonra yalnızca örneklem üzerindeki farklı örüntülerin sayısı önem taşır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir örneklemin hatasının yerine rastgele işaretli bir toplam koymak;
- bir küme sınıfının VC boyutunu ispatıyla birlikte bulmak;
- bir sınıfın $N$ noktadan kesip çıkardığı alt kümelerin sayısını sınırlamak;
- bir küme sınıfının düzgün büyük sayılar yasasına sahip olup olmadığına karar vermek ve hatayı sınırlamak;
- sonlu boyutlu bir sınıfı az sayıda kümeyle örtmek;
- örneklemden büyük olabilen bir boyutta doğrusal fonksiyonlar için hatayı sınırlamak;
- bir örneklem üzerinde en iyisi olarak seçilmiş bir kuralı değerlendirmek;
- sonlu bir sınıfın büyüme fonksiyonunu ve bir Rademacher ortalamasını hesaplamak.

## Ön koşullar

Bölüm 1: @prop:sgv-maximum. Bölüm 6: @def:rmn-covering, @prop:rmn-packing. P1: @thm:hoeffding, @thm:union-bound, @thm:chebyshev-inequality, @thm:borel-cantelli-first. P3: @prop:slaw-glivenko-cantelli, @prop:mart-azuma, @thm:mart-doob-lp. N6: @thm:lsp-holder. D1: @thm:choose-counts-subsets. Kısım 5.6 yalnızca sabitlerin bir karşılaştırması için kullanılır.

Bu bölümde $N$ bir örneklemin büyüklüğüdür ve üç girdili $N(T, d, \varepsilon)$ bir örtme sayısıdır. $A$'nın göstergesi $\mathbf{1}_A$'dır ve $A \mathbin{\triangle} A'$, $A$ ile $A'$ kümelerinin tek birinde bulunan noktaların kümesidir. Rastgele bir işaretin, $\varepsilon_1$ örneğindeki gibi, bir indisi vardır ve indissiz $\varepsilon$ küçük bir sayıdır. Bütün logaritmalar doğaldır.

Programlar `examples/P8/vc/` içindedir.
