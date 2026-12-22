---
title: Notlar
source: content/N4-ordinary-differential-equations/08-sturm-liouville/notes.md
source_hash: "af22c099"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Charles Sturm, ikinci mertebeden doğrusal diferansiyel denklemler üzerine yazdığı makaleyi 28 Eylül 1833'te Paris Bilimler Akademisi'nde okudu. Makale 1836'da, Joseph Liouville'in kurduğu derginin ilk cildinde yayımlandı [@sturm1836]. Girişte, ısı ve küçük titreşimler problemlerinin bu tür denklemlere götürdüğü ve bu denklemlerin integralinin nadiren alınabildiği söylenir. Bu yüzden makale, çözümlerin sıfırlarını, işaret değişimlerini ve maksimumlarını doğrudan denklemlerden bulur. Sturm denklemi $\frac{d}{dx}\big( K \frac{dV}{dx} \big) + G V = 0$ biçiminde yazar. Katsayılar bir $m$ parametresine bağlıdır. Başlıca aracı $K \frac{dV}{dx} / V$ oranıdır. Bu oran, @def:strm-pruefer tanımındaki Prüfer açısı için $\cot\theta$ olur. Sturm, $G$ arttığında ya da $K$ azaldığında bu oranın nasıl değiştiğini izler. @exr:strm-sturm-paper alıştırmasında incelenen XII numaralı kısımdaki teorem, karşılaştırma teoremini ve parametre büyürken sıfırların sayısını içerir.

Liouville, fonksiyonların açılımı üzerine yazdığı makaleyi 30 Kasım 1835'te sundu ve makale aynı ciltte yayımlandı [@liouville1836]. Liouville işe, öz ısısı $g$, iletkenliği $k$ ve yayma katsayısı $l$ noktadan noktaya değişen bir çubuktaki ısıdan başlar. Her uçta Robin türünden bir koşul vardır. Değişkenlerine ayırma, $V$ fonksiyonları için özdeğer problemine götürür ve Liouville keyfî bir başlangıç sıcaklığını bu fonksiyonlarla açar. Sturm'un kökler ve sıfırlar üzerindeki sonuçlarını ve @eq:strm-green eşitliğinin simetrisinden çıkan ortogonalliği kullanır. @exr:strm-liouville-paper alıştırması ilk kısmı okur. @exr:strm-liouville alıştırmasındaki değişken değiştirme, problemi $p = w = 1$ olan bir probleme dönüştürür ve Liouville'in adını taşır.

@thm:strm-expansion teoremindeki tamlık ispatı David Hilbert'e dayanır. Hilbert 1904'ten 1910'a kadar doğrusal integral denklemleri üzerine altı bildiri yayımladı [@hilbert1904]. İlki, sürekli simetrik çekirdekli bir integral denkleminin gerçek özdeğerleri olduğunu ve fonksiyonları kendi özfonksiyonlarıyla açtığını ispatlar. Sonraki bildiriler bunu sınır değer problemlerinin Green fonksiyonlarına uygular. Böylece Sturm ve Liouville'in problemleri, @prop:strm-green-compact önermesindeki gibi, kompakt simetrik operatörler için problemlere dönüşür.

Heinz Prüfer 1926'da çözümü kutupsal biçimde yazdı: $y = \rho \sin\theta$ ve $p y' = \rho \cos\theta$. Böylece açı, kendine ait birinci mertebeden @eq:strm-pruefer denklemini sağlar [@pruefer1926]. Prüfer bu açıyla düzgün bir problemin özdeğerlerini, özfonksiyonların sıfır sayısını ve sürekli fonksiyonların bu özfonksiyonlarla açılımını türetti. Açı bugün salınım teorisi için ve özdeğerleri sayan sayısal yöntemler için standart araçtır.

Richard Courant 1920'de diferansiyel operatörlerin özdeğerlerini @eq:strm-minmax min-max ilkesiyle karakterize etti. Bu ilkeyi farklı bölgelerin ve farklı katsayıların özdeğerlerini karşılaştırmak için kullandı [@courant1920]. Lord Rayleigh, 1870'lerde ses teorisi üzerine kitabında titreşen sistemlerin perdesini tahmin etmek için @eq:strm-rayleigh bölümünü deneme fonksiyonlarıyla kullanmıştı.

## Buradan nereye

N7, Hilbert uzayındaki kompakt öz-eşlenik operatörler için spektral teoremi ispatlar. @thm:strm-expansion bunun somut bir örneğidir. N7 ayrıca Rayleigh bölümünü ve min-max ilkesini bu çerçevede ele alır. N8, $-y'' = \lambda y$ için açılım olan Fourier serilerini, her noktadaki yakınsamalarıyla birlikte ele alır. Buradaki teori noktasal yakınsamayı yalnızca pürüzsüz fonksiyonlar için verir. N9, ısı, dalga ve Laplace denklemlerini düzlemdeki ve uzaydaki bölgelerde değişkenlerine ayırır. Ayrılan denklemler Sturm-Liouville problemleridir ve çoğu zaman Bessel ve Legendre denklemleri gibi tekil problemlerdir. Orada Courant'ın ilkesi farklı bölgelerin özdeğerlerini karşılaştırır ve @eq:strm-weyl formülündeki Weyl yasası, Laplace operatörünün bir sınırın altındaki özdeğerlerinin sayısı için bir yasaya dönüşür. N10, Prüfer dönüşümündeki gibi bir açının dönmesini çember ve simit üzerindeki akışlar için kullanır. N23, Bessel, Legendre, Hermite ve Laguerre özel fonksiyonlarını, tekil problemlerin özfonksiyonları olarak sıfırlarıyla ve ortogonalliğiyle birlikte geliştirir. C1, özdeğerlerin atış ve sonlu farklar yöntemleriyle sayısal hesabını, @exr:strm-compute alıştırmasındaki deneyin düşündürdüğü hata sınırlarıyla birlikte ele alır.

## Başka kitaplar

[@teschl2012, Bölüm 5], Sturm-Liouville problemlerini kompakt simetrik operatörler çerçevesinde ele alır. Kısım 5.3 ve 5.4 düzgün problemleri Green fonksiyonlarıyla ve özfonksiyon açılımlarıyla verir. Kısım 5.5 Prüfer açısıyla salınım teorisini verir. Kısım 5.6 periyodik problemleri ele alır. Bu bölüm periyodik problemlere yalnızca @exr:strm-periodic alıştırmasında değinir.

Mathlib'de Sturm-Liouville teorisi ve salınım teoremleri yoktur. Mathlib'de bir iç çarpım uzayındaki sürekli doğrusal dönüşümün Rayleigh bölümü, `ContinuousLinearMap.rayleighQuotient`, vardır. Ayrıca bu bölümün bir küre üzerinde maksimum ya da minimum aldığı bir noktanın özvektör olduğu da ispatlanmıştır: `IsSelfAdjoint.hasEigenvector_of_isMaxOn` ve `IsSelfAdjoint.hasEigenvector_of_isMinOn`. Bunlar @thm:strm-expansion için kullanılan akıl yürütmenin soyut biçimidir. @exr:strm-lean alıştırmasındaki türevler `HasDerivAt.sin`, `HasDerivAt.cos` ve `HasDerivAt.const_mul` kullanır [@mathlib2026].
