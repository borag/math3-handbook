---
title: "Sınıflandırma"
source: content/C5-data-analysis/05-classification/index.md
source_hash: "ae210eff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:clf-opening içindeki resim 569 meme tümörünü hücre çekirdeklerinin iki ölçümü üzerinde gösterir. Her tümör ya kötü huylu ya da iyi huyludur ve iki tür örtüşür. Sınıflandırıcı, yeni bir tümörün sınıfını ölçümlerinden söyleyen bir kuraldır. Bu bölüm böyle kurallar kurar ve bunların ne sıklıkla yanıldığını sorar.

::: figure fig:clf-opening {fig=c5-clf-opening width=0.95}
WDBC verisinin 569 tümörü; yatay eksende çekirdeklerin ortalama yarıçapı, düşey eksende dış hatlarının ortalama içbükey noktaları. Dolu noktalar 212 kötü huylu tümör, içi boş noktalar 357 iyi huylu tümördür. Kesikli çizgi @sec:clf-opening kısmının kuralıdır: 0.04846'nın üstündeki bir tümöre kötü huylu denir. Bu kural 169 test tümöründe 13 hata yapar.
:::

Olabilecek en iyi kural olan Bayes sınıflandırıcısı, bilmediğimiz bir şeyi, verinin dağılımını gerektirir. Bölümün her yöntemi onu kendi yoluyla kestirir. Gauss sınıfları doğrusal ve kuadratik sınırlar verir. Lojistik model her sınıfın olasılığını Newton yöntemiyle doğrudan uydurur. En yakın komşu kuralı, yeni noktanın yakınındaki eğitim noktalarına sorar. Sonunda dört kuralı aynı test tümörleri üzerinde, hatalarına ve ROC eğrilerine göre karşılaştırırız.

Programlar `examples/C5/classify/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Bayes sınıflandırıcısının hata oranının en küçük olduğunu ispatlamak ve eşiğini eşit olmayan maliyetler için kaydırmak;
- doğrusal ve kuadratik diskriminant analizini uydurmak ve Fisher'ın diskriminant yönlerini bir genelleştirilmiş özdeğer problemi olarak bulmak;
- bir lojistik regresyon modelini yinelemeli yeniden ağırlıklandırılmış en küçük karelerle uydurmak ve kestirimin ne zaman var olduğuna karar vermek;
- multinom lojistik modeli, softmax fonksiyonunun Hesse matrisiyle, Newton yöntemini kullanarak uydurmak;
- k en yakın komşuyla sınıflandırmak ve k'nin ve ölçeklemenin etkisini görmek;
- bir ROC eğrisi çizmek ve altındaki alanı, kötü huylu bir tümörün iyi huylu bir tümörden yüksek skor alma olasılığı olarak yorumlamak.

## Ön koşullar

P1'den [[conditional-probability|koşullu olasılık]] ve Bayes kuralı (@def:conditional-probability, @thm:bayes) gerekir. P2'den, yoğunluğuyla birlikte [[multivariate-normal-distribution|çok değişkenli normal dağılım]] (@def:sdist-mvn, @prop:sdist-mvn-density), [[maximum-likelihood-estimator|en çok olabilirlik kestiricisi]] (@def:mle-mle) ve [[fisher-scoring|Fisher skorlama yöntemi]] (@alg:mle-newton, @prop:mle-fisher-scoring) gerekir. C4'ten, kuadratik yakınsamasıyla birlikte [[newton-method-minimization|Newton yöntemi]] (@def:qnwt-newton-step, @thm:qnwt-local-quadratic), [[logistic-loss|lojistik kayıp]] (@def:sgd-logistic-loss) ve dışbükeylik için [[hessian-matrix|Hesse matrisi]] testi (@prop:cvxf-hessian-test) gerekir. A1'den [[positive-definite|pozitif tanımlı]] matrisler (@def:positive-definite), [[cholesky-factorization|Cholesky ayrışımı]] (@thm:cholesky) ve Rayleigh teoremi (@thm:rayleigh) gerekir. S21'den [[test-sensitivity|duyarlılık]] ve [[test-specificity|özgüllük]], S24'ten [[logistic-function|lojistik fonksiyon]] (@def:twf-logistic) gerekir. Bu ciltten, Bölüm 1'in [[standardized-data|standartlaştırılmış verisi]] ve [[mahalanobis-distance|Mahalanobis uzaklığı]] (@def:dmx-standardized, @def:dmx-mahalanobis), aynı bölümün [[curse-of-dimensionality|boyut laneti]] üzerine kısmı (@sec:dmx-dimension) ve Bölüm 2'den [[iteratively-reweighted-least-squares|yinelemeli yeniden ağırlıklandırılmış en küçük kareler]] (@def:linm-irls) gerekir.
