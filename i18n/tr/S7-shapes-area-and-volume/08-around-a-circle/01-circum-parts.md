---
title: Çemberin elemanları
source: content/S7-shapes-area-and-volume/08-around-a-circle/01-circum-parts.md
source_hash: "550629dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S1'de [[circle|daire]]yle tanıştınız. Dairenin kenarı yuvarlak bir eğridir; bu eğriye çember denir. Çemberin her noktası ortadaki bir noktaya aynı uzaklıktadır. Bu kısımda o noktaya ve o uzaklığa ad vereceksiniz ve çember çizmenin iki yolunu öğreneceksiniz.

## Merkez, yarıçap ve çap

@fig:circum-parts içindeki (a) resmine bakın. Ortadaki O noktası çemberin **merkez**idir. Çemberin her noktası O'ya aynı uzaklıktadır. Merkezden çember üzerindeki bir noktaya giden bir [[line-segment|doğru parçası]], çemberin bir **yarıçap**ıdır. İngilizcede “radius” (yarıçap) sözcüğünün çoğulu “radii”dir. Bir çemberin bütün yarıçapları aynı uzunluktadır ve bu uzunluğa da yarıçap deriz. Onu $r$ ile gösteririz.

::: figure fig:circum-parts {fig=s7-circum-parts width=0.9}
(a) O merkezi ve dört yarıçap. Bütün yarıçaplar aynı uzunluktadır. (b) BC çapı, merkezden geçerek çemberin bir yanından öbür yanına gider. İki yarıçaptan oluşur.
:::

Şimdi @fig:circum-parts içindeki (b) resmine bakın. BC doğru parçası çemberin bir noktasından başlar, merkezden geçer ve öbür yana gider. Bu, çemberin bir **çap**ıdır. Uzunluğuna da çap deriz ve onu $d$ ile gösteririz. Çap, çemberin en geniş yerindeki genişliğidir. Genişliği 24 cm olan bir tabağın çapı 24 cm'dir.

BC çapı iki yarıçaptan oluşur: OB ve OC. Üzerlerindeki işaretler, bu ikisinin aynı uzunlukta olduğunu gösterir. Bu bize bölümün ilk kuralını verir.

::: proposition prop:circum-diameter (Çap ve yarıçap)
Bir çemberin çapı yarıçapının iki katıdır, yarıçapı da çapının yarısıdır:
$$d = 2 \times r, \qquad r = d \div 2.$$
:::

::: proof (Neden işe yarar)
Çap O merkezinden geçer, bu yüzden O onu iki parçaya ayırır. Her parça merkezden çember üzerindeki bir noktaya gider, yani her parça bir yarıçaptır. İki yarıçapın uzunluğu da $r$'dir, bu yüzden çap $r + r = 2 \times r$ olur.
:::

::: example ex:circum-d-and-r (Birinden ötekine)
Bir madenî paranın yarıçapı 1.25 cm'dir. Çapı $2 \times 1.25 = 2.5$ cm'dir. Yuvarlak bir masanın genişliği 1.2 m'dir. Bu onun çapıdır, bu yüzden yarıçapı $1.2 \div 2 = 0.6$ m, yani 60 cm'dir.
:::

## Çember çizmek

Pergelin iki bacağı vardır: birinin ucu sivridir, öbürü bir kurşun kalem tutar. @fig:circum-draw içindeki (a) resmine bakın. Yarıçapı 3 cm olan bir çember çizmek için pergeli, bir cetvel üzerinde sivri uçla kalem arasında 3 cm olacak biçimde açın. Sivri ucu kâğıtta merkeze koyun. Sonra pergeli tepesinden tutarak çevirin ve kalemi tam bir tur döndürün. Çevirirken pergelin açıklığını değiştirmeyin.

::: figure fig:circum-draw {fig=s7-circum-draw width=0.9}
(a) 3 cm açılmış bir pergel. Sivri uç merkezde kalır, kalem etrafında döner. (b) Büyük bir çember için bir çivi, bir ip halkası ve bir kalem aynı işi görür.
:::

Pergel işe yarar, çünkü sivri uçla kalem arasındaki uzaklık değişmez. Bu yüzden kalemin çizdiği her nokta merkeze 3 cm uzaklıktadır. Çember de tam olarak budur.

Bahçedeki bir çiçek tarhı gibi büyük bir çember için pergel çok küçüktür. @fig:circum-draw içindeki (b) resmine bakın. Merkeze bir çivi ya da bir kazık çakın. Ona bir ip bağlayın, ipin öbür ucuna bir kalem ya da bir çubuk bağlayın. İpi gergin tutarak tam bir tur dönün. İpin çividen kaleme kadar olan uzunluğu yarıçaptır.

## Merkezi bulmak

Kâğıttan kesilmiş bir dairenin merkezinde işaret yoktur. Merkezi katlayarak bulabilirsiniz. Bölüm 4'te, bir dairenin merkezinden geçen her doğrunun bir simetri doğrusu olduğunu gördünüz. Bu yüzden bir daireyi iki yarısı tam üst üste gelecek biçimde ikiye katlarsanız kat yeri merkezden geçer. Kat yeri bir çaptır. @fig:circum-fold-centre içindeki resme bakın.

::: figure fig:circum-fold-centre {fig=s7-circum-fold-centre width=0.7}
(a) Daireyi ikiye katlayın: kat yeri bir çaptır. (b) Başka bir yönde yeniden katlayın. İki kat yeri merkezde kesişir.
:::

Daireyi bir kez ikiye katlayıp açın. Sonra başka bir yönde ikiye katlayıp yeniden açın. Her kat yeri bir çaptır ve her çap merkezden geçer. İki farklı çap tek bir noktada kesişir, demek ki o nokta merkezdir.

::: pitfall pit:circum-r-or-d (Yarıçap mı, çap mı?)
Her soruyu dikkatle okuyun. Genişliği 6 cm olan bir tekerleğin çapı 6 cm, yarıçapı 3 cm'dir. 6 cm açılmış bir pergel yarıçapı 6 cm olan bir çember çizer; bu çemberin çapı 12 cm'dir. Uzun olan çaptır: bir yandan öbür yana tam geçer.
:::

::: check chk:circum-parts
1. Bir çemberin yarıçapı 4.5 cm'dir. Çapı kaç cm'dir?
2. Yuvarlak bir havuzun genişliği 7 m'dir. Yarıçapı kaç m'dir?
3. Çapı 10 cm olan bir çember çizmek için pergeli kaç cm açmalısınız?
4. Kim, kazıktan çubuğa kadar 2.5 m uzunluğunda bir iple bir çember çiziyor. Çemberinin genişliği kaç m'dir?
:::
