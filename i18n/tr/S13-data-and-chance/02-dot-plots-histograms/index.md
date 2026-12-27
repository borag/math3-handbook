---
title: Nokta grafikleri ve histogramlar
source: content/S13-data-and-chance/02-dot-plots-histograms/index.md
source_hash: "91292ab8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo, sınıfındaki 30 öğrencinin boyunu en yakın santimetreye yuvarlayarak ölçüyor. Boyları bir listeye yazıyor: 151, 146, 163, 150, 139 ve böyle devam ediyor. Boyların neredeyse hepsi birbirinden farklı olduğu için bir sıklık tablosunda yaklaşık 30 satır olur ve her satırın sıklığı 1 ya da 2'dir. Leo sınıfı böyle bir tabloda göremez. Boyları 5 cm'lik aralıklara ayırıyor ve @fig:dph-opening içindeki gibi her aralık için bir sütun çiziyor. Şimdi öğrencilerin yarısının 145 cm ile 155 cm arasında olduğunu, 140 cm'nin altında ya da 165 cm'nin üstünde çok az öğrenci bulunduğunu bir bakışta görüyor.

::: figure fig:dph-opening {fig=s13-dph-opening width=0.6}
Leo'nun sınıfındaki 30 öğrencinin boyları, 5 cm'lik aralıklarla. 150 ile 155 cm arasındaki sütun en yüksek olanıdır: 8 öğrencinin boyu bu aralıktadır.
:::

Leo bir histogram çizmiştir. Bu bölümde nicel verinin iki resmini öğreneceksiniz: az sayıda farklı değeri olan veriler için nokta grafiğini ve çok sayıda farklı değeri olan veriler için histogramı. Ayrıca verinin biçimini resimden okumayı öğreneceksiniz.

::: note {for=teachers}
Bu bölümde nicel verinin grafiğini çizeceğiz. İlk kısım bir nokta grafiği çizer ve bu grafiğin sıklık tablosuyla aynı bilgiyi taşıdığını ispatlar. İkinci kısım bir dağılımın biçimini okur: tepelerini, kümelerini ve boşluklarını, ayrıca simetrik ya da çarpık olup olmadığını. Üçüncü kısım veriyi, sol uçlarını içeren ve sağ uçlarını içermeyen eşit genişlikli grup aralıklarına ayırır ve her değerin tam olarak bir aralığa düştüğünü ispatlar. Dördüncü kısım bir histogram çizer ve sütunlarının alanlarının sıklıklarla orantılı olduğunu ispatlar. Genişlikler eşit değilse yükseklik, her birim için sıklık olmalıdır. Sık görülen hatalar, histogramın sütunları arasında boşluk bırakmak ve sınırdaki bir değeri iki kez saymaktır. Diğerleri, eşit olmayan genişlikli aralıkları yükseklik sıklık olacak biçimde çizmek ve histogramı kategorilerin sütun grafiği gibi okumaktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir nokta grafiği çizmek ve sıklıkları bu grafikten okumak;
- verinin biçimini betimlemek: tepeler, kümeler, boşluklar ve simetrik ya da çarpık olması;
- nicel veriyi eşit genişlikli grup aralıklarına ayırmak ve bir gruplandırılmış sıklık tablosu yapmak;
- bir histogram çizmek ve okumak;
- aralıklar için iyi bir genişlik seçmek ve eşit olmayan genişlikli aralıkları doğru çizmek.

## Başlamadan önce

Bölüm 1'den [[numerical-data|nicel veri]] kavramını, bir değerin [[frequency|sıklığını]] ve [[frequency-table|sıklık tablosunu]] bilmeniz gerekir. S3'ten sütun grafiklerini, S6'dan bir ölçümü yuvarlamayı bilmeniz gerekir. Bölümün son kısmı için S9'dan [[rate|birimli oran]] kavramını bilmeniz gerekir.
