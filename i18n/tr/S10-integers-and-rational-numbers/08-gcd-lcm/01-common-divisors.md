---
title: Ortak bölenler
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/01-common-divisors.md
source_hash: "c32504e6"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bölümün başındaki karoların kenarı 12'yi de 18'i de bölmelidir. Her sayının bölenlerini listeleyin. 12'nin bölenleri 1, 2, 3, 4, 6 ve 12'dir. 18'in bölenleri 1, 2, 3, 6, 9 ve 18'dir. Her iki listede de bulunan sayılar 1, 2, 3 ve 6'dır. Bunlar 12 ve 18'in ortak bölenleridir ve en büyüğü 6'dır. @fig:gcl-divisors iki listeyi kesişen iki çemberde gösterir.

::: figure fig:gcl-divisors {fig=s10-gcl-divisors width=0.55}
12'nin bölenleri ve 18'in bölenleri. Ortak bölenler kesişimdedir ve bunların en büyüğü 6'dır.
:::

::: definition def:gcl-gcd (En büyük ortak bölen) {lean="none: the school definition as the largest common divisor; Mathlib defines Nat.gcd by Euclid's method and proves Nat.dvd_gcd"}
İki sayının ortak böleni, her ikisini de bölen bir sayıdır. $a$ ve $b$ sayılarının **en büyük ortak bölen**i, ortak bölenlerinin en büyüğüdür. Bunu kısaca $\operatorname{EBOB}(a, b)$ diye yazarız.
:::

Böylece $\operatorname{EBOB}(12, 18) = 6$ olur. Herhangi iki sayının ortak bölenlerinden biri her zaman 1'dir, bu yüzden en büyük ortak bölen her zaman en az 1'dir. EBOB tam olarak 1 olduğunda bu sayılara özel bir ad verilir.

::: definition def:gcl-coprime (Aralarında asal) {lean="none: the school definition; Mathlib has Nat.Coprime a b, which means Nat.gcd a b = 1"}
$a$ ve $b$ sayıları, $\operatorname{EBOB}(a, b) = 1$ olduğunda **aralarında asal**dır. Başka bir deyişle, 1'den başka ortak bölenleri yoktur.
:::

::: example ex:gcl-gcd (En büyük ortak bölenler)
1. $\operatorname{EBOB}(8, 12) = 4$: ortak bölenler 1, 2 ve 4'tür.
2. $\operatorname{EBOB}(15, 25) = 5$.
3. $\operatorname{EBOB}(7, 21) = 7$, çünkü 7, 21'i böler. $a$, $b$'yi böldüğünde $\operatorname{EBOB}(a, b) = a$ olur.
4. $\operatorname{EBOB}(8, 9) = 1$, yani 8 ve 9 aralarında asaldır.
5. Farklı iki asal sayı her zaman aralarında asaldır. Örneğin, $\operatorname{EBOB}(5, 7) = 1$.
:::

::: example ex:gcl-gcd-non (Örnek olmayan bir durum)
Leo, 8 ve 9'un aralarında asal olmadığını söylüyor, çünkü ikisi de asal sayı değil. Ama “aralarında asal” ifadesi her bir sayıyla değil, sayı çiftiyle ilgilidir. 8'in bölenleri 1, 2, 4, 8 ve 9'un bölenleri 1, 3, 9'dur. Ortak bölenleri yalnızca 1'dir, bu yüzden 8 ve 9 aralarında asaldır. Buna karşılık 6 ve 15 aralarında asal değildir, çünkü 3 ikisini de böler.
:::

## En sade hâldeki kesirler

Bir kesrin payı ve paydası aralarında asalsa kesir en sade hâldedir. Bir kesri en sade hâline getirmek için payı ve paydayı bunların en büyük ortak bölenine bölün. Örneğin, $\operatorname{EBOB}(12, 18) = 6$ olduğundan $\tfrac{12}{18} = \tfrac{12 \div 6}{18 \div 6} = \tfrac{2}{3}$ olur.

::: proposition prop:gcl-simplest (EBOB'a bölmek en sade hâli verir)
$g = \operatorname{EBOB}(a, b)$ olsun. O zaman $a \div g$ ve $b \div g$ aralarında asaldır.
:::

::: proof
$a \div g$ ve $b \div g$ sayılarının 1'den büyük bir $d$ ortak böleni olduğunu varsayalım. O zaman bazı $m$ ve $n$ sayıları için $a \div g = d \times m$ ve $b \div g = d \times n$ olur. Böylece $a = (d \times g) \times m$ ve $b = (d \times g) \times n$ olur. Bu durumda $d \times g$, $a$ ve $b$'nin bir ortak bölenidir ve $g$'den büyüktür. $g$ en büyük olduğu için bu mümkün değildir. Demek ki $a \div g$ ve $b \div g$ aralarında asaldır.
:::

## En sade hâl için bir yöntem

::: example ex:gcl-method-simplest (Bir kesri sadeleştirme)
$\tfrac{84}{126}$ kesrini en sade hâline getirin.

Adım 1. 84'ün bölenlerini listeleyin: 1, 2, 3, 4, 6, 7, 12, 14, 21, 28, 42 ve 84.

Adım 2. Bunlardan 126'yı da bölen en büyüğünü bulun. En büyüğünden başlayarak deneyin: 84, 126'yı bölmez ama $126 = 3 \times 42$. Böylece $\operatorname{EBOB}(84, 126) = 42$ olur.

Adım 3. Bölün: $84 \div 42 = 2$ ve $126 \div 42 = 3$.

Adım 4. Böylece $\tfrac{84}{126} = \tfrac{2}{3}$ olur ve 2 ile 3 aralarında asaldır.
:::

::: pitfall pit:gcl-greatest (En büyük olmalı, yalnızca ortak olması yetmez)
3, 12 ve 18'in bir ortak bölenidir ama en büyüğü değildir. $\tfrac{12}{18}$ kesrinin payını ve paydasını 3'e bölerseniz $\tfrac{4}{6}$ elde edersiniz ve bu kesir en sade hâlde değildir. En büyük ortak böleni arayın ya da pay ve payda aralarında asal olana kadar yeniden sadeleştirin.
:::

::: check chk:gcl-common-divisors
1. 24 ve 36'nın ortak bölenlerini listeleyin ve $\operatorname{EBOB}(24, 36)$ değerini bulun.
2. 14 ve 25 aralarında asal mıdır? 14 ve 21 aralarında asal mıdır?
3. $\tfrac{24}{36}$ ve $\tfrac{45}{60}$ kesirlerini en sade hâlde yazın.
4. Kenarları 20 ve 30 birim olan bir dikdörtgen aynı büyüklükte kare karolarla kaplanıyor. En büyük olası karonun kenar uzunluğu nedir?
:::
