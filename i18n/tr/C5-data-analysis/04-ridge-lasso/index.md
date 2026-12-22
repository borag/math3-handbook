---
title: "Ridge regresyonu ve lasso"
source: content/C5-data-analysis/04-ridge-lasso/index.md
source_hash: "923f2a43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1'deki kırmızı şaraplara uygulanan en küçük kareler on bir ölçümün hepsini kullanır ve katsayılarının birkaçı 0'dan ayırt edilemez (@fig:rgl-opening). İki kestirici, daha küçük bir varyans karşılığında küçük bir yanlılığı kabul eder. Ridge regresyonu $\lambda \lVert b \rVert^2$ cezasını ekler ve uyumu temel doğrultular boyunca küçültür. Lasso $\lambda \lVert b \rVert_1$ cezasını ekler ve bazı katsayıları tam olarak 0 yapar, yani ölçümleri de seçer.

::: figure fig:rgl-opening {fig=c5-rgl-opening width=0.85}
@sec:rgl-opening içindeki 1199 standartlaştırılmış eğitim şarabı üzerinde en küçük kareler. Her satır bir ölçümdür: nokta onun katsayısıdır, çubuk ise her iki yana iki standart hata kadar uzanır. Satırlar katsayıya göre sıralanmıştır.
:::

Bölüm ikisini de şaraplara uydurur ve her öngörüyü, hiçbir uydurmada kullanılmayan 400 şarap üzerinde kontrol eder. Lassoyu koordinat inişiyle, onun bütün yolunu ise en küçük açı regresyonuyla hesaplar. Ardından bir simülasyon, lassonun sıfırdan farklı gerçek katsayıları ne zaman bulduğunu gösterir; son kısım da lassonun hatası için bir sınır ispatlar.

Programlar `examples/C5/shrink/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ridge regresyonunu tekil değer ayrışımıyla uydurmak ve etkin serbestlik derecesini hesaplamak;
- ridge regresyonunu bir sonsal mod olarak ve bir yuvar içinde bir en küçük kareler problemi olarak yorumlamak;
- lassonun optimallik koşullarını ifade edip kullanmak ve lassoyu sıcak başlangıçlı koordinat inişiyle çözmek;
- lasso yolunun parçalı doğrusal olduğunu ispatlamak ve bu yolu en küçük açı regresyonuyla hesaplamak;
- ridge regresyonunu, lassoyu ve en küçük kareleri uydurmada kullanılmayan veriler üzerinde karşılaştırmak ve karşılaştırmanın neyi göstermediğini söylemek;
- lassonun yavaş yakınsama hızını ispatlamak ve lassonun gerçek desteği ne zaman bulduğunu ifade etmek.

## Ön koşullar

P2'den bir tasarımın [[multicollinearity|çoklu doğrusal bağlantısı]], [[variance-inflation-factor|varyans şişirme faktörü]] (@prop:ols-vif), [[ridge-regression|ridge regresyonu]] (@def:ols-ridge, @prop:ols-ridge-svd, @thm:ols-ridge-mse), [[hat-matrix|şapka matrisi]] ve Bayesçi bir modelin [[prior-distribution|önseli]] ile [[posterior-distribution|sonsalı]] gerekir. A1'den [[least-squares-solution|en küçük kareler]], [[singular-value|tekil değerler]], [[trace|iz]] ve [[positive-definite|pozitif tanımlı]] matrisler gerekir. C3'ten, bir filtre olarak [[tikhonov-regularization|Tikhonov düzenlileştirmesi]] gerekir (@thm:svdc-filter). C4'ten [[subgradient|alt gradyanlar]] ve [[subdifferential|alt diferansiyel]] (@def:cvxf-subgradient, @prop:cvxf-optimality-subgradient, @prop:cvxf-subdifferential-rules), [[soft-thresholding|yumuşak eşikleme]] (@def:prox-soft-thresholding, @prop:prox-soft-thresholding), [[lasso|lasso]] ve proksimal gradyan yöntemi (@def:prox-lasso, @alg:prox-ista) ve [[coordinate-descent|koordinat inişi]] (@alg:gdes-coordinate) gerekir. Bölüm 1'den [[standardized-data|standartlaştırılmış veri]] (@def:dmx-standardized), Bölüm 3'ten ise [[principal-direction|temel doğrultular]] (@def:eym-scores) gerekir.
