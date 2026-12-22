---
title: Öklid'den Hilbert'e aksiyomlar
source: content/G2-classical-geometry/01-hilbert-axioms/index.md
source_hash: "ca80f637"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öklid'in Elemanlar adlı kitabının ilk önermesi, bir $AB$ doğru parçası üzerine eşkenar üçgen kurar. @fig:hax-opening içindeki resimde olduğu gibi, merkezi $A$ olan ve $B$'den geçen çemberi ve merkezi $B$ olan ve $A$'dan geçen çemberi çizin ve kesiştikleri noktaya $C$ deyin. O zaman $AC$ ve $BC$ ikisi de $AB$'ye eşittir. İspat, Öklid'in hiçbir postulatının sağlamadığı bir noktayı kullanır: Öklid'in listesindeki hiçbir şey iki çemberin kesiştiğini söylemez.

::: figure fig:hax-opening {fig=g2-hax-opening width=0.62}
Öklid'in I.1 önermesi. Merkezleri $A$ ve $B$ olan ve birbirinin merkezinden geçen çemberler $C$ noktasında kesişir ve $ABC$ üçgeni eşkenardır. Koordinatları rasyonel olan noktaların düzleminde, $A = (0, 0)$ ve $B = (1, 0)$ için $C = (1/2, \sqrt{3}/2)$ noktası eksiktir, bu yüzden çemberler kesişmez. İçi boş nokta bu noktayı gösterir.
:::

Bu bölüm temeli onarır. Öklid'in postulatlarını okur, neleri dışarıda bıraktıklarını bulur ve yerlerine David Hilbert'in aksiyomlarını koyar. Hilbert'in beş aksiyom grubu vardır. Burada dördünü kullanırız: geliş, sıralama, eşlik ve paralellik. Beşinci grup olan süreklilik @sec:hax-cartesian kısmında devreye girer. Her gruptan sonra şunu sorarız: şimdiye kadarki aksiyomlardan hangi önermeler çıkar? Cevabı modellerle veririz. Model, aksiyomların doğru olduğu bir yapıdır. Yedi noktalı sonlu bir model, geliş aksiyomlarının paralellikler hakkında hiçbir şey söylemediğini gösterir. Taksi uzaklığıyla donatılmış düzlem, KAK eşlik kuralının diğer aksiyomlardan çıkmadığını gösterir.

Bölümün ortası nötr geometridir, yani paralellik aksiyomu çıkarılmış Hilbert aksiyomlarının geometrisi. Bu geometride bir üçgenin açı toplamının en çok $180^\circ$ olduğunu ve paralellik aksiyomunun Playfair biçiminin ancak ve ancak açı toplamı $180^\circ$ ise geçerli olduğunu ispatlarız. Sonraki bölümlerin diski ve küresi öbür durumları verir. Bölüm, geliş aksiyomlarını ve paralellik aksiyomunu sağlayan sonlu afin düzlemlerle ve sonlu bir doğru listesi için aksiyomları denetleyen bir programla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Öklid'in ispatlarının, postulatlarının söylemediği olguları nerede kullandığını söylemek;
- Hilbert'in geliş, sıralama ve eşlik aksiyomlarını ifade etmek ve verilen bir yapının bunları sağlayıp sağlamadığına karar vermek;
- bir önermenin bir aksiyom kümesinden bağımsız olduğunu iki modelle ispatlamak;
- düzlemin ayrılması ve çapraz çubuk teoremlerini, ayrıca AKA ve KKK eşlik kurallarını KAK'tan ispatlamak;
- Saccheri-Legendre teoremini ispatlamak ve Playfair aksiyomunun açı toplamı $180^\circ$ ile denk olduğunu ispatlamak;
- $\mathbb{R}^2$'nin Hilbert aksiyomlarının bir modeli olduğunu ve taksi uzaklığı için KAK'ın geçersiz olduğunu göstermek;
- sonlu bir cisim üzerinde afin düzlemi kurmak ve sonlu bir afin düzlemin noktalarını ve doğrularını saymak.

## Ön koşullar

Okul geometrisinden üçgenleri, derece cinsinden açıları ve eşlik kurallarını, @sec:g2-are-you-ready kısmındaki testteki gibi bilmeniz gerekir. A1'den, @sec:hax-cartesian için iç çarpımı ve vektörler için kosinüs teoremini bilmeniz gerekir. A3'ten ya da A1'den sonlu cisimleri bilmeniz gerekir: testteki Soru 9'da olduğu gibi, $p$ asalı modülünde tam sayılar bir $\mathbb{F}_p$ cismi oluşturur. @sec:hax-finite-models kısmında dört elemanlı bir [[field]] kullanırız ve onu orada kurarız.
