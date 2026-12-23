---
title: "Hamming sınırı"
source: content/D5-coding-theory/04-bounds/03-cbd-hamming.md
source_hash: "603b6a59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$t$ hatayı düzelten bir kodun, kod kelimelerinin etrafındaki $t$ yarıçaplı yuvarları ayrıktır. Uzayda yalnızca $q^n$ kelime vardır ve bu, yuvarların sayısını sınırlar. Bu düşünceyi @ex:chan-no-six örneğinde bir kod için kullandık. $V_q(n, t) = \sum_{i=0}^{t} \binom{n}{i} (q - 1)^i$'nin $t$ yarıçaplı bir yuvardaki kelimelerin sayısı olduğunu hatırlayın (@thm:chan-ball-volume).

::: theorem thm:cbd-hamming (Hamming sınırı)
$1 \le d \le n$ ve $t = \lfloor (d - 1)/2 \rfloor$ olsun. O zaman
$$ A_q(n, d) \, V_q(n, t) \le q^n . $$ {#eq:cbd-hamming}
Buna **Hamming sınırı** (Hamming bound) ya da küre paketleme sınırı denir.
:::

::: proof
$C$, $M = A_q(n, d)$ kelimeli ve bütün uzaklıkları en az $d$ olan bir kod olsun. Bir $y$ kelimesinin, farklı iki $c$ ve $c'$ kod kelimesinin etrafındaki $t$ yarıçaplı yuvarların ikisinde de olduğunu varsayın. O zaman üçgen eşitsizliği gereğince $d(c, c') \le d(c, y) + d(y, c') \le 2t \le d - 1$ olur, bu ise olanaksızdır. Demek ki $M$ yuvar, @fig:cbd-hamming içindeki gibi ayrıktır. Her birinde $V_q(n, t)$ kelime vardır ve hepsinde birlikte en çok $q^n$ kelime vardır.
:::

::: lean thm:cbd-hamming
:::

::: figure fig:cbd-hamming {fig=d5-cbd-hamming width=0.7}
Uzunluğu 6 olan 64 ikili kelime; ilk üç bit satırı, son üç bit sütunu verir. 8 kod kelimesinin çerçevesi kalındır ve 1 yarıçaplı her yuvar, aynı sayıyı taşıyan 7 hücredir. Yuvarlar 56 kelimeyi örter.
:::

@fig:cbd-hamming içinde $n = 6$ ve $d = 3$'tür, dolayısıyla $t = 1$ ve $64/7 \approx 9.1$'dir. Hamming sınırı 9 kod kelimesine izin verir, ama böyle bir kod yoktur: $A_2(6, 3) = 8$'dir. Yuvarların dışındaki 8 kelime 1 yarıçaplı bir yuvar içermez.

::: example ex:cbd-hamming-ten (10 uzunluğu, 5 uzaklığı)
Burada $t = 2$ ve $V_2(10, 2) = 1 + 10 + 45 = 56$'dır. Demek ki $A_2(10, 5) \le 1024/56 \approx 18.3$ ve büyüklük bir tam sayı olduğu için $A_2(10, 5) \le 18$'dir. Singleton sınırı yalnızca 64 verir. Sonraki kısım bu durum için ikisinden de iyi bir sınır verir.
:::

@eq:cbd-hamming eşitsizliğinde eşitliği sağlayan bir koda mükemmel denir. $t$ yarıçaplı yuvarları bütün uzayı doldurur.

::: example ex:cbd-perfect (Eşitliği sağlayan kodlar, Bölüm 3'ten)
Uzunluğu $n = 2^r - 1$ olan ikili Hamming kodunun $2^{n - r}$ kelimesi vardır ve $d = 3$'tür. Yuvarlarında $1 + n = 2^r$ kelime vardır ve $2^{n - r} \cdot 2^r = 2^n$'dir. İkili Golay kodunun uzunluğu 23, kelime sayısı $2^{12}$ ve $d = 7$'dir. 3 yarıçaplı yuvarlarında $1 + 23 + 253 + 1771 = 2048 = 2^{11}$ kelime vardır ve $2^{12} \cdot 2^{11} = 2^{23}$'tür. Demek ki $A_2(2^r - 1, 3) = 2^{n - r}$ ve $A_2(23, 7) = 4096$'dır.
:::

Çift $d$ sayıları için sınır bilginin bir kısmını boşa harcar. $t$ yarıçapı $d = 5$ ve $d = 6$ için aynıdır. İkili kodlar için önce @lem:cbd-change-length lemmasını kullanabiliriz. $n = 8$ ve $d = 4$ için sınır $256/9$, yani en çok 28 kelime verir. Ama $A_2(8, 4) = A_2(7, 3) \le 128/8 = 16$'dır ve bu gerçek değerdir.

::: check chk:cbd-hamming
1. $A_2(9, 3)$ için Hamming sınırını hesaplayın ve @fig:cbd-opening ile karşılaştırın.
2. Hamming sınırı hangi $d$ için aşikâr $A_q(n, d) \le q^n$ ifadesidir?
3. $q = 3$, $n = 4$ ve $d = 3$ olan tetrakodun Hamming sınırına ulaştığını gösterin.
:::
