---
title: Notlar
source: content/G2-classical-geometry/06-conics-quadrics/notes.md
source_hash: "60dc67bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Menaechmus konik kesitleri yaklaşık MÖ $350$ yılında buldu. Perge'li Apollonius, Conics adlı kitabının sekiz cildini yaklaşık MÖ $200$ yılında yazdı [@heath1896]. Apollonius eğik bir dairesel koniyi düzlemlerle kesti ve üç eğriyi @exr:cnq-apollonius ile verilen özelliğe göre adlandırdı. İskenderiyeli Pappus, üç eğrinin hepsi için odak ve doğrultman özelliğini yaklaşık MS $300$ yılında ispatladı.

Germinal Pierre Dandelin, @thm:cnq-dandelin içindeki kürelerle kurduğu makalesini 1822'de Brüksel Akademisi'nde okudu [@dandelin1822]. James Joseph Sylvester eylemsizlik yasasını 1852'de ispatladı [@sylvester1852]. Bu yasayla @sec:cnq-affine içindeki imza çifti bir değişmez oldu. Konikleri ve kuadrikleri sınıflandırmak da doğrusal cebirin bir parçası oldu.

## Buradan nereye

Bölüm 9, Bölüm 8'deki sonsuzdaki noktaları düzleme ekler. O zaman elips, parabol ve hiperbol tek bir projektif konik olur. @sec:cnq-five-points içindeki kutup doğrusu, bir koniğin noktaları hakkındaki her teoremi onun teğet doğruları hakkında bir teoreme çevirir. Pascal teoremini Brianchon teoremine çevirmesi buna örnektir. Bölüm 10, hiperbolik düzlemi @sec:cnq-quadrics içindeki $x^2 + y^2 - z^2 = -1$ hiperboloidinin bir kanadı üzerinde kurar. G3 cildi kuadrikleri eğrilikleriyle birlikte yüzeyler olarak inceler ve @thm:cnq-rulings içindeki regle yüzeylerle yeniden karşılaşır.

## Başka kitaplar

[@brannan2012, Bölüm 1], konikleri odak ve doğrultmanla, Dandelin küreleriyle, yansıma özellikleriyle ve bir koniğin türünü denkleminden bulmakla ele alır. Kısım 2.5 afin dönüşümleri koniklere uygular. [@glaeser2016], düzlemdeki ve uzaydaki konikler hakkında uzun ve zengin çizimli bir kitaptır. [@bergerpansu1984], Projective Quadrics, Affine Quadrics ve Euclidean Conics bölümlerinde bu bölümle ilgili problemleri çözümleriyle verir.

Mathlib'de kuadratik form `QuadraticForm` ile gösterilir ve `QuadraticMap` yapısının özel bir hâlidir. Tersinir bir doğrusal dönüşümle birbirine bağlanan iki form `QuadraticMap.Equivalent` ile ifade edilir [@mathlib2026]. Sylvester yasası `QuadraticForm.equivalent_signType_weighted_sum_squared` olarak görünür. Bu ifade, gerçek bir formu $1$, $-1$ ve $0$ işaretli karelerin toplamı olarak yazar. Sayılar `QuadraticForm.sigPos` ve `QuadraticForm.sigNeg` ile verilir. Simetrik bir matrisin özdeğerleri `Matrix.IsHermitian.eigenvalues` ile, spektral teorem `Matrix.IsHermitian.spectral_theorem` ile gösterilir. `Matrix.det_fin_three` ise $3 \times 3$ bir determinantı açar. Mathlib'de Dandelin teoreminin ya da konik veya kuadriklerin sınıflandırmasının bir ifadesini bulamadık.
