---
title: "Deneyler: sıklık ne zaman bir değere oturur?"
source: content/S13-data-and-chance/08-experiments/index.md
source_hash: "78fae96c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai bir raptiyeyi masanın üzerine atıyor. Raptiye ya ucu yukarı bakarak ya da yan yatarak düşüyor. Leo soruyor: “Ucu yukarı gelme olasılığı kaçtır?” Bölüm 7'de eş olasılıklı çıktıları saymıştık. Ama raptiyenin simetrisi yok: iki çıktısı eş olasılıklı değil ve daha küçük eşit çıktılara bölünemiyor. Bu yüzden Mai raptiyeyi 100 kez atıyor ve sayıyor. @fig:frq-opening onun sonucunu gösteriyor: 62 kez ucu yukarı.

::: figure fig:frq-opening {fig=s13-frq-opening width=0.95}
Bir raptiye ucu yukarı bakarak (solda) ya da yan yatarak (sağda) düşer. Mai raptiyeyi 100 kez attı: 62 kez ucu yukarı, 38 kez yan yatmış.
:::

O hâlde ucu yukarı gelme olasılığı 0.62 midir? Tam olarak değil. 100 atış daha yapılırsa 58 ya da 65 çıkabilir. Ama Mai ne kadar çok atış yaparsa, ucu yukarı gelme payı o kadar az değişir. Bu bölümde bu payı, yani göreli sıklığı inceleyeceğiz. Deney tekrarlandıkça göreli sıklığın bir değere oturmasını izleyeceğiz, sayamadığımız bir olasılığı tahmin etmek için onu kullanacağız ve deneyi bizim yerimize bir zarın ya da rastgele rakamların yapmasına izin vereceğiz.

::: note {for=teachers}
Bölüm, Bölüm 7'deki olasılığı Bölüm 1-6'daki verilere bağlar. İlk kısım bir denemeyi ve göreli sıklığı tanımlar ve göreli sıklıkların olasılıklar gibi davrandığını ispatlar: her biri 0 ile 1 arasındadır ve toplamları 1'dir. İkinci kısım göreli sıklığı deneme sayısına göre çizer ve her yeni denemenin onu giderek daha az oynattığını ispatlar. Göreli sıklığın olasılığa yakın bir değere oturması deneyde gözlenen bir sonuçtur ve ancak sonraki bir ciltte ispatlanır. Üçüncü kısım çok sayıda denemeden bir olasılığı tahmin eder ve bir sınıfın verilerini birleştirir. Son kısım bir deneyin simülasyonunu yapmak için zarlar ve rastgele rakamlar kullanır. Sık yapılan hatalar şunlardır: az sayıda denemenin göreli sıklığını olasılığın kendisi saymak, beklenen sayının tam olarak çıkacağını sanmak ve bir madenî paranın arka arkaya gelen yazıları telafi edeceğine inanmak.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir deneyin sonuçlarından bir olayın göreli sıklığını bulmak;
- göreli sıklığın deneme sayısına göre grafiğini çizmek ve okumak;
- göreli sıklığın neden giderek daha az değiştiğini ve bir madenî paranın arka arkaya gelen yazıları neden telafi etmediğini açıklamak;
- çok sayıda denemeden bir olasılığı tahmin etmek, bir sınıfın sonuçlarını birleştirmek ve bir sayıyı öngörmek;
- bir zarla ya da rastgele rakamlarla bir simülasyon planlamak ve yürütmek.

## Başlamadan önce

Bölüm 1'den bir değerin [[frequency|sıklığını]] bir çeteleden ya da tablodan bulmayı bilmeniz gerekir. Bölüm 7'den [[equally-likely-outcomes|eş olasılıklı çıktılar]] için [[probability-of-event|olasılık]] kavramını ve “A değil” [[complementary-event|tümleyen olayını]] bilmeniz gerekir. S5 ve S9'dan bir kesri ondalık gösterim ve yüzde olarak yazmayı ve bir ondalık gösterimi yuvarlamayı bilmeniz gerekir.
