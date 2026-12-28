---
title: İspat nedir?
source: content/S16-euclidean-geometry/01-what-is-a-proof/index.md
source_hash: "77011059"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çember üzerine birkaç nokta koyun ve bu noktaları ikişer ikişer doğrularla birleştirin. Doğrular çemberin içini bölgelere ayırır. 1 nokta ile 1 bölge, 2 nokta ile 2 bölge, 3 nokta ile 4 bölge, 4 nokta ile 8 bölge ve 5 nokta ile 16 bölge olur (@fig:prf-opening). 6 nokta ile kaç bölge olur?

::: figure fig:prf-opening {fig=s16-prf-opening width=1.0}
Bir çember üzerinde bir ile beş arası nokta ve bu noktaları ikişer ikişer birleştiren doğrular. Bölge sayıları 1, 2, 4, 8 ve 16'dır.
:::

Sayılar her seferinde iki katına çıkıyor, bu yüzden cevap 32 gibi görünüyor. Dikkatle çizin ve sayın. 31 bulursunuz, hiçbir zaman 32 bulmazsınız. 6 noktayı düzgün bir altıgenin köşelerine koyarsanız yalnızca 30 bulursunuz. Beş resim bir örüntü verdi ve örüntü yanlıştı. Bu bölüm, bir geometri önermesinin yalnızca çizdiğimiz şekiller için değil, her şekil için doğru olduğunu nasıl bilebileceğimizi soruyor. Cevap bir ispattır: kabul ettiğimiz birkaç önermeden, yani aksiyomlardan başlayan bir gerekçe zinciri.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir örüntünün ya da bir resmin bir önermeyi neden ispatlamadığını açıklamak;
2. tanımsız bir terimi tanımlı bir terimden ayırmak ve bir tanımı sınamak;
3. kitabın ilk dört aksiyomunu, yani doğrular, uzaklık, bir doğrunun iki tarafı ve açı ölçüsü ile ilgili aksiyomları ifade etmek;
4. bir teoremi iki sütunda ispatlamak ve bir teoremi olmayana ergi yoluyla ispatlamak;
5. bir önermenin karşıtını yazmak ve doğru olup olmadığına karar vermek.

## Başlamadan önce

S7 Şekiller, Alan ve Hacim kitabından nokta, doğru, doğru parçası, ışın ve açı sözcüklerine ve açıların derece cinsinden ölçüsüne ihtiyacınız var. S10 Tam Sayılar ve Rasyonel Sayılar kitabından bir sayının mutlak değeri $|x|$ bilgisine ihtiyacınız var. Karşı örnek fikri S11 İfadeler ve Denklemler kitabından gelir. S12 Geometri ve Dönüşümler geometride ilk gerekçeleri verdi; bu bölüm ise her şeye yeniden baştan başlar.

::: note {for=teachers}
Bu bölüm bütün kitabın kurallarını koyar, bu yüzden sonraki bölümlerden daha yavaştır. Aksiyomlar Birkhoff'u [@birkhoff1932] izler: sayılarla işaretlenmiş bir cetvel ve bir açıölçer aksiyomların parçasıdır, böylece arada olma ve açıların toplanması sayılarla ilgili bilgilere indirgenir. Öğrencilerin aksiyomları ezberlemesi gerekmez ama onlara atıf yapmayı öğrenmeleri gerekir. Bölümün teoremleri bilerek kolay seçilmiştir: ters açılar, bir kez kesişen iki doğru ve bir noktadaki dikme. Ağırlık ispatların biçimindedir. En sık görülen hatalar “şekilden” gibi bir gerekçe ve kendi hükmünü kullanan bir ispattır (@pit:prf-circular). Karşıtla ilgili Kısım 6, sonraki her bölümün kullandığı bir alışkanlığı kazandırır. Kısım 1 ve 2 bir derse sığar, Kısım 3 ve 4 birer ders ister, Kısım 5 ise iki derse değer.
:::
