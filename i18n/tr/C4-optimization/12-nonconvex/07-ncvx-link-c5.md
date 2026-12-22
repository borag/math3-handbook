---
title: "Bağlantı: sonraki ciltlerde optimizasyon"
source: content/C4-optimization/12-nonconvex/07-ncvx-link-c5.md
source_hash: "1b147622"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cildin bu son kısmı ileriye bakar. C4'teki hiçbir şey ona dayanmaz.

## Bu cildin yöntemleri nereye gidiyor {#sec:ncvx-link-forward link=C5}

### Veri analizi

C5 Veri Analizi cildi bu cildin yöntemlerini araç olarak kullanır. Oradaki temel bileşenler analizi @sec:ncvx-benign kısmının problemidir. Önde gelen [[principal-direction|temel doğrultular]] izdüşürülen verinin varyansını en büyük yapar ve [[eckart-young-mirsky-theorem|Eckart-Young-Mirsky teoremi]] (@thm:eym-mirsky-approximation) düşük ranklı en iyi yaklaşımı, yani @eq:ncvx-factorization fonksiyonunun minimumunu verir. C5, doğrusal modelleri, @prop:ncvx-least-squares-pl önermesinin problemi olan en küçük karelerle uydurur ve ridge regresyonu ile lasso için Bölüm 10'un cezalarını ekler. Lojistik regresyon, pürüzsüz dışbükey bir kaybı Bölüm 6 ve 8'in yöntemleriyle minimize eder, destek vektör makineleri ise dışbükey bir kuadratik programı Bölüm 4'ün dualitesi aracılığıyla çözer.

### Kombinatoryal optimizasyon

Henüz yazılmamış olan C7 Kombinatoryal Optimizasyon cildi, @eq:ncvx-integer-program içindeki gibi değişkenlerin tam sayı olmasının gerektiği tam sayılı programlamayı ele alacak. Ana aracı @sec:ncvx-hard kısmının aracı olacak: bir doğrusal program olan gevşetmeyi Bölüm 5 ve 9'un yöntemleriyle çözmek ve değerini bir sınır olarak kullanmak. Kesen düzlemler, her tam sayı noktasının sağladığı ama kesirli optimumun sağlamadığı doğrusal eşitsizlikler ekler. İki parçalı çizgelerin geliş matrisleri için gevşetmenin her köşesi bir tam sayı noktasıdır ve Bölüm 5'in dualitesi Kőnig ve Menger teoremlerini ve en büyük akış en küçük kesim teoremini verir.

### Dışbükey analiz, makine öğrenmesi ve kontrol

Sonraki ciltlerden üçü daha henüz yazılmamıştır; onları yalnızca adlarıyla anıyoruz. C17 Dışbükey Analiz, Bölüm 2 ve 4'ün eşleniğini, alt diferansiyelini ve dualitesini, Bölüm 10'un proksimal yöntemlerinin arkasındaki monoton operatörler teorisiyle birlikte, sonsuz boyutta ele alır. C12 Makine Öğreniminin Matematiği bu bölümün dışbükey olmayan problemlerinden başlar: sinir ağlarının eğitimi, eyer noktalarının ve iyi huylu problemlerin rolü ve stokastik gradyan yöntemlerinin hızları. C24 Kontrol Teorisi, bilinmeyenin zamanın bir fonksiyonu olduğu, yörüngeler üzerindeki optimizasyon problemlerini çözer.

### Bu cildin ele almadıkları

Optimizasyonun dört konusu C4'ün dışındadır. Tam sayılı programlama gelecekteki C7'ye bırakılmıştır. Varyasyonlar hesabı, birinci mertebe koşulu Euler-Lagrange denklemi olmak üzere, bir fonksiyonlar uzayı üzerinde bir fonksiyoneli minimize eder. Optimal kontrol, Pontryagin'in maksimum ilkesi ve Bellman denklemiyle, bir dinamik sistem ekler; bu, gelecekteki C24'ün konusudur. Nelder ve Mead yöntemi gibi türevsiz yöntemler, Piyavskii algoritmasının yaptığı gibi, $f$'nin yalnızca değerlerini kullanır.
