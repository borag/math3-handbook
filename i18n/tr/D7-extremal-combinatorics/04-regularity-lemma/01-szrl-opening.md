---
title: Uzaktan bakılan bir çizge
source: content/D7-extremal-combinatorics/04-regularity-lemma/01-szrl-opening.md
source_hash: "1cfc0191"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:szrl-opening içindeki çizgeyi sayılarla betimleyelim. $V_1, V_2, V_3$, 20'şer köşeden oluşan üç grup olsun. Satırları $V_i$'nin, sütunları $V_j$'nin olan blokta siyah hücreleri sayarız ve bütün hücrelerin sayısı olan $20 \cdot 20 = 400$'e böleriz.

| | $V_1$ | $V_2$ | $V_3$ |
| --- | --- | --- | --- |
| $V_1$ | 400 hücrede 344, 0.860 | 400 hücrede 207, 0.518 | 400 hücrede 43, 0.108 |
| $V_2$ | 400 hücrede 207, 0.518 | 400 hücrede 50, 0.125 | 400 hücrede 326, 0.815 |
| $V_3$ | 400 hücrede 43, 0.108 | 400 hücrede 326, 0.815 | 400 hücrede 154, 0.385 |

Bütün matrisin siyah hücrelerinin sayısı $344 + 50 + 154 + 2(207 + 43 + 326) = 1700 = 2 \cdot 850$'dir, çünkü her ayrıt iki hücre verir. Tabloda, çizgeyi belirleyen $\binom{60}{2} = 1770$ evet-hayır cevabının yerine altı farklı sayı vardır.

$V_2$'nin ilk 10 köşesini ve $V_3$'ün ilk 10 köşesini alın. $V_2$ ile $V_3$'ün bloğu düzgün dağılmış bir griyse, bu kümeler arasındaki 100 hücrenin yaklaşık 81 ya da 82'si siyahtır. Bu hücrelere bakmadık. Tablo başka sayıları da öngörür. Her gruptan bir tane olmak üzere rastgele üç köşe, yaklaşık $\frac{207}{400} \cdot \frac{326}{400} \cdot \frac{43}{400} \approx 0.0453$ olasılıkla bir üçgen oluşturur. Demek ki her grupta bir köşesi olan yaklaşık $0.0453 \cdot 20^3 \approx 363$ üçgen vardır.

Bu öngörüler tutmayabilir. Yoğunluğu $\frac{1}{2}$ olan bir blokta sol üst dörtte birin ve sağ alt dörtte birin siyah, öteki iki dörtte birin beyaz olduğunu varsayalım. $\frac{1}{2}$ sayısı blok için doğru, dörtte birlerin her biri için yanlıştır. Böyle bir blok düzgün dağılmış bir gri değildir. Bunu düzeltebilir ve iki grubu yarılara ayırabiliriz. O zaman dört yeni bloğun hepsinin yoğunluğu 0 ya da 1 olur ve betimleme kusursuzdur.

Demek ki üç soru vardır.

1. Bir blok ne zaman düzgün dağılmış bir gridir? Cevap, tek bir $\varepsilon$ parametresi olan bir tanımdır ve @sec:szrl-regular-pairs kısmındadır.
2. Bir betimleme kötüyse daha ince bir betimleme işe yarar mı? Ayırmak başka yerlerde yeni kötü bloklar oluşturabilir. İlerlemeyi gösteren bir sayıya ihtiyacımız var. Bu sayı enerjidir ve @sec:szrl-energy kısmındadır.
3. Kaç gruba ihtiyacımız var? Her köşe kendi başına bir grupsa betimleme kusursuzdur, ama çizge kadar uzundur. @sec:szrl-regularity kısmındaki lemma, bütün çizgeler için sınırlı sayıda grubun yettiğini söyler.

Lemma, matrisin küçük bir parçasını kaplayan bazı kötü bloklara izin verir. @sec:szrl-bounds kısmı bu istisnanın gerekli olduğunu gösterir.

::: check chk:szrl-opening
1. Farklı gruplar arasındaki üç sayının hepsi 0.5 olsaydı, @fig:szrl-opening içindeki çizgede her grupta bir köşesi olan kaç üçgen beklerdiniz?
2. Bir çizgenin 40 köşesi vardır ve çizge, $K_{20}$'nin iki ayrık kopyasından oluşur. Onu iki grupla hangi tablo betimler? Tek gruplu tablo ne söyler?
3. Böyle bir tablonun köşegenindeki bir eleman 1 olabilir mi?
:::
