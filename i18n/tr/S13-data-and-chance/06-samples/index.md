---
title: Küçük bir örneklem büyük bir grup hakkında ne söyleyebilir?
source: content/S13-data-and-chance/06-samples/index.md
source_hash: "875f06b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai'nin okulunun müdürünün yeni bir sorusu var: “Öğrencilerimiz haftada kaç dakika okuyor?” Okulda 600 öğrenci var. Hepsine sormak haftalar sürer. Bu yüzden Mai, tarafsız bir yöntemle 40 öğrenci seçiyor, yalnızca onlara soruyor ve onların cevaplarını 600 öğrencinin tamamı hakkında bir şey söylemek için kullanıyor. @fig:smp-opening okulu 600 nokta olarak, seçilen 40 öğrenciyi de içi dolu noktalar olarak gösteriyor.

::: figure fig:smp-opening {fig=s13-smp-opening width=1}
Okulun 600 öğrencisi, her biri için bir nokta. İçi dolu 40 nokta, Mai'nin sorduğu öğrencilerdir.
:::

40 cevap, 600 öğrenci hakkında bir şey söyleyebilir mi? Söyleyebilir; yeter ki 40 öğrenci iyi seçilmiş olsun ve cevabın kesin bir sayı değil, bir tahmin olduğunu unutmayalım. Bu bölümde öğrencileri nasıl seçeceğimizi, hangi seçim yollarının yanlış cevap verdiğini ve yeniden seçim yaptığımızda cevabın ne kadar değişebileceğini öğreneceğiz.

::: note {for=teachers}
Bu bölüm, örneklemden evrene geçiş adımı hakkındadır. Birinci kısım evreni ve örneklemi tanımlar, büyüterek bir sayıyı tahmin eder. Bir örneklemin verdiği tek kesin sınırları ispatlar. İkinci kısım yanlı örneklemi tanımlar ve iki parçadan oluşan bir evrenin aritmetik ortalamasının, parçaların aritmetik ortalamaları arasında kaldığını ispatlar. Bu yüzden tek bir parçadan alınan örneklem yanlış aritmetik ortalamayı tahmin eder. Üçüncü kısım rastgele örneklemi tanımlar, rastgele rakam tablosuyla bir örneklem seçer ve tahminin her zaman kesin sınırlar içinde kaldığını ispatlar. Dördüncü kısım, birçok örneklemin aritmetik ortalamalarıyla örneklem değişkenliğini gösterir. $n$ üyeli örneklemlerin olası aritmetik ortalamalarının, $n$ büyüdükçe daralan bir aralıkta kaldığını ispatlar. Bölüm “aynı şans” sözünü gündelik anlamıyla kullanır, Bölüm 7 bunu olasılıkla tam olarak tanımlar. Sık görülen hatalar, tahminin kesin bir sayı gibi okunması ve daha büyük yanlı örneklemin yanlılığın çaresi sanılmasıdır. Diğerleri, gelişigüzel bir seçimin rastgele sanılması ve tek bir küçük örnekleme fazla güvenilmesidir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir anketin evrenini ve örneklemini adlandırmak;
- bir örneklemden bir evrenin bir sayısını ya da aritmetik ortalamasını tahmin etmek;
- yanlı bir örneklemi fark etmek ve cevabı hangi yöne çektiğini söylemek;
- kutudaki adlarla ya da rastgele rakam tablosuyla rastgele bir örneklem seçmek;
- farklı örneklemlerin neden farklı cevaplar verdiğini ve daha büyük örneklemlerin neden daha az değiştiğini açıklamak.

## Başlamadan önce

Bölüm 1'den [[survey|anketi]], Bölüm 3'ten [[measure-of-centre|merkezî eğilim ölçüsünü]] ve [[data-median|ortancayı]], Bölüm 2'den [[dot-plot|nokta grafiğini]] bilmeniz gerekir. Ayrıca S8'deki gibi bir grubun kesirlerini ve yüzdelerini de bilmeniz gerekir.
