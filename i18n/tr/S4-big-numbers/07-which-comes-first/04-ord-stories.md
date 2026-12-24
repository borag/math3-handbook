---
title: Bir ifadede hikâye
source: content/S4-big-numbers/07-which-comes-first/04-ord-stories.md
source_hash: "8d438e08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S3, Bölüm 11'de iki adımlı hikâyeleri çözdünüz. Her adım için ayrı bir işlem yazdınız. Şimdi iki adımı tek bir ifadede yazabilirsiniz. İşlem önceliği, okuyana hangi adımın önce geldiğini söyler.

## Parantez gerekmediğinde

Canan'ın 50 liralık bir kâğıt parası var. Tanesi 8 lira olan 3 defter alıyor. Ne kadar para üstü alır? @fig:s4-ord-change-bar hikâyeyi bir şerit olarak gösteriyor.

::: figure fig:s4-ord-change-bar {fig=s4-ord-change-bar width=0.85}
Canan'ın 50 liralık kâğıt parası bir şerit olarak. 8 liralık üç parça defterlerdir. Soru işaretli parça para üstüdür.
:::

İlk adım defterlerin tutarıdır: $3 \times 8$. İkinci adım bu tutarı 50'den çıkarır. Tek ifadeyle:
$$50 - 3 \times 8 = 50 - 24 = 26.$$
Canan 26 lira para üstü alır. Burada parantez gerekmez. İşlem önceliğine göre çarpım önce yapılır ve hikâyenin ilk adımı da budur.

## Parantez gerektiğinde

Kim'in 15 kırmızı ve 9 mavi boncuğu var. Bütün boncukları 4 arkadaşı arasında eşit paylaştırıyor. Her arkadaş kaç boncuk alır? @fig:s4-ord-share-bar hikâyeyi gösteriyor.

::: figure fig:s4-ord-share-bar {fig=s4-ord-share-bar width=0.85}
Kim'in boncukları, aynı uzunlukta iki şerit olarak. Üstteki şeridin 15'lik bir parçası ve 9'luk bir parçası var. Alttaki şeridin 4 eşit parçası var, her arkadaşa bir parça.
:::

İlk adım toplamdır: $15 + 9 = 24$. İkinci adım toplamı paylaştırır: $24 \div 4 = 6$. Burada ilk adım bir toplamadır ve toplama kendiliğinden önce gelmez. Bu yüzden onu parantez içine alırız:
$$(15 + 9) \div 4 = 24 \div 4 = 6.$$
Her arkadaş 6 boncuk alır.

::: pitfall pit:ord-forgot-brackets (Eksik bir parantez çifti)
Eren, Kim'in hikâyesini $15 + 9 \div 4$ diye yazıyor. İşlem önceliğine göre bu ifade önce 9'u 4'e böler, sonra 15'i ekler. Oysa Kim yalnızca mavi boncukları değil, 24 boncuğun hepsini paylaştırıyor. Hikâyede hangi adımın önce geldiğini kendinize sorun.
:::

## Bir hikâyeyi tek ifade olarak yazmak

1. Hikâyenin ilk adımını bulun ve yazın.
2. İkinci adımı onun çevresine yazın.
3. İlk adım $+$ ya da $-$ ise ve ikinci adım $\times$ ya da $\div$ ise, ilk adımı parantez içine alın.
4. Değeri bulun ve hikâyeyle kontrol edin.

::: example ex:ord-shop (İki tür şey)
Eren tanesi 5 lira olan 2 kalem ve tanesi 10 lira olan 3 cetvel alıyor. 50 liralık bir kâğıt parayla ödüyor. Para üstü için tek bir ifade yazın.

*Cevap.* Kalemler $2 \times 5$, cetveller $3 \times 10$ lira tutar. Tutarın tamamını 50'den çıkarmak için tutarı parantez içine alırız:
$$50 - (2 \times 5 + 3 \times 10) = 50 - (10 + 30) = 50 - 40 = 10.$$
Eren 10 para üstü alır. @prop:ord-take-two ile şöyle de yazabilirsiniz: $50 - 2 \times 5 - 3 \times 10 = 50 - 10 - 30 = 10$.
:::

## İfadeden hikâyeye

Ters yönde de gidebilirsiniz. $(6 + 4) \times 3$ için bir hikâye şöyle olabilir: “3 rafın her birinde 6 kırmızı ve 4 mavi fincan var. Kaç fincan var?” Değer 30'dur.

::: example ex:ord-which-story (Hangi hikâye?)
Hangi hikâye $4 \times 5 + 2$ ifadesine, hangisi $4 \times (5 + 2)$ ifadesine uyar?

- A hikâyesi: 4 çocuğun her birinin 5 şekeri ve 2 elması var. Hepsinin toplam kaç yiyeceği var?
- B hikâyesi: 4 çocuğun her birinin 5 şekeri var. Öğretmenlerinin 2 şekeri daha var. Kaç şeker var?

*Cevap.* B hikâyesinde öğretmenin 2 şekeri yalnızca bir kez, en sonda eklenir. Yani B hikâyesi $4 \times 5 + 2 = 22$ ifadesidir. A hikâyesinde her çocuğun $5 + 2 = 7$ yiyeceği vardır, yani A hikâyesi $4 \times (5 + 2) = 28$ ifadesidir.
:::

::: check chk:ord-stories
1. Bir kutuda 6 sıra yumurta var, her sırada 5 yumurta. Eren 4 yumurta kırıyor. Kırılmayan yumurtalar için tek bir ifade yazın ve değerini bulun.
2. Canan pazartesi 12 sayfa, salı 8 sayfa okuyor. Bunu 3 hafta boyunca yapıyor. Sayfa sayısı için tek bir ifade yazın ve değerini bulun.
3. $(20 - 2) \div 3$ için bir hikâye anlatın.
:::
