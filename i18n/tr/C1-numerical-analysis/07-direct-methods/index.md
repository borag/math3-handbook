---
title: Doğrusal sistemler için doğrudan yöntemler
source: content/C1-numerical-analysis/07-direct-methods/index.md
source_hash: "df73753c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$10^{-20} x_1 + x_2 = 1$, $x_1 + x_2 = 2$ sistemini çözün. Çözümü $x_1 \approx x_2 \approx 1$'dir ve matris tekilden çok uzaktır: koşul sayısı yaklaşık 2.6'dır. Denklemlerin verildiği sırayla uygulanan Gauss yok etmesi, ikinci satırdan birinci satırın $10^{20}$ katını çıkarır. Çift duyarlıkta ikinci satır $-10^{20} x_2 = -10^{20}$ olur, yani $x_2 = 1$ bulunur ve geriye doğru yerine koyma $x_1 = (1 - 1)/10^{-20} = 0$ verir. @fig:dls-opening iki doğruyu ve hesaplanan iki noktayı gösterir. Önce denklemlerin yerini değiştirirseniz $x_1 = x_2 = 1$ bulursunuz. İyi bir problemi kötü bir algoritma bozdu.

::: figure fig:dls-opening {fig=c1-dls-opening width=0.8}
$10^{-20} x_1 + x_2 = 1$ (neredeyse yatay) ve $x_1 + x_2 = 2$ doğruları $(1, 1)$ yakınında kesişir. Satırların yeri değiştirilmeden yapılan yok etme, birinci doğru üzerinde olan ama ikinci doğrudan uzak kalan $(0, 1)$ noktasını (içi boş) verir. Kısmi pivotlamalı yok etme ise bütün basamakları doğru olan $(1, 1)$ noktasını (içi dolu) verir.
:::

A1, yok etmeyi kesin aritmetikte bir yöntem olarak öğretti. Bu bölüm, yok etmenin kayan noktalı aritmetikte ne yaptığını sorar. Yok etmeyi $PA = LU$ ayrışımı olarak yazarız, maliyetini sayarız ve geri hatasını elemanların büyümesiyle sınırlayan Wilkinson teoremini ispatlarız. Sonra özel matrislerin yapısını kullanırız: pozitif tanımlı, bant, üç köşegenli ve seyrek matrisler. Son kısım en küçük kareler problemlerini çözer ve normal denklemlerin neden kullanılmaması gerektiğini gösterir.

Programlar `examples/C1/linsys/` içindedir ve her şekil, sayılarını kontrol eden, `figs/C1/` içindeki bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yok etmeyi $PA = LU$ olarak yazmak, çarpanlarla çözmek ve maliyeti saymak;
- kısmi ve tam pivotlamayı açıklamak ve büyüme çarpanını hesaplamak;
- üçgen çözümlerin ve yok etmenin geri hata sınırlarını ispatlamak, bunları koşul sayısıyla ileri hata sınırlarına çevirmek;
- hesaplanan bir çözümü yinelemeli iyileştirmeyle iyileştirmek ve hatayı ne zaman azalttığını söylemek;
- pozitif tanımlı, bant ve üç köşegenli sistemleri doğru yöntemle çözmek ve pivotlamanın ne zaman gerekmediğini bilmek;
- bir seyrek matrisi saklamak, dolgusunu çizgesinden öngörmek ve yeniden sıralamak;
- en küçük kareler problemlerini Householder QR ile çözmek ve normal denklemlerin neden doğruluk kaybettirdiğini açıklamak.

## Ön koşullar

A1'den şunlara ihtiyacınız var: [[gaussian-elimination|Gauss yok etmesi]], [[back-substitution|geriye doğru yerine koyma]] (@alg:back-substitution), [[lu-factorization|LU ayrışımı]] (@thm:lu), [[partial-pivoting|kısmi pivotlama]], [[cholesky-factorization|Cholesky ayrışımı]] (@thm:cholesky), [[positive-definite|pozitif tanımlı matrisler]], [[householder-reflection|Householder yansımaları]] (@alg:householder-qr), [[normal-equations|normal denklemler]] (@thm:normal-equations) ve [[condition-number|koşul sayısı]] (@def:condition-number). A2'den doğrusal sistemler için değişim teoremi (@thm:man-perturbation) ve büyüme çarpanı (@prop:nla-growth) gerekir. Bölüm 1'den standart model (@def:flp-standard-model), [[unit-roundoff|birim yuvarlama]] $u$ ve $\gamma_n = nu/(1 - nu)$ sabiti ile [[backward-error|geri hata]] fikri gerekir.
