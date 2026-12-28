---
title: "M-kestiriciler ve Z-kestiriciler"
source: content/P7-mathematical-statistics/05-m-estimators/index.md
source_hash: "627b9d09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Newcomb'un ışık için ölçtüğü $66$ süreden ikisi ötekilerin çok altındadır (@fig:mzes-newcomb). Ne kadar uzakta oldukları ortalama için önemlidir, ortanca için değildir. Bu bölüm bu iki kestirim ve daha birçoğu için ortak bir teori verir: her biri, bir ortalamanın en yüksek noktası ya da bir sıfırıdır.

::: figure fig:mzes-newcomb {fig=p7-mzes-newcomb width=0.95 panels=2}
Newcomb'un ışık için ölçtüğü süreler, ilk kısmın birimleriyle. (a) $66$ değerin hepsi. (b) $0$'ın üstündeki $64$ değer; çizgiler bütün değerlerin $26.21$ olan ortalamasında ve $27$ olan ortancasında ve $64$ değerin $27.75$ olan ortalamasındadır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kestiriciyi, veri üzerinden alınan bir ortalamanın sıfırı ya da en yüksek noktası olarak yazmak ve hedefini belirtmek;
- onun tutarlı olduğunu ayrılmış bir maksimumla, kompakt bir kümeyle ya da dışbükey bir ölçütle ispatlamak;
- limit dağılımını ve standart hatasını, yanlış bir modelde de, sandviçle bulmak;
- bir kestiriciyi Newton yönteminin bir adımıyla iyileştirmek;
- etki fonksiyonlarını ve kırılma noktalarını hesaplamak;
- Huber kestiricisinin kesme değerini seçmek ve onun hangi sınıfta en iyi olduğunu söylemek;
- ağır kuyruklu verilerden bir ortalamayı kestirmek.

## Ön koşullar

Bölüm 1 ve 3: @thm:smod-cumulants, @def:unbi-regular, @lem:unbi-interchange. P1: @thm:hoeffding. P2: @def:desc-mad, @def:desc-trimmed-mean, @prop:desc-median-minimizes, @prop:pest-median-efficiency, @prop:sdist-quantile-asymptotic, @thm:mle-asymptotic-normal, @thm:nlm-gauss-markov, @prop:nlm-sandwich. P3: @prop:slaw-iid-truncation, @thm:lind-multivariate, @thm:lind-lindeberg-feller, @thm:chf-cramer-wold, @thm:wconv-slutsky. N2: @thm:implicit-function. N3: @thm:cmap-banach. N6: @thm:mct-dominated, @prop:lsp-riesz-subsequence.

Bu bölümde $\rho$ bir kayıptır, Kısım 4.9'daki afinite değildir. $\mathbf{1}_k$ matrisi birim matristir. $N(0, 1)$'in yoğunluğu ve dağılım fonksiyonu $\varphi_0$ ve $\Phi$'dir. $k$ harfi $\theta$'nın boyutudur, Kısım 5.8'den başlayarak ise Huber kestiricisinin sabitidir.

Programlar `examples/P7/mest/` içindedir.
