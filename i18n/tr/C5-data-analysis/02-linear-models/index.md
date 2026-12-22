---
title: "Uygulamada doğrusal modeller"
source: content/C5-data-analysis/02-linear-models/index.md
source_hash: "bdd09a02"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir otomobil, fazladan her 1000 libre ağırlık için galon başına kaç mil kaybeder? @fig:linm-opening, 392 otomobilin yakıt ekonomisini ağırlıklarına karşı, en küçük kareler doğrusuyla birlikte çizer. Doğru, galon başına 7.6 mil der. Ama noktalar bükülür, otomobiller üç bölgeden gelir, birkaç otomobil doğrunun uzağındadır ve yayılım ağırlıkla birlikte değişir. Bu bölüm, bu olguların her birini hesaba katan doğrusal modeller uydurur.

::: figure fig:linm-opening {fig=c5-linm-opening width=0.85}
Auto MPG verisinin 392 eksiksiz otomobilinin ağırlıklarına karşı yakıt ekonomisi. $x$ 1000 libre cinsinden ağırlık olmak üzere, $\hat y = 46.22 - 7.65\, x$ en küçük kareler doğrusu, 1600 librede galon başına yaklaşık 34.0 milden 5100 librede yaklaşık 7.2 mile iner. Bulut bükülür: hafif otomobiller için dik, ağır otomobiller için daha yatıktır.
:::

P2 Bölüm 10 doğrusal modelin teorisini verdi. Bu bölüm, tek bir gerçek tablo üzerinde uygulamayı ele alır: kararlı hesaplama, eğriler ve nitel değişkenler, tanılar ve aykırı değerlere direnen ya da bir kantili izleyen uyumlar. Programlar `examples/C5/linmodel` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Householder QR ile doğrusal bir model uydurmak ve merkezlemenin koşul sayısını nasıl değiştirdiğini ispatlamak;
- polinomlar ve regresyon spline'ları uydurmak, bir Vandermonde tasarımının koşul sayısını sınırlamak ve B-spline'ları hesaplamak;
- nitel bir öngörücüyü ve etkileşimlerini kodlamak ve etkileşimli bir modelin ana etkilerini neden koruduğunu açıklamak;
- artık grafiklerini, şapka değerlerini ve Cook uzaklıklarını okumak ve yanıtı dönüştürmek;
- tek bir kötü noktanın en küçük kareleri çökertebileceğini ispatlamak ve her adımın amaç fonksiyonunu düşürdüğünün ispatıyla birlikte, IRLS ile bir Huber M-kestiricisi uydurmak;
- bir örneklem kantilinin kontrol kaybını minimize ettiğini ispatlamak ve simpleks yöntemiyle kantil regresyonu uydurmak.

## Ön koşullar

P2 Bölüm 10'dan: [[linear-regression-model|doğrusal regresyon modeli]], [[design-matrix|tasarım matrisi]] ve [[indicator-regressor|gösterge regresörleri]] (@def:ols-design-matrix), [[least-squares-estimator|en küçük kareler kestiricisi]] (@thm:ols-estimator-formula), [[hat-matrix|şapka matrisi]] (@prop:ols-hat-properties), [[hat-value|şapka değerleri]] ve [[cooks-distance|Cook uzaklığı]] (@def:ols-hat-value, @def:ols-cooks-distance). P2 Bölüm 12'den: F testi (@thm:nlm-f-test) ve [[weighted-least-squares|ağırlıklı en küçük kareler]] (@def:nlm-gls). P2 Bölüm 1'den: [[median|ortanca]], [[sample-quantile|örneklem kantili]] ve [[median-absolute-deviation|ortanca mutlak sapma]] (@def:desc-sample-quantile, @def:desc-mad). A1'den: [[normal-equations|normal denklemler]], QR ile en küçük kareler ve [[condition-number|koşul sayısı]] (@thm:normal-equations, @thm:least-squares-qr, @def:condition-number). C3 Bölüm 4'ten: Householder QR ve onun geriye doğru kararlılığı (@thm:qrl-ls-backward-stable). C1 Bölüm 3'ten: [[vandermonde-matrix|Vandermonde matrisi]] ve [[cubic-spline|kübik spline'lar]] (@def:itp-vandermonde, @def:itp-spline). C4'ten: [[convex-function|dışbükey fonksiyonlar]] ve [[subgradient|alt gradyanlar]] (Bölüm 2) ile [[linear-program|doğrusal program]], onun duali ve [[simplex-method|simpleks yöntemi]] (Bölüm 5, @def:lpsx-dual, @thm:lpsx-duality, @alg:lpsx-revised). Bölüm 1'den: Auto MPG verisi ve bir one-hot kodlamanın rankı (@prop:dmx-one-hot-rank).
