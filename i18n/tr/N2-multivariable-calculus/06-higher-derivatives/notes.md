---
title: Notlar
source: content/N2-multivariable-calculus/06-higher-derivatives/notes.md
source_hash: "6fc9bf91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Euler ve Clairaut, 1740 civarında eğri aileleri ve diferansiyel formlar üzerine çalışmalarında $f_{xy} = f_{yx}$ eşitliğini kullandılar. Onların ve sonraki birçok kişinin akıl yürütmeleri, @thm:schwarz teoreminin zor kısmı olan iki limitin yer değiştirmesini kendiliğinden doğru kabul etti. Hermann Amandus Schwarz 1873'te açık bir varsayımla, yani bir karışık kısmi türevin sürekliliğiyle bir ispat verdi [@schwarz1873]. Giuseppe Peano'nun birçok eklemeyle yayına hazırladığı 1884 tarihli Genocchi analizinde Peano, @ex:hder-peano-counterexample türünden bir örnekle bir varsayımın gerekli olduğunu gösterdi [@genocchi1884].

Laplace, 1780'lerde kütle çekim potansiyeli için $\Delta u = 0$ denklemini kullandı. Gauss, 1840 tarihli bir makalede bu tür potansiyellerin teorisini kurdu [@gauss1840]. Kütlelerden arınmış bir bölgede potansiyelin her kürenin üzerindeki değerlerinin ortalaması olduğunu ve orada ne maksimumu ne de minimumu bulunduğunu ispatladı. Bunlar, @exr:hder-mean-value-property alıştırmasındaki ortalama değer özelliği ve @exr:hder-maximum-principle alıştırmasındaki maksimum ilkesidir. “Harmonik fonksiyon” adı daha sonra, on dokuzuncu yüzyılda ortaya çıktı.

Çoklu indislerle yazım, yirminci yüzyılda kısmi diferansiyel denklemler teorisiyle birlikte yaygınlaştı. Bu yazım, $n$ değişkenli Taylor formülünü, $k$ yerine $\alpha$ konmuş tek değişkenli formüle dönüştürür.

## Buradan nereye

Bölüm 7, kritik noktaları sınıflandırmak için ikinci mertebeden Taylor formülünü kullanır: $\nabla f = \mathbf{0}$ olan bir noktada, @fig:hder-hessian-shapes içindeki resimde olduğu gibi, Hesse matrisi çoğu durumda minimum, maksimum ve eyer arasında karar verir. Bölüm 8, ters fonksiyon ve kapalı fonksiyon teoremleri için $C^1$ ve $C^k$ sınıfından dönüşümlere ihtiyaç duyar. Laplace operatörü, $\int \Delta u = \int \nabla u \cdot \mathbf{n}$ eşitliğini veren Gauss teoremiyle Bölüm 15'te, ısı, dalga ve Laplace denklemleriyle de diferansiyel denklemler ciltlerinde yeniden karşımıza çıkar. Beş nokta formülü, bu denklemler için sayısal yöntemlerin başlangıcıdır.

## Başka kitaplar

[@spivak1965, Bölüm 2], ikinci türevlerin simetrisini burada olduğu gibi çift fark ile ispatlar. [@rudin1976, Bölüm 9], Schwarz teoremini daha zayıf varsayımlarla ifade eder ve $C^k$ sınıfından dönüşümler için Taylor formülünü verir. [@hubbard2015, Bölüm 3], çok değişkenli Taylor polinomlarını çoklu indislerle ve birçok örnekle işler. [@axler2001], harmonik fonksiyonlara kısa ve okunaklı bir giriştir ve başında ortalama değer özelliği ile maksimum ilkesi bulunur. [@evans2010, Bölüm 2], bir kısmi diferansiyel denklemler dersinin parçası olarak $\mathbb{R}^n$ içindeki Laplace denklemi için aynı sonuçları ispatlar.
