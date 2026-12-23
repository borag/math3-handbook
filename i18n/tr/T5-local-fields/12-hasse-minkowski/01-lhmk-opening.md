---
title: "Rasyonel bir sıfır var mıdır?"
source: content/T5-local-fields/12-hasse-minkowski/01-lhmk-opening.md
source_hash: "2711a75e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şu denklemin, en az biri sıfırdan farklı olan rasyonel sayılarla çözümlerini arıyoruz:
$$ 5x^2 + 7y^2 = 13z^2 $$ {#eq:lhmk-opening}
Ortak bir paydayla çarpabiliriz, dolayısıyla rasyonel çözümler ve tam sayı çözümler aynı sorudur. Yerleri tek tek gözden geçiriyoruz.

*Gerçek sayılar.* İki taraf da pozitif olabilir, dolayısıyla $\mathbb{R}$'de bir sıfır vardır.

*$2 \cdot 5 \cdot 7 \cdot 13$'ü bölmeyen asallar.* Böyle bir $p$ asalında $\langle 5, 7, -13 \rangle$ formu, rankı $3$ olan bir birim formdur. @prop:lqfm-unimodular gereğince $\mathbb{Q}_p$'de bir sıfırı vardır. Demek ki sonsuz sayıda yer hiçbir iş gerektirmez.

*$5$ asalı.* Bir sıfır için $7y^2 \equiv 13z^2 \pmod 5$ gerekir. $7$ ile çarptıktan sonra bu, $7 \cdot 13 = 91$'in $5$ modülünde bir kare olduğunu söyler. Öyledir, çünkü $91 \equiv 1$'dir.

*$7$ asalı.* Şimdi $5 \cdot 13 = 65$, $7$ modülünde bir kare olmalıdır ve $65 \equiv 2 \equiv 3^2$'dir.

*$13$ asalı.* Burada $5x^2 + 7y^2 \equiv 0$'dır, dolayısıyla $-35$, $13$ modülünde bir kare olmalıdır ve $-35 \equiv 4 = 2^2$'dir.

Tek sayı olan üç asalda denkliğin bir çözümü vardır ve Hensel lemması onu $\mathbb{Z}_p$'ye yükseltir. Geriye $2$ asalı kalır. @eq:lqfm-ternary gereğince $2$'deki işaret $(5 \cdot 13, 7 \cdot 13)_2 = (65, 91)_2$'dir ve bu $1$'dir, çünkü $65 \equiv 1 \pmod 8$, $\mathbb{Q}_2$'de bir karedir.

Demek ki her yerde bir sıfır vardır. @thm:padl-ternary gereğince $\mathbb{Q}$'da bir sıfır vardır ve bu durumda küçüktür: $5 \cdot 9 + 7 \cdot 1 = 52 = 13 \cdot 4$.

::: example ex:lhmk-opening-more (Birinden daha çok çözüm)
$z^2$'ye bölün. Çözümler @fig:lhmk-opening içindeki $5X^2 + 7Y^2 = 13$ eğrisinin rasyonel noktaları olur ve $(3, 1, 2)$, $P = (\frac32, \frac12)$ olur. $P$'den geçen, eğimi $m$ rasyonel olan bir doğru eğriyle ikinci bir noktada kesişir. Bu nokta rasyoneldir, çünkü ikinci dereceden bir denklemin iki kökünün toplamı rasyoneldir. $X = \frac32 + s$ ve $Y = \frac12 + ms$ ile denklem şu olur:
$$ s \bigl( (5 + 7m^2)s + 15 + 7m \bigr) = 0 . $$
Demek ki $s = -\frac{15 + 7m}{5 + 7m^2}$'dir. $m = -1$ eğimi $s = -\frac8{12} = -\frac23$'ü ve $(\frac56, \frac76)$ noktasını verir. Bu, $(5, 7, 6)$ çözümüdür. $m = \frac12$ eğimi $s = -\frac{74}{27}$'yi ve $(-\frac{67}{54}, -\frac{47}{54})$ noktasını verir. $P$'den farklı her rasyonel nokta, $P$'den geçen, eğimi rasyonel olan bir doğru üzerinde ya da düşey doğru üzerindedir. Demek ki bütün çözümler elimizdedir.
:::

Rankı $3$ ya da daha büyük olan bir formun bir sıfırı sonsuz sayıda sıfır verir. Demek ki zor soru, hiç sıfır olup olmadığıdır.

::: example ex:lhmk-no-zero (Sıfırı olmayan bir denklem)
$3x^2 + 5y^2 = 7z^2$ için kötü yerler, @ex:lqfm-ternary-signs gereğince, $3$ ve $7$'dir. Örneğin $5y^2 \equiv 7z^2 \pmod 3$, $2y^2 \equiv z^2$ olduğunu söyler ve bu, $y \equiv z \equiv 0$ olmasını zorunlu kılar. O zaman $9$, $3x^2$'yi böler, dolayısıyla $3$, $x$'i böler ve çözümü tekrar tekrar $3$'e bölebiliriz. Hiçbir arama gerekmez.
:::

## 2 asalı serbest midir?

Birinci örnekte $2$ asalı iyiydi ve onu sonda kontrol ettik. T2'de Legendre'ın algoritması $2$'ye hiç bakmaz (@alg:padl-legendre). Bunu, yerleri birbirine bağlayan bir yasa sayesinde yapabilir. Bölüm 11'de bunu örneklerde gördük: bir koniğin kötü yerlerinin sayısı her zaman çift sayıydı. Bu bir teoremse son yer hiçbir kontrol gerektirmez. $\mathbb{R}$, $5$, $7$ ve $13$ iyiyse geriye en çok bir yer kalır ve bir, tek sayıdır.

Daha çok değişkenle, tek bir kötü yer olanaklıdır.

::: example ex:lhmk-one-bad-place (Dört değişkende tek bir kötü yer)
$x^2 + y^2 + z^2 = 7w^2$ denkleminin $\mathbb{R}$'de bir sıfırı vardır. Tek sayı olan her $p$ asalı için $\mathbb{Q}_p$'de de vardır, çünkü $\langle 1, 1, 1 \rangle$, rankı $3$ olan bir birim formdur ve $w = 0$ olan bir sıfırı vardır. $p = 2$'de hiç yoktur. Gerçekten, $(x, y, z, w)$ bir ilkel sıfır olsun. $w$ tek sayıysa $x^2 + y^2 + z^2 \equiv 7 \pmod 8$'dir ve bu, $0, 1, 4$ kareleriyle olanaksızdır. $w$ çift sayıysa $x^2 + y^2 + z^2 \equiv 0 \pmod 4$'tür, dolayısıyla $x$, $y$ ve $z$ de çift sayıdır ve sıfır ilkel değildir.
:::

Demek ki yasa, konikler üzerine, yani Hilbert sembolü üzerine bir önerme olmalıdır. Onu şimdi ispatlıyoruz.

::: check chk:lhmk-opening
1. $5X^2 + 7Y^2 = 13$'ün, $(\frac32, \frac12)$'den geçen ve eğimi $1$ olan doğrunun verdiği noktasını bulun. Bu, @eq:lhmk-opening denkleminin hangi çözümüdür?
2. $6x^2 + 5y^2 = 11z^2$ için hangi yerleri kontrol etmelisiniz? Küçük bir çözüm bulun.
3. $x^2 + y^2 + z^2 = 15w^2$'nin $\mathbb{Q}_2$'de hiçbir sıfırı olmadığını doğrudan gösterin.
:::
