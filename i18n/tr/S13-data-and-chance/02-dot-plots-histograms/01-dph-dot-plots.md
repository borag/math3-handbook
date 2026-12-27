---
title: Nokta grafikleri
source: content/S13-data-and-chance/02-dot-plots-histograms/01-dph-dot-plots.md
source_hash: "2e387412"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, sınıfındaki 24 öğrenciye şunu soruyor: “Geçen ay kaç kitap okudunuz?”. Cevaplar 0 ile 6 arasındaki doğal sayılardır. Mai 0'dan 6'ya kadar bir sayı doğrusu çiziyor ve her öğrenci için cevabın üstüne bir nokta koyuyor. İki öğrenci aynı cevabı verince ikinci nokta birincinin üstüne gidiyor. Noktalar @fig:dph-dot içindeki gibi sütunlar hâlinde yığılıyor.

::: figure fig:dph-dot {fig=s13-dph-dot width=0.85}
24 öğrencinin geçen ay okuduğu kitaplar. Solda: her öğrenci için bir nokta olan bir nokta grafiği. Sağda: aynı verilerin sıklık tablosu. Her sütunun yüksekliği, tablodaki sıklıktır.
:::

## Nokta grafiği çizmek

::: definition def:dph-dot-plot (Nokta grafiği) {lean="none: the school name for a picture of numerical data with one dot for each data value above its place on a number line"}
Nicel verilerin **nokta grafiği**, bir sayı doğrusundan ve her veri değeri için doğrunun üstünde, değerin yerinde duran bir noktadan oluşur. Eşit değerlerin noktaları, eşit adımlarla, üst üste bir sütunda durur.
:::

Bir nokta grafiği her veri değerini korur. @fig:dph-dot içinde 24 noktayı sayabilirsiniz ve 7 öğrencinin 2 kitap, bir öğrencinin 6 kitap okuduğunu görebilirsiniz.

::: proposition prop:dph-same (Bir nokta grafiği ve bir sıklık tablosu aynı bilgileri taşır)
Bir nokta grafiğinden verilerinin sıklık tablosunu yazabiliriz ve sıklık tablosundan nokta grafiğini çizebiliriz. Noktaların sayısı, veri değerlerinin sayısıdır.
:::

::: proof
Bir nokta grafiğinde, bir değerin üstündeki sütunda o değere eşit her veri değeri için bir nokta vardır. Yani sütundaki noktaların sayısı o değerin sıklığıdır ve tabloyu yazabiliriz. Ters yönde, tablo her değerin $f$ sıklığını verir ve değerin üstüne $f$ noktalık bir sütun çizeriz. Her veri değeri tam olarak bir nokta verir, bu yüzden noktaların sayısı veri değerlerinin sayısıdır.
:::

Demek ki nokta grafiği ve sıklık tablosu aynı verilerin iki biçimidir. Nokta grafiği verileri bir bakışta gösterir. Tablo ile hesap yapmak daha kolaydır.

::: example ex:dph-draw (Futbol maçlarındaki goller)
15 maçtaki gol sayıları 2, 0, 3, 1, 1, 4, 2, 2, 0, 1, 2, 3, 1, 2, 7'dir. Bir nokta grafiği çizin.

Adım 1. En küçük ve en büyük değeri bulun: 0 ve 7. 0'dan 7'ye kadar eşit adımlı bir sayı doğrusu çizin.

Adım 2. Her değeri sayın: 0 gol iki kez, 1 gol dört kez, 2 gol beş kez, 3 gol iki kez, 4 gol bir kez ve 7 gol bir kez. 5 ya da 6 gollü maç yoktur.

Adım 3. Her değer için bir nokta sütunu çizin: 0'dan 7'ye kadar değerlerin üstüne 2, 4, 5, 2, 1, 0, 0 ve 1 nokta.

Adım 4. Kontrol edin: $2 + 4 + 5 + 2 + 1 + 1 = 15$, bu da maç sayısıdır.
:::

5 ile 6'nın üstündeki boş yerler önemlidir. Nokta grafiği sayı doğrusunun ölçeğini korur, bu yüzden 7 gollü maçın diğerlerinden uzak olduğunu gösterir.

::: example ex:dph-not-dot (Örnek olmayan bir durum: adların nokta grafiği)
Kim, sınıfındaki öğrencilerin en sevdiği renklerin bir nokta grafiğini çiziyor ve renkleri bir doğru boyunca kırmızı, mavi, yeşil, sarı sırasıyla koyuyor. Bu, sütun grafiği gibi sayımların bir resmidir. Ama bu kitaptaki anlamıyla bir nokta grafiği değildir, çünkü doğru üzerindeki sıranın ve uzaklıkların bir anlamı yoktur. Yeşili ilk sıraya koyabilirdi ve hiçbir şey değişmezdi. Nokta grafiği, doğrunun bir sayı doğrusu olduğu nicel veriler içindir.
:::

::: pitfall pit:dph-uneven (Adımları eşit olmayan sütunlar)
Eren, bazı sütunların noktalarını birbirine yakın, bazılarınınkini birbirinden uzak çiziyor. O zaman 4 noktalık bir sütun, 5 noktalık bir sütundan daha yüksek görünebilir. Sütunların yükseklikleri sıklıklar gibi karşılaştırılsın diye bir nokta grafiğinin her noktası yukarı doğru aynı adımı atmalıdır. Kareli kâğıt yardımcı olur: her kareye bir nokta.
:::

::: check chk:dph-dot-plots
1. 3, 5, 4, 3, 6, 3, 4, 8, 5, 3 sayılarının nokta grafiğini çizin.
2. @fig:dph-dot içinde kaç öğrenci en az 4 kitap okumuş?
3. Bir nokta grafiğinin sütunlarında 1, 3, 6, 2 ve 3 nokta var. Bu grafik kaç veri değerini gösterir?
4. En yakın santimetreye yuvarlanarak ölçülmüş 30 öğrencinin boyları için nokta grafiği neden kötü bir seçimdir?
:::
