---
title: Çitler, direkler ve çerçeveler
source: content/S7-shapes-area-and-volume/05-perimeter/04-perim-stories.md
source_hash: "b49c4170"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İnsanlar bir şeklin çevresine bir şey koyacakları zaman çevre uzunluğuna ihtiyaç duyar: bir tarlanın çevresine çit, bir resmin çevresine çerçeve, bir kekin çevresine kurdele, bir havuzun çevresine karo kenarlık. Her hikâyeyi iki kez okuyun. Önce şekli ve kenarlarını bulun, sonra şeklin çevresine ne konacağını bulun.

## Önce tek birim

Bir şeklin kenarları her zaman aynı birimde verilmez. Toplamadan önce bütün uzunlukları tek birimle yazın, S6, Bölüm 8'de yaptığınız gibi.

::: example ex:perim-desk (Bir masa)
Eren'in masasının üstü 1.2 m uzunluğunda ve 60 cm genişliğinde. Eren kenarın çevresine, baştan sona bir şerit bant yapıştırmak istiyor. Ne kadar bant gerekir? İki kenarı da santimetre ile yazın: 1.2 m, 120 cm eder. Çevre uzunluğu $2 \times (120 + 60) = 2 \times 180 = 360$ cm, yani 3.6 m'dir.
:::

::: pitfall pit:perim-mixed (Karışık birimler)
Canan masanın çevre uzunluğunu $2 \times (1.2 + 60) = 122.4$ diye buluyor. Ama 1.2 metreyi, 60 santimetreyi sayar. Bu yüzden toplamın bir anlamı yoktur. Önce uzunluklardan birinin birimini değiştirin, sonra toplayın.
:::

## Çit direkleri

Bir çit için direk gerekir. Direkler çit boyunca eşit aralıklarla duruyorsa, çevre uzunluğu kaç direk gerektiğini söyler. @fig:perim-posts içindeki resme bakın.

::: figure fig:perim-posts {fig=s7-perim-posts width=0.75}
(a) Çit boyunca her 2 m'de bir direk olan 10 m'ye 6 m'lik bir bahçe: 16 direk. (b) Her 2 m'de bir direk olan 10 m uzunluğunda düz bir çit: 6 direk.
:::

::: example ex:perim-posts-ring (Bir bahçenin çevresindeki direkler)
@fig:perim-posts içindeki (a) resminde yer alan bahçe 10 m'ye 6 m olduğundan çiti $2 \times (10 + 6) = 32$ m uzunluğundadır. Her 2 m'de bir direk durur. Bu yüzden çitte 2 m'lik $32 \div 2 = 16$ aralık vardır. Çevresinde yürüyün: her aralıktan sonra bir direkle karşılaşırsınız ve son aralıktan sonra ilk direğe dönersiniz. Yani direk sayısı aralık sayısı kadardır: 16 direk.
:::

::: pitfall pit:perim-posts-line (Düz bir çit için bir direk fazla gerekir)
Eren bir duvar boyunca 10 m'lik düz bir çit yapıyor ve her 2 m'ye bir direk koyuyor. “$10 \div 2 = 5$ direk” diyor. @fig:perim-posts içindeki (b) resminde sayın. 5 aralık var ama her aralığın iki ucunda da direk gerekir. Bu yüzden 6 direk vardır. Düz bir çit kapanmaz, bu yüzden aralıktan bir direk fazla gerekir. Bir şeklin çevresindeki çit kapanır, bu yüzden direk sayısı aralık sayısı kadardır.
:::

## Çerçeveler ve kenarlıklar

Bir çerçeve bir resmin çevresine gelir. Çerçevenin içi resmin kenarına değer. Çerçevenin dışı daha büyüktür, çünkü çerçevenin bir genişliği vardır. @fig:perim-frame içindeki resme bakın.

::: figure fig:perim-frame {fig=s7-perim-frame width=0.45}
2 cm genişliğinde bir çerçevedeki 20 cm uzunluğunda, 15 cm yüksekliğinde bir fotoğraf. Çerçevenin dışı 24 cm uzunluğunda ve 19 cm yüksekliğindedir.
:::

::: example ex:perim-frame (Fotoğraf çerçevesi)
Kim, 20 cm uzunluğunda ve 15 cm yüksekliğinde bir fotoğrafı 2 cm genişliğinde bir çerçeveye koyuyor. Çerçeve solda 2 cm, sağda 2 cm ekler. Bu yüzden çerçevenin dışı $20 + 2 + 2 = 24$ cm uzunluğundadır. Aynı şekilde yüksekliği $15 + 2 + 2 = 19$ cm olur. Dış kenarın çevre uzunluğu $2 \times (24 + 19) = 86$ cm'dir. Fotoğrafın kenarı ise yalnızca $2 \times (20 + 15) = 70$ cm'dir.
:::

## Ne kadar tutar?

Bir çit, bir bant ya da bir kenarlığın her metresi aynı fiyata geliyorsa, önce çevre uzunluğunu bulun, sonra çarpın.

::: example ex:perim-cost (Ördek çiti)
Açılış hikâyesindeki bahçe tarhının çiti 20 m uzunluğundadır. Çitin her metresi 5 lira tutar. Bu yüzden çit $20 \times 5 = 100$ lira tutar. Eren'in 10 m'si yalnızca 50 lira tutardı ama iki kenarı açık bırakırdı ve ördekler içeri girerdi.
:::

::: check chk:perim-stories
1. Bir halı 2.5 m uzunluğunda ve 1.5 m genişliğinde. Halının çevresine kaç metre kenarlık gerekir?
2. Kare biçimli bir tarlanın kenarları 40 m. Her köşede bir direk var, sonra çit boyunca her 5 m'de bir direk duruyor. Kaç direk vardır?
3. 30 cm'ye 20 cm'lik bir resmin 3 cm genişliğinde bir çerçevesi var. Çerçevenin dış kenarının çevre uzunluğu kaçtır?
4. Bandın her metresi 2 lira tutuyor. @ex:perim-desk örneğindeki masanın çevresindeki bant ne kadar tutar? Dükkân yalnızca tam metre sattığı için önce tam metreye yukarı yuvarlayın.
:::
