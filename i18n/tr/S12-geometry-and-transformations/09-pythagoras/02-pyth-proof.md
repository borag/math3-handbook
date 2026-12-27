---
title: İspat
source: content/S12-geometry-and-transformations/09-pythagoras/02-pyth-proof.md
source_hash: "cec0c940"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:pyth-squares içindeki tablonun akla getirdiği kural şudur. İspatı yalnızca alanları kullanır ve bir makasla yapabilirsiniz.

::: theorem thm:pyth-theorem (Pisagor bağıntısı)
Dik kenarları $a$ ve $b$, hipotenüsü $c$ olan bir dik üçgende
$$
a^2 + b^2 = c^2 .
$$
Hipotenüs üzerindeki karenin alanı, dik kenarlar üzerindeki iki karenin alanları toplamına eşittir.
:::

@thm:pyth-theorem ile verilen ifade **Pisagor bağıntısı**dır. Buna Pisagor teoremi de denir.

## Kesip taşıyın

Kâğıttan dik üçgenin dört kopyasını kesin. Sonra kenarı $a + b$ olan iki kare çizin. Dört üçgeni her bir karenin içine @fig:pyth-proof içindeki iki biçimde yerleştirin.

::: figure fig:pyth-proof {fig=s12-pyth-proof width=0.95}
Aynı dört dik üçgenle kenarı $a + b$ olan iki kare. (a) Üçgenler dört köşede durur ve ortada kenarı $c$ olan bir şekil bırakır. (b) Üçgenler $a \times b$ boyutlarında iki dikdörtgen oluşturur ve kenarı $a$ olan bir kare ile kenarı $b$ olan bir kare bırakır.
:::

\(a) şeklinde büyük karenin her kenarı $a$ uzunluğunda bir parçaya ve $b$ uzunluğunda bir parçaya bölünür. Karenin çevresinde dolaşırken parçalar hep aynı sırayla gelir. Dört üçgen köşelere oturur ve hipotenüsleri ortada dört kenarı $c$ uzunluğunda olan bir şekil oluşturur. (b) şeklinde üçgenler iki köşede iki dikdörtgen oluşturur. Geriye kenarı $a$ olan bir kare ile kenarı $b$ olan bir kare kalır.

::: proof
İki büyük karenin alanı aynıdır: $(a + b)^2$. Her birinde alanı aynı olan dört üçgen vardır. Dört üçgeni ikisinden de çıkarın. (a) şeklinde iç şekil kalır. (b) şeklinde alanları $a^2$ ve $b^2$ olan iki kare kalır. Eşit alanlardan eşit alanlar çıkarılırsa eşit alanlar kalır. Demek ki (a) şeklindeki iç şeklin alanı $a^2 + b^2$'dir.

İç şeklin dört kenarı $c$ uzunluğundadır. Aşağıda açılarının dik açı olduğunu göstereceğiz. O zaman iç şekil kenarı $c$ olan bir karedir ve alanı $c^2$'dir. Böylece $a^2 + b^2 = c^2$.
:::

## İç şekil bir karedir

Dört kenarı eşit olan bir şekil her zaman kare değildir. Eşkenar dörtgenin dört kenarı eşittir ama dik açısı yoktur. Bu yüzden ispat, iç şeklin her açısının dik açı olduğunu göstermelidir. Kare gibi görünen bir resim yetmez.

Dik üçgenin dar açılarına $\alpha$ ve $\beta$ deyin. $\alpha$, $a$ dik kenarının karşısında, $\beta$ ise $b$ dik kenarının karşısında olsun. Üçgenin iç açıları toplamına (@thm:asum-triangle-sum) göre $\alpha + \beta + 90^\circ = 180^\circ$. Böylece
$$
\alpha + \beta = 90^\circ .
$$
@fig:pyth-corner, iç şeklin büyük karenin alt kenarı üzerindeki $P$ köşesini gösteriyor.

::: figure fig:pyth-corner {fig=s12-pyth-corner width=0.45}
Alt kenardaki $P$ noktasında sol üçgenin açısı $\beta$, sağ üçgenin açısı $\alpha$'dır. İç şeklin köşesi bu ikisinin arasındadır.
:::

Sol üçgen $P$ noktasına $b$ dik kenarının karşısındaki açısıyla, yani $\beta$ ile gelir. Sağ üçgen $P$ noktasına $a$ dik kenarının karşısındaki açısıyla, yani $\alpha$ ile gelir. $P$ noktasındaki üç açı, alt kenarın doğru açısını doldurur. Bu yüzden iç şeklin köşesindeki açı şudur:
$$
180^\circ - (\alpha + \beta) = 180^\circ - 90^\circ = 90^\circ .
$$
Diğer üç köşe de aynı biçimde, büyük karenin sıradaki kenarıyla gösterilir. Böylece dört açının hepsi dik açıdır ve iç şekil bir karedir. İspat tamamlanır.

::: note {for=teachers}
Büyük karenin merkezi etrafında çeyrek dönüş, @fig:pyth-proof (a) içindeki her üçgeni bir sonrakine götürür (Bölüm 4, @def:mov-turn). Bu, parçaların neden yerine oturduğunu açıklar. Yukarıdaki ispat buna gerek duymaz: yalnızca kenar uzunluklarını ve iç açılar toplamını kullanır.
:::

## Cebirle ispat

Aynı ispat yalnızca sayılarla da yazılabilir. (a) şeklinde büyük kare, iç kare ile dört üçgenden oluşur:
$$
(a + b)^2 = c^2 + 4 \cdot \tfrac{1}{2}ab = c^2 + 2ab .
$$
(b) şeklinde büyük kare, iki kare ile iki dikdörtgenden oluşur:
$$
(a + b)^2 = a^2 + b^2 + 2ab .
$$
Sol taraflar eşittir, bu yüzden $c^2 + 2ab = a^2 + b^2 + 2ab$. İki taraftan da $2ab$ çıkarın, $c^2 = a^2 + b^2$ bulunur.

İkinci satır, toplamın karesi için bir resimden okunan bir kuraldır. S15 bunu bütün sayılar için cebirle ispatlar. Burada ona yalnızca uzunluklar için ihtiyacımız var ve (b) resmi onun ispatıdır.

## Park

Şimdi açılıştaki soruyu cevaplayabiliriz. İki kenar boyunca giden yol ile çimenlerin üzerinden geçen yol, dik kenarları 40 m ve 30 m olan bir dik üçgen oluşturur. Çimenlerin üzerinden geçen yolun metre cinsinden uzunluğuna $d$ deyin. @thm:pyth-theorem ile
$$
d^2 = 40^2 + 30^2 = 1600 + 900 = 2500 .
$$
$d$ uzunluğu 0 ya da pozitiftir, bu yüzden $d = \sqrt{2500} = 50$. Çimenlerin üzerinden geçen yol 50 m'dir ve parktaki yoldan 20 m kısadır.

::: check chk:pyth-proof
1. @fig:pyth-proof içinde $a = 2$ ve $b = 5$ alın. Büyük karenin alanını, dört üçgenin alanını ve iç karenin alanını hesaplayın.
2. İç şeklin dört kenarının $c$ uzunluğunda olduğunu söylemek neden yetmez?
3. Bir dikdörtgenin kenarları 12 cm ve 5 cm'dir. Köşegeni kaç santimetredir?
:::
