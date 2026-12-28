---
title: "Parametrik olmayan kestirim ve Le Cam, Fano ve Assouad ile minimaks alt sınırlar"
source: content/P7-mathematical-statistics/08-minimax-bounds/index.md
source_hash: "6fa2de31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün bir fonksiyonu $n$ gözlemden ne kadar iyi kestirebiliriz? Hata, bir ortalama için olduğundan daha yavaş düşer (@fig:mnlb-price). Bu bölümde, hatası belli bir mertebeden olan yöntemler ve en kötü durumda hiçbir yöntemin mertebesinin daha iyi olmadığının ispatları vardır.

::: figure fig:mnlb-price {fig=p7-mnlb-price width=0.8}
Gözlem sayısı $n$'ye karşı hata; iki eksen de logaritmiktir. Düz çizgili eğri, bir normal yoğunluğun en iyi bant genişliğiyle çekirdek kestiriminin integralli hata kareler ortalamasıdır. Kesikli doğru, örneklem ortalamasının $\frac1n$ hatasıdır. Noktalı doğrunun eğimi $-\frac45$'tir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- çekirdek kestirimlerinin ve yerel polinomların yanlılığını, varyansını ve en iyi bant genişliğini bulmak;
- iki dağılımla, çok sayıda dağılımla ya da bir dağılımlar küpüyle bütün kestiriciler için bir alt sınır ispatlamak;
- bu üç yöntem arasında seçim yapmak;
- bir normal ortalamalar dizisini izdüşümlerle, doğrusal kurallarla ve eşiklerle kestirmek;
- cevabı veren kişiyi koruyan bir cevabın neye mal olduğunu söylemek.

## Ön koşullar

Bölüm 2: @prop:dcsn-mean-minimax. Bölüm 4: @prop:umpt-error-sum, @eq:umpt-affinity-bounds, @prop:umpt-affinity-bounds. P1: @thm:hoeffding. P2: @def:desc-kde. P8: @thm:lsi-variational, @eq:lsi-pinsker.

$\varepsilon$ harfi Kısım 8.7 ve 8.8'de bir gürültü düzeyi, Kısım 8.9'da bir mahremiyet düzeyidir. $K$ harfi bir çekirdek ya da bir tümsektir. Toplam varyasyon uzaklığı $d_{TV}(P, Q) = \sup_A \lvert P(A) - Q(A) \rvert$'dır.

Programlar `examples/P7/rates/` klasöründedir.
