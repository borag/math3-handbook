---
title: Projektif dönüşümler, çapraz oran ve temel teorem
source: content/G2-classical-geometry/09-projective-maps/index.md
source_hash: "007f2904"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:pmap-opening içindeki gibi, döşeli bir zeminin fotoğrafını çekin. Kare karolar farklı boyutlarda dörtgenlere dönüşür ve zeminin hiçbir uzunluğu ya da açısı korunmaz. Yine de doğrular doğru olarak kalır ve bir doğru üzerindeki nokta o doğru üzerinde kalır. Projektif düzlemin bir dönüşümü zemini fotoğrafa taşır. Bu dönüşüm dört köşenin görüntüleriyle belirlenir, bu yüzden fotoğraftaki dört nokta bütün zemini yeniden kurmak için yeter.

::: figure fig:pmap-opening {fig=g2-pmap-opening width=0.9}
$4 \times 3$ kare karodan oluşan bir zeminin fotoğrafı ve zeminin kendisi. Bir projektif dönüşüm zemini fotoğrafa taşır. Bu dönüşüm dört köşeyle belirlenir ve gölgeli karoyu gölgeli karonun üzerine götürür.
:::

Bu bölüm bu dönüşümleri inceler. Bu dönüşümler tersinir matrislerden gelir ve projektif doğrusal grubu oluşturur. Genel konumdaki dört nokta düzlemin bir dönüşümünü belirler ve gerçek sayılar üzerinde doğruları koruyan her birebir örten dönüşüm böyle bir dönüşümdür. Uzunluklar ve uzunlukların oranları kaybolur, ama bir doğru üzerindeki dört noktanın bir sayısı korunur: çapraz oran. Onunla farklı doğrular üzerindeki noktaları karşılaştırır ve konikleri doğrulardan kurarız. Son kısım, bir koniğin altı noktası üzerine Pascal teoremini ve onun duali olan Brianchon teoremini ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen dört noktayı verilen dört noktaya götüren projektif dönüşümün matrisini bulmak;
- bir matrisin ve onun sıfırdan farklı katlarının neden aynı dönüşümü verdiğini açıklamak ve $\mathrm{PGL}_3(F)$ grubunu betimlemek;
- $\mathbb{RP}^2$'nin doğruları koruyan birebir örten dönüşümleri için temel teoremi söylemek ve kullanmak;
- bir çapraz oranı hesaplamak, permütasyonlar altında aldığı altı değeri listelemek ve dördüncü harmonik noktayı cetvelle kurmak;
- iki doğru arasındaki bir projektif dönüşümü perspektivitelerin bir çarpımı olarak yazmak;
- bir noktası olan gerçek bir koniği $xz = y^2$ normal biçimine getirmek ve onu bir doğruyla parametrelemek;
- bir noktanın kutup doğrusunu bulmak ve Pascal ile Brianchon teoremlerini ispatlamak;
- fotoğrafı çekilmiş bir düzlemi programla düzeltmek ve küçük bir koniğin her altıgeninde Pascal teoremini test etmek.

## Ön koşullar

Bölüm 8'den projektif düzlem $\mathbf{P}^2(F)$, homojen koordinatlar, vektörel çarpımlarla birleştirme ve kesişim (@thm:rpp-join-meet), afin haritalar (@def:rpp-affine-chart) ve dualite (@sec:rpp-duality) gerekir. Bölüm 5'ten afin dönüşümler ve afin geometrinin temel teoremi (@thm:afg-fundamental) gerekir. A2'den kuadratik formlar ve Sylvester'in eylemsizlik yasası (@thm:form-sylvester) gerekir. A3'ten grup etkileri (@def:act-action) ve birinci izomorfizma teoremi (@thm:hom-first-isomorphism) gerekir.
