---
title: Notlar
source: content/G3-curves-and-surfaces/08-geodesics/notes.md
source_hash: "4d4a9a28"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Yüzeyler üzerindeki en kısa çizgiler, Dünya'nın ölçülmesinden doğdu. Johann Bernoulli ve Euler bunları genel yüzeyler üzerinde incelemişti ve Euler onların diferansiyel denklemlerini bulmuştu. 1733'te Clairaut, Paris Akademisi'ne Cassini'nin Paris meridyenine dik olarak çizdiği çizgi üzerine bir bildiri okudu [@clairaut1733]. Ölçmecilerin yönteminin, her yeni kenarın ve bir önceki kenarın uzantısının zemine dik bir düzlemde bulunduğu bir eğri çizdiğini gösterdi. Böyle bir çizgi, noktaları arasındaki en kısa çizgidir ve bir dönel yüzeyde @thm:geo-clairaut ile verilen bağıntıyı sağlar (@exr:geo-clairaut1733).

Gauss'un 1827 tarihli Disquisitiones adlı eseri, en kısa çizgileri yüzeylerin içsel geometrisi için bir araç yaptı [@gauss1827]. 15. maddede, bir noktadan çıkan eşit uzunluktaki en kısa çizgilerin uçlarından geçen çizginin her birini dik açıyla kestiğini ispatlar. Bu, @thm:geo-gauss-lemma ile verilen lemmadır. 19. maddede bu çizgileri ve aralarındaki açıyı koordinat olarak alır, metriği $dp^2 + m^2\,dq^2$ biçiminde yazar ve $k = -m_{pp}/m$ bulur (@exr:geo-gauss1827). 20. maddede bunu en kısa çizgilerden oluşan bir üçgen üzerinde integre eder. Bölüm 9 bunu sürdürür.

1847'de Liouville, kendi dergisinde Theorema Egregium'un bir ispatını yayımladı. Bertrand bu ispatı öğretim için fazla uzun buldu ve 1848'de küçük bir jeodezik çemberin uzunluğunu kullanarak ispatı verdi [@bertrand1848] (@exr:geo-bertrand1848). Aynı ciltte Diguet çemberin uzunluğunu ve alanını hesapladı [@diguet1848], Puiseux da Liouville'e yazdığı bir mektupta üçüncü bir ispat verdi [@puiseux1848]. Ortogonal bir haritada jeodezik eğrilik için @eq:geo-liouville formülü Liouville'indir. Onu, Monge'un Application de l'analyse à la géométrie adlı eserinin beşinci baskısına yazdığı notlarda yayımladı [@liouville1850]. Liouville, bir önceki notun sonunda jeodezik eğrilik adını kendisinin önerdiğini yazar. Bonnet bu adı 1848 tarihli, Journal de l'École Polytechnique'te çıkan makalesinde kullandı [@nabonnand1995, s. 165]. Minding'in sabit eğrilikli yüzeyler hakkındaki teoremi [@minding1839], @sec:geo-polar-curvature içindeki kutupsal koordinatları kullanır.

Kovaryant türev ve paralel taşıma çok daha sonra geldi. Christoffel'in 1869 tarihli sembolleri ve Ricci ile Levi-Civita'nın 1900 tarihli mutlak diferansiyel hesabı formülleri verdi. 1917'de Levi-Civita, bunların genel görelilikteki eğri uzay-zaman için bir vektörün bir eğri boyunca dönmeden taşınmasını anlattığını gördü. Hopf ve Rinow'un 1931 tarihli teoremi, tam bir yüzeyde en kısa eğrilerin ne zaman var olduğunu açıkladı.

## Buradan nereye

Bölüm 9, jeodezik eğriliği kapalı bir eğri boyunca ve $K$'yi eğrinin içindeki bölge üzerinde integre eder. Ortaya çıkan yerel Gauss-Bonnet teoremi, paralel taşımanın bir vektörü döndürdüğü açıyı açıklar (@exr:geo-holonomy). Bölüm 10 teoremi global yapar ve Bölüm 12, Minding teoremini @thm:geo-jacobi-polar ile ispatlar. G8'de kovaryant türev, bir Riemann manifoldunun Levi-Civita koneksiyonu olur ve üstel dönüşüm, Gauss lemması ve Jacobi denklemi her boyutta geçerlidir. Orada Hopf-Rinow teoremi, tam manifoldlarda en kısa jeodezikleri verir. Enerjinin birinci varyasyonu, varyasyonlar hesabının başlangıcıdır ve bir yüzeyin jeodezikleri, serbest bir parçacığın o yüzeydeki yollarıdır.

## Başka kitaplar

[@docarmo2016, Kısım 4-4, 4-6 ve 4-7] bu bölümün konusunu Minding teoremiyle birlikte işler. Kitabın Kısım 5-3'ü Hopf-Rinow teoremini ispatlar. [@pressley2010, Bölüm 9] aynı konuları birçok örnekle verir. Mathlib'de, @exr:geo-lean ile kullanılan iç çarpımın türevi ve Picard-Lindelöf teoremi `IsPicardLindelof` olarak vardır [@mathlib2026]. Bir yüzeyin jeodeziklerini tanımlamaz.
