---
title: "Jacobi alanları ve eşlenik noktalar"
source: content/G8-riemannian-geometry/05-jacobi-fields/index.md
source_hash: "4f66fd84"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$'dir, dolayısıyla birim kürenin eğriliği $+1$'dir. İki kişi aynı noktadan yola çıkıyor ve yönleri küçük bir açı kadar farklı olan jeodezikler boyunca yürüyor. Bir küre üzerinde yarım turdan sonra yeniden buluşurlar. Bir düzlem üzerinde hiçbir zaman buluşmazlar ve aralarındaki uzaklık yolun uzunluğu gibi büyür. Bir hiperbolik düzlem üzerinde bu uzaklık üstel olarak büyür (@fig:jac-opening).

::: figure fig:jac-opening {fig=g8-jac-opening width=1.0}
$\varepsilon = \frac{1}{2}$ açısını yapan iki jeodeziğin arasındaki dilim. (a) Birim küre üzerinde dilim karşıt noktada kapanır. (b) Üç model düzlemin dilimleri, orta çizgileri boyunca düzleştirilerek çizilmiş. $r$'deki yükseklik, yayın $\frac{1}{2} \sin r$, $\frac{1}{2} r$ ya da $\frac{1}{2} \sinh r$ uzunluğudur.
:::

Bu bölüm, yakın jeodeziklerin arasındaki uzaklığın denklemini bulur. Denklem doğrusaldır ve biricik katsayısı eğriliktir. Demek ki bir noktadan çıkan jeodeziklerin yeniden bir araya gelip gelmediğini, yuvarların ne kadar büyük olduğunu ve hangi metriklerin bir noktanın yakınında uyuştuğunu eğrilik belirler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sabit eğrilikli uzaylarda ve $\mathbb{C}P^n$'de Jacobi denklemini yazmak ve çözmek;
- $\exp_p$'nin türevini Jacobi alanlarından hesaplamak;
- eşlenik noktaları ve katlılıklarını bulmak;
- $K \le 0$ ise eşlenik nokta olmadığını ispatlamak;
- kutupsal koordinatlardaki hacim yoğunluğunu Ricci eğriliğiyle sınırlamak;
- iki metriğin iki noktanın yakınında izometrik olup olmadığına Cartan teoremiyle karar vermek;
- $\mathbb{R}^n$'nin bir altmanifoldunun odak noktalarını bulmak.

## Ön koşullar

Bölüm 2: bir eğri boyunca kovaryant türev (@thm:lcc-along-curve) ve [[parallel-transport|paralel taşıma]]. Bölüm 3: jeodezik akış (@thm:rgeo-geodesic-flow), üstel dönüşüm (@def:rgeo-exp) ve Gauss lemması (@thm:rgeo-gauss-lemma). Bölüm 4: simetrileriyle birlikte [[riemann-curvature-tensor|eğrilik tensörü]], [[sectional-curvature|kesit eğriliği]] ve [[ricci-curvature|Ricci eğriliği]]. G3'ten: bir yüzey üzerinde kutupsal koordinatlar (@thm:geo-jacobi-polar). G4'ten: akışlar ve Killing alanları.
