---
title: "Merdivenler, karolar ve ritimler"
source: content/S20-sequences-and-series/07-recursion-fibonacci/03-rcs-counting.md
source_hash: "7a0212be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fibonacci sayıları yalnızca tavşanları saymaz. Bir şeyi 1 ve 2 büyüklüğündeki parçalardan kurmanın yollarını da sayarlar. Yöntem her seferinde aynıdır: ilk parçaya bakın ve daha küçük şeyler için bulunan sayıları kullanın.

## Merdiven çıkmak

Bir merdivenin $n$ basamağı var. Onu bir ya da iki basamaklık adımlarla çıkıyorsunuz. Merdiveni çıkmanın kaç yolu vardır? Yolların sayısına $c_n$ deyin. $n = 4$ için @fig:rcs-stairs beş yolun hepsini gösteriyor.

::: figure fig:rcs-stairs {fig=s20-rcs-stairs width=0.95}
Dört basamağı 1 ve 2'lik adımlarla çıkmanın beş yolu: 1+1+1+1, 1+1+2, 1+2+1, 2+1+1 ve 2+2. Yaylar adımları gösterir.
:::

::: proposition prop:rcs-stairs (Bir ve iki basamaklık adımlar)
$n$ basamağı 1 ve 2'lik adımlarla çıkmanın yollarının sayısı $c_n = F_{n+1}$'dir.
:::

::: proof
Bir basamağın bir yolu vardır, bu yüzden $c_1 = 1$. İki basamağın iki yolu vardır, 1+1 ve 2, bu yüzden $c_2 = 2$. Şimdi $n + 2$ basamağı alalım ve ilk adıma bakalım. İlk adım 1 ise geriye $n + 1$ basamak kalır ve onları çıkmanın $c_{n+1}$ yolu vardır. İlk adım 2 ise geriye $n$ basamak kalır ve $c_n$ yol vardır. Her yolun bir ilk adımı olduğu için $c_{n+2} = c_{n+1} + c_n$ olur. $(F_{n+1})$ dizisi $F_2 = 1$ ve $F_3 = 2$ ile başlar ve aynı kuralı izler. @prop:rcs-two-start gereğince her $n$ için $c_n = F_{n+1}$'dir.
:::

Demek ki 10 basamaklı bir merdivenin $F_{11} = 89$ yolu, 20 basamaklı bir merdivenin $F_{21} = 10\,946$ yolu vardır.

::: pitfall pit:rcs-order (Sıra önemlidir)
1+2 ve 2+1 tırmanışları iki farklı yoldur, çünkü adımlar farklı sırayla gelir. Her büyüklükte kaç adım olduğunu saymakla yetinirseniz başka bir cevap bulursunuz. Dört basamak için böyle üç seçenek vardır (dört tane 1, iki tane 1 ve bir tane 2, iki tane 2), beş değil.
:::

## Kareler ve dominolar

Aynı sayı bir döşeme probleminde de karşımıza çıkar. Bir şerit 1 birim yüksekliğinde ve $n$ birim uzunluğundadır. Onu $1 \times 1$ büyüklüğünde karelerle ve $1 \times 2$ büyüklüğünde dominolarla, boşluk ve üst üste binme olmadan kaplıyorsunuz. Her döşeme soldan sağa $n$ basamaklık bir tırmanış olarak okunur: bir kare 1'lik adımdır, bir domino 2'lik adımdır. Böylece şeridin $F_{n+1}$ döşemesi vardır. @fig:rcs-tilings uzunluğu 5 olan bir şeridin sekiz döşemesini gösteriyor.

::: figure fig:rcs-tilings {fig=s20-rcs-tilings width=0.65}
$1 \times 5$ şeridin kareler ve dominolarla $F_6 = 8$ döşemesi. Soldaki beşi bir kareyle, sağdaki üçü bir dominoyla başlar.
:::

Döşemeler bazı özdeşlikleri görmeyi kolaylaştırır. Uzunluğu $m + n$ olan bir şeridi $m$ noktasında kesin. Kesim ya iki karonun arasından geçer ya da @fig:rcs-split içindeki gibi bir dominonun ortasından geçer.

::: figure fig:rcs-split {fig=s20-rcs-split width=0.9}
Uzunluğu $m + n$ olan bir şerit, burada $m = 4$ ve $n = 3$. Solda: $m$ noktasındaki kesim iki karonun arasındadır. Sağda: bir domino $m$ ve $m + 1$ hücrelerini kaplar.
:::

İlk durumda döşeme, uzunluğu $m$ olan bir döşemenin ardından uzunluğu $n$ olan bir döşemedir. Bunların sayısı $F_{m+1} F_{n+1}$'dir. İkinci durumda bir domino $m$ ve $m + 1$ hücrelerini kaplar, öncesinde uzunluğu $m - 1$ olan bir döşeme, sonrasında uzunluğu $n - 1$ olan bir döşeme bulunur. Bunların sayısı $F_m F_n$'dir. Uzunluğu $m + n$ olan bütün döşemelerin sayısı $F_{m+n+1}$ olduğundan şu eşitlik vardır:
$$ F_{m+n+1} = F_{m+1} F_{n+1} + F_m F_n. $$

::: example ex:rcs-split (Kesim özdeşliğini deneyin)
$m = 4$ ve $n = 3$ alın. Sol taraf $F_8 = 21$'dir. Sağ taraf $F_5 F_4 + F_4 F_3 = 5 \cdot 3 + 3 \cdot 2 = 15 + 6 = 21$'dir. $m = n = 5$ alın: o zaman $F_{11} = 89$ ve $F_6^2 + F_5^2 = 64 + 25 = 89$'dur.
:::

$m = n$ için özdeşlik $F_{2n+1} = F_{n+1}^2 + F_n^2$ der. Yani iki komşu Fibonacci sayısının karelerinin toplamı yine bir Fibonacci sayısıdır.

## Uzun ve kısa heceler

Hindistan'daki şairler bu örüntüleri Leonardo'dan çok önce sayıyordu. Sanskrit şiirinde kısa bir hece bir vuruş, uzun bir hece iki vuruş alır. $n$ vuruşluk bir dizeyi kaç ritim doldurur? Bu yine merdiven sayımıdır, bu yüzden cevap $F_{n+1}$'dir. Bilginler Virahanka (600 ile 800 arasında), Gopala (1135'ten önce) ve Hemacandra (yaklaşık 1150) her sayının kendinden önceki iki sayının toplamı olduğu kuralını verdi [@singh1985]. Bizim Fibonacci sayıları dediğimiz sayılar, Leonardo'nun kitabından çok daha eskidir.

::: check chk:rcs-counting
1. 6 basamağı 1 ve 2'lik adımlarla çıkmanın kaç yolu vardır?
2. $1 \times 3$ şeridin kareler ve dominolarla üç döşemesini sıralayın.
3. $F_{11}$'i daha küçük Fibonacci sayılarından hesaplamak için $m = 6$ ve $n = 4$ ile kesim özdeşliğini kullanın.
4. 7 basamaklı bir merdivende tam olarak iki tane 2'lik adım kullanan kaç tırmanış vardır?
:::
