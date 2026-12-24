---
title: Katla ve eşleştir
source: content/S7-shapes-area-and-volume/04-folding-and-turning/01-symm-fold.md
source_hash: "f66c443c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in kelebeğinin birbirine uyan iki yarısı var. Bu kısımda bunun için bir test öğreneceksiniz: şekli katlayın ve bakın. Ayrıca bir yarıdaki her noktanın öbür yarıda nereye gittiğini göreceksiniz.

## Katlama testi

Bir kâğıt parçasına bir şekil çizin ve onu kesip çıkarın. Şekli bir doğru boyunca katlayın, böylece bir parça öbür parçanın üstüne gelsin. Sonra katlanmış şekli ışığa tutun.

- İki parça tam olarak uyuyorsa, yani iki yanda da dışarı taşan kâğıt yoksa, kat yeri şeklin **simetri doğrusu**dur. @fig:symm-fold-test içindeki (a) resminde yer alan kalp bir örnektir.
- Dışarı taşan kâğıt varsa kat yeri bir simetri doğrusu değildir.

En az bir simetri doğrusu olan şekle **simetrik** denir. Simetri doğrusu şekli aynı büyüklükte ve aynı biçimde iki yarıya böler. Bir yarı, öbür yarının ayna görüntüsüdür.

::: figure fig:symm-fold-test {fig=s7-symm-fold-test width=0.8}
(a) Kalbin ortasından inen kat yeri bir simetri doğrusudur. (b) L harfinin ortasından inen kat yeri simetri doğrusu değildir: sağ parçanın kesik çizgiyle çizilmiş görüntüsü sol parçanın üstüne oturmaz.
:::

@fig:symm-fold-test içinde ve bu bölümün bütün resimlerinde simetri doğrusu, çizgi ve noktalardan oluşan kesikli bir doğru olarak çizilir. (b) resmindeki L şekline bakın. Kat yeri şeklin ortasından, yukarıdan aşağıya geçer. Ama katladığımızda L'nin ayağı solda, uzun kısmı sağda dışarı taşar. Bir şeklin ortasından geçen doğru her zaman bir simetri doğrusu değildir.

::: example ex:symm-cut-out (Simetrik bir şekil kesin)
Bir kâğıdı ortadan ikiye katlayın. Katlanmış kâğıda yarım bir kalp çizin, kalbin ortası kat yerinde olsun. Çizginiz boyunca iki katı birden kesin. Kâğıdı açın. Bütün bir kalp elde edersiniz ve kat yeri bir simetri doğrusudur, çünkü iki yarı birlikte kesilmiştir. Kâğıttan bebekler, yıldızlar ve maskeler bu şekilde kesilir.
:::

## Ayna testi

Küçük bir ayna ikinci bir test sağlar. Aynayı sayfa üzerinde, sınamak istediğiniz doğru boyunca dik olarak durdurun. Aynaya bir yandan bakın. Şeklin bir yarısını ve onun aynadaki görüntüsünü görürsünüz. Bu görüntü şeklin tamamıyla aynıysa doğru bir simetri doğrusudur. Bu test, katlayamayacağımız, kitaptaki şekiller için iyidir.

::: check chk:symm-fold
1. Bir A4 kâğıdını kısa kenarlar buluşacak biçimde katlayın. Kat yeri kâğıdın bir simetri doğrusu mu? Bir simetri doğrusu olan ikinci bir kat yeri bulun.
2. Büyük A harfini bir kâğıt parçasına büyük yazın. İki yarısı uyacak biçimde onu nereden katlayabilirsiniz?
3. Eren şöyle diyor: “Bir şeklin ortasından geçen doğru her zaman bir simetri doğrusudur.” @fig:symm-fold-test içindeki L'ye bakın. Eren haklı mı?
:::

## Bir nokta nereye gider?

Bir simetri doğrusu boyunca katladığımızda bir yarının her noktası öbür yarının bir noktasının üstüne düşer. Bu noktaya onun görüntüsü deriz. Kelebekte her boya lekesi görüntüsünü öbür kanada basmıştı. @fig:symm-point-image bir ABC üçgenini ve onun $A'B'C'$ görüntüsünü gösteriyor. $A'$ simgesini “A üssü” diye okuruz. A'nın düştüğü noktadır.

::: figure fig:symm-point-image {fig=s7-symm-point-image width=0.6}
Bir üçgen ve onun ayna görüntüsü. A'dan görüntüsü $A'$'ne çizilen [[line-segment|doğru parçası]] simetri doğrusunu M noktasında dik açıyla keser. İşaretler AM ile $MA'$'nün aynı uzunlukta olduğunu gösterir.
:::

A ile $A'$'nü birleştirin ve ölçün. Aynısını B ile $B'$ için, C ile $C'$ için de yapın. Her seferinde aynı iki bilgiyi bulursunuz.

::: proposition prop:symm-point-image (Bir nokta ve görüntüsü)
Bir doğru boyunca katlayın ve A noktası $A'$ noktasının üstüne düşsün. O zaman A ve $A'$ doğruya aynı uzaklıktadır ve doğrunun zıt yanlarındadır. $AA'$ doğru parçası doğruya [[perpendicular|dik]]tir.
:::

::: proof (Neden işe yarar)
$AA'$ doğru parçası doğruyu M noktasında kessin. M kat yerinin üzerindedir, bu yüzden kat onu oynatmaz. Katladığımızda A, $A'$'nün üstüne düşer ve M olduğu yerde kalır. Bu yüzden MA doğru parçası $MA'$ doğru parçasının üstüne düşer ve ikisinin uzunluğu aynıdır. MA ile doğru arasındaki açı da $MA'$ ile doğru arasındaki açının üstüne düşer, yani bu iki açı aynı büyüklüktedir. Yan yana gelen bu iki açı bir doğru açı oluşturur. Bir doğru açı oluşturan iki eşit açı dik açıdır. Bölüm 1'de denetleyicinizin köşesini dik açı yapan neden de budur.
:::

Bu bilgi, bir noktanın görüntüsünü katlamadan çizmenin bir yolunu verir. Noktadan doğruya dik açıyla bir doğru parçası çizin. Onu ölçün. Doğrunun öbür yanında aynı uzunluk kadar ilerleyin. Doğru parçanızın ucu görüntüdür. Simetri doğrusu üzerindeki noktalar yer değiştirmez: her biri kendi görüntüsüdür.

::: example ex:symm-image-point (Bir görüntü çizin)
Bir P noktası bir doğrunun solunda ve doğruya 3 cm uzaklıktadır. Görüntüsü nerededir? Gönyeyi doğrunun üzerine koyun ve P'den doğruya dik açıyla bir doğru parçası çizin. Uzunluğu 3 cm'dir. Onu doğrunun sağ yanında 3 cm daha uzatın. Yeni uç $P'$ görüntüsüdür. $PP'$ doğru parçası 6 cm uzunluğundadır ve doğru onu ortadan keser.
:::

::: check chk:symm-image
1. Bir nokta bir simetri doğrusuna 25 mm uzaklıkta. Görüntüsü noktadan ne kadar uzaktır?
2. Bir doğru ve onun bir yanında bir üçgen çizin. Üçgenin görüntüsünü cetvel ve gönyeyle çizin. Çiziminizi bir aynayla kontrol edin.
3. Simetri doğrusu üzerindeki bir noktanın görüntüsü nerededir?
:::
