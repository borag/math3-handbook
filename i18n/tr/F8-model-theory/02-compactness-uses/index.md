---
title: Kompaktlık ve ilk kullanımları
source: content/F8-model-theory/02-compactness-uses/index.md
source_hash: "e909ad7a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir haritada sonsuz sayıda ülke var ve onu, komşular farklı renkler alacak biçimde dört renkle boyamak istiyoruz. Her ülkenin yerine bir nokta koyun ve komşuları bir çizgiyle birleştirin. Sonuç sonsuz bir çizgedir ve @fig:cpct-opening bunun bir parçasını gösterir. Her sonlu parça boyanabilir; sağda üç parça boyamalarıyla birlikte duruyor.

::: figure fig:cpct-opening {fig=f8-cpct-opening width=0.95}
Solda: düzlemdeki sonsuz bir çizgenin bir bölümü ve üç sonlu parça. Sağda: üç parça ve her biri için bir boyama. Sayılar renklerdir. $v$ noktası ilk iki parçanın içindedir; rengi bir boyamada 1, öbüründe 3'tür. Resim, çizgenin geri kalanını ve parçaların bütün öbür boyamalarını göstermez.
:::

Boyamalar birbirine uymuyor. $v$ noktasında birinci parça 1, ikinci parça 3 diyor. Daha büyük bir parçanın kendi boyamaları vardır ve bunların hiçbiri elimizdekileri sürdürmek zorunda değildir. Demek ki parçalar hakkında bildiklerimizin birleşimini almak yetmez. Yine de bütün çizgenin bir boyaması var mıdır?

Vardır ve çizgede hiçbir örüntüye gerek yoktur. Bir boyamanın koşullarını birinci mertebeden cümleler olarak yazarız: her koşul için küçük bir cümle. Bu cümlelerin sonlu bir kümesi sonlu bir parçadan söz eder, dolayısıyla bir modeli vardır. Kompaktlık teoremi gereğince bütün cümlelerin birlikte bir modeli vardır ve boyama ondan okunur.

Bu bölüm bu akıl yürütmeyi her kısmında kullanır. İlk üç kısım nesneler bulur: bir boyama, bir doğrusal sıralama, bir grup üzerinde bir sıralama. Kısım 2.4 ve 2.5, bir teorinin aksiyomlarının biçiminin, modellerinin sınıfında nasıl göründüğünü sorar. Kısım 2.6 ve 2.7 iki teoriyi birleştirir ve gizli bir tanımın açık hâle getirilebileceğini gösterir. Kısım 2.8 ve 2.9 sonsuz kümelerde ve sonsuz dizilerde düzen bulur. Bölüm 11, son kısmın dizilerinden modeller kurar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonsuz bir nesne hakkındaki bir ifadeyi, sonlu parçaları hakkındaki aynı ifadeden ispatlamak;
- böyle bir ispatın ne zaman başarısız olduğunu fark etmek ve neyi vermediğini söylemek;
- örneklerde, bir grubun çarpmanın koruduğu bir sıralaması olup olmadığına karar vermek;
- bir teorinin evrensel aksiyomları ya da “her biri için vardır” biçiminde aksiyomları olup olmadığına karar vermek;
- bir yapının iki elemanter genişlemesini amalgamlamak ve iki teorinin ortak bir modelini bulmak;
- bir örnekte bir ara formül bulmak ve bir yüklemin tanımı olmadığını göstermek;
- Ramsey teoremini ispatlamak ve sonlu biçimini kompaktlıkla elde etmek;
- bir elemanter genişlemede her sıra tipinden bir ayırt edilemez dizi bulmak.

## Ön koşullar

F2'den [[compactness-theorem|kompaktlık teoremine]] (@thm:lsk-compactness) ve bunun sonuçlar için olan biçimine (@cor:lsk-compactness-consequence) ihtiyacınız var. Bölüm 1'den yeni sabitlere (@lem:mstr-new-constants), diyagramlara (@prop:mstr-diagram), kısmi elemanter dönüşümlerin genişletilmesine (@thm:mstr-extend-map) ve elemanter zincirlerin birleşimlerine (@thm:mstr-elementary-chain) ihtiyacınız var. Kısım 2.3, sonlu üreteçli değişmeli grupların yapısını (@cor:fab-torsion-free) ve grupların sunumlarını (@def:pres-presentation) kullanır. Kısım 2.4 [[field-of-fractions|kesirler cismini]] (@def:idom-field-of-fractions) kullanır. Kısım 2.8, F3'teki ikililer için Ramsey teoreminden (@thm:club-ramsey) başlar.
