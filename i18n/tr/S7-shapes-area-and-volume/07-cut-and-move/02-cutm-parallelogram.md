---
title: Paralelkenarın alanı
source: content/S7-shapes-area-and-volume/07-cut-and-move/02-cutm-parallelogram.md
source_hash: "d2ae67ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim, A tarhını bir kesme ve bir taşıma ile dikdörtgene çevirdi. Bu kısımda aynı işi herhangi bir paralelkenarla yapacaksınız. Sonra alanını hemen veren bir kural bulacaksınız.

## Kesip taşıyın

Kâğıda bir paralelkenar çizin ve kesip çıkarın. @fig:cutm-para-cut içindeki (a) resminde olduğu gibi tabanı 6 cm, yüksekliği 4 cm olsun. Yüksekliği sol üst köşeden çizin ve yükseklik boyunca kesin. Sol uçtan bir üçgen ayrılır. Onu sağ uca taşıyın. Orada tam oturur, çünkü bir paralelkenarın iki eğik kenarı paralel ve eşittir (Bölüm 3). (b) resmindeki şekil bir dikdörtgendir.

::: figure fig:cutm-para-cut {fig=s7-cutm-para-cut width=0.95}
(a) Tabanı 6 cm, yüksekliği 4 cm olan ve bir yükseklik boyunca kesilmiş paralelkenar. (b) Üçgen sol uçtan (kesikli çizgi) sağ uca taşınır ve şekil bir dikdörtgen olur.
:::

Dikdörtgenin uzunluğu ne kadardır? Üçgen soldan ayrılıp sağa gitti, bu yüzden alt kenar hâlâ 6 cm'dir, yani paralelkenarın tabanı kadardır. Yüksekliği ne kadardır? Yan kenarı kesim çizgisidir, bu yüzden yüksekliği 4 cm'dir, yani paralelkenarın yüksekliği kadardır. Dikdörtgenin alanı $6 \times 4 = 24\ \text{cm}^2$'dir. Kâğıttan hiçbir şey eksilmedi ya da eklenmedi, bu yüzden paralelkenarın alanı da aynıdır: $24\ \text{cm}^2$.

::: proposition prop:cutm-para (Paralelkenarın alanı)
Bir paralelkenarın alanı, tabanı ile yüksekliğinin çarpımıdır:
$$\text{alan} = \text{taban} \times \text{yükseklik}.$$
Yükseklik, tabana ait olan yükseklik olmalıdır. İki uzunluk da aynı birimde olmalıdır.
:::

::: proof (Neden işe yarar)
@fig:cutm-para-cut içindeki gibi bir üst köşeden yükseklik boyunca kesin. Yüksekliğin ayağı taban üzerine düşerse bir dik üçgen kesip ayırırsınız. Bu üçgenin eğik kenarı paralelkenarın bir kenarıdır. Üçgeni taban boyunca, tabanın uzunluğu kadar taşıyın. Üçgenin eğik kenarı bu durumda paralelkenarın karşı kenarının üzerine oturur, çünkü iki kenar paralel ve eşittir. Parçalar, uzunluğu taban, genişliği yükseklik olan bir dikdörtgen oluşturur. Kesmek ve taşımak alanı değiştirmez, bu yüzden paralelkenarın alanı taban çarpı yüksekliktir. Paralelkenar, yüksekliğin ayağı tabanın dışına düşecek kadar yatıksa kuralı aşağıdaki @prop:cutm-same-base yine verir.
:::

Bir dikdörtgende yükseklik bir kenardır, bu yüzden kural yine uzunluk çarpı genişliktir. Dikdörtgen, eğik olmayan bir paralelkenardır.

::: example ex:cutm-bed-a (Yine A tarhı)
@fig:cutm-opening içindeki A tarhının tabanı 4 m'dir. Tarh 3 satır kareyi kapladığı için yüksekliği 3 m'dir. Alanı $4 \times 3 = 12\ \text{m}^2$'dir, yani Kim'in makasla bulduğu alanla aynıdır. A tarhının eğik kenarı 3 m'den uzundur ama ona ihtiyacımız yok.
:::

::: example ex:cutm-tile (Bir zemin karosu)
Bir karo, tabanı 20 cm ve yüksekliği 15 cm olan bir paralelkenar biçimindedir. Alanı $20 \times 15 = 300\ \text{cm}^2$'dir. $3\ \text{m}^2$'lik yeri kaç karo kaplar? Bu $30\,000\ \text{cm}^2$ eder, bu yüzden hiçbir karo kesilmezse $30\,000 \div 300 = 100$ karo gerekir.
:::

## Aynı taban, aynı yükseklik

@fig:cutm-para-same içindeki (a) resmine bakın. İki paralel doğru arasındaki uzaklık 3 cm'dir. Aralarında bir dikdörtgen ve iki paralelkenar duruyor. Her birinin alttaki doğru üzerindeki tabanı 4 cm'dir. Her biri $4 \times 3 = 12\ \text{cm}^2$'dir, çok yatık olanı bile.

::: figure fig:cutm-para-same {fig=s7-cutm-para-same width=0.95}
(a) Tabanı ve yüksekliği aynı olan üç paralelkenar. (b) ve (c) Çok yatık bir paralelkenarın alanı neden dikdörtgeninkiyle aynıdır: birbirinin aynısı olan iki üçgeni çıkarın.
:::

::: proposition prop:cutm-same-base (Aynı taban, aynı yükseklik)
Tabanlarının uzunluğu aynı ve yükseklikleri aynı olan iki paralelkenarın alanı aynıdır.
:::

::: proof (Neden işe yarar)
@fig:cutm-para-same içindeki (b) ve (c) resimlerinde olduğu gibi iki paralelkenarı aynı AB tabanı üzerine ve üst kenarları aynı doğru üzerinde olacak şekilde koyun. Biri ABEF dikdörtgenidir. Diğeri sağa yatık olan ABCD paralelkenarıdır. İkisi birlikte ABCF şeklini doldurur. (b) resminde AFD üçgenini ABCF şeklinden çıkarırsanız ABCD paralelkenarı kalır. (c) resminde BEC üçgenini ABCF şeklinden çıkarırsanız ABEF dikdörtgeni kalır. BEC üçgeni, AFD üçgeninin AB uzunluğu kadar taşınmış hâlidir, bu yüzden alanları aynıdır. Aynı şekilden aynı alanı çıkarırsanız aynı alan kalır. Yani ABCD ve ABEF'nin alanı aynıdır. Bu ispat, paralelkenar ne kadar yatık olursa olsun geçerlidir.
:::

## Eğilen çerçeve

6 cm, 5 cm, 6 cm ve 5 cm uzunluğunda dört çubukla bir çerçeve yapın. Yatabilmesi için her köşeye bir raptiye koyun. @fig:cutm-para-lean içindeki resim çerçeveyi üç kez gösteriyor. Dik durduğunda bir dikdörtgendir ve alanı $6 \times 5 = 30\ \text{cm}^2$'dir. Yattığında kenarlar aynı kalır ama yükseklik kısalır. Yükseklik 4 cm olduğunda alan $24\ \text{cm}^2$, yükseklik 3 cm olduğunda $18\ \text{cm}^2$ olur.

::: figure fig:cutm-para-lean {fig=s7-cutm-para-lean width=0.95}
Kenarları 6 cm ve 5 cm olan bir çerçeve. (a) Dik durduğunda alanı 30 santimetrekaredir. (b) ve (c) Yattığında yükseklik ve alan küçülür.
:::

Demek ki bir paralelkenarın dört kenarı alanını söylemez. Çerçevenin [[perimeter|çevre uzunluğu]] 22 cm olarak kalır ama alan değişir. Çerçeve neredeyse düz yattığında alan neredeyse sıfırdır.

::: pitfall pit:cutm-slant-times (Kenarları çarpmayın)
Eren, @fig:cutm-para-lean içindeki (b) resminde görülen çerçevenin alanını $6 \times 5 = 30\ \text{cm}^2$ diye buluyor. Ama 5 cm eğik kenardır, yükseklik değildir. Alan $6 \times 4 = 24\ \text{cm}^2$'dir. Tabanı yükseklikle çarpın, öbür kenarla değil.
:::

::: check chk:cutm-para
1. Bir paralelkenarın tabanı 8 cm, yüksekliği 3.5 cm'dir. Alanını bulun.
2. Bir paralelkenarın alanı $42\ \text{cm}^2$ ve tabanı 7 cm'dir. Yüksekliğini bulun.
3. @fig:cutm-base-height içindeki resimde, AD tabanı çarpı bu tabana ait yüksekliğin, AB tabanı çarpı ona ait yükseklikle aynı alanı verdiğini kontrol edin.
4. @fig:cutm-para-lean içindeki gibi bir çerçevenin kenarları 10 cm ve 4 cm'dir. Bu çerçevenin alanı en çok kaç olabilir?
:::
