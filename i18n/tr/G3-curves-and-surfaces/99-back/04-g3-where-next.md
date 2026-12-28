---
title: Sonraki adım
source: content/G3-curves-and-surfaces/99-back/04-g3-where-next.md
source_hash: "ac88c34b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bir uzay eğrisinin eğriliğini ve burulmasını, bir düzlem eğrisinin eğriliğini hesaplayabilirsiniz ve kapalı düzlem eğrileri hakkındaki global teoremleri biliyorsunuz. Bir yüzey üzerinde iki temel formu, asli eğrilikleri, $K$ ve $H$ değerlerini hesaplayabilirsiniz. $K$'nin yalnızca metriğe bağlı olduğunu biliyorsunuz, jeodezikleri bulabilir ve paralel taşıma ile hesap yapabilirsiniz. Gauss-Bonnet teoremini, $\iint_S K\,dA = 2\pi\chi(S)$, ispatladınız ve eğriliği cinse, vektör alanlarına ve üçgen ağlarına bağlamak için kullandınız. Bu el kitabının birçok cildi buradan başlar.

## G8 Riemann Geometrisi

G8, Bölüm 7'nin önerdiği gibi yüzeyin çevresindeki $\mathbb{R}^3$ uzayını bırakır ve yalnızca metriği tutar. Herhangi bir boyuttaki bir manifold üzerinde bir Riemann metriği birinci temel formun yerini alır ve Bölüm 8'deki kovaryant türev Levi-Civita koneksiyonu olur. Gauss eğriliği eğrilik tensörü ve kesit eğriliği olur. Jeodezikler, üstel dönüşüm ve Bölüm 12'deki Hopf ve Rinow teoremi her boyutta yeniden karşımıza çıkar. @sec:geo-polar-curvature, $K$'yi küçük bir jeodezik çemberin çevresiyle ölçtü. G8'de küçük bir yuvarın hacmi skaler eğriliği aynı biçimde ölçer. Bonnet ile Myers'in ve Cartan ile Hadamard'ın karşılaştırma teoremleri, Bölüm 12'de sabit eğrilikli yüzeyler için bulunan sonuçları genişletir. G8 için G3, G4 ve G5 gerekir.

## G4 Manifoldlar

Bölüm 3'teki regüler yüzeyler, $\mathbb{R}^3$ içindeki $2$ boyutlu altmanifoldlardır. G4 bir manifoldu yalnızca haritalarıyla tanımlar ve üzerinde teğet uzayları, vektör alanlarını ve diferansiyel formları kurar. Buradaki Stokes teoremi, Bölüm 9'un yerel Gauss-Bonnet teoremi için kullandığı Green teoremini içerir. G4 ayrıca $\mathbb{R}^3$ içindeki her kompakt yüzeyin yönlendirilebilir olduğunu ispatlar. Bölüm 10 bunu topolojiden almıştı. Her pürüzsüz manifoldun bir üçgenlemesi olduğunu söyleyen Cairns ve Whitehead teoremini de ifade eder. G4 için G1 Topoloji, A2 ve N2 gerekir.

## G5 Cebirsel Topoloji

Bölüm 10, $\chi$'nin üçgenlemeye bağlı olmadığını Gauss-Bonnet teoremiyle, yani bir metrikle ispatladı ve kompakt yüzeylerin sınıflandırmasını ifade etti. G5, homeomorf yüzeyler için $\chi$'nin aynı olduğunu metrik kullanmadan ispatlar. Sınıflandırmayı da homeomorfizma farkıyla ispatlar, G9 ise onu difeomorfizma farkıyla ispatlar. Bölüm 2'deki dönme indeksi, çemberden çembere giden bir dönüşümün derecesidir. G5, kompakt yönlendirilmiş yüzeyler arasındaki herhangi bir dönüşümün derecesini tanımlar. O zaman $\iint_S K\,dA$, Gauss dönüşümünün derecesinin $4\pi$ katıdır ve Kısım 10.6'daki Poincaré-Hopf teoremi Euler sınıfı hakkında bir ifade olur. G5 için G1 ve A4 gerekir.

## G11 Karakteristik Sınıflar

Gauss-Bonnet teoreminin, boyutu çift sayı olan her kompakt yönlendirilmiş Riemann manifoldu için bir biçimi vardır. Bu, Chern-Gauss-Bonnet teoremidir. Eğriliğin bir polinomu olan Pfaffian'ın integrali, $\chi$'nin sabit bir katıdır. G11, Euler sınıfını ve Chern ile Pontryagin sınıflarını bir koneksiyonun eğriliğinden kurar ve bunların integrallerinin metriğe bağlı olmadığını gösterir. G11 için G5 ve G8 gerekir.

## N5 Karmaşık Analiz ve G6 Riemann Yüzeyleri

Bölüm 11, metriğin $\lambda^2(du^2 + dv^2)$ olduğu izotermal koordinatları ve holomorf verilerden bir minimal yüzey üreten Weierstrass-Enneper formüllerini kullandı. Her yönlendirilmiş yüzeyin izotermal koordinatları vardır ve bunların değişimleri holomorftur, bu yüzden her yönlendirilmiş yüzey bir Riemann yüzeyidir. N5 holomorf fonksiyonlar için araçları verir. G6 uniformizasyon teoremini ispatlar: cinsi $g \ge 2$ olan her kompakt Riemann yüzeyinin konform sınıfında $K = -1$ olan bir metrik vardır. Gauss-Bonnet teoremi, bu sabitin işaretinin $\chi$'nin işareti olması gerektiğini gösterir. G6 için N5, G4 ve G5 gerekir.

## G26 Dışbükey Geometri

Bölüm 2 izoperimetrik eşitsizliği ve dört tepe noktası teoremini ispatladı, Bölüm 6'nın alıştırmaları da dışbükey bir çokyüzlünün paralel yüzeylerinin alanını buldu. G26 her boyutta dışbükey cisimleri inceler. Brunn-Minkowski eşitsizliği $\mathbb{R}^n$ içinde izoperimetrik eşitsizliği verir. Minkowski problemi ise Gauss eğriliği normalin bir fonksiyonu olarak verildiğinde bir dışbükey cisim ister. G26 için N6 Ölçü gerekir.

## Diğer ciltler

G20 Geometrik Akışlar, bir eğriyi ya da bir metriği eğriliğiyle hareket ettirir. Eğri kısaltma akışı her basit kapalı düzlem eğrisini önce dışbükey, sonra yuvarlak yapar. Kompakt bir yüzey üzerindeki Ricci akışı ise $K$'yi sabit yapar. G20 için G8 ve N11 gerekir. N4 Adi Diferansiyel Denklemler, Bölüm 1 ve 8'in Frenet denklemleri ve jeodezikler için kullandığı, varlık ve başlangıç verilerine bağlılık teoremlerini ispatlar. G1 Topoloji, Bölüm 10'un ihtiyaç duyduğu kompaktlığı ve bağlantılılığı verir ve G4 ile G5'e giden ilk adımdır.

## Nereden başlamalı

Yüksek boyutlarda eğrilik istiyorsanız önce G4'ü, sonra G8'i okuyun. Bölüm 10'daki global teoremler sizi en çok ilgilendiriyorsa önce G5'i, sonra G11'i okuyun. Minimal yüzeyleri ve izotermal koordinatları sevdiyseniz önce N5'i, sonra G6'yı okuyun. Bölüm 2'deki kapalı düzlem eğrilerini sevdiyseniz önce N6'yı, sonra G26'yı okuyun.
