---
title: Kendi grafiğinizi yapın
source: content/S2-adding-and-subtracting/12-picture-graphs/05-make-a-graph.md
source_hash: "69cad138"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bir nesne ya da şekil grafiğini kendiniz yapabilirsiniz. Bir soruya, birkaç cevaba ve kareli bir kâğıda ihtiyacınız var; böylece her resim aynı büyüklükte bir kareye çizilir.

::: proposition prop:pic-make (Bir grafik için beş adım)
1. Tek bir soru sorun ve verilebilecek cevapları seçin.
2. Cevapları bir çetele tablosunda toplayın ve satırların toplamının bütün cevapları verdiğini kontrol edin.
3. Her cevap için bir satır çizin ve başına cevabın adını yazın.
4. Aynı büyüklükte resimler çizin, her kareye bir resim koyun ve sütunlar oluşturun.
5. Üste bir başlık yazın ve bir resmin neyi gösterdiğini söyleyen bir satır ekleyin.
:::

::: proof (Neden işe yarar)
@prop:pic-tally-total gereğince 2. adım, hiçbir cevabın kaybolmadığından ve hiçbirinin iki kez sayılmadığından emin olmayı sağlar. @prop:pic-longest-row gereğince 4. adım satırları doğru karşılaştırmamızı sağlar, böylece en uzun satır en çok olanı gösterir. 5. adım, okuyana grafiğin neyi gösterdiğini ve her resmi nasıl sayacağını söyler.
:::

::: example ex:pic-pets (Sınıfın evcil hayvanları)
Canan arkadaşlarına “Hangi evcil hayvanınız var?” diye soruyor. Cevaplar şöyle: kedi, köpek, köpek, balık, kedi, köpek, kedi, köpek. Çetele tablosunda kedi 3, köpek 4, balık 1 çıkıyor ve cevapların sayısı $3 + 4 + 1 = 8$. Canan 3 kedilik bir satır, 4 köpeklik bir satır ve 1 balıklık bir satır çiziyor. Her kareye bir resim koyuyor. Üste “Evcil hayvanlarımız” başlığını, altına da şunu yazıyor: bir resim 1 evcil hayvandır.
:::

::: pitfall pit:pic-no-title (Yazısız bir grafik)
Tom, başlığı ve adları olmayan daire satırları çiziyor. Arkadaşı bakıp soruyor: “Daireler neyi sayıyor?” Yazısız bir grafik hiçbir şey anlatmaz. Her satırın bir adı, grafiğin de bir başlığı olmalıdır.
:::

## Oyun: Zar at ve say

Bu oyun iki, üç ya da dört oyuncu içindir. Bir zara, kâğıda ve kaleme ihtiyacınız var. Başlamadan önce her oyuncu zarın hangi yüzünün en çok geleceğini tahmin eder. Sonra zarı 20 kez atın. Her atıştan sonra o yüzün satırına bir çetele çizgisi çizin. @fig:pic-game bir oyunu gösteriyor. Her satırın çizgilerini sayın ve satırların toplamının 20 ettiğini kontrol edin. Sonra çetele tablonuzdan bir grafik çizin. En uzun satırı veren yüzü tahmin eden oyuncu kazanır. Yeniden oynayın: yine aynı yüz mü kazanıyor?

::: figure fig:pic-game {fig=s2-graph-game width=0.35}
Zar at ve say oyununun bir turu: bir zarın 20 atışı, her atış için bir çetele çizgisi.
:::

Bu oyunda 4 yüzü 5 kez geldi, bu yüzden en uzun satır onunki. Satırların toplamı $3 + 4 + 2 + 5 + 3 + 3 = 20$ eder, her atış için bir çizgi vardır.

::: check chk:pic-make
1. Şekil grafiği yapmanın beş adımı nelerdir?
2. @fig:pic-game içinde hangi yüz en az kez geldi?
3. Bir grafikteki bütün resimler neden aynı büyüklükte olmalıdır?
:::
