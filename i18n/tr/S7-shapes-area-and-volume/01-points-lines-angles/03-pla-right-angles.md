---
title: Dik açılar ve kâğıt gönye
source: content/S7-shapes-area-and-volume/01-points-lines-angles/03-pla-right-angles.md
source_hash: "f4f625ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı açılar özeldir, çünkü onları cetvelsiz ve başka bir araç olmadan yapabiliriz. Bu kısımda bir kâğıt parçasını katlayarak dik açı yapacaksınız. Sonra onunla her açıyı dört türden birine ayıracaksınız.

## Kâğıttan bir gönye yapın

Kenarı yırtılmış bir kâğıt parçası alın. @fig:pla-fold-tester ne yapacağınızı gösteriyor.

1. Kâğıt parçasını herhangi bir yerden bir kez katlayın. Kat yerini düzce bastırın. Kat yeri düz bir kenardır.
2. Düz kenarın iki yarısı üst üste gelecek biçimde bir kez daha katlayın. Yine düzce bastırın.
3. İki kat yerinin buluştuğu yeni köşe sizin gönyenizdir.

::: figure fig:pla-fold-tester {fig=s7-pla-fold-tester width=0.95}
(a) İlk katlama. (b) Kat yeri düz bir kenardır; kesikli çizgi ikinci kat yeridir. (c) Köşe bir dik açıdır. (d) Açılınca kat yerleri dört dik açı oluşturur.
:::

## Doğru açılar ve dik açılar

@fig:pla-fold-tester içindeki (b) resminde ilk kat yerine bakın. Kat yerinin üzerine bir nokta koyun ve kat yerinin bu noktanın iki yanındaki iki parçasına bakın. Bunlar noktadan çıkan iki ışındır ve zıt yönleri gösterirler. Birlikte bir doğru oluştururlar. Bir açının iki kolu zıt yönleri gösteriyorsa tek bir doğru oluşturur. Bu açı bir **doğru açı**dır. Bir yarım dönüştür.

İkinci kat yeri, doğru açıyı iki açıya böler. Kenarın iki yarısı üst üste geldiği için iki açı birbirinin üstüne biner. Bu yüzden aynı büyüklüktedirler. Bir **dik açı**, bir doğru açının yarısıdır. Bir sayfanın köşesi ya da bir [[square|karenin]] köşesi gibi dik bir köşedeki açıdır. Dik açıyı, @fig:pla-fold-tester içindeki (c) resminde olduğu gibi köşesine küçük bir kare çizerek gösteririz.

::: proposition prop:pla-four-right (Bir noktanın çevresinde dört dik açı)
Yan yana duran iki dik açı bir doğru açı oluşturur. Bir noktanın çevresindeki dört dik açı bir tam dönüşü doldurur.
:::

::: proof (Neden işe yarar)
Gönyeyi @fig:pla-fold-tester içindeki (d) resminde olduğu gibi açın. İkinci kat yeri, ilk kat yerinin üstündeki doğru açıyı iki eşit açıya böldü, yani her biri bir dik açıdır. Yan yana duran iki dik açı doğru açıyı oluşturur. İlk kat yerinin altında da kâğıt katlanmıştı, yani orada iki dik açı daha vardır. Dört dik açı, kat yerlerinin kesiştiği noktanın çevresini tamamen dolaşır. İki doğru açı, biri ilk kat yerinin üstünde biri altında, bir tam dönüşü doldurur. Demek ki dört dik açı bir tam dönüşü doldurur.
:::

## Dört açı türü

Artık açıları ayırabiliriz. Her açıyı bir dik açıyla ve bir doğru açıyla karşılaştırırız. @fig:pla-angle-kinds dört türü gösteriyor.

- Bir **dar açı**, bir dik açıdan küçüktür.
- Bir dik açı, bir doğru açının yarısıdır.
- Bir **geniş açı**, bir dik açıdan büyük ve bir doğru açıdan küçüktür.
- Bir doğru açı, bir yarım dönüştür. Kolları tek bir doğru oluşturur.

::: figure fig:pla-angle-kinds {fig=s7-pla-angle-kinds width=0.85}
Kolları aynı uzunlukta olan dört açı türü.
:::

## Gönyeyi kullanın

Bir açıyı kontrol etmek için gönyenizin köşesini açının köşesine koyun. Katlı kenarlardan birini bir kolun üzerine yatırın. Sonra öbür kola bakın. @fig:pla-tester-check olabilecek üç durumu gösteriyor.

::: figure fig:pla-tester-check {fig=s7-pla-tester-check width=0.8}
Üç açının üzerinde gönye; katlı kenarlardan biri alttaki kolun üzerinde.
:::

- Öbür kol gönyenin köşesinin içindedir. Açı dardır.
- Öbür kol gönyenin öbür kenarı boyunca uzanır. Açı bir dik açıdır.
- Öbür kol gönyenin dışındadır ve iki kol bir doğru oluşturmaz. Açı geniştir.

::: example ex:pla-classroom (Bir odadaki açılar)
Kim sınıfındaki köşeleri kontrol ediyor. Kapının köşesi, tahtanın köşesi ve kitabının köşesi dik açıdır. Saatin akrebi ile yelkovanı saat 2 iken bir dar açı yapar. Sonuna kadar açılmış bir dizüstü bilgisayar, ekranla tuşlar arasında bir geniş açı yapar.
:::

## Yatık duran dik açılar

Bir dik açının kollarından birinin sayfada düz durması gerekmez. Masanın üzerinde bir kitabı döndürün, köşeleri yine dik açı olarak kalır. @fig:pla-tilted yatık duran üç dik açıyı gösteriyor.

::: figure fig:pla-tilted {fig=s7-pla-tilted width=0.75}
Üç yöndeki dik açılar ve döndürülmüş bir kare.
:::

::: pitfall pit:pla-tilted (Bir dik açı herhangi bir yönü gösterebilir)
Eren, @fig:pla-tilted içindeki (b) resminde döndürülmüş kareye bakıp şöyle diyor: “Bu bir kare değil. Düz duran bir köşesi yok.” Ama bir açının büyüklüğü onu döndürdüğümüzde değişmez. Gönyenizi sayfayla birlikte döndürün, her köşeye uyar. Demek ki döndürülmüş şekil hâlâ dört dik açılı bir karedir.
:::

::: check chk:pla-right
1. Bir gönye yapın. Oturduğunuz odada üç dik açı, bir dar açı ve bir geniş açı bulun.
2. Saat 3 iken bir saatin akrebi ile yelkovanı nasıl bir açı yapar? Saat 6 iken?
3. Bir dik açı, bir doğru açının yarısından büyük mü, küçük mü? Nedenini söyleyin.
:::
