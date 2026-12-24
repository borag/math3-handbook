---
title: İşlemi seçin
source: content/S3-multiplying-and-dividing/11-stories-in-two-steps/04-choose-the-operation.md
source_hash: "27fb39f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hikâyenin her adımı, tek işlemli küçük bir hikâyedir. İşlemi seçmek için adımı bir şerit olarak çizin ve neyin bilinmediğini sorun. @fig:tws-choose en sık karşılaşacağınız dört şeridi gösteriyor.

::: figure fig:tws-choose {fig=s3-tws-choose width=1}
Bir adım için dört şerit. (a) ve (c) şeritlerinde bütün bilinmiyor. (b) şeridinde iki parçadan biri bilinmiyor. (d) şeridinde 3 eşit parçadan biri bilinmiyor.
:::

::: proposition prop:tws-choose (Dört şerit, dört işlem)
İki parçadan bütünü bulmak için toplayın. Bütünden ve öbür parçadan eksik parçayı bulmak için çıkarın. Eşit parçalardan bütünü bulmak için çarpın. Bütünden bir eşit parçayı ya da eşit parçaların sayısını bulmak için bölün.
:::

::: proof (Neden işe yarar)
\(a) şeridinde iki parça bütünü doldurur, bu yüzden bütün onların toplamıdır (@prop:bar-whole). (b) şeridinde eksik parça, bilinen parça çıkarılmış bütündür (@prop:bar-part). (c) ve (d) şeritleri eşit parçalı şeritlerdir, bu yüzden çarparsınız ya da bölersiniz (@prop:tws-equal-parts).
:::

::: example ex:tws-minibus (İki adım ve bir kalan)
27 çocuktan oluşan bir sınıf 3 öğretmenle müzeye gidiyor. Her minibüse 8 kişi sığıyor. Sınıfın kaç minibüse ihtiyacı var? 1. adım, iki parçalı bir şerit: $27 + 3 = 30$ kişi. 2. adım, 8'lik eşit parçalı bir şerit: $30 \div 8 = 3 \text{ kalan } 6$. Üç minibüs doluyor ve 6 kişinin hâlâ bir koltuğa ihtiyacı var, bu yüzden sınıfın 4 minibüse ihtiyacı vardır (@sec:what-to-do-with-the-rest).
:::

::: pitfall pit:tws-one-word (Tek bir sözcüğü değil, hikâyenin tamamını okuyun)
Kim'in 12 deniz kabuğu var. Kim'in kabukları Eren'inkilerden 4 fazla. Eren'in kaç deniz kabuğu var? Canan “fazla” sözcüğünü görüyor ve topluyor: $12 + 4 = 16$. Ama Eren'in kabukları Kim'inkilerden fazla değil, azdır. İki şeridi çizin: Kim'in şeridi, Eren'in şeridi ile 4'lük bir parçadan oluşur. Demek ki Eren'in $12 - 4 = 8$ deniz kabuğu var. İşlemi tek bir sözcükten değil, şeritten seçin.
:::

## Oyun: Sınıf dükkânı

İki oyunculu bir oyun. İki zar, kâğıt ve kurşun kalem gerekir. @fig:tws-game içindeki gibi, sınıf dükkânında bir kurşun kalem 4 lira, bir silgi 3 lira. Her oyuncunun harcayacak 30 lirası var. Sıra size geldiğinde iki zarı atın. Hangi zarın kurşun kalem sayısını, hangi zarın silgi sayısını vereceğini seçin. Tutarı bulun ve iki adımı yazın. Tutar 30 liradan fazlaysa hiçbir şey alamazsınız. 30 liraya daha yakın harcayan oyuncu turu kazanır. 5 tur oynayın.

::: figure fig:tws-game {fig=s3-tws-game width=0.8}
Sınıf dükkânı: bir kurşun kalem 4 lira, bir silgi 3 lira. Canan 3 ile 5 atıyor.
:::

::: check chk:tws-choose
1. Hangi işlemi kullanırsınız? (a) 6 torbanın her birinde 5 elma var. Kaç elma var? (b) 35 çocuk beşer kişilik takımlar kuruyor. Kaç takım olur? (c) 40 şeker var ve çocuklar 13 tanesini yiyor. Kaç şeker kalır?
2. Her adım için bir şerit çizin ve çözün: Eren tanesi 9 lira olan 2 kitap alıyor. 20'lik kâğıt parayla ödüyor. Para üstü ne kadardır?
3. Oyunda Canan 3 ile 5 atıyor. Seçebileceği iki tutarı bulun. Hangisi 30 liraya daha yakındır?
:::
