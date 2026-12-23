---
title: Notlar
source: content/G4-manifolds/10-de-rham/notes.md
source_hash: "e3cf85bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré, bir manifoldun Betti sayılarını 1895 tarihli Analysis Situs adlı çalışmasında tanımladı [@poincare1895]. Onlara, bir yüzeyin kabul ettiği kesimleri sayan Betti'nin adını verdi. Aynı makalede, kapalı ve yönlendirilmiş bir manifold için $b_k = b_{n-k}$ dualitesini ifade etti. İlk ispatında boşluklar vardı. Ardından gelen ek makalelerde dual hücre kompleksleriyle ikinci bir ispat verdi.

Cartan, 1929'da kompakt Lie grupları da dâhil olmak üzere kompakt homojen uzaylar üzerinde değişmez formların integrallerini inceledi [@cartan1929]. Kapalı formların tam formlara göre bölüm uzayının Betti sayılarını verdiğini ve periyotları $0$ olan kapalı bir formun tam olduğunu öne sürdü. De Rham bu önermeleri 1931 tarihli tezinde, üçgenlemeler ve formların periyotlarıyla ispatladı [@derham1931] (@exr:drc-derham1931). “de Rham kohomolojisi” adı daha sonra, 1930'ların ve 1940'ların kohomoloji teorileri karşılaştırılırken ortaya çıktı.

Brouwer, 1911'de aynı boyutlu manifoldlar arasındaki bir dönüşümün derecesini tanımladı ve derecenin homotopi altında değişmediğini ispatladı [@brouwer1911]. Bununla tüylü top teoremini $S^2$'den boyutu çift sayı olan bütün kürelere genişletti. Hopf, 1927'de bir vektör alanının indekslerinin toplamının Euler karakteristiği olduğunu ispatladı [@hopf1927]. Bir yıl önce, boyutu çift sayı olan bir hiperyüzeyin Gauss dönüşümünün derecesinin Euler karakteristiğinin yarısı olduğunu göstermişti. Bu, @sec:drc-link-g3 kısmındaki tam sayıdır [@hopf1926].

Weil, 1952'de de Rham teoreminin iyi örtüyle ispatını verdi [@weil1952]. Bunu, açık kümelerin kesişimleri üzerindeki formların çift kompleksi aracılığıyla yaptı. Bott ve Tu bu yöntemi kitaplarının temeli yaptı [@bott1982]. Kitap, sonluluğu, Künneth formülünü, Poincaré dualitesini ve de Rham teoremini bir iyi örtü üzerinde tek bir tümevarımla ispatlar (@exr:drc-bott1982).

## Buradan nereye

Bölüm 11, kapalı formların yeniden ortaya çıktığı distribüsyonları ve yapraklanmaları ele alır: bir $\ker\theta$ düzlem alanı, $\theta \wedge d\theta = 0$ olduğunda integrallenebilirdir. Bölüm 12, Cartan'ın bulduğu gibi, kompakt bağlantılı bir Lie grubunun de Rham gruplarının değişmez formlarından geldiğini söyler ve bu grupları $T^n$ ile $S^3$ için hesaplar. Hodge teoremi, kompakt bir Riemann manifoldunun her sınıfında tam olarak bir harmonik form bulunduğunu söyler. Riemann geometrisi hakkındaki G8 bu teoremi ifade eder ve her sınıfta en çok bir harmonik form bulunduğunu ispatlar. Geri kalanını, planlanan G15 cildi ispatlar. G11, eğrilik formlarının de Rham sınıflarını, yani karakteristik sınıfları ve @eq:drc-gauss-bonnet-class eşitliğinin bütün çift boyutlara genellemesini kullanır.

## Başka kitaplar

[@lee2013, Bölüm 17 ve 18] en yakın kaynaktır. Bölüm 17 homotopi değişmezliğini, Mayer-Vietoris dizisini, en yüksek derece kohomolojisini ve derece teorisini ispatlar. Bölüm 18 de Rham teoremini tekil zincirlerle ispatlar. [@bott1982] daha da ileri gider: kompakt destekler, Thom izomorfizması ve spektral dizilerle. [@tu2011, Bölüm 24-26], Mayer-Vietoris dizisine daha kısa bir yoldur. [@guillemin1974, Bölüm 3] dereceyi kesişim teorisiyle ele alır, [@milnor1965] ise tüylü top teoremini ve derece formülünü birkaç sayfada ispatlar. [@hatcher2002], @alg:drc-betti algoritmasındaki tekil ve simpleksel homolojiyi ele alır.

Mathlib, türevi $0$ olan bir fonksiyonun sabitliğini `IsOpen.is_const_of_deriv_eq_zero` (@exr:drc-lean) ve `isLocallyConstant_of_fderiv_eq_zero` olarak ifade eder. Bağlantılı kümeler için `IsLocallyConstant.apply_eq_of_isPreconnected` kullanılır [@mathlib2026]. Sürekli dönüşümlerin homotopilerini `ContinuousMap.Homotopy` olarak, tekil homolojiyi `AlgebraicTopology.singularHomologyFunctor` olarak içerir. Mathlib'de bir manifoldun de Rham grupları henüz yoktur.
