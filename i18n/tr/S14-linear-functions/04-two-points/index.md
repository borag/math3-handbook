---
title: "İki noktadan geçen doğru"
source: content/S14-linear-functions/04-two-points/index.md
source_hash: "88c790f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir taksi şirketi her yolculuk için sabit bir ücret ve her kilometre için aynı ücreti alıyor. Canan, 3 km'lik bir yolculuk için 14 lira ödüyor. Ertesi hafta 7 km'lik bir yolculuk için 22 lira ödüyor. Ücretin kuralını bulmak istiyor, böylece 12 km'lik bir yolculuğu planlayabilecek. @fig:tpt-opening iki yolculuğunu iki nokta olarak gösteriyor. Ücretin kuralı doğrusal bir fonksiyondur, bu yüzden grafiği bir doğrudur ve bu doğru iki noktadan da geçer.

::: figure fig:tpt-opening {fig=s14-tpt-opening width=0.6}
İki taksi yolculuğu: 3 km için 14 lira ve 7 km için 22 lira. İki noktadan geçen doğru, ücretin kuralının grafiğidir. Bir yolculuktan ötekine uzaklık 4 km artar ve ücret 8 lira artar, bu yüzden her kilometre 2 lira tutar.
:::

İki nokta yeter. İlk yolculuktan ikincisine uzaklık 4 km artar ve ücret 8 lira artar. O hâlde her kilometre $8 \div 4 = 2$ lira tutar ve bu, eğimdir. 3 km'lik bir yolculuk 14 lira tutar ve 3 km'nin ücreti $3 \times 2 = 6$ lira eder, bu yüzden sabit ücret $14 - 6 = 8$ lira olur. Kural $y = 2x + 8$ biçimindedir ve 12 km'lik bir yolculuk $2 \times 12 + 8 = 32$ lira tutar.

Bölüm 3'te bir doğrunun eğimini ve düşey ekseni kestiği noktayı bildiğimizde doğrunun denklemini yazmıştık. Uygulamada bu noktayı nadiren biliriz. Canan'ın durumundaki gibi iki noktayı ya da bir noktayı ve eğimi biliriz. Bu bölüm her durumda doğrunun denklemini bulur ve doğrunun hangi noktalarını kullanırsak kullanalım denklemin hep aynı olduğunu ispatlar. Sonra iki noktadan geçen doğruyu, bu noktaların arasındaki değerleri tahmin etmek için kullanır.

::: note {for=teachers}
Bölüm, eğimi verilen bir noktadan geçen doğrunun $y - y_1 = m(x - x_1)$ nokta-eğim biçimini ispatlar. Sonra birinci koordinatları farklı iki noktadan, düşey olmayan tam olarak bir doğru geçtiğini ispatlar ve bu doğrunun eğimini ve $y$-kesenini verir. Tekliğin ispatı salt cebirdir: iki denklemi taraf tarafa çıkarırız. Üçüncü kısım bir hikâyenin iki bilgisini doğrusal bir kurala çevirir. Son kısım, bilinen iki değer arasındaki bir değerin tahmini olan doğrusal interpolasyonu ele alır ve verinin çok dışındaki bir tahmine karşı uyarır. Sık yapılan hatalar şunlardır: $y - (-3)$ içinde kaybedilen bir işaret, düşey ve yatay değişimin farklı sırayla alındığı bir eğim ve 0'a bölen bir düşey doğru formülü. Öğrenciler ayrıca verinin çok dışındaki bir tahmine de güvenir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- eğimi verilen bir noktadan geçen doğrunun denklemini nokta-eğim biçiminde ve $y = mx + b$ biçiminde yazmak;
- verilen iki noktadan geçen doğrunun denklemini yazmak;
- iki noktanın ne zaman düşey bir doğru verdiğini fark etmek ve onun denklemini yazmak;
- denklemin, doğrunun kullandığınız iki noktasına bağlı olmadığını açıklamak;
- bir hikâyenin iki bilgisini doğrusal bir kurala çevirmek ve eğimin ve $y$-keseninin ne anlama geldiğini söylemek;
- bilinen iki değer arasındaki bir değeri doğrusal interpolasyonla tahmin etmek;
- verinin çok dışındaki bir tahminin neden yanlış olabileceğini açıklamak.

## Başlamadan önce

Bölüm 2'den iki nokta arasındaki [[slope-of-line|eğim]] bilgisine ihtiyacınız var. Bir doğru üzerindeki nokta için Bölüm 2'deki testi de bilmelisiniz. Bir nokta, ancak ve ancak $A$'dan o noktaya eğim $m$ ise $A$'dan geçen ve eğimi $m$ olan doğru üzerindedir. Bölüm 3'ten $y = mx + b$ [[slope-intercept-form|biçimini]], [[y-intercept|y-kesenini]] ve düşey doğruların $x = k$ denklemlerini bilmeniz gerekir. S11, Bölüm 6 ve 7'deki gibi tek bilinmeyenli [[linear-equation|birinci dereceden denklemleri]] çözebilmeli ve S10'daki gibi negatif sayılarla ve kesirlerle işlem yapabilmelisiniz.
