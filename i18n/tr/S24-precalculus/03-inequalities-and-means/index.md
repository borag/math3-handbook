---
title: "Eşitsizlikler: mutlak değerler ve ortalamalar eşitsizliği"
source: content/S24-precalculus/03-inequalities-and-means/index.md
source_hash: "9f7be742"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

20 metre uzunluğunda bir ip, yerde bir dikdörtgen çizer. Kenarlar 1 ve 9 ise alan 9 metrekaredir. Kenarlar 2 ve 8 ise alan 16, 3 ve 7 ise 21, 4 ve 6 ise 24, 5 ve 5 ise 25 olur. Alanlar kareye doğru büyür. Ama kenarların doğal sayı olması gerekmez. 4.9 ve 5.1 kenarları ya da kimsenin denemediği başka kenarlar 25'ten fazla verebilir mi? Bir tablo bunu çözemez, çünkü sonsuz sayıda dikdörtgen vardır. Hepsi için aynı anda geçerli olan bir ispata ihtiyacımız var.

::: figure fig:ieq-opening {fig=s24-ieq-opening width=0.95}
Çevre uzunluğu 20 olan dikdörtgenler. Solda: 2'ye 8, 5'e 5 ve 8'e 2 dikdörtgenleri tek bir köşeden çizilmiştir. Uzak köşeleri $x + y = 10$ doğrusu üzerindedir ve karenin (taralı) alanı 25'tir. Sağda: $A = x(10 - x)$ alanı, $x$ kenarına göre çizilmiştir. Noktalar kenarları doğal sayı olan dikdörtgenlerdir ve eğrinin tepesi $(5, 25)$ noktasındadır.
:::

@fig:ieq-opening soruyu iki biçimde gösteriyor. Bu bölüm, çevre uzunluğu 20 olan hiçbir dikdörtgenin kareyi geçemediğini ispatlar ve çok daha fazlasını da ispatlar. Bir eşitsizlik, sonsuz sayıda sayı hakkında aynı anda söylenmiş bir ifadedir. Bu bölüm de böyle ifadeleri ispatlayan araçları bir araya getirir: sıralama kuralları, mutlak değerler, üçgen eşitsizliği ve ortalamalar eşitsizliği. Bölüm 8 ile 12 arasında bu araçlar, bir sayının hedefine ne kadar yakın olduğunu söyler ve bu, analizin dilidir.

::: note {for=teachers}
@sec:ieq-rules, sıralama kurallarını tek bir fikirden, yani $a < b$ ifadesinin $b - a > 0$ demek olmasından ispatlar ve bunları toplamları, farkları, çarpımları ve bölümleri tahmin etmek için kullanır. @sec:ieq-absolute, $|x - a| < r$ ifadesini bir uzaklık olarak okur ve bir ya da iki mutlak değer içeren eşitsizlikleri çözer. @sec:ieq-triangle, $|a + b| \le |a| + |b|$ eşitsizliğini ispatlar ve $x$ sayısı 2'ye yakınken $|x^2 - 4|$ ifadesini sınırlamak için kullanır. Bu, limitlerin ihtiyaç duyduğu türden ilk tahmindir. @sec:ieq-am-gm, ortalamalar eşitsizliğini iki, üç ve dört sayı için iki resimle ispatlar. @sec:ieq-optimize, en büyük kutuyu, en ucuz konserve kutusunu ve en kısa çiti grafik çizmeden bulur. Sık yapılan hatalar, iki eşitsizliği birbirinden çıkarmak ve işareti bilinmeyen bir ifadeyle çarpmaktır. Öğrenciler ayrıca iki parçaya ayrılan bir eşitsizlik için $-2 > x + 1 > 2$ yazar ve çarpım sabit değilken ortalamalar eşitsizliğini kullanır. Öğrencilerden her seferinde eşitlik durumunu isteyin: bir sınırın erişilebilir olup olmadığını gösterir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. eşitsizlikleri toplama, çarpma, karesini alma ve tersini alma kurallarını ispatlamak ve bunları bir ifadeyi tahmin etmek için kullanmak;
2. bir ya da iki mutlak değer içeren eşitsizlikleri çözmek ve bir aralığı $|x - c| \le r$ biçiminde yazmak;
3. $|a + b| \le |a| + |b|$ üçgen eşitsizliğini ve ters biçimini ispatlamak ve bunları bir noktanın yakınında bir ifadeyi sınırlamak için kullanmak;
4. iki, üç ve dört sayı için ortalamalar eşitsizliğini ispatlamak ve eşitliğin ne zaman geçerli olduğunu söylemek;
5. bir niceliğin en büyük ya da en küçük değerini grafik çizmeden ortalamalar eşitsizliğiyle bulmak.

## Başlamadan önce

S11'den [[inequality|eşitsizlikler]], [[linear-inequality|birinci dereceden eşitsizlikler]] ve [[double-inequality|çift taraflı eşitsizlikler]] gerekir. S10'dan bir uzaklık olarak [[absolute-value-as-distance|mutlak değer]], S12'den de [[square-root|karekök]] ve bir üçgenin kenarları için [[triangle-inequality|üçgen eşitsizliği]] gerekir. S15'ten @sec:mm-fences kısmındaki çit problemleri gerekir. S17'den [[absolute-value-function|mutlak değer fonksiyonu]], [[interval-of-numbers|aralıklar]], [[sign-chart|işaret tabloları]], [[equivalent-inequalities|denk eşitsizlikler]] ve [[geometric-mean|geometrik ortalama]] gerekir. @sec:new-from-old içinden, @sec:nfo-sums-products kısmındaki $x + \frac{1}{x}$ toplamı gerekir.
