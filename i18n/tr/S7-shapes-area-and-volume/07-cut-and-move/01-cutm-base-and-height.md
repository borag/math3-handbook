---
title: Taban ve yükseklik
source: content/S7-shapes-area-and-volume/07-cut-and-move/01-cutm-base-and-height.md
source_hash: "7d53af73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dikdörtgenin bir uzunluğu ve bir genişliği vardır ve bunlar dik açıyla kesişir. Bir paralelkenar ya da bir üçgen yatıktır, bu yüzden kenarları dik açıyla kesişmez. Bu şekillerin alanını bulmak için iki yeni sözcüğe ihtiyacımız var: taban ve yükseklik.

## Bir taban seçin

Bir şekli üzerine oturttuğumuz kenara **taban** denir. Tabanı çoğu zaman sayfanın altına çizeriz ama her kenar taban olabilir. Tabandan karşı kenara ya da karşı köşeye olan uzaklığa **yükseklik** denir. Yüksekliği tabana dik açıyla ölçeriz. Yani yükseklik tabana diktir. Şeklin orada bir dik açısı yoksa yükseklik şeklin bir kenarı değildir.

@fig:cutm-base-height içindeki (a) resmine bakın. ABCD paralelkenarında taban AB'dir ve 6 cm uzunluğundadır. Karşı kenar olan DC, AB'ye paraleldir. Kesikli bir çizgi D'den AB'ye dosdoğru iner ve ona dik açıyla değer. Bu çizgi yüksekliktir ve 4 cm uzunluğundadır. Yüksekliği DC'nin herhangi bir noktasından çizebilirsiniz. DC ile AB paralel olduğu için bu çizgilerin hepsi 4 cm uzunluğundadır.

::: figure fig:cutm-base-height {fig=s7-cutm-base-height width=0.95}
İki farklı taban seçilen bir paralelkenar. (a) Taban AB 6 cm'dir ve ona ait yükseklik 4 cm'dir. (b) Taban AD 5 cm'dir ve ona ait yükseklik 4.8 cm'dir.
:::

\(b) resminde AD kenarını taban olarak seçiyoruz. Bu kenar 5 cm uzunluğundadır. Şimdi yükseklik B'den AD doğrusuna iner ve ona dik açıyla değer. Yükseklik 4.8 cm'dir. Sayfayı AD altta olacak biçimde çevirin. Bu çizginin de (a) resmindeki gibi yükseklik olduğunu görürsünüz. Demek ki bir paralelkenarın iki yüksekliği vardır, paralel kenar çiftlerinin her biri için bir tane. Her tabanın kendi yüksekliği vardır. Bir tabanı her zaman kendi yüksekliğiyle birlikte kullanın.

## Gönyeyle bir yükseklik çizin

Bir tabana ait yüksekliği çizmek için gönyenizin dik açısının bir kenarını tabanın üzerine koyun. Gönyeyi, diğer kenarı karşı köşeye değene kadar taban boyunca kaydırın. O kenar boyunca köşeden tabana bir çizgi çizin. Sonra çizgiyi cetvelinizle ölçün. Bu, Bölüm 1'deki dik doğru çizme yöntemidir.

## Bir üçgenin yükseklikleri

Bir üçgenin üç kenarı vardır, bu yüzden üç tabanı vardır. Her taban için yükseklik, karşı köşeden tabana dik açıyla iner. @fig:cutm-tri-heights içindeki resim, taban altta olduğunda yüksekliğin nereye düştüğünü gösteriyor.

::: figure fig:cutm-tri-heights {fig=s7-cutm-tri-heights width=0.95}
Üç üçgende üst köşeden inen yükseklik. (a) Bir dar açılı üçgen: yükseklik üçgenin içindedir. (b) Bir dik üçgen: yükseklik bir kenardır. (c) Bir geniş açılı üçgen: yükseklik üçgenin dışındadır ve uzatılarak çizilen tabana değer.
:::

Dar açılı bir üçgende yükseklik üçgenin içindedir. Bir dik üçgende dik açıyı oluşturan iki kenar birbirine diktir. Bu yüzden bunlardan biri taban ise öbürü yüksekliktir. Geniş açılı bir üçgende üst köşeden inen yükseklik üçgenin dışına düşebilir. O zaman tabanı noktalı bir çizgiyle uzatın. Yükseklik bu uzatılmış doğruya dik açıyla değer. Yine de bu yüksekliktir: köşeden taban doğrusuna olan uzaklıktır.

::: example ex:cutm-which-height (Hangi doğru yüksekliktir?)
Bir paralelkenarın kenarları 9 cm ve 5 cm'dir. 9 cm'lik kenara ait yükseklik 4 cm'dir. Kim, yüksekliğin 5 cm olduğunu söylüyor, çünkü eğik kenar tabandan üste gidiyor. Ama eğik kenar tabana dik değildir. Yükseklik, tabandan üste dosdoğru çıkan en kısa yoldur. Taban ile üst kenar arasındaki her eğik çizgi daha uzundur. Demek ki yükseklik 4 cm'dir ve eğik kenardan daha kısadır.
:::

::: pitfall pit:cutm-slant (Eğik kenar yükseklik değildir)
Yükseklik de eğik kenar da tabandan karşı kenara gider, bu yüzden bunları karıştırmak kolaydır. Çizgiyi gönyenizin dik açısıyla deneyin. Tabana dik açıyla değmiyorsa yükseklik değildir. Bir paralelkenarın yüksekliği hiçbir zaman eğik kenarından uzun değildir ve paralelkenar yatıksa ondan kısadır.
:::

::: check chk:cutm-base-height
1. @fig:cutm-base-height içindeki (a) resminde taban AB'dir. Tabanın karşısındaki kenar hangisidir? Yükseklik kaçtır?
2. Geniş açılı bir üçgen çizin. En uzun kenarı taban olarak seçin. Yükseklik üçgenin içinde mi, dışında mı? Sonra geniş açının yanındaki daha kısa bir kenarı taban olarak seçin ve soruyu yeniden cevaplayın.
3. Bir dik üçgenin kenarları 3 cm, 4 cm ve 5 cm'dir. Dik açı, 3 cm ile 4 cm'lik kenarların arasındadır. Taban 4 cm'lik kenar ise yükseklik kaçtır?
:::
