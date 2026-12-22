---
title: "Karışım modelleri ve EM algoritması"
source: content/C5-data-analysis/08-mixture-models/index.md
source_hash: "4639fe65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yellowstone'daki Old Faithful yaklaşık saatte bir püskürür. @fig:gmm-opening, A. Azzalini ve A. W. Bowman'ın incelediği, Ağustos 1985'ten başlayan püskürmeler arasındaki 299 bekleme süresini sayar. Histogramın biri 54 dakika, öteki 80 dakika yakınında iki tümseği vardır ve tek bir normal eğri, hangisi olursa olsun, ona uymaz.

::: figure fig:gmm-opening {fig=c5-gmm-opening width=0.95}
Old Faithful'un püskürmelerinden önceki 299 bekleme süresi, dakika cinsinden, 4 dakikalık sınıflarda. Kesiksiz eğri, sayımlara ölçeklenmiş, uydurulan $0.31 \, \mathcal{N}(54.20, 4.95^2) + 0.69 \, \mathcal{N}(80.36, 7.51^2)$ karışımıdır; kesikli eğriler onun iki parçasıdır. Ortalaması 72.31 ve standart sapması 13.87 olan tek normal eğri (noktalı) iki tümseği de kaçırır.
:::

Basit bir hikâye tümsekleri açıklar: her püskürme iki gizli çeşitten birindendir ve her çeşidin bekleme süresi normaldir. EM algoritması çeşitleri olasılıklar olarak tahmin eder, tahmini veri sayarak her çeşidin dağılımını uydurur ve her turda olabilirliği yükseltir. Sert tahminlerle bu, Bölüm 7'nin Lloyd algoritmasıdır.

Programlar `examples/C5/mixture/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu bir karışımı örtük bir değişkenle yazmak ve olabilirliğinin neden sınırsız olduğunu söylemek;
- E ve M adımlarını ifade etmek, EM'nin olabilirliği düşürmediğini ispatlamak ve onu kanıt alt sınırı üzerinde koordinat çıkışı olarak okumak;
- bir Gauss karışımı için EM'yi türetmek ve çalıştırmak, sorumlulukları yumuşak küme etiketleri olarak okumak;
- Lloyd algoritmasının EM'nin bir limiti olduğunu göstermek;
- EM'nin hızını betimlemek ve bileşenlerin sayısını BIC ile seçmek;
- normal bir örneklemin eksik değerlerini EM ile doldurmak.

## Ön koşullar

Bölüm 1'den [[standardized-data|standartlaştırılmış veri]] (@def:dmx-standardized), [[mahalanobis-distance|Mahalanobis uzaklığı]] (@def:dmx-mahalanobis) ve [[missing-data|eksik veri]] (@sec:dmx-missing, @def:dmx-missing-mechanisms) gerekir. Bölüm 7'den [[lloyds-algorithm|Lloyd algoritması]] (@def:kmc-lloyd, @alg:kmc-lloyd) ve k-ortalamalar++ tohumlaması (@alg:kmc-plusplus) gerekir. P1'den [[conditional-expectation|koşullu beklenen değer]] ve Jensen eşitsizliği (@thm:jensen) gerekir. P2'den [[multivariate-normal-distribution|çok değişkenli normal dağılım]], [[log-likelihood|log-olabilirlik]] ve [[maximum-likelihood-estimator|en çok olabilirlik kestiricisi]] gerekir. Ayrıca Gibbs eşitsizliğiyle birlikte [[kullback-leibler-divergence|Kullback-Leibler ıraksaması]] (@def:mle-kl, @thm:mle-gibbs) gerekir. A1'den simetrik bir matrisin [[eigenvalue|özdeğerleri]], [[trace|izi]] ve [[determinant|determinantı]] gerekir.
