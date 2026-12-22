---
title: Özet
source: content/D3-graph-theory/12-kuratowski/summary.md
source_hash: "c85f7bf5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bağlantılı bir düzlem çizgesinin $G^{*}$ dualinin her yüzde bir köşesi ve her ayrıtı kesen bir ayrıtı vardır. $f$ köşesi, $m$ ayrıtı ve $n$ yüzü vardır. $G$'nin bir köprüsü, $G^{*}$'da bir ilmek verir. $n$ köşeli bir düzlem üçgenlemesinin $3n - 6$ ayrıtı vardır ve $n \ge 4$ için 3-bağlantılıdır.
- $G$, $H$'nin bir altbölüntüsünü içeriyorsa $H$, $G$'nin topolojik minörüdür. $H$, silmeler ve daraltmalarla elde ediliyorsa $H$, $G$'nin minörüdür. Her topolojik minör bir minördür. $K_{3,3}$ için karşıtı da doğrudur ve bir $K_5$ minörü, $K_5$'in ya da $K_{3,3}$'ün bir altbölüntüsünü verir. Düzlemsel çizgeler minör-kapalıdır.
- Kuratowski teoremi: bir çizge ancak ve ancak $K_5$'in ya da $K_{3,3}$'ün hiçbir altbölüntüsünü içermiyorsa düzlemseldir. Thomassen'in ispatı: en küçük karşı örnek 3-bağlantılıdır, $G/e$ 3-bağlantılı olacak şekilde bir $e$ ayrıtı vardır ve $G/e$'nin bir çizimi, bir Kuratowski alt çizgesi ortaya çıkmadıkça $G$'ye genişler. Wagner teoremi aynı önermenin minörlerle söylenişidir.
- Tutte teoremi: 3-bağlantılı bir düzlemsel çizgenin bir yüz döngüsünü dışbükey bir çokgen üzerine yerleştirin ve diğer her köşeyi komşularının ortalamasına koyun. Doğrusal denklem sisteminin tek bir çözümü vardır ve bu çözüm bir dışbükey çizimdir. Buradan Fáry teoremi çıkar: her düzlemsel çizgenin ayrıtları doğru parçası olan bir çizimi vardır.
- Demoucron, Malgrange ve Pertuiset testi, her seferinde bir parçacığın bir yolunu, onu kabul eden bir yüze ekler ve yalnızca bir kabul edilebilir yüzü olan parçacığı tercih eder. Düzlemselliğe polinom zamanda karar verir. Düzlemsel olmama için gerekli olmayan ayrıtları silmek, sertifika olarak bir Kuratowski alt çizgesi bırakır.
- Dört renk teoremi, indirgenebilir konfigürasyonlardan oluşan bir kaçınılmaz küme ile ispatlanır. Yük boşaltma, toplamı $-12$ olan $\deg(v) - 6$ yüklerinden başlar. Wernicke teoremi: en küçük derecesi 5 olan bir üçgenlemenin, uç noktalarının dereceleri 5 ve 5 ya da 5 ve 6 olan bir ayrıtı vardır.
- Bir döndürme sistemi, yüz yürüyüşlerini ve negatif olmayan bir tam sayı olan $g = (2 - n + m - f)/2$ cinsini verir. Cinsi $g \ge 1$ olan çizgeler $H(g)$-boyanabilir ve Ringel ve Youngs teoremi gereğince $K_{H(g)}$ bunun en iyi sonuç olduğunu gösterir. $K_7$ simit üzerinde yer alır.
- Gonthier'nin dört renk teoremi ispatı Coq ile kontrol edilir. Düzlemsel haritaları Euler formülüyle tanımlar ve konfigürasyonları ispatın içinde hesaplayarak kontrol eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G^{*}$ | bir G düzlem çizgesinin duali; G'nin her yüzünde bir köşesi ve G'nin her ayrıtını kesen bir ayrıtı vardır | @sec:kur-plane-graphs |
| $G/e$ | G'nin e ayrıtının daraltılmasıyla elde edilen G/e çizgesi | @sec:kur-kuratowski |
| $\gamma(G)$ | bağlantılı bir G çizgesinin cinsi, G'nin döndürme sistemlerinin en küçük cinsi, gamma(G) diye okunur | @sec:kur-heawood |
| $H(g)$ | g cinsinin Heawood sayısı, (7 + sqrt(1 + 48g))/2 sayısının taban değeri, H(g) diye okunur | @sec:kur-heawood |
