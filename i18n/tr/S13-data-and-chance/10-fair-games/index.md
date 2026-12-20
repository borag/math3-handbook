---
title: "Adil oyunlar ve adil olmayan oyunlar"
source: content/S13-data-and-chance/10-fair-games/index.md
source_hash: "9508dc0d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai ile Leo iki zar atıp iki sayıyı çarpıyor. Çarpım çift olunca Mai, tek olunca Leo bir puan alıyor. Mai, “İki tür çarpım var, çift ve tek, o hâlde oyun adil” diyor. 20 oyun sonunda Mai'nin 16, Leo'nun 4 puanı var. @fig:fair-opening bunun nedenini gösteriyor.

::: figure fig:fair-opening {fig=s13-fair-opening width=0.95}
(a) İki zarın çarpımları. Çarpımı çift olan 27 hücre boyalıdır, yalnızca iki tek sayının çarpımı olan 9 hücre beyazdır. (b) 20 oyundan sonra Mai ile Leo'nun puanları.
:::

Eş olasılıklı 36 ikiliden 27'sinde çarpım çifttir. Bu yüzden Mai bir oyunu $\tfrac{27}{36} = \tfrac{3}{4}$ olasılıkla kazanır. 20 oyunda yaklaşık $\tfrac{3}{4} \times 20 = 15$ puan bekleyebilir. Bu bölümde bir oyunun ne zaman adil olduğuna karar veriyoruz ve birçok oyunun oyun başına ortalama kazancını buluyoruz. Bunu adil olmayan oyunları adil yapmak için kullanıyoruz ve bir madenî paranın önceki atışlarını hatırlamadığını gösteriyoruz.

::: note {for=teachers}
Bu bölüm, Bölüm 7 ile 9'daki olasılığı ve Bölüm 3'teki aritmetik ortalamayı bir araya getirir. İlk kısım adil oyunu eşit kazanma olasılıklarıyla tanımlar ve adilliğe çıktı tablolarından karar verir. İkinci kısım bir kazancın beklenen değerini, kazançlarla olasılıkların çarpımlarının toplamı olarak tanımlar. Gerçek oyunlarda ortalama kazancın, olasılıkların yerine bağıl sıklıklar konmuş aynı toplam olduğunu ispatlar. Üçüncü kısım bir oyunun adil fiyatını ve adil olmayan bir oyunu adil yapan puanları bulur. Bu, bölümün dönüm noktası becerisidir. Son kısım çarpma kuralıyla madenî paranın belleği olmadığını ispatlar ve gerçek ile uydurma atış listelerindeki serileri inceler. Sık yapılan hatalar, sonuç türlerini eş olasılıklıymış gibi saymak ve olası kazançların sade ortalamasını almaktır. Öğrenciler ayrıca tek bir oyunda beklenen değeri bekler ve bir tura serisinden sonra yazının gelmesi gerektiğini sanır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir oyunun adil olup olmadığına çıktı tablosundan ya da ağaç şemasından karar vermek;
- bir oyunun kazancının beklenen değerini bulmak ve onu birçok oyunun oyun başına ortalama kazancı olarak açıklamak;
- bir oyunun adil fiyatını bulmak ve adil olmayan bir oyunu adil yapan puanları vermek;
- bir madenî paranın neden belleği olmadığını ve gerçek atışlarda serilerin neden sık görüldüğünü açıklamak.

## Başlamadan önce

Bölüm 3'ten bir sayı listesinin aritmetik ortalamasını bilmeniz gerekir. Bölüm 7'den [[probability-of-event|olasılık]] ve [[complementary-event|tümleyen olay]] kavramlarını bilmeniz gerekir. Bölüm 8'den [[relative-frequency|bağıl sıklık]]ı ve onun çok sayıda denemede nasıl bir değere oturduğunu bilmeniz gerekir. Bölüm 9'dan [[table-of-outcomes|çıktı tablosu]]nu, [[tree-diagram|ağaç şeması]]nı ve çarpma kuralını bilmeniz gerekir.
