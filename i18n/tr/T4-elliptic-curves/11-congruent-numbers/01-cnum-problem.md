---
title: "Problem"
source: content/T4-elliptic-curves/11-congruent-numbers/01-cnum-problem.md
source_hash: "db183c54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $n$ pozitif tam sayısı, üç kenarı da rasyonel olan bir dik üçgenin alanıysa [[congruent-number|kongrüent sayı]]dır (T1, Bölüm 9). Kenarları 3, 4 ve 5 olan üçgenin alanı 6'dır, bu yüzden 6 kongrüenttir. Bu bölümün sorusu, hangi tam sayıların kongrüent olduğudur.

Dik kenarlara $a$ ve $b$, hipotenüse $c$ deriz. Yani alanı $n$ olan bir üçgen, şu koşulları sağlayan bir pozitif rasyonel sayı üçlüsüdür:
$$ a^2 + b^2 = c^2 , \qquad \frac{ab}{2} = n . $$ {#eq:cnum-triangle}

## Karesiz sayılar yeter

Kenarları $k > 0$ olan bir rasyonel sayıyla ölçeklemek alanı $k^2$ ile çarpar. Bu yüzden $n$ ve $nk^2$ ya ikisi de kongrüenttir ya da ikisi de değildir (@exr:dio-congruent). Her pozitif tam sayı, $m$ karesiz olmak üzere $n = mk^2$ biçimindedir, bu yüzden karesiz $m$'lere karar vermek yeter. Örneğin 24 kongrüenttir, çünkü $24 = 6 \cdot 2^2$ olur ve 6, 8, 10 üçgeninin alanı 24'tür. 45 de kongrüenttir, çünkü $45 = 5 \cdot 3^2$ olur.

## İlk örnekler

::: proposition prop:cnum-five-six-seven (5, 6 ve 7 sayıları)
Kenarları
$$ \left( \frac32, \frac{20}{3}, \frac{41}{6} \right) , \qquad (3, 4, 5) , \qquad \left( \frac{24}{5}, \frac{35}{12}, \frac{337}{60} \right) $$
olan dik üçgenlerin alanları 5, 6 ve 7'dir. Dolayısıyla 5, 6 ve 7 kongrüent sayılardır.
:::

::: proof
Birincisi için $(3/2)^2 + (20/3)^2 = 9/4 + 400/9 = (81 + 1600)/36 = 1681/36 = (41/6)^2$ ve $\frac12 \cdot \frac32 \cdot \frac{20}{3} = 5$ olur. İkincisi için $9 + 16 = 25$ ve $3 \cdot 4/2 = 6$ olur. Üçüncüsü için $(24/5)^2 + (35/12)^2 = (82944 + 30625)/3600 = 113569/3600 = (337/60)^2$ ve $\frac12 \cdot \frac{24}{5} \cdot \frac{35}{12} = 7$ olur.
:::

@fig:cnum-opening üç üçgeni çizer. Böyle üçgenler nereden gelir? Her rasyonel dik üçgen, ilkel bir Pisagor üçlüsünün bir $q(A, B, C)$ katıdır. İlkel üçlüler, $u > v \geq 1$ aralarında asal ve biri tek, öbürü çift olmak üzere $A = u^2 - v^2$, $B = 2uv$, $C = u^2 + v^2$ biçimindedir (@thm:dio-pythagorean). $(A, B, C)$ üçgeninin alanı şudur:
$$ \frac{AB}{2} = uv(u - v)(u + v) . $$
O hâlde $n$ ancak ve ancak bu çarpımın bir değeri $n$ ile bir karenin çarpımıysa kongrüenttir. $(u, v) = (5, 4)$ ikilisi, alanı $180 = 5 \cdot 6^2$ olan $(9, 40, 41)$ üçlüsünü verir ve 6'ya bölmek alanı 5 olan üçgeni verir. $(16, 9)$ ikilisi, alanı $25200 = 7 \cdot 60^2$ olan $(175, 288, 337)$ üçlüsünü verir ve 60'a bölmek alanı 7 olan üçgeni verir.

Tablo, $u \leq 8$ olan ikilileri, alanın karesiz kısmı $m$ ile birlikte listeler; yani alan, $m$ ile bir karenin çarpımıdır.

| $(u, v)$ | Üçlü | Alan | $m$ | $(u, v)$ | Üçlü | Alan | $m$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $(2, 1)$ | 3, 4, 5 | 6 | 6 | $(7, 2)$ | 45, 28, 53 | 630 | 70 |
| $(3, 2)$ | 5, 12, 13 | 30 | 30 | $(7, 4)$ | 33, 56, 65 | 924 | 231 |
| $(4, 1)$ | 15, 8, 17 | 60 | 15 | $(7, 6)$ | 13, 84, 85 | 546 | 546 |
| $(4, 3)$ | 7, 24, 25 | 84 | 21 | $(8, 1)$ | 63, 16, 65 | 504 | 14 |
| $(5, 2)$ | 21, 20, 29 | 210 | 210 | $(8, 3)$ | 55, 48, 73 | 1320 | 330 |
| $(5, 4)$ | 9, 40, 41 | 180 | 5 | $(8, 5)$ | 39, 80, 89 | 1560 | 390 |
| $(6, 1)$ | 35, 12, 37 | 210 | 210 | $(8, 7)$ | 15, 112, 113 | 840 | 210 |
| $(6, 5)$ | 11, 60, 61 | 330 | 330 | | | | |

Demek ki 5, 6, 14, 15 ve 21 ilk on beş ikili arasında ortaya çıkar, 7 ise çıkmaz ve $m$ değerleri dağınıktır. Arama, bir üçgen varsa onu bulur, ama uzun sürebilir ve bir sayının kongrüent olmadığını hiçbir zaman gösteremez. Kısım 11.3, alanı 157 olan ve bu türden hiçbir aramanın ulaşamayacağı bir üçgen gösterir.

## Aritmetik dizi oluşturan üç kare

Ad, problemin daha eski bir biçiminden gelir. $(a, b, c)$ üçlüsü @eq:cnum-triangle koşullarını sağlıyorsa
$$ \left( \frac{a + b}{2} \right)^2 - \left( \frac{c}{2} \right)^2 = \frac{2ab}{4} = n , \qquad \left( \frac{c}{2} \right)^2 - \left( \frac{a - b}{2} \right)^2 = n . $$ {#eq:cnum-progression}
Dolayısıyla $((a - b)/2)^2$, $(c/2)^2$ ve $((a + b)/2)^2$ rasyonel kareleri, ortak farkı $n$ olan bir aritmetik dizi oluşturur. $n = 5$ için bunlar şunlardır:
$$ \left( \frac{31}{12} \right)^2 , \quad \left( \frac{41}{12} \right)^2 , \quad \left( \frac{49}{12} \right)^2 , $$
çünkü $1681 - 961 = 2401 - 1681 = 720 = 5 \cdot 144$. Fibonacci bu üç kareyi 1225'te buldu. Böyle bir dizinin ortak farkına *congruum* denirdi ve adın kökeni budur. Tersine, aritmetik dizi oluşturan ve farkı $n$ olan üç rasyonel kare, alanı $n$ olan bir üçgen verir (@exr:cnum-progression).

## Kongrüent olmayan sayılar

::: proposition prop:cnum-one-two-three (1, 2 ve 3 sayıları)
1, 2 ve 3 sayıları kongrüent değildir. Hiçbir kare kongrüent değildir.
:::

::: proof
Fermat'nın dik üçgen teoremi (@thm:dio-right-triangle) gereğince hiçbir kare kongrüent değildir. 1, 2 ve 3 için Bölüm 5, $y^2 = x^3 - n^2x$ eğrisinin yalnızca $O$, $(0, 0)$, $(\pm n, 0)$ noktalarına sahip olduğunu 2-inişle gösterdi (@prop:tdsc-x3-minus-x, @prop:tdsc-n2-n3). Alanı $n$ olan bir üçgen, @sec:tdsc-examples kısmındaki dönüşümle, o eğri üzerinde $y \neq 0$ olan bir nokta verirdi.
:::

Fermat'nın 1 için ispatı, $x^4 - y^4 = z^2$ denklemi üzerinde bir iniştir (@lem:dio-four-minus). Kısım 11.2, problemi her $n$ için bir eliptik eğrinin, son ispattaki eğrinin, rasyonel noktaları hakkında bir soruya dönüştürür. O zaman 1, 2 ve 3 genel bir yöntemin ilk durumlarıdır.

## Kısa bir tarihçe

Kenarları rasyonel olan dik üçgenler hakkındaki problemler Diofantos'a kadar uzanır. Dickson'ın tarih kitabının kaydettiği gibi, onuncu yüzyıldan iki Arapça el yazması, hangi sayıların böyle üçgenlerin alanı olduğunu daha o zaman sorar [@dickson1920, Bölüm XVI]. Fibonacci'nin 1225 tarihli *Liber quadratorum* kitabı $(41/12)^2 - 5$ ve $(41/12)^2 + 5$ sayılarının kare olduğunu buldu ve hiçbir karenin kongrüent sayı olmadığını tam bir ispat vermeden ifade etti. Fermat bu iddiayı, Diofantos'un kitabının kendi nüshasına düştüğü ve 1670'te basılan bir notta ispatladı [@fermat1670].

Modern hikâye, Kısım 11.2'deki eliptik eğriyle başlar. Heegner 1952'de birçok asalın kongrüent olduğunu ispatladı [@heegner1952]. Tunnell 1983'te, Birch ve Swinnerton-Dyer sanısı doğruysa soruyu her $n$ için karara bağlayan bir ölçüt verdi [@tunnell1983]. Kısım 11.6, bütün hikâyeyi @fig:cnum-history ile gösterir.

::: check chk:cnum-problem
1. 54 kongrüent midir? Alanı 6 olan üçgeni kullanın.
2. Hangi $(u, v)$ ikilisi 3, 4, 5 üçgenini verir ve onun için $uv(u - v)(u + v)$ kaçtır?
3. 3, 4, 5 üçgeni için @eq:cnum-progression içindeki üç kareyi bulun.
:::
