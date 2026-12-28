---
title: "Saçılım grafiğinde ilişki"
source: content/S22-statistics/06-correlation/01-crr-association.md
source_hash: "8f955224"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S14'te değer çiftlerinin [[scatter-plot|saçılım grafiklerini]] çizdik ve bunlardan gözle bir [[trend-line|eğilim doğrusu]] geçirdik. Burada böyle bir grafiğin neyi gösterdiğini sözcüklerle anlatıyoruz. Sonraki kısım bu sözcükleri bir sayıya dönüştürür.

## Değer çiftleri

Bu bölümde veriler $n$ tane $(x_1, y_1), (x_2, y_2), \dots, (x_n, y_n)$ çiftidir. Her çift bir kişiye, güne ya da nesneye aittir. @fig:crr-opening içinde $x_i$, $i$. günün santigrat derece cinsinden en yüksek sıcaklığıdır ve $y_i$, o gün satılan soğuk içecek sayısıdır. $x_1, \dots, x_n$ listesinin ortalaması $\bar{x}$, standart sapması $\sigma_x$'tir. $y_1, \dots, y_n$ listesinin ortalaması $\bar{y}$, standart sapması $\sigma_y$'dir.

Çiftlerin sırası önemli değildir ama eşleşmeleri önemlidir. Günlerin içecek sayılarını karıştırırsak iki liste ortalamalarını ve standart sapmalarını korur, ama grafik tamamen değişir. Korelasyon, iki listenin değil çiftlerin bir özelliğidir.

## Yön

::: definition def:crr-direction (Pozitif ve negatif ilişki)
Birinin büyük değerleri ötekinin büyük değerleriyle, küçük değerleri de küçük değerleriyle birlikte görülüyorsa iki değişkenin **pozitif ilişki**si vardır. Birinin büyük değerleri ötekinin küçük değerleriyle birlikte görülüyorsa iki değişkenin **negatif ilişki**si vardır.
:::

Bir saçılım grafiğinde pozitif ilişki, soldan sağa yükselen bir bulut olarak görünür. Negatif ilişki ise alçalan bir bulut olarak görünür. @fig:crr-opening içindeki sıcaklık ile içecekler arasında pozitif ilişki vardır. Dış sıcaklık ile bir evin kışın ısınmak için yaktığı gaz arasında negatif ilişki vardır: soğuk günlerde ev daha çok yakar.

Tanım, her çift için geçerli bir kuraldan değil, bir eğilimden söz eder. @fig:crr-opening içinde 27 derecelik gün 26 derecelik günden daha sıcaktır, ama dükkân o gün daha az içecek sattı: 130'a karşı 120 içecek. İlişki yine de pozitiftir, çünkü daha sıcak günlerin çoğunda satış daha fazladır.

## Biçim ve güç

Bir grafiğin biçimi, bulutun şeklidir. Birçok bulut bir doğruyu izler. Diğerleri bir eğriyi izler, iki gruba ayrılır ya da hiç şekli yoktur. Bu bölümde bir doğruyu izleyen bulutlara bakıyoruz ve doğruyu ne kadar yakından izlediklerini soruyoruz.

Doğrusal bir ilişkinin gücü, noktaların bir doğruya yakınlığıdır. @fig:crr-strength, örnek verilerle çizilmiş, her biri 30 noktalı dört bulutu gösteriyor. (d) panelinde noktalar yükselen bir doğrunun çevresinde dar bir şeritte yer alır ve ilişki güçlüdür. (c) panelinde şerit geniştir ve ilişki daha zayıftır. (a) paneli oldukça güçlü ve negatiftir. (b) panelinin hiç yönü yoktur.

::: figure fig:crr-strength {fig=s22-crr-strength width=1}
30 noktalı dört bulut (örnek veri). Her panelin altındaki sayı, Kısım 2'deki korelasyon katsayısıdır. Bu sayı 1'e ya da $-1$'e ne kadar yakınsa noktalar bir doğruya o kadar yakındır.
:::

Güçlü bir ilişki tahmin yapmamıza izin verir. 30 derecelik bir günde @fig:crr-opening içindeki dükkân yaklaşık 150 içecek bekleyebilir ve gerçek sayı bundan uzak olmaz. @fig:crr-strength içindeki (c) panelinde $x$'ten yapılan bir tahmin çok daha az güvenilirdir.

::: example ex:crr-describe (Üç betimleme)
Her grafiğin yönünü, biçimini ve gücünü betimleyin.

1. İkinci el bir arabanın yaşı ve fiyatı. Eski arabalar daha ucuzdur ve noktalar soldan sağa hafif bir eğri boyunca alçalır. İlişki negatif ve oldukça güçlüdür.
2. Bir sınıftaki 30 öğrencinin boyu ve kütlesi. Daha uzun öğrenciler daha ağır olma eğilimindedir, ama aynı boydaki iki öğrenci 10 kg farklı olabilir. İlişki pozitif ve doğrusaldır, gücü orta düzeydedir.
3. Bir öğrencinin ayın kaçında doğduğu ve bir matematik sınavındaki puanı. Bulutun yönü yoktur. İlişki yoktur.
:::

::: pitfall pit:crr-scales (Görünüm ölçeklere bağlıdır)
$y$ ölçeğini sıkıştırdığımızda ya da eksenlerin aralığını uzattığımızda aynı noktalar bir doğruya daha yakın görünür. Aynı verinin iki grafiği, güç hakkında iki farklı izlenim verebilir. Gücü, çizime bağlı olmayan bir sayıyla ölçmenin nedenlerinden biri budur.
:::

::: remark rem:crr-two-roles
Birçok grafikte bir değişken ötekini açıklamaya yardım edebilir: sıcaklık satışları açıklamaya yardım edebilir, ama tersi olmaz. O zaman açıklayan değişkeni yatay eksene koyarız. İlişkinin kendisi için roller önemli değildir: sıcak günler yüksek satışlarla, yüksek satışlar da sıcak günlerle birlikte görülür. Sonraki kısımdaki korelasyon katsayısı, $x$ ile $y$'nin yerini değiştirdiğimizde değişmeyecektir.
:::

::: check chk:crr-association
Pozitif ilişki mi, negatif ilişki mi, yoksa hiç ilişki mi beklediğinizi söyleyin. (a) Bir paketin kütlesi ve paketi göndermenin fiyatı. (b) Bir yetişkinin ayakkabı numarası ve yetişkinin ilk adındaki harf sayısı. (c) Sabit bir yolculukta bir arabanın hızı ve yolculuğun sürdüğü süre.
:::
