---
title: Doğrular üzerinde değerleri bulmak
source: content/S9-ratio-and-rate/05-double-number-lines/02-finding-values.md
source_hash: "7b440c65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir musluk bir depoyu sabit bir hızla dolduruyor: 8 dakikada 12 L su. 5 dakikada ne kadar su akar? 5 sayısı 8'in çarpanı değildir, bu yüzden (8 dakika, 12 L) ikilisinin hiçbir doğal sayıda kopyası 5 dakika vermez. Çift sayı doğrusu, güvenebileceğiniz küçük adımlarla 5 dakikaya ulaşmanızı sağlar.

## Dört hamle

Bildiğiniz bir ikiliyle başlar ve yeni ikililer yaparsınız. Her hamle iki doğruya da aynı şeyi yapar ve @prop:dnl-same-ratio yeni ikilinin aynı çift sayı doğrusu üzerinde olduğunu söyler.

- Çarpın. İki doğru boyunca da 2 katı, 3 katı ya da daha fazlası kadar ilerleyin. 8 dakika ve 12 L'den 16 dakika ve 24 L elde edersiniz.
- İkiye ya da başka bir sayıya bölün. İki doğru boyunca da yarısı kadar ilerleyin. 8 dakika ve 12 L'den 4 dakika ve 6 L elde edersiniz.
- Önce 1 birimi bulun. İki değeri de üstteki değere bölün. 8 dakika ve 12 L'den 1 dakika ve $12 \div 8 = 1.5$ L elde edersiniz.
- Parçaları toplayın. Bilinen iki ikiliyi uç uca ekleyin. 4 dakika ve 6 L ile 1 dakika ve 1.5 L'den 5 dakika ve 7.5 L elde edersiniz.

@fig:dnl-strategies musluk sorusunu cevaplayan üç hamleyi gösteriyor.

::: figure fig:dnl-strategies {fig=s9-dnl-strategies width=1}
Dakika ve litre çift sayı doğrusu üzerinde üç hamle. Üst: 4 dakika ve 6 L elde etmek için 8 dakika ve 12 L'yi ikiye bölün. Orta: 1 dakika ve 1.5 L elde etmek için 8'e bölün. Alt: 5 dakika ve 7.5 L elde etmek için 4 dakika ve 1 dakika ikililerini toplayın.
:::

Demek ki musluk 5 dakikada 7.5 L verir. Aynı cevaba başka yollarla da ulaşabilirsiniz. 1 dakikanın ikilisi 1 dakika ve 1.5 L'dir, 5 dakika bunun 5 kopyasıdır, yani $5 \times 1.5 = 7.5$ L eder. Aynı cevaba giden iki yol iyi bir kontroldür.

“Parçaları toplama” hamlesinin bir gerekçesi olmalı, çünkü bu bir çarpma değildir. Aşağıdaki önerme bunu verir.

::: proposition prop:dnl-add (İki ikiliyi toplamak)
Üstte $x_1$, altta $y_1$ olan ikili ile üstte $x_2$, altta $y_2$ olan ikili aynı çift sayı doğrusu üzerinde olsun. O zaman üstte $x_1 + x_2$, altta $y_1 + y_2$ olan ikili de bu doğru üzerindedir. $x_1$, $x_2$'den büyükse üstte $x_1 - x_2$, altta $y_1 - y_2$ olan ikili de öyledir.
:::

::: proof
Doğrunun bilinen ikilisi üstte $a$, altta $b$ olsun ve $k = \tfrac{b}{a}$ diyelim. @prop:dnl-same-ratio gereği $y_1 = k \times x_1$ ve $y_2 = k \times x_2$ olur. İki eşitliği toplayalım: $y_1 + y_2 = k \times x_1 + k \times x_2 = k \times (x_1 + x_2)$. Bu, $x_1 + x_2$ üst değeri için @prop:dnl-same-ratio kuralıdır, dolayısıyla alt doğrudaki karşılığı $y_1 + y_2$'dir. Eşitlikleri toplamak yerine çıkarırsanız ikinci iddiayı elde edersiniz.
:::

İspat dağılma özelliğini kullanır: $k \times x_1 + k \times x_2 = k \times (x_1 + x_2)$. Resimde, üst doğruda bir $x_1$ adımını ve bir $x_2$ adımını uç uca koyun. Bunlar alt doğruda bir $y_1$ adımının ve bir $y_2$ adımının üstünde durur.

## İki çentik arasındaki değerler

Bir araba yakıtı sabit bir hızla kullanıyor: her 100 km için 6 L. 250 km'lik bir yolculukta ne kadar yakıt kullanır? @fig:dnl-part-step çift sayı doğrusunu gösteriyor.

::: figure fig:dnl-part-step {fig=s9-dnl-part-step width=1}
Bir araba her 100 km için 6 L yakıt kullanıyor. Çentikler 100 km ve 6 L adımlarındadır. 250 km'lik yolculuk 200 km ile 300 km'nin tam ortasındadır, yani yakıtı da 12 L ile 18 L'nin tam ortasındadır.
:::

250 km değeri, 200 km ve 300 km çentiklerinin tam ortasındadır. Alt doğrunun da adımları eşittir, bu yüzden yakıt 12 L ile 18 L'nin ortasındadır, yani 15 L'dir. Dört hamlenin diliyle: 200 km 2 adımdır, bu yüzden 12 L kullanır. 50 km yarım adımdır, bu yüzden 3 L kullanır. Parçaları toplayın: $12 + 3 = 15$ L.

::: example ex:dnl-pencils (Kutudaki kalemler)
4 kalemlik bir kutu 10 lira tutuyor. 6 kalem kaç lira tutar? 14 kalem kaç lira tutar?

1 kalemi bulmak isterseniz fiyatı $10 \div 4$ lira olur ve bu bir doğal sayı değildir. Bu yüzden 1 kalemi değil 2 kalemi bulun: ikiliyi yarıya bölün, 2 kalem 5 lira eder. Altı kalem, 4 kalem ile 2 kalemdir, yani $10 + 5 = 15$ lira tutar. On dört kalem, 2 kalemlik 7 adımdır, yani $7 \times 5 = 35$ lira tutar. Başka bir yolla kontrol edin: 14 kalem $3 \times 4 + 2$ kalemdir, yani $3 \times 10 + 5 = 35$ lira tutar.
:::

::: example ex:dnl-flour (Ekmek için un)
Bir fırıncı 2 somun ekmek için 750 g un kullanıyor. 5 somun için ne kadar un kullanır? 6 kg undan kaç somun ekmek pişirebilir?

Üst doğruya somunları, alt doğruya gramları çizin ve 750'nin üstüne 2'yi işaretleyin. Yarıya bölerek 1 somun için 375 g bulun. O hâlde 5 somun, 2 somun, 2 somun ve 1 somundur, yani $750 + 750 + 375 = 1875$ g un kullanır. İkinci soru için 6 kg'ı 6000 g olarak yazın, böylece alt doğrudaki iki değerin birimi aynı olsun. 6000 g içindeki 750 g'lık adımları sayın: $6000 \div 750 = 8$ adım. Her adım üst doğruda 2 somundur, yani 6 kg, $8 \times 2 = 16$ somun verir.
:::

@ex:dnl-flour örneğinin ikinci sorusu alt doğrudan üst doğruya gider. Çift sayı doğrusu iki yönde de işler. İki doğrudan herhangi birindeki bir değerden başlayabilirsiniz.

::: pitfall pit:dnl-add-same (İki doğruya da aynı sayıyı eklemeyin)
Musluk 8 dakikada 12 L veriyor. Leo diyor ki: “10 dakika, 8'den 2 dakika fazladır, bu yüzden musluk $12 + 2 = 14$ L verir.” Bu yanlıştır. Üst doğrudaki 2 dakikalık aralığa, alt doğruda 2 L'lik bir aralık karşılık gelmez. $2 \times 1.5 = 3$ L'lik bir aralık karşılık gelir, yani musluk 10 dakikada $12 + 3 = 15$ L verir. İki doğrunun ölçekleri farklıdır. Üst doğrudaki bir hamleye, alt doğruda aynı miktarla değil, aynı çarpanla yapılan bir hamle karşılık gelir.
:::

::: check chk:dnl-finding
1. Bir yazıcı 3 dakikada 45 sayfa basıyor. Çift sayı doğrusu kullanarak 1 dakikada, 4 dakikada ve 7 dakikada basılan sayfa sayısını bulun.
2. 8 m ipin kütlesi 2 kg. Parçaları toplayarak 12 m ipin kütlesini bulun.
3. Bir bitki sabit bir hızla 4 haftada 6 cm uzuyor. Leo, 6 haftada 8 cm uzayacağını söylüyor. Doğru uzunluğu bulun ve Leo'nun neyi yanlış yaptığını söyleyin.
:::
