---
title: Kutu grafiği çizmek
source: content/S13-data-and-chance/05-box-plots/02-box-draw.md
source_hash: "678b879f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beş sayıdan oluşan bir liste kısadır ama bir resim daha çabuk okunur. @fig:box-build içindeki gibi, beş sayı özetini bir ölçeğin üstüne çizeriz. Verinin ortadaki yarısı bir kutu olur, alttaki ve üstteki çeyrekler de iki çizgi olur.

::: figure fig:box-build {fig=s13-box-build width=1}
11 öğrencinin okuduğu kitaplar. Altta: nokta grafiği. Üstte: aynı ölçekte, 2, 5, 8, 12, 21 beş sayı özetinden çizilen kutu grafiği.
:::

## Kutu ve bıyıklar

::: definition def:box-plot (Kutu grafiği) {lean="none: a school picture of the five-number summary above a scale"}
Nicel verinin **kutu grafiği**, beş sayı özetinden bir ölçeğin üstüne çizilir. $Q_1$'den $Q_3$'e bir kutu çizilir ve kutunun içinden ortancanın olduğu yerde bir çizgi geçer. Kutunun uçlarından en küçük değere ve en büyük değere giden iki çizgiye bıyık denir.
:::

Kutu grafiğine kutu-bıyık grafiği de denir. Bu kitaptaki gibi ölçeğin boyunca uzanabilir ya da bir ölçeğin yanında dik durabilir.

::: example ex:box-draw (Kitapların kutu grafiğini çizmek)
@ex:box-books içindeki kitapların kutu grafiğini çizin.

Adım 1. Beş sayı özeti 2, 5, 8, 12, 21'dir.

Adım 2. Bütün değerleri kapsayan, 0'dan 24'e kadar eşit adımlı bir ölçek çizin.

Adım 3. Ölçeğin üstüne 5'ten 12'ye bir kutu çizin ve kutunun içinden 8'de bir çizgi geçirin.

Adım 4. 2'den kutunun sol ucuna bir bıyık, kutunun sağ ucundan 21'e bir bıyık çizin. Ölçeğe bir ad verin: bir yılda okunan kitaplar.
:::

## Kutu grafiğini okumak

Bir kutu grafiğinin dört parçası sol bıyık, kutunun iki parçası ve sağ bıyıktır. Her parça verinin yaklaşık dörtte birini içerir. Kutu verinin yaklaşık yarısını, yani ortadaki yarısını içerir. Kutunun uzunluğu çeyrekler açıklığıdır. Bir bıyığın ucundan ötekinin ucuna kadar bütün grafik, açıklık kadar uzundur.

Parçaların uzunlukları farklı olabilir. @fig:box-build içinde 12'den 21'e uzanan sağ bıyık, 2'den 5'e uzanan sol bıyıktan daha uzundur. İki bıyık da öğrencilerin yaklaşık dörtte birini gösterir. Uzun bıyık, üstteki çeyreğin değerlerinin 12 ile 21 kitap arasına yayılmış olduğunu söyler. Kısa bıyık, alttaki çeyreğin değerlerinin birbirine yakın olduğunu söyler. Sağ parçası uzun olan bir kutu grafiği, sağa [[skewed-data|çarpık]] bir veriyi gösterir.

::: example ex:box-not-bar (Örnek olmayan bir durum: aritmetik ortalama için bir sütun)
Sam, 0'dan 9.2'ye, yani kitapların aritmetik ortalamasına kadar tek bir sütun çiziyor. Bu sütun merkezi gösterir ama yayılım hakkında hiçbir şey göstermez. Çeyrekleri, en küçük değeri ya da en büyük değeri göstermez. Bu, tek bir sayı için bir sütundur, bir kutu grafiği değildir.
:::

Bir kutu grafiği yalnızca beş sayıyı sakladığı için kısadır. Verinin geri kalanı kaybolur. Bu yüzden farklı veriler aynı resmi verebilir.

::: proposition prop:box-same-plot (Farklı veriler, aynı kutu grafiği)
Aynı kutu grafiğine sahip iki farklı veri kümesi vardır.
:::

::: proof
@fig:box-same, 11 değerli iki veri kümesini gösteriyor. A verisi 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10; B verisi 0, 2, 2, 2, 2, 5, 8, 8, 8, 8, 10'dur. İkisinin de en küçük değeri 0, altıncı sıradaki ortancası 5 ve en büyük değeri 10'dur. A'nın alt yarısı 0, 1, 2, 3, 4, B'nin alt yarısı 0, 2, 2, 2, 2'dir, bu yüzden ikisinde de $Q_1 = 2$ olur. A'nın üst yarısı 6, 7, 8, 9, 10, B'nin üst yarısı 8, 8, 8, 8, 10'dur, bu yüzden ikisinde de $Q_3 = 8$ olur. Beş sayı özetleri eşittir, dolayısıyla kutu grafikleri de eşittir.
:::

::: figure fig:box-same {fig=s13-box-same width=1}
A verisinin ve B verisinin nokta grafikleri farklıdır ama beş sayı özetleri aynıdır: 0, 2, 5, 8, 10. Bu yüzden kutu grafikleri de aynıdır.
:::

A verisi eşit biçimde dağılmıştır, B verisi ise 2'de ve 8'de olmak üzere iki yığın oluşturur. Kutu grafiği bunu göremez. Biçim önemliyse bir nokta grafiği ya da bir histogram da çizin.

::: pitfall pit:box-long-part (Daha uzun bir parça daha çok değer içermez)
Eren, kitapların uzun sağ bıyığını görüyor ve “Çoğu öğrenci 12 ile 21 arasında kitap okudu.” diyor. Bu yanlıştır. Dört parçanın her biri, uzunluğu ne olursa olsun, öğrencilerin yaklaşık dörtte birini içerir. Uzun bir parça değerlerinin yayılmış olduğunu, kısa bir parça ise değerlerin birbirine yakın olduğunu gösterir.
:::

::: check chk:box-plots
1. Bir kutu grafiğinin bıyıkları 12'den 20'ye ve 35'ten 50'ye uzanıyor. Kutusu 20'den 35'e uzanıyor ve ortanca 26'da. Beş sayı özetini ve çeyrekler açıklığını yazın.
2. 1\. sorudaki kutu grafiğinde değerlerin yaklaşık kaçta kaçı 12 ile 20 arasındadır? Yaklaşık kaçta kaçı 20 ile 50 arasındadır?
3. Bir kutu grafiğinin sağ bıyığı sol bıyığının üç katı uzunluğunda. Sağ bıyıkta daha çok değer var mıdır?
4. Tepe değeri bir kutu grafiğinden okuyabilir misiniz? @fig:box-same ile deneyin.
:::
