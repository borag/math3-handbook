---
title: Notlar
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/notes.md
source_hash: "b5d98e01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bölümün en eski sonucu, dışbükey bir çokyüzlünün açı eksikliklerinin toplamının sekiz dik açıya, yani bizim birimlerimizle $4\pi$'ye eşit olduğunu söyleyen Descartes teoremidir (@thm:ggb-descartes). Bu teorem, 1630 dolaylarından kalma, katıların elemanları hakkındaki kısa bir el yazmasında yer alır. El yazması kaybolmuştur. Leibniz'in 1676'da Paris'te çıkardığı bir kopyadan bilinir. Bu kopya on dokuzuncu yüzyılda bulunmuş ve basılmıştır. Federico'nun kitabında metin, bir çeviri ve bir yorum vardır [@federico1982]. Descartes'ta ayrıca köşelerin, yüzlerin ve düzlem açıların sayıları arasında bir bağıntı da vardır. Bu bağıntı özenle okunursa $V - E + F = 2$ verir. Descartes ayrıtlara ad vermemiş ve formülü bu biçimde yazmamıştır.

Euler, $V - E + F = 2$ formülünü 1750'de Goldbach'a yazdığı bir mektupta ileri sürdü ve Elementa doctrinae solidorum adlı yapıtında yayımladı [@euler1758]. Ayrıtlar onun kendi buluşudur: onlara acies der ve onları ilk sayan odur. Aynı ciltteki ikinci bir makale, formülü çokyüzlünün köşelerini birer birer keserek ispatlamaya çalışır ve bu ispatta boşluklar vardır. İlk tam ispatı Legendre, Éléments de géométrie adlı kitabında verdi [@legendre1794]. Legendre çokyüzlüyü iç bir noktadan küreye izdüşürür ve küresel çokgenlerin alanlarını toplar, tıpkı @thm:ggb-euler-polyhedra içinde yapıldığı gibi. Richeson'ın kitabı formülün ve onun pek çok ispatının uzun hikâyesini anlatır [@richeson2008].

Gauss 1827'de bir geodezik üçgenin açılarının toplamının $\pi$ artı integral eğriliğine eşit olduğunu ispatladı. Bonnet, 1848 tarihli yüzeylerin genel teorisi üzerine yazdığı makalede, bir yüzey üzerindeki eğrinin geodezik eğriliğini tanıttı ve teoremi daire tipindeki her bölgeye genişletti [@bonnet1848]. Bu, önceki bölümdeki yerel teoremdir. Kompakt bir yüzey için olan biçim, yani @thm:ggb-gauss-bonnet, bir yüzeyin Euler karakteristiğini gerektirir ve yüzyılın ilerleyen yıllarında ortaya çıktı.

Möbius 1863'te, uzaydaki her kapalı yönlendirilebilir yüzeyin, onun temel ilişki dediği bir ilişkiyle, kulplu bir küreye bağlı olduğunu gösterdi [@mobius1863]. Sınıflandırmanın bugünkü ölçütlere uyan ispatları üçgenlemeleri kullanır. Radó 1925'te her yüzeyin bir üçgenlemesi olduğunu ispatladı [@rado1925].

Poincaré, diferansiyel denklemlerle tanımlanan eğriler üzerine yazdığı makalenin üçüncü kısmında [@poincare1885], cinsi $p$ olan kapalı bir yüzey üzerindeki bir vektör alanının sıfırlarını inceledi. Düğümlerin, odakların ve eyerlerin $N + F - C = 2 - 2p$ bağıntısını sağladığını ispatladı (@exr:ggb-poincare1885). Hopf, teoremi her boyuttaki manifoldlara genişletti [@hopf1927]: bir vektör alanının indekslerinin toplamı Euler karakteristiğine eşittir (@exr:ggb-hopf1927). @thm:ggb-poincare-hopf teoreminin iki ismi birden taşımasının nedeni budur.

## Buradan nereye

G5 cildi (Cebirsel Topoloji), kompakt bir yüzeyin Euler karakteristiğinin pürüzsüz yapıya bağlı olmadığını ispatlar, onu her sonlu hücre kompleksi için tanımlar ve bu bölümün yalnızca ifade ettiği kompakt yüzeylerin sınıflandırmasını ispatlar. G8 cildi (Riemann Geometrisi), Gauss-Bonnet teoremini yalnızca $\mathbb{R}^3$ içindeki yüzeyler için değil, herhangi bir Riemann metriği olan kompakt yüzeyler için ispatlar ve onu karşılaştırma teoremlerinde kullanır. G11 cildi (Karakteristik Sınıflar), Chern ile Gauss ve Bonnet'nin teoremini ispatlar: çift boyutlu, kompakt, yönlendirilmiş bir Riemann manifoldunda, eğrilikteki bir polinomun integrali Euler karakteristiğinin bir katıdır. D1 cildinin Bölüm 13'ü Euler formülünü düzlem çizgeleri için ispatlar. D3 cildinin Bölüm 12'si ise bir çizgenin cinsini tanımlamak için bir yüzeyin Euler karakteristiğini kullanır. Geometri işlemede, @sec:ggb-discrete kısmındaki ayrık teorem, bir ağın kapalı olduğunu kontrol etmek ve cinsini bulmak için kullanılır.

## Başka kitaplar

[@docarmo2016, Kısım 4-5] yerel ve global Gauss-Bonnet teoremini, regüler bölgeleri, üçgenlemeleri ve Euler karakteristiğini, ayrıca bir vektör alanının indeksini ve Poincaré teoremini içerir. Üçgenlemelerin varlığını ve sınıflandırmayı, bu bölümün yaptığı gibi, ispatsız ifade eder. [@pressley2010, Bölüm 13] basit kapalı eğriler ve eğrisel çokgenler için Gauss-Bonnet teoremini, kompakt bir yüzeyin Euler sayısını, holonomiyi ve vektör alanlarının tekil noktalarını içerir. [@richeson2008], Descartes'tan çağdaş topolojiye Euler formülünün tarihidir ve pek çok ispat içerir. Mathlib'de cebirin temel teoremi `Complex.exists_root` olarak vardır ve @exr:ggb-index-power bunu indekslerle ispatlar [@mathlib2026]. Orada yüzeylerin üçgenlemelerini, bir yüzeyin Euler karakteristiğini, Gauss-Bonnet teoremini ve tüylü top teoremini bulamadık.
