---
title: Veriyi gruplamak
source: content/S13-data-and-chance/02-dot-plots-histograms/03-dph-intervals.md
source_hash: "1fb5cae2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo'nun 30 boyu 136 cm ile 171 cm arasında değişiyor ve hemen her boy birbirinden farklı. Bu boyların nokta grafiği uzun ve yassı olur, sütunlarında bir ya da iki nokta bulunur. Biçimi görmek için Leo sayı doğrusunu 5 cm uzunluğunda eşit parçalara kesiyor ve her parçadaki boyları sayıyor. @fig:dph-intervals noktaları ve kesimleri gösteriyor.

::: figure fig:dph-intervals {fig=s13-dph-intervals width=1}
30 boyun nokta grafiği, 5 cm'lik aralıklara bölünmüş hâlde. Her aralığın üstündeki sayı, o aralıktaki değerlerin sayısıdır. 150 cm gibi bir kesim noktasındaki boy, sağındaki aralığa girer.
:::

## Grup aralıkları

::: definition def:dph-interval (Grup aralığı ve gruplandırılmış sıklık tablosu) {lean="none: the school names for a half-open interval of values used to group numerical data and for the table of the counts in such intervals"}
Sayı doğrusunun $a$ değerinden $b$ değerine kadar olan, $a$'yı içeren ama $b$'yi içermeyen bir parçasına **grup aralığı** denir. Onu “$a$'dan $b$'nin altına kadar” diye yazarız. Aralığın genişliği $b - a$'dır. Birbirini izleyen grup aralıklarını ve her aralık için içindeki veri değerlerinin sayısını listeleyen tabloya **gruplandırılmış sıklık tablosu** denir.
:::

Neden “$b$'nin altına kadar”? 150 cm'lik bir boy iki aralığa değil, tek bir aralığa girmelidir. “Sol uç içeride, sağ uç dışarıda” kuralıyla 150, 150'den 155'in altına kadar olan aralığa girer; 145'ten 150'nin altına kadar olan aralığa girmez.

::: proposition prop:dph-one (Her değer tam olarak bir aralığa düşer)
$a$'dan başlayan $w$ genişliğindeki grup aralıklarını alın: $a$'dan $a + w$'nin altına kadar, $a + w$'den $a + 2w$'nin altına kadar ve böyle devam ederek $a + K \times w$'de biten aralığa kadar. $a \leq v < a + K \times w$ olan her $v$ değeri bu aralıklardan tam birinin içindedir.
:::

::: proof
0'dan başlayarak sayılan $k$ numaralı aralık, $a + k \times w$'den $a + (k + 1) \times w$'nin altına kadar gider. $v$ değeri, tam olarak $k \times w \leq v - a < (k + 1) \times w$ olduğunda, yani $k \leq \dfrac{v - a}{w} < k + 1$ olduğunda bu aralığın içindedir. 0 ile $K$ arasındaki bir sayı için bu özelliği sağlayan tam olarak bir $k$ doğal sayısı vardır: $\dfrac{v - a}{w}$ sayısının tam kısmı. Demek ki $v$ tam olarak bir aralığın içindedir.
:::

Böylece, Bölüm 1'deki gibi, aralıklar bütün veriyi kapsadığında gruplandırılmış sıklık tablosunun sıklıklarının toplamı veri değerlerinin sayısına eşittir.

İspat, bir değerin aralığını bulmak için hızlı bir yol da verir. $v = 157$, $a = 135$ ve $w = 5$ için: $\dfrac{157 - 135}{5} = 4.4$, yani $k = 4$ ve 157, $135 + 20 = 155$'ten 160'ın altına kadar olan aralıktadır.

::: example ex:dph-table (Leo'nun gruplandırılmış sıklık tablosu)
30 boyun gruplandırılmış sıklık tablosunu 5 cm'lik aralıklarla yapın.

Adım 1. En kısa boy 136, en uzun boy 171'dir. Aralıklar 5'in katlarından başlasın ve bütün veriyi kapsasın diye 135'ten başlayıp 175'te bitirin.

Adım 2. Her aralıktaki boyları @fig:dph-intervals üzerinden sayın. 135'ten 140'ın altına kadar: 2. 140'tan 145'in altına kadar: 3. Sonra 7, 8, 4, 3, 2 ve 1.

Adım 3. Kontrol edin: $2 + 3 + 7 + 8 + 4 + 3 + 2 + 1 = 30$.
:::

Gruplandırılmış bir tablo bazı bilgileri kaybeder. Tablodan 8 öğrencinin boyunun 150 cm'den 155 cm'nin altına kadar olduğunu biliriz ama kesin boylarını artık bilmeyiz. Karşılığında biçimi görürüz.

::: example ex:dph-bad-intervals (Örnek olmayan bir durum: çakışan aralıklar)
Sam, 135 ile 140, 140 ile 145, 145 ile 150 ve böyle devam eden aralıkları kullanıyor ve kesim noktasındaki her boyu iki aralığa da koyuyor. Tablosu 150'yi iki kez sayıyor ve toplamı 33 çıkıyor. Bunlar bizim anlamımızda grup aralığı değildir, çünkü 150 ikisine birden aittir. “$a$'dan $b$'nin altına kadar” kuralı bunu önler.
:::

## Aralıkları seçmek

Okul verileri için genellikle 5 ile 10 arası aralık iyi çalışır. Daha az aralık biçimi gizler, daha çok aralık ise 0 ya da 1 değer içeren pek çok aralık bırakır. 2, 5, 10 ya da 20 gibi kolay okunan bir genişlik seçin ve ilk aralığı genişliğin bir katından başlatın. Kötü bir genişlikle ne olduğunu Kısım 4 gösterir.

Veriler yuvarlandığında aralıklara dikkat etmek gerekir. Leo en yakın santimetreye ölçtü, bu yüzden 150 cm diye yazılan bir boy 149.5 cm ile 150.5 cm arasındadır. Okul verilerinde bu yarım santimetreyi yok sayar ve yazılan değerlerle çalışırız.

::: pitfall pit:dph-gaps-in-table (Boşluklu aralıklar)
Kim, tam santimetre cinsinden boylar için 135 ile 139, 140 ile 144, 145 ile 149 ve böyle devam eden aralıklar yapıyor. Bu, onun tam santimetre değerleri için işe yarar. Ama o zaman 139.5 cm'lik bir boy hiçbir aralığa uymaz. Birbirini izleyen “$a$'dan $b$'nin altına kadar” aralıkları, hangi veri olursa olsun hiç boşluk bırakmaz.
:::

::: check chk:dph-intervals
1. 135'ten başlayan, genişliği 5 olan aralıklardan hangisinde 165 cm'lik boy yer alır? Peki 164 cm?
2. 3, 17, 25, 8, 12, 14, 31, 19, 22, 10, 6, 28 verisi için 0'dan başlayan, genişliği 10 olan aralıklarla bir gruplandırılmış sıklık tablosu yapın.
3. Veri 47 ile 93 arasında değişiyor. Bir genişlik ve bir ilk aralık seçin.
4. Gruplandırılmış bir sıklık tablosu veri hakkındaki bazı bilgileri neden kaybeder?
:::
