---
title: İkizkenar üçgenler ve orta dikme
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/index.md
source_hash: "f347225f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$ ve $B$ kasabaları düz bir demir yolunun aynı tarafında bulunuyor. Demir yolu şirketi, hat üzerinde, iki kasabaya da aynı uzaklıkta tek bir $S$ istasyonu kurmak istiyor (@fig:iso-opening). İstasyon nereye yapılmalı? Her zaman yapılabilir mi? Demir yolunun hangi noktası $A$ kasabasına en yakındır?

::: figure fig:iso-opening {fig=s16-iso-opening width=0.8}
$A$ ve $B$ kasabaları ve düz bir $r$ demir yolu. Kesikli doğru, $A$ ve $B$ noktalarına eşit uzaklıktaki noktaların kümesidir. $S$ istasyonu bu doğrunun demir yolunu kestiği yerdedir ve $SA = SB$.
:::

$S$ noktasını deneme yoluyla bulabilirsiniz: demir yolu boyunca bir noktayı kaydırıp ölçersiniz. Bu bölüm daha iyi bir cevap veriyor. $A$ ve $B$ noktalarına eşit uzaklıktaki noktalar tek bir doğru oluşturur ve $S$, bu doğrunun demir yolunu kestiği noktadır. Bu arada bölüm, taban açıları teoreminin karşıtını ispatlar ve bir üçgenin kenarlarıyla açılarını karşılaştırır. Ayrıca bir noktadan bir doğruya indirilen dikmenin en kısa yol olduğunu gösterir. Üçgen eşitsizliğini de ispatlar: bir üçgende her kenar, diğer ikisinin toplamından kısadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. iki açısı eşit olan bir üçgenin ikizkenar olduğunu ispatlamak;
2. bir üçgenin kenarlarını açılarına göre, açılarını da kenarlarına göre sıralamak;
3. üçgen eşitsizliğini ispatlamak ve üç uzunluğun üçgen oluşturup oluşturmadığına karar vermek için kullanmak;
4. bir noktadan bir doğruya indirilen dikmenin, doğruya çizilen en kısa doğru parçası olduğunu ispatlamak ve dik üçgenler için DHK kuralını (dik açı, hipotenüs, kenar) kullanmak;
5. orta dikmeyi ve açıortayı geometrik yer olarak tanımlamak ve her birinin iki yönünü de ispatlamak.

## Başlamadan önce

Bölüm 1, 2 ve 3'e ihtiyacınız var. Bölüm 1'den: dört aksiyom, iki sütunlu ispatlar ve bir önermenin karşıtı. Bölüm 2 ve 3'ten: KAK aksiyomu, AKA, KKK ve AAK kuralları, taban açıları teoremi, dış açı eşitsizliği ve bir üçgenin iç açıları toplamı. S12 Geometri ve Dönüşümler cildinden orta dikme, açıortay ve orta nokta sözcüklerine ve orta dikmenin cetvel ve pergelle çizimine ihtiyacınız var.

::: note {for=teachers}
Bölüm, Öklid'in I.6 ve I.18 ile I.20 arasındaki önermelerini [@heath1908] Kiselev'in gösterimiyle [@kiselev2006] izler. İlk üç kısım tek bir üçgenle, son üç kısım uzaklıklar ve geometrik yerlerle ilgilidir. Üçgen eşitsizliğinin Kısım 3'teki ispatı kısadır, ama öğrenciler fazladan $D$ noktasını akıl etmekte zorlanır. Önce onlara düz bir yolun neden daha kısa olması gerektiğini sorun ve bunun açılarla ilgili bir sonuç olduğunu görmelerini sağlayın. Kısım 5 ve 6'da bir geometrik yer ispatının iki yönünü vurgulayın (@pit:iso-one-direction). Açıortay teoremindeki, dikme ayaklarına ilişkin koşul güçlü öğrencilere bırakılabilir. Kısım 1 ve 2 bir derse, Kısım 3 ve 4 birer derse, Kısım 5 ve 6 birlikte bir derse sığar.
:::
