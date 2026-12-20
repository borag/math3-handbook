---
title: Küpün açınımları
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/02-nets-of-a-cube.md
source_hash: "7c9f4d15"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küp kutuyu ayrıtlarının bazıları boyunca kesin ve düz olarak açın. Birbirine bağlı altı kare elde edersiniz. Bu kısımda altı karenin hangi dizilişlerinin yeniden katlanıp küp olduğunu öğreneceksiniz.

## Bir küpü açın

Boşluk ve çakışma olmadan katlanıp bir cisim oluşturan düz şekle o cismin **açınım**ı denir. @fig:nets-fold (a) bir küpün açınımını gösteriyor. Artıya benziyor. Ortadaki kare küpün tabanıdır. Çevresindeki dört kareyi yukarı katlayın: ön, arka, sol ve sağ yüzleri oluştururlar. Son kare katlanıp üst yüzü oluşturur.

::: figure fig:nets-fold {fig=s7-nets-fold width=0.65}
(a) Artı biçiminde bir küp açınımı. Her karenin üzerinde oluşturduğu yüzün adı var. (b) Katladıktan sonra küp. Üst, ön ve sağ yüzü görebilirsiniz.
:::

Açınımda küpün her yüzü için bir tane olmak üzere 6 kare vardır. Katladığınızda açınımın iki kenarı bir araya gelerek küpün bir ayrıtını oluşturur. @fig:nets-fold (a) içindeki açınımda iki karenin birleştiği 5 iç kenar ve dış çevresinde 14 kenar vardır. 14 dış kenar ikişer ikişer bir araya gelip küpün 7 ayrıtını oluşturur ve $5 + 7 = 12$ eder.

## Zihninizde katlayın

Bir dizilişi makas kullanmadan deneyebilirsiniz. Karelerden birini taban seçin. Sonra diğer kareleri teker teker yukarı katlayın ve her birinin hangi yüzü oluşturduğunu söyleyin. İki kare aynı yüzü oluşturmak istiyorsa dizilişin açınım olmadığını anlarsınız. İki bilgi bu denemeyi hızlandırır.

::: proposition prop:nets-opposite (Açınımda karşılıklı yüzler)
Bir küp açınımında düz bir sırada üç kare alın. Birinci ve üçüncü kare küpün karşılıklı yüzlerini oluşturur.
:::

::: proof (Neden işe yarar)
Ortadaki kare küpün tabanı olsun. Birinci kare, tabanın bir kenarı boyunca yukarı katlanır ve bir yan yüzü oluşturur. Üçüncü kare, tabanın karşı kenarı boyunca yukarı katlanır. Böylece birinci yüzün karşısındaki yan yüzü oluşturur.
:::

::: proposition prop:nets-not-net (Hiç katlanmayan iki diziliş)
Altı karenin bir dizilişinde düz bir sırada beş kare ya da bir nokta çevresinde dört kare varsa, bu diziliş bir küp açınımı değildir.
:::

::: proof (Neden işe yarar)
Bir sırada beş kare alın. @prop:nets-opposite gereği birinci ve üçüncü kare karşılıklı yüzleri oluşturur. Üçüncü ve beşinci kare de karşılıklı yüzleri oluşturur. Böylece birinci ve beşinci kare aynı yüzü oluşturur ve çakışır. Şimdi bir nokta çevresinde dört kare alın. Bir küpün köşesinde yalnızca üç yüz buluşur, bu yüzden dört kare tek bir köşe çevresinde katlanamaz. Bunlardan ikisi çakışır.
:::

::: example ex:nets-test (Bir dizilişi deneyin)
@fig:nets-not içindeki (b) dizilişine bakın. Dört karelik bir sıra var, birinci karenin üstünde bir kare ve üçüncü karenin altında bir kare var. Sıranın ikinci karesi taban olsun. Birinci ve üçüncü kareler yukarı katlanıp sol ve sağ yüzleri oluşturur. Dördüncü kare tabanla birlikte üçlü bir sıradadır, bu yüzden @prop:nets-opposite gereği üst yüzü oluşturur. Birinci karenin üstündeki kare sol yüze bağlıdır ve katlanıp arka yüzü oluşturur. Üçüncü karenin altındaki kare sağ yüze bağlıdır ve katlanıp ön yüzü oluşturur. Altı yüzün hepsi farklıdır, bu yüzden bu diziliş bir açınımdır.
:::

## Hangi yüzler karşılıklı?

Zarın üzerindeki sayılar bir küpün üzerindedir. Karşılıklı yüzlerdeki sayıların toplamı her zaman 7'dir: 1'in karşısında 6, 2'nin karşısında 5, 3'ün karşısında 4 vardır. @fig:nets-dice içindeki resme bakın. Açınımların üzerinde bazı sayılar var. Eksik sayıları @prop:nets-opposite yardımıyla bulun.

::: figure fig:nets-dice {fig=s7-nets-dice width=0.7}
Bir zarın iki açınımı. (a) Üzerinde 1, 2 ve 3 sayıları olan bir artı. (b) Dört karelik bir sıra; ikinci karenin üstünde bir kare, üçüncü karenin altında bir kare var ve üzerlerinde 1, 2 ve 4 sayıları yazıyor. Diğer kareler boş.
:::

::: example ex:nets-dice (Zarı tamamlayın)
(a) açınımında 1, uzun sıranın üst ucundadır. Ondan iki kare aşağıdaki kare onunla üçlü bir sıradadır, bu yüzden 1'in karşısındadır ve 6'yı gösterir. 2, kısa sıranın sol ucundadır, bu yüzden sağ uç onun karşısındadır ve 5'i gösterir. 3, uzun sıranın alt ucundadır. Artının ortadaki karesi ondan iki kare yukarıdadır, bu yüzden 4'ü gösterir. (b) açınımında 1 ve 4 uzun sıradadır ve onların iki kare sağındaki kareler karşılarındadır. Bunlar 6 ve 3'ü gösterir. İki kare kalır: 2 ve sıranın altındaki kare. Bunlar son karşılıklı yüz çiftidir, bu yüzden son kare 5'i gösterir.
:::

## Bir küpün bütün açınımları

Kenar kenara birleşen altı karenin 35 farklı dizilişi vardır. Çevirdiğiniz ya da ters çevirdiğiniz bir dizilişi aynı diziliş sayarız. 35 dizilişin yalnızca 11'i bir küp açınımıdır. @fig:nets-eleven hepsini gösteriyor.

::: figure fig:nets-eleven {fig=s7-nets-eleven width=1}
Bir küpün 11 açınımı. İlk satırda dört karelik bir sırası olan altı açınım var. İkinci satırda ortasında üç karelik bir sıra olan üç açınım, üçerli iki sırası olan bir açınım ve ikişerli üç sırası olan bir açınım var.
:::

İlk satırdaki açınımlara bakın. Her birinde dört karelik bir sıra vardır ve bu kareler küpün çevresini ön, sağ, arka ve sol olarak dolanır. Bir kare sıranın üstüne, bir kare de altına gelir ve bunlar üst ve taban olur. Bunları yerleştirmenin 6 yolu vardır.

::: figure fig:nets-not {fig=s7-nets-not width=0.85}
Altı karenin dört dizilişi. (a) Üçerli iki sıra. (b) Dört karelik bir sıra, birinci karenin üstünde bir kare ve üçüncü karenin altında bir kare. (c) Beş karelik bir sıra ve üstünde bir kare. (d) Dört karelik bir sıra ve üstünde yan yana iki kare.
:::

::: pitfall pit:nets-six-is-not-enough (Altı kare yetmez)
Küpün her açınımında altı kare vardır ama altı karenin her dizilişi bir açınım değildir. @fig:nets-not içindeki resme bakın. (a) dizilişinde bir nokta çevresinde dört kare, (c) dizilişinde bir sırada beş kare vardır, bu yüzden @prop:nets-not-net gereği katlanmazlar. (d) dizilişinde de bir nokta çevresinde dört kare vardır. Yalnızca (b) dizilişi bir açınımdır.
:::

::: check chk:nets-cube
1. Bir küp açınımı, dört karelik bir sıra ile birinci karenin üstünde bir kare ve son karenin altında bir kareden oluşuyor. Katlanıp küp olur mu? Sıranın birinci karesinin karşısında hangi kare var?
2. Altı karelik bir sıra bir küp açınımı mıdır? Nedenini söyleyin.
3. Bir küp açınımında kaç kare olmalıdır? Küpün kaç ayrıtı, iki karenin birleştiği açınımın içindedir?
:::
