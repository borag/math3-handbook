---
title: "Ne kadar olası? 0'dan 1'e olasılık"
source: content/S13-data-and-chance/07-how-likely/index.md
source_hash: "1136908a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai'nin içinde altı pul olan bir torbası var: 3 kırmızı, 2 mavi ve 1 yeşil. Leo bakmadan bir pul çekecek. Leo “Üç renk var, bu yüzden her rengin olasılığı 3'te 1” diyor. Mai başını sallıyor. “Altı pul var ve üçü kırmızı. Kırmızının olasılığı 6'da 3.” Hangisi haklı? @fig:prb-opening torbayı ve cevabı gösteriyor.

::: figure fig:prb-opening {fig=s13-prb-opening width=0.95}
3 kırmızı (R), 2 mavi (B) ve 1 yeşil (G) pul içeren bir torba. Altı pulun her biri eş olasılıklıdır. 0'dan 1'e uzanan doğruda yeşilin olasılığı $\tfrac{1}{6}$, mavinin $\tfrac{1}{3}$, kırmızının $\tfrac{1}{2}$'dir.
:::

Mai haklı. Altı pul eş olasılıklıdır ama üç renk eş olasılıklı değildir. S8'de bir olayın olasılığını, olayın gerçekleştiği durumların sayısını bütün olası durumların sayısına bölerek bulmuştunuz. Bu bölümde bu fikri kesin bir tanıma dönüştürüyor ve ona bir işaret ($P$) veriyoruz. Bir olasılığın her zaman 0 ile 1 arasında bir sayı olduğunu ve bir şeyin olmama olasılığının, 1 eksi olma olasılığı olduğunu ispatlıyoruz. Ayrıca saymadan önce eş olasılıklı çıktıları bulmayı öğreniyoruz.

::: note {for=teachers}
Bu bölüm S8'deki olasılık fikrini kesin bir tanıma dönüştürür. İlk kısım bir deneyin çıktılarını adlandırır ve bunların ne zaman eş olasılıklı olduğunu sorar: bir zarın ya da madenî paranın simetrisiyle veya bir çarkın eşit parçalarıyla. İkinci kısım, eş olasılıklı çıktılar için bir olayın olasılığını S9'daki parçanın bütüne oranı olarak tanımlar ve bunu kesir, ondalık gösterim veya yüzde olarak yazar. Üçüncü kısım her olasılığın 0 ile 1 arasında olduğunu ispatlar ve farklı torbaların olasılıklarını karşılaştırır. Son kısım “A değil” kuralını ve ortak çıktısı olmayan olayların olasılıklarının toplanmasını ispatlar, ayrıca eş olasılıklı olmayan iki zarın toplamlarını ele alır. Sık görülen hatalar şunlardır: boyutları farklı üç renk için $\tfrac{1}{3}$ olasılığı yazmak, parçanın bütüne oranı yerine parçanın parçaya oranını kullanmak ve iki zarın her toplamı için $\tfrac{1}{11}$ yazmak.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir deneyin çıktılarını sıralamak ve eş olasılıklı olup olmadıklarına karar vermek;
- eş olasılıklı çıktıları olan bir olayın olasılığını kesir, ondalık gösterim ve yüzde olarak bulmak;
- bir olasılığı 0'dan 1'e uzanan doğru üzerinde göstermek ve iki olasılığı karşılaştırmak;
- bir olayın olmama olasılığını bulmak;
- iki zarın toplamlarının olasılıklarını 36 ikiliden bulmak.

## Başlamadan önce

S8'den, bir olayın olasılığını olası durumları sayarak bulmayı ve iki zar atılınca olabilecek 36 durumu bilmeniz gerekir. S9'dan [[ratio|oran]], [[part-to-whole-ratio|parçanın bütüne oranı]] ve [[percent|yüzde]] kavramlarını bilmeniz gerekir. S5 ve S6'dan kesirleri sadeleştirmeyi, karşılaştırmayı ve toplamayı, bir kesri ondalık gösterim olarak yazmayı bilmeniz gerekir.
