---
title: Prizmalar ve kesitler
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/01-cyl-prisms.md
source_hash: "f9529e1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kurşun kalem, iki ucu üçgen olan bir çikolata ve bir oda birer prizmadır. Bu kısımda S7'den bildiğiniz prizmanın parçalarını hatırlayacak ve prizmaları düzlemlerle keseceksiniz.

## Taban ve yükseklik

S7, Bölüm 11'de gördüğünüz gibi bir [[prism|prizmanın]] birbirine eş çokgenler olan iki ucu ve ucun her kenarı için bir dikdörtgen yüzü vardır. Bu bölümde uçlardan herhangi birine prizmanın tabanı diyoruz. Tabanın alanını $B$ ile yazıyoruz. Prizmanın $h$ yüksekliği, iki ucu arasındaki uzaklıktır.

@fig:cyl-parts içindeki resme bakın. Birinci prizma bir ucunun üzerinde durur, bu yüzden tabanı altta ve üsttedir. İkinci prizma bir ev biçimindedir ve yan yatar. Tabanı evin ucundaki beşgendir, yerdeki dikdörtgen değil. Yüksekliği evin uzunluğudur.

::: figure fig:cyl-parts {fig=s12-cyl-parts width=0.8}
(a) Her ucu üçgen olan dik bir prizma. Üst uç bir $B$ tabanıdır ve $h$ yüksekliktir. (b) Yan yatan, ev biçimindeki bir prizma. $B$ tabanı öndeki beşgendir, $h$ yüksekliği de prizmanın uzunluğudur.
:::

Bir prizmanın tabanını bulmak için birbirine eş çokgenler olan ve karşılıklı duran iki yüz arayın. Prizmada böyle birden fazla çift varsa, bir kutuda olduğu gibi, istediğiniz çifti seçebilirsiniz. Bir kutuda üç çift eş dikdörtgen vardır, bu yüzden bir kutunun her yüzü taban olabilir.

S7'deki prizmaların yan yüzleri dikdörtgendir. Bu prizmalar diktir: yan ayrıtlar uçlarla dik açı yapar. Bu bölümün ilerleyen kısımlarında bir prizmanın üst ucunu yana da iteceğiz. O zaman yan yüzler paralelkenar olur ve prizma eğilir. Böyle bir prizmaya eğik prizma deriz. Yüksekliği yine iki ucunun düzlemleri arasındaki uzaklıktır ve bu düzlemlere dik ölçülür.

## Bir cismi kesmek

Bir somun ekmeği, bir salatalığı ya da bir çikolatayı bıçakla kesin. Gördüğünüz düz yüz, kesimin biçimidir.

::: definition def:cyl-cross-section (Kesit)
Bir cismin **kesit**i, bir düzlemin cismi kestiği yerdeki düz şekildir.
:::

Bir cismin, onu kesen her düzlem için bir tane olmak üzere birçok kesiti vardır. Bir prizma için en yararlı düzlemler tabana paraleldir. @fig:cyl-cross-section, her ucu düzgün beşgen olan bir prizmayı ve bir silindiri gösteriyor. Tabana paralel bir düzlem her cismi, tabanın bir kopyası olan bir şekilde keser.

::: figure fig:cyl-cross-section {fig=s12-cyl-cross-section width=0.8}
Tabana paralel bir düzlemle (kesikli çizgi) kesilen cisimler. (a) Her ucu beşgen olan bir prizmanın kesiti, uçlara eş bir beşgendir. (b) Bir silindirin kesiti, uçlara eş bir dairedir.
:::

::: proposition prop:cyl-same-section (Bir prizmanın kesitleri)
Bir prizmanın tabanına paralel bir düzlemle yapılan her kesit, tabanla aynı biçime ve büyüklüğe sahiptir. Yani böyle her kesitin alanı $B$'dir. Bu, dik prizmalar ve eğik prizmalar için doğrudur.
:::

::: proof
Prizmanın üst ucu, tabana tek bir [[translation|öteleme]] uygulanarak elde edilir. Her yan ayrıt tabanın bir $P$ köşesini üstteki $P'$ köşesine bağlar ve bütün yan ayrıtlar paraleldir ve aynı uzunluktadır. Tabanın $t$ kadar yukarısındaki, tabana paralel bir düzlem, her yan ayrıtı uzunluğunun aynı $\frac{t}{h}$ kesrinde keser. Bu yüzden kesitin her köşesi, tabanın bir köşesine aynı ötelemenin uygulanmasıyla elde edilir: tabandan üste giden ötelemenin $\frac{t}{h}$ kesri. Kesitin kenarları yan yüzler üzerinde durur ve her biri ötelenmiş iki köşeyi bağlar. Böylece kesit, tabanın tek bir ötelemeyle ötelenmiş hâlidir. Bir öteleme, @sec:mov-slides içinde düzlemin ötelemelerinde olduğu gibi bütün uzunlukları ve bütün açıları korur. Bu yüzden kesit tabanın bir kopyasıdır ve alanı $B$'dir.
:::

İspat, yan ayrıtlar paralel olduğu için işe yarar. Ayrıtları bir noktada birleşen bir cismin, örneğin bir piramidin, kesitleri yukarı doğru küçülür. Piramit bir prizma değildir.

::: example ex:cyl-which-prisms (Prizma mı, değil mi?)
- Altı düz yüzü olan yeni bir kurşun kalem bir prizmadır. Tabanı bir altıgendir.
- Bir tuğla bir prizmadır. Yüzlerinin her biri taban olabilir.
- Bir çorba konservesi prizma değildir, çünkü uçları dairedir ve yanı eğridir. O bir silindirdir.
- Kare tabanlı bir piramit prizma değildir. Tabanına paralel bir kesit karedir ama kesim yukarı çıktıkça kare küçülür.
:::

::: pitfall pit:cyl-floor-base (Yerdeki yüz)
Tom, @fig:cyl-parts (b) içindeki evin tabanının yerdeki dikdörtgen olduğunu söylüyor. Ama yere paralel kesitler, çatı daraldığı için farklı genişliklerde dikdörtgenlerdir. Taban, kopyaları cismi dolduran bir yüz olmalıdır: burada öndeki beşgen.
:::

Bir prizmanın başka kesimleri başka biçimlerde olabilir. Bir küpü üç köşesinden geçecek biçimde keserseniz kesit bir üçgen olur. Ortasından eğik bir bıçakla keserseniz kesit bir altıgen olabilir. Bu bölümde yalnızca tabana paralel kesimleri kullanıyoruz.

::: check chk:cyl-prisms
1. Her ucu üçgen olan ve 20 cm uzunluğunda bir çikolatanın tabanı nedir ve yüksekliği nedir?
2. Bir kutu 5 cm × 4 cm × 3 cm boyutlarındadır. Taban olabilecek üç yüz çiftini adlandırın ve her biri için yüksekliği verin.
3. Ayrıtları 4 cm olan bir küp, alt yüzüne paralel ve onun 1 cm üstündeki bir düzlemle kesiliyor. Kesitin biçimi nedir ve alanı kaçtır?
:::
