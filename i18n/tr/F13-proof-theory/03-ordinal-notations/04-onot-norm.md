---
title: Kısa olan kaç kod vardır?
source: content/F13-proof-theory/03-ordinal-notations/04-onot-norm.md
source_hash: "4a3bfa85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\omega$'nın altında sonsuz sayıda kod vardır, $\omega$ ile $\omega \cdot 2$ arasında da sonsuz sayıda kod vardır. Sıralama bir adın uzunluğu hakkında hiçbir şey söylemez. 1000 sayısının kodunda bin tane $\omega$ sembolü vardır; $\omega^{\omega^\omega}$'da ise dört tane vardır ve bu kod ötekinin çok üstünde durur. Bu kısımda uzunluğu ölçeriz. Bu ölçü bize sonlu kod kümeleri verecek ve sonlu kümelerle sayabiliriz.

## Norm

::: definition def:onot-norm (Bir kodun normu) {lean="none: planned in math3-lean with an own type of codes"}
Kısa yazılışlar kullanılmadan yazıldığında $\alpha$ içinde bulunan $\omega$ sembollerinin $N(\alpha)$ sayısına, $\alpha$ **ordinal gösteriminin normu** (norm of an ordinal notation) denir:
$$ N(0) = 0, \qquad N(\omega^{\alpha_1} + \dots + \omega^{\alpha_k}) = k + N(\alpha_1) + \dots + N(\alpha_k) . $$ {#eq:onot-norm}
:::

Demek ki $N(1) = N(\omega^0) = 1$ ve $N(n) = n$. Ayrıca $N(\omega) = 1 + N(1) = 2$, $N(\omega^2) = 1 + N(2) = 3$ ve $N(\omega^\omega) = 1 + N(\omega) = 3$. @ex:onot-compare içindeki iki kod için şunu elde ederiz:
$$ N(\omega^{\omega^2 + 1} + \omega^3) = (1 + 4) + (1 + 3) = 9, \qquad N(\omega^{\omega^2 + 1} + \omega^2 \cdot 5) = 5 + 5 \cdot 3 = 20 . $$
Küçük olan kodun normu daha büyüktür. Norm sıralamayla uyumlu değildir ve böyle bir amacı da yoktur.

## Kodlar ve ağaçlar

@fig:onot-codes içinde kök dışındaki her köşe bir $\omega$ sembolünü temsil eder. Bu yüzden normu $n$ olan bir kod, $n + 1$ köşeli bir ağaçtır. Her ağaç bir kod mudur? Bir kodun dalları azalan sıradadır. Kombinatorikteki köklü bir ağacın dalları arasında bir sıra yoktur. Böyle ağaçlara etiketsiz köklü ağaç denir: Dallarının sırası değiştirilerek biri öbürüne dönüştürülebiliyorsa iki ağaç aynıdır (D2, @sec:smb-trees). Dalları sıralayabiliriz ve bunu yalnızca bir yolla yapabiliriz.

::: proposition prop:onot-trees (Kodlar köklü ağaçlardır) {lean="none: Mathlib has no unlabelled rooted trees"}
$t_n$, normu $n$ olan kodların sayısı olsun.

1. Normu $n$ olan kodlar, $n + 1$ köşeli etiketsiz köklü ağaçlarla birebir eşlenir.
2. $t_0 = 1$ olur ve $n \ge 1$ için
$$ t_n = \sum \; \binom{t_0 + i_1 - 1}{i_1} \binom{t_1 + i_2 - 1}{i_2} \cdots \binom{t_{n - 1} + i_n - 1}{i_n} , $$ {#eq:onot-trees}
Burada toplam, $1 \cdot i_1 + 2 \cdot i_2 + \dots + n \cdot i_n = n$ koşulunu sağlayan bütün $i_1, \dots, i_n \ge 0$ sayıları üzerindendir.
3. Her $n$ için, normu en çok $n$ olan yalnızca sonlu sayıda kod vardır.
:::

::: proof

1. $\alpha$'nın üsleri $\alpha_1, \dots, \alpha_k$ olsun. Ağacı, dalları $\alpha_1, \dots, \alpha_k$'nin ağaçlarını taşıyan bir köktür. Ağacın $N(\alpha) + 1$ köşesi olduğunu norm üzerinde tümevarımla gösteririz. Kök için $1$, her dal için $N(\alpha_i) + 1$ köşesi vardır; bunlar birlikte $1 + k + N(\alpha_1) + \dots + N(\alpha_k) = 1 + N(\alpha)$ eder. Her etiketsiz köklü ağacın tam olarak bir koda ait olduğunu köşe sayısı üzerinde tümevarımla gösteririz. Böyle bir ağaç, dallarının sonlu çoklu kümesiyle, yani sıralarına bakılmaksızın dallarının listesiyle belirlenir. Hipotez gereğince her dal tam olarak bir koda aittir, bu yüzden ağaç sonlu bir kod çoklu kümesiyle belirlenir. Kodlar doğrusal sıralıdır, dolayısıyla bir kod çoklu kümesinin, içinde kodların artmadığı tam olarak bir listesi vardır. Bu liste, bir kodun üslerinin listesidir.
2. Normu $n \ge 1$ olan bir kod, üslerinin çoklu kümesiyle belirlenir. $i_j$, normu $j - 1$ olan üslerin sayısı olsun; her üs, geçtiği sayıda sayılır. Bunların her biri toplamın normuna $j$ katar, bu yüzden $1 \cdot i_1 + 2 \cdot i_2 + \dots + n \cdot i_n = n$ olur. Verilen $i_j$ sayıları için, her $j$'de normu $j - 1$ olan $t_{j - 1}$ kod arasından $i_j$ kodluk bir çoklu küme seçilir. Böyle $\binom{t_{j - 1} + i_j - 1}{i_j}$ çoklu küme vardır (@thm:stars-and-bars).
3. Madde 2 ve $n$ üzerinde tümevarım gereğince her $t_n$ sonludur.
:::

@eq:onot-trees bu sayıları birbiri ardından verir. $n = 4$ için olanaklı beş toplam şunlardır: $4 = 1 + 1 + 1 + 1$ bir seçimle, $2 + 1 + 1$ bir seçimle, $2 + 2$ bir seçimle, $3 + 1$, $t_2 = 2$ seçimle ve $4$, $t_3 = 4$ seçimle. Toplam dokuz eder. @sec:onot-computing kısmındaki program bütün kodları listeler ve şunları bulur:

| Norm $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Normu $n$ olan kodlar | 1 | 1 | 2 | 4 | 9 | 20 | 48 | 115 | 286 |

D2 köklü ağaçları başka bir yolla, üreteç fonksiyonları için bir denklemle sayar (@thm:smb-rooted-trees) ve aynı sayıları elde eder. Bu sayılar tam sayı dizileri ansiklopedisinde de vardır [@oeisa000081].

::: example ex:onot-nine-codes (Normu 4 olan dokuz kod)
Artan sırada şunlardır:
$$ 4, \quad \omega + 2, \quad \omega \cdot 2, \quad \omega^2 + 1, \quad \omega^3, \quad \omega^\omega + 1, \quad \omega^{\omega + 1}, \quad \omega^{\omega^2}, \quad \omega^{\omega^\omega} . $$
@fig:onot-trees bunların ağaçlarını gösterir. Normu $n$ olan en küçük kod $n$ sayısıdır, yani $n$ dallı bir köktür. En büyüğü, kısa yazılışlar kullanılmadan yazıldığında, $n$ tane $\omega$ sembolünden oluşan bir kuledir, yani bir yoldur.
:::

::: figure fig:onot-trees {fig=f13-onot-trees width=1.0}
Normu 4 olan dokuz kod, artan sırada, ağaçlarıyla birlikte. Her ağacın beş köşesi vardır. Kök en alttaki köşedir ve dallar soldan sağa azalır.
:::

## Kısa kodlar uzun yürüyüşleri sınırlar

$\omega$'dan aşağı inen bir kod dizisi istediğimiz kadar uzun olabilir, çünkü ikinci eleman herhangi bir sayı olabilir. Elemanların kısa olması gerekiyorsa uzunluğun önceden bildiğimiz bir sınırı vardır. $\alpha_0 > \alpha_1 > \dots > \alpha_s$, her $i$ için $N(\alpha_i) \le n$ olan kodlar olsun. Bunlar birbirinden farklıdır, bu yüzden en çok $t_0 + t_1 + \dots + t_n$ tanedirler. $n = 5$ için en çok $1 + 1 + 2 + 4 + 9 + 20 = 37$ tane vardır ve normu en çok 5 olan 37 kodun tamamı, azalan sırada, böyle bir dizidir.

Bölüm 5'te norm için sınır, dizi boyunca yavaşça büyüyebilir, örneğin $N(\alpha_i) \le n + i$ olabilir. O zaman da dizilerin olabilecek en büyük bir uzunluğu vardır. $\varepsilon_0$'ın altındaki kodlar için bu uzunluk, $n$'nin bir fonksiyonu olarak, tam olduğu Peano aritmetiğinde ispatlanabilen her fonksiyondan daha hızlı büyür.

::: check chk:onot-norm

1. $N(\omega^{\omega \cdot 2} \cdot 3 + \omega + 4)$ değerini hesaplayın.
2. Normu 3 olan kodlar hangileridir ve ağaçları nelerdir?
3. Olağan toplam için $N(\alpha + \beta) = N(\alpha) + N(\beta)$ olur mu?
:::
