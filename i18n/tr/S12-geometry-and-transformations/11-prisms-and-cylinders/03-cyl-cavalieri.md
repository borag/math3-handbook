---
title: Bir desteyi itmek
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/03-cyl-cavalieri.md
source_hash: "5b835aeb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:cyl-prism-volume ispatında dik bir prizma kutu parçalarına ayrılır. Eğik bir prizma bu kadar kolay kutulara ayrılmaz. Bu kısımda onun hacmini bir kâğıt destesiyle bulacağız.

## Bir kâğıt destesi

Birbirinin aynısı 16 kâğıttan oluşan bir deste alın ve onu düzgünce üst üste koyun: @fig:cyl-paper (a) içindeki gibi bir kutu elde edersiniz. Şimdi desteyi bir yandan itin, böylece her kâğıt altındaki kâğıdın üzerinde biraz kayar. Her kâğıt aynı adım kadar kayarsa deste, (b) içindeki gibi eğik bir prizma olur. Kâğıtlar farklı adımlarla kayarsa destenin yan yüzleri, (c) içindeki gibi eğrilir.

::: figure fig:cyl-paper {fig=s12-cyl-paper width=0.9}
Aynı 16 kâğıttan oluşan, yükseklikleri aynı üç deste. (a) Düz bir deste bir kutudur. (b) Her kâğıt sağa doğru aynı adım kadar itilir ve deste eğik bir prizma olur. (c) Kâğıtlar farklı adımlarla itilir ve yan yüzler eğrilir.
:::

Üç destenin hacmi aynıdır. Hepsi aynı kâğıtlardan yapılmıştır ve bir itme bir kâğıdın hacmini değiştirmez. Yükseklikleri de aynıdır ve her kâğıt, kendi yüksekliğinde aynı alana sahip ince bir kesittir.

Şimdi gittikçe daha ince kâğıtlar düşünün. Deste bir cisim olur ve her kâğıt bir kesit olur. Bu, iki cismi kesitleriyle karşılaştıran bir kurala götürür. Kural, onu 1635'te yayımlayan İtalyan matematikçi Bonaventura Cavalieri'nin adını taşır.

## Cavalieri ilkesi

::: proposition prop:cyl-cavalieri (Cavalieri ilkesi, temel bilgi)
İki cisim iki paralel düzlem arasında bulunsun. Bu iki düzleme paralel her düzlemin iki cismi alanları eşit kesitlerde kestiğini varsayalım. O zaman iki cismin hacimleri eşittir.
:::

**Cavalieri ilkesi** bu kitapta ispatsız verilen bir temel bilgidir. Kâğıt destesi onu inandırıcı kılar. Bir ispat için eğri yüzlü cisimlerde hacmin dikkatli bir tanımı gerekir ve bu ispat, integralleri içeren sonraki kitaplarda yer alır.

@fig:cyl-cavalieri ilkeyi nasıl kullandığımızı gösteriyor. İki cismi aynı zemine, zemin alt düzlem olacak şekilde dikin ve zemine paralel her düzlemin kesitlerini karşılaştırın. İki cismin şekilleri farklı olabilir. Yalnızca her yükseklikteki kesitlerin alanları aynı olmalıdır.

::: figure fig:cyl-cavalieri {fig=s12-cyl-cavalieri width=0.75}
Kare tabanının kenarı 2 olan bir kutu ile eğik bir silindir aynı zemin üzerinde durur ve yükseklikleri aynıdır. Zemine paralel bir düzlem kutuyu bir karede, silindiri bir dairede keser. İki kesitin (koyu) alanı da 4'tür. Bu her yükseklikte doğrudur, bu yüzden iki cismin hacimleri eşittir.
:::

## Eğik bir prizmanın hacmi

::: theorem thm:cyl-slanted-prism (Eğik bir prizmanın hacmi)
Taban alanı $B$ ve yüksekliği $h$ olan eğik bir prizmanın hacmi şudur:
$$V = Bh.$$
Burada $h$, iki ucun düzlemleri arasındaki uzaklıktır ve bu düzlemlere dik ölçülür.
:::

::: proof
Eğik prizmayı bir ucu üzerinde, bir zemine dikin. Yanına, aynı tabana ve aynı $h$ yüksekliğine sahip dik bir prizma dikin. @prop:cyl-same-section gereği zemine paralel her düzlem iki prizmayı da tabanın bir kopyasında keser, bu yüzden iki kesitin alanı da $B$'dir. $h$ yüksekliğinin üstünde ve zeminin altında düzlem iki prizmayı da kesmez. Cavalieri ilkesine göre iki prizmanın hacimleri eşittir. Dik prizmanın hacmi @thm:cyl-prism-volume gereği $Bh$'dir.
:::

Yani “taban çarpı yükseklik” kuralı, dik ya da eğik her prizma için geçerlidir. Şimdi başlangıçtaki soruyu cevaplayabiliriz. @fig:cyl-opening içindeki iki madenî para yığınının yüksekliği aynıdır ve her yükseklikte ikisinde de aynı büyüklükte birer madenî para vardır. Bu yüzden metal hacimleri aynıdır, beklediğimiz gibi.

::: example ex:cyl-leaning-block (Eğik duran bir blok)
Bir tahta blok eğik bir prizmadır. Her ucu 4 cm × 3 cm boyutlarında bir dikdörtgendir ve eğik yan ayrıtları 10 cm uzunluğundadır. Blok eğik durur, bu yüzden üst uç alt ucun yalnızca 8 cm üstündedir. Taban alanı $B = 4 \times 3 = 12\ \text{cm}^2$ ve yükseklik $h = 8$ cm'dir, bu yüzden $V = 12 \times 8 = 96\ \text{cm}^3$ olur.
:::

::: pitfall pit:cyl-slant-length (Eğik ayrıt yükseklik değildir)
@ex:cyl-leaning-block içinde Eren, $12 \times 10 = 120\ \text{cm}^3$ hesaplar. Eğik bir ayrıtın uzunluğunu yükseklik olarak kullanır. Oysa blok, her biri $12\ \text{cm}^2$ olan ince dikdörtgenlerden oluşan itilmiş bir destedir ve deste yalnızca 8 cm yüksekliğindedir. Hacim $96\ \text{cm}^3$'tür.
:::

İlke, her yükseklikte eşit alan ister. Eş tabanlar ve eşit yükseklikler yetmez.

::: pitfall pit:cyl-only-base (Eş tabanlar yetmez)
Kare tabanlı bir piramit ile bir kutunun tabanı aynı karedir ve yükseklikleri aynıdır. Zemindeki kesitlerinin alanları eşittir. Ama piramidin kesitleri yukarı çıktıkça küçülür, kutunun kesitleri ise küçülmez. Bu yüzden Cavalieri ilkesi burada bir şey söylemez ve hacimler farklıdır. Bölüm 12 (@thm:cone-pyramid-volume) piramidin hacminin kutunun hacminin üçte biri olduğunu gösterir.
:::

::: example ex:cyl-two-prisms (Farklı şekiller, eşit hacimler)
Bir prizma dik kenarları 6 cm ve 4 cm olan bir dik üçgenin üzerinde, bir kutu da 4 cm × 3 cm boyutlarında bir dikdörtgenin üzerinde durur. İkisi de 5 cm yüksekliğindedir. Üçgenin alanı $\frac{6 \times 4}{2} = 12\ \text{cm}^2$'dir ve dikdörtgenin alanı da $12\ \text{cm}^2$'dir. Bu yüzden her yükseklikte iki kesitin alanı $12\ \text{cm}^2$'dir ve iki cismin hacmi aynıdır: $12 \times 5 = 60\ \text{cm}^3$.
:::

::: check chk:cyl-cavalieri
1. Eğik bir prizmanın taban alanı $20\ \text{cm}^2$'dir. Üst ucu alt ucun 6 cm üstündedir ve eğik ayrıtları 7 cm uzunluğundadır. Hacmini bulun.
2. İki cisim bir zeminde durur ve yükseklikleri aynıdır. Her yükseklikte birinci cismin kesiti alanı $9\ \text{cm}^2$ olan bir kare, ikincinin kesiti alanı $9\ \text{cm}^2$ olan bir üçgendir. Hacimleri hakkında ne biliyorsunuz?
3. @fig:cyl-paper içindeki üç destenin yüzey alanı aynı mıdır? Bir gerekçe verin.
:::
