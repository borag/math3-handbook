---
title: Özel üçgenler ve kenarları doğal sayı olan üçgenler
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/05-pyt-special.md
source_hash: "b95120e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki dik üçgen tekrar tekrar karşımıza çıkar: bir karenin yarısı ve bir eşkenar üçgenin yarısı. Bu üçgenlerin kenarları Pisagor bağıntısından, açıları ise önceki bölümlerden bulunur. Bunlardan sonra bu kısım, hangi dik üçgenlerin kenarlarının doğal sayı olduğunu sorar.

## Karenin yarısı ve eşkenar üçgenin yarısı

İki üçgen @fig:pyt-special ile gösterilmiştir.

::: proposition prop:pyt-special (İki özel üçgen)
(a) Açıları $45^\circ$, $45^\circ$ ve $90^\circ$ olan ve dik kenarları $s$ olan bir dik üçgende hipotenüs $s\sqrt2$ olur.

(b) Açıları $30^\circ$, $60^\circ$ ve $90^\circ$ olan ve hipotenüsü $2s$ olan bir dik üçgende $30^\circ$'lik açının karşısındaki dik kenar $s$, $60^\circ$'lik açının karşısındaki dik kenar $s\sqrt3$ olur.
:::

::: figure fig:pyt-special {fig=s16-pyt-special width=0.85}
(a) Köşegen, kenarı $s$ olan bir kareyi açıları $45^\circ$, $45^\circ$ ve $90^\circ$ olan iki üçgene ayırır. (b) $A$ köşesinde $30^\circ$, $B$ köşesinde $60^\circ$ açısı olan $ABC$ üçgeni ve onun $AC$ doğrusuna göre simetriği olan $ADC$ üçgeni. Birlikte $ABD$ eşkenar üçgenini oluştururlar.
:::

::: proof
(a) İki dar açı eşittir, bu yüzden dik kenarlar eşittir (@thm:iso-converse) ve ikisi de $s$'dir. Pisagor bağıntısına göre $c$ hipotenüsü için $c^2 = s^2 + s^2 = 2s^2$ olur, yani $c = s\sqrt2$.

(b) Dik açı $C$ köşesinde olsun, $\angle A = 30^\circ$, $\angle B = 60^\circ$ ve $AB = 2s$ olsun. $CB$ ışınının zıt ışını üzerinde $CD = CB$ olacak şekilde $D$ noktasını seçin, @fig:pyt-special (b) içindeki gibi. $ACB$ ve $ACD$ üçgenlerinin ortak kenarı $AC$'dir, $CB = CD$ kenarları eşittir ve $C$'de dik açıları vardır. Bu yüzden KAK eşlik kuralına göre eştirler. Böylece $AD = AB$, $\angle D = \angle B = 60^\circ$ ve $\angle CAD = \angle CAB = 30^\circ$ olur. $ABD$ üçgeninin $A$, $B$ ve $D$ köşelerinde $60^\circ$ açıları vardır, bu yüzden eşkenardır (@cor:iso-equilateral) ve $BD = AB = 2s$ olur. $C$, $BD$'nin orta noktası olduğu için $BC = s$ olur. Son olarak $AC^2 = (2s)^2 - s^2 = 3s^2$, yani $AC = s\sqrt3$.
:::

Böylece birinci üçgenin kenarları $1 : 1 : \sqrt2$ oranındadır, ikincisinin kenarları ise $1 : \sqrt3 : 2$ oranındadır. @thm:smr-aa gereğince açıları bunlar olan her üçgen bunlara benzerdir, bu yüzden oranlar hepsi için geçerlidir.

::: example ex:pyt-equilateral (Eşkenar üçgenin yüksekliği ve alanı)
Kenarı $t$ olan bir eşkenar üçgenin yüksekliği $\tfrac{\sqrt3}{2} t$'dir. Yükseklik onu açıları $30^\circ$, $60^\circ$ ve $90^\circ$ olan ve hipotenüsü $t$ olan iki üçgene ayırır (@prop:iso-apex-line). Bu yüzden $2s = t$ alarak @prop:pyt-special (b) önermesini kullanırız. Alanı $\tfrac12 \cdot t \cdot \tfrac{\sqrt3}{2} t = \tfrac{\sqrt3}{4} t^2$'dir. $t = 10$ cm için yükseklik yaklaşık 8.66 cm, alan yaklaşık 43.3 cm²'dir.
:::

::: pitfall pit:pyt-half-angle (Açının yarısı kenarın yarısı değildir)
@prop:pyt-special (b) içinde $30^\circ$'lik açının karşısındaki dik kenar hipotenüsün yarısıdır. Buradan $15^\circ$'lik açının karşısındaki dik kenarın hipotenüsün dörtte biri olduğu ya da $60^\circ$'lik açının karşısındaki dik kenarın $30^\circ$'lik açının karşısındaki dik kenarın iki katı olduğu sonucu çıkmaz. Bu kenar $\sqrt3 \approx 1.73$ kat uzundur. Uzunluklar açılarla orantılı değildir. Bölüm 4, @thm:iso-larger-side sonrasında aynı noktayı vurgulamıştı.
:::

## Pisagor üçlüleri

Kenarları 3, 4 ve 5 olan üçgenin kenarları doğal sayıdır. Kenarları 5, 12 ve 13 olan üçgen de öyledir. $x^2 + y^2 = z^2$ eşitliğini sağlayan ve hepsi 0'dan büyük olan $x$, $y$, $z$ doğal sayılarına Pisagor üçlüsü denir. @thm:pyt-converse gereğince her üçlü bir dik üçgen verir ve açılışta kullanılan ip her üçlü için işe yarar. $(x, y, z)$ bir üçlü ise her $k \ge 1$ doğal sayısı için $(kx, ky, kz)$ de bir üçlüdür, çünkü $(kx)^2 + (ky)^2 = k^2 (x^2 + y^2) = (kz)^2$. Bu yüzden $(6, 8, 10)$ ve $(9, 12, 15)$ üçlüleri yeni değildir. Üç sayısının 1'den büyük ortak böleni olmayan bir üçlüye ilkel denir. Öklid, *Elemanlar*'ın X. Kitabında üçlü üreten bir kural verir [@heath1908].

::: proposition prop:pyt-euclid-formula (Öklid formülü)
$m > n \ge 1$ doğal sayıları için
$$ x = m^2 - n^2, \qquad y = 2mn, \qquad z = m^2 + n^2 $$
sayıları bir Pisagor üçlüsü oluşturur.
:::

::: proof
$m > n$ olduğu için sayılar pozitif doğal sayılardır. Açarız:
$$ x^2 + y^2 = m^4 - 2m^2n^2 + n^4 + 4m^2n^2 = m^4 + 2m^2n^2 + n^4 = (m^2 + n^2)^2 = z^2 . $$
:::

| $m$ | $n$ | $m^2 - n^2$ | $2mn$ | $m^2 + n^2$ |
| --- | --- | --- | --- | --- |
| 2 | 1 | 3 | 4 | 5 |
| 3 | 2 | 5 | 12 | 13 |
| 4 | 1 | 15 | 8 | 17 |
| 4 | 3 | 7 | 24 | 25 |
| 5 | 2 | 21 | 20 | 29 |
| 5 | 4 | 9 | 40 | 41 |
| 3 | 1 | 8 | 6 | 10 |

Son satır $2 \cdot (4, 3, 5)$'tir, ilkel değildir: $m$ ile $n$'nin ikisi de tek sayı olduğunda üç sayı da çift sayıdır. Önermenin karşıtı da doğrudur. $y$ çift olan her ilkel üçlü, ortak böleni olmayan ve ikisi birden tek sayı olmayan $m$ ve $n$ ile Öklid formülünden gelir. @exr:pyt-all-triples ispatın taslağını verir. Bu ispat geometriden çok sayı teorisine aittir.

::: example ex:pyt-triple-leg (Dik kenarı verilmiş bir üçlü)
Bir dik kenarı 20 olan ve kenarları doğal sayı olan bir dik üçgen var mıdır? Öklid formülünde $2mn = 20$, yani $mn = 10$ alınırsa $(m, n) = (5, 2)$ ya da $(10, 1)$ bulunur ve $(21, 20, 29)$ ile $(99, 20, 101)$ üçlüleri elde edilir. $m^2 - n^2 = 20$ için $(m, n) = (6, 4)$ ve $(20, 48, 52)$ üçlüsü bulunur. Bu üçlü $4 \cdot (5, 12, 13)$'tür. Formül her üçlüyü vermez: $5 \cdot (3, 4, 5) = (15, 20, 25)$ üçlüsünün de bir dik kenarı 20'dir. Bu, formülün verdiği $(3, 4, 5)$ üçlüsünün 5 katıdır.
:::

::: check chk:pyt-special
1. Bir karenin köşegeni 10 cm'dir. Kenarını bulun.
2. Açıları $30^\circ$, $60^\circ$ ve $90^\circ$ olan bir üçgende en kısa kenar 7 cm'dir. Öbür iki kenarı bulun.
3. $m = 6$ ve $n = 1$ için Öklid formülünün verdiği üçlüyü bulun. İlkel midir?
:::
