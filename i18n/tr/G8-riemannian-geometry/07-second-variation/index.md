---
title: "İkinci varyasyon ve Bonnet-Myers teoremi"
source: content/G8-riemannian-geometry/07-second-variation/index.md
source_hash: "04fb9ed1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$'dir, dolayısıyla birim kürenin eğriliği $+1$'dir. Bir büyük çemberin her yayı bir jeodeziktir. Ama yay çemberin yarısından uzunsa ortasını bir yana itebiliriz ve yay kısalır (@fig:svar-opening).

::: figure fig:svar-opening {fig=g8-svar-opening width=1.0}
(a) Birim küre üzerinde uzunluğu $L = 4$ olan bir yay ve uçları aynı olan üç eğri. Bir eğrinin yayın üzerindeki yüksekliği, $\varepsilon = 0.2$, $0.4$ ve $0.6$ için $\varepsilon \sin\frac{\pi t}{L}$'dir. (b) $\varepsilon$'un fonksiyonu olarak uzunluğun eğrisi üzerinde, bunların $3.985$, $3.941$ ve $3.872$ uzunlukları. Kesikli parabol, ikinci mertebeden terim olan $4 - 0.383 \, \varepsilon^2$'dir.
:::

Uzunluğun birinci varyasyonu her jeodezik için $0$'dır. Farkı ikinci varyasyon görür ve pozitif eğrilik onu negatif yapar. Demek ki pozitif eğrilik, en kısa eğrilerin uzunluğunu ve onunla birlikte uzayın büyüklüğünü sınırlar. Bu bölüm Bonnet ve Myers teoremini ispatlar: $\operatorname{Ric} \ge (n-1)k > 0$ olan tam bir manifold kompakttır, çapı en çok $\pi/\sqrt{k}$'dir ve temel grubu sonludur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- uçları altmanifoldlar üzerinde olduğunda da, enerjinin ve uzunluğun ikinci varyasyonunu hesaplamak;
- bir jeodeziğin nereye kadar yakındaki eğriler arasında en kısa olduğuna eşlenik noktalarla karar vermek;
- bir jeodeziğin indeksini eşlenik noktalarından bulmak;
- basit uzaylarda bir noktanın kesim noktaları kümesini bulmak ve manifoldu onunla betimlemek;
- Bonnet ve Myers teoremini ispatlamak ve metrikleri dışlamak için kullanmak;
- pozitif kesit eğriliği için Synge ve Frankel teoremlerini ispatlamak;
- indeksi ve kesim noktalarını bir programla hesaplamak.

## Ön koşullar

Bölüm 2: [[parallel-transport|paralel taşıma]]. Bölüm 3: birinci varyasyon (@thm:rgeo-first-variation) ve Gauss lemması (@thm:rgeo-gauss-lemma). Bölüm 4: [[sectional-curvature|kesit eğriliği]], [[ricci-curvature|Ricci eğriliği]] ve ikinci temel form (@def:rcur-second-form). Bölüm 5: [[jacobi-field|Jacobi alanları]] ve [[conjugate-point-geodesic|eşlenik noktalar]]. Bölüm 6: [[hopf-rinow-theorem|Hopf ve Rinow teoremi]] (@thm:hori-hopf-rinow), örtüler ve bir sınıfın en kısa ilmeği (@thm:hori-closed-geodesic). G5: temel grup ve evrensel örtü.
