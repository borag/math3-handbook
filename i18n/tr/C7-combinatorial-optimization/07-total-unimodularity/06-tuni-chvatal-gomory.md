---
title: Bir eşitsizliği yuvarlamak
source: content/C7-combinatorial-optimization/07-total-unimodularity/06-tuni-chvatal-gomory.md
source_hash: "c23a36f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:tuni-plane içindeki atölyeye geri dönün. $(\frac94, \frac{15}{4})$ köşesi tam sayılı değildir. Onu kesip atan ve bütün tam sayı noktalarını koruyan bir eşitsizlik istiyoruz. $x + y \le 6$ satırının $\frac34$'ünü ve $5x + 9y \le 45$ satırının $\frac14$'ünü alın ve toplayın:
$$ 2x + 3y \le 15.75 . $$
$x$ ve $y$ tam sayıyken sol taraf bir tam sayıdır. Demek ki en çok 15'tir ve $2x + 3y \le 15$'i ispatladık. Köşede sol taraf $15.75$'tir, dolayısıyla köşe gitmiştir. @fig:tuni-rounding içinde görüldüğü gibi yalnızca bu doğru zarfın tamamını verir. Yeni en iyi köşe, değeri 40 olan $(0, 5)$'tir.

::: figure fig:tuni-rounding {fig=c7-tuni-rounding width=0.62}
Kesikli $2x + 3y = 15.75$ doğrusu, tam sayılı olmayan köşeden geçer. Onunla düz $2x + 3y = 15$ doğrusu arasında hiç tam sayı noktası yoktur, dolayısıyla eşitsizliği içeri kaydırabiliriz.
:::

## Kesme

::: definition def:tuni-chvatal-gomory (Chvátal-Gomory kesmesi) {lean="none: Mathlib has no cutting planes"}
$A$ ve $b$ tam sayılı olmak üzere $P = \{x \in \mathbb{R}^n : Ax \le b, \ x \ge 0\}$ olsun. Her $y \ge 0$ satırı için
$$ \lfloor yA \rfloor x \le \lfloor yb \rfloor $$ {#eq:tuni-cut}
eşitsizliği $P$'nin bir **Chvátal-Gomory kesmesi**dir (Chvátal-Gomory cut). Burada $\lfloor yA \rfloor$ eleman eleman aşağı yuvarlanır. $P$'nin bütün bu kesmeleri sağlayan noktalarının $P'$ kümesi, $P$'nin *birinci kapanış*ıdır. $P^{(0)} = P$ ve $P^{(i + 1)} = (P^{(i)})'$ alır ve her adıma bir *tur* deriz. $t$, $P^{(t)} = P_I$ olan en küçük sayıysa $P$ çokyüzlüsü $t$ tur gerektirir.
:::

::: proposition prop:tuni-closure (Birinci kapanış) {lean="none: a short consequence of the definition"}
Birinci kapanış, verileri tam sayı olan bir çokyüzlüdür ve $P_I \subseteq P' \subseteq P$'dir.
:::

::: proof
$x$, $P$'nin bir tam sayı noktası olsun. $x \ge 0$ ve $y \ge 0$ olduğundan $\lfloor yA \rfloor x \le yAx \le yb$'dir. Sol taraf bir tam sayıdır, dolayısıyla en çok $\lfloor yb \rfloor$'dir. Demek ki $P'$, $P$'nin bütün tam sayı noktalarını içerir. Dışbükeydir, dolayısıyla $P_I$'yı içerir.

$q = \lfloor y \rfloor$ ile $y = q + r$ yazın. O zaman $\lfloor yA \rfloor = qA + \lfloor rA \rfloor$ ve $\lfloor yb \rfloor = qb + \lfloor rb \rfloor$'dir. Demek ki $y$'nin kesmesi, $r$'nin kesmesiyle $Ax \le b$'nin satırlarının bir bileşiminin toplamıdır. Dolayısıyla yalnızca elemanları $[0, 1)$'de olan $y$'ler önemlidir. Bunlar için $\lfloor yA \rfloor$ ve $\lfloor yb \rfloor$'deki tam sayılar sınırlıdır, bu yüzden sonlu sayıda farklı kesme vardır.
:::

Kapanış, $P$'yi nasıl betimlediğimize bağlı değildir. $P$ boş olmasın, $w$ tam sayılı bir satır olsun ve $P$ üzerinde $wx \le \delta$ geçerli olsun. @cor:pldy-valid gereğince $w \le yA$ ve $yb \le \delta$ olan bir $y \ge 0$ satırı vardır. Demek ki $w \le \lfloor yA \rfloor$'dir ve $P'$ üzerinde $wx \le \lfloor yA \rfloor x \le \lfloor yb \rfloor \le \lfloor \delta \rfloor$ olur. Sözcüklerle: *katsayıları tam sayı olan her geçerli eşitsizlik, sağ tarafını aşağı yuvarlayabilir*.

## Çiçek eşitsizlikleri kesmelerdir

Bir üçgende $\frac12$ ağırlıklı üç $x(\delta(v)) \le 1$ koşulu $x_{12} + x_{13} + x_{23} \le \frac32$ verir. Yuvarlamadan sonra sağ taraf 1'dir ve bu, üç köşenin hepsinden oluşan, köşe sayısı tek olan kümenin eşitsizliğidir.

::: proposition prop:tuni-blossom-cut (Bir yuvarlamayla çiçek eşitsizlikleri) {lean="none: Mathlib has no matching polytope"}
$G = (V, E)$ ilmeksiz bir çizge olsun ve $P$, $v \in V$ için $x(\delta(v)) \le 1$ ve $x \ge 0$ ile verilsin. Eleman sayısı tek olan her $U \subseteq V$ için $x(E[U]) \le \frac12 (\lvert U \rvert - 1)$ eşitsizliği $P$'nin bir Chvátal-Gomory kesmesidir. Demek ki $P$'nin birinci kapanışı $G$'nin eşleme politopudur.
:::

::: proof
$U$'daki köşelerin satırlarına $\frac12$, öbürlerine 0 ağırlığını verin. İki ucu da $U$'da olan bir ayrıtın katsayısı $\frac12 + \frac12 = 1$ olur. Yalnızca bir ucu $U$'da olan bir ayrıtınki $\frac12$ olur ve bu 0'a yuvarlanır. $\frac12 \lvert U \rvert$ sağ tarafı, aşağıya $\frac12 (\lvert U \rvert - 1)$'e yuvarlanır. @thm:mpol-matching-polytope gereğince bu eşitsizlikler ve $P$'ninkiler eşleme politopunu betimler. Demek ki $P'$ onun içindedir ve @prop:tuni-closure gereğince onu içerir.
:::

Eleman sayısı tek olan kümelerin sayısı $\lvert V \rvert$'ye göre üstel olduğu hâlde burada bir tur yeter. Ama doğru ağırlıkları yine de *bulmamız* gerekir.

## Tablodan gelen ağırlıklar

Gomory, simpleks yönteminin son tablosundan okunabilen ağırlıklar buldu [@gomory1958]. Atölyede $s_1$ ve $s_2$, iki satırın aylak değişkenleri olsun. En iyi köşede $y$'nin satırı şudur:
$$ y - \tfrac54 s_1 + \tfrac14 s_2 = \tfrac{15}{4} . $$
$-\frac54$ ve $\frac14$ katsayılarının kesirli kısımları $\frac34$ ve $\frac14$'tür. Bunlar yukarıdaki ağırlıklardır.

::: proposition prop:tuni-gomory (Gomory kesmesi) {lean="none: Mathlib has no simplex method"}
$\bar x$, $A$ ve $b$ tam sayılı olmak üzere $Ax + s = b$, $x, s \ge 0$'ın bir temel olurlu çözümü olsun. $x_v$, değeri $\bar x_v$ tam sayı olmayan bir temel bilinmeyen olsun. $r_i$, $s_i$ aylak değişkeninin tabloda $x_v$'nin satırındaki katsayısı olsun ve $y_i = r_i - \lfloor r_i \rfloor$ olsun. O zaman $\bar x$, $y$'nin kesmesini ihlal eder.
:::

::: proof
$x_v$'nin satırı, özgün denklemlerin $r(Ax + s) = rb$ bileşimidir, çünkü aylak değişkenlerdeki katsayıları $r$'dir. Demek ki $rb = \bar x_v$'dir. $y = r - \lfloor r \rfloor$'den $\lfloor yA \rfloor = \lfloor rA \rfloor - \lfloor r \rfloor A$ ve $\lfloor yb \rfloor = \lfloor \bar x_v \rfloor - \lfloor r \rfloor b$ elde ederiz. $\bar s = b - A\bar x$ olsun. O zaman şu geçerlidir:
$$ \lfloor yA \rfloor \bar x = \lfloor rA \rfloor \bar x - \lfloor r \rfloor (b - \bar s) = \bigl( \lfloor rA \rfloor \bar x + \lfloor r \rfloor \bar s \bigr) - \lfloor r \rfloor b . $$
$x_v$'nin satırında temel bilinmeyenlerin katsayıları $x_v$ için 1, öbürleri için 0'dır ve yuvarlama bunları değiştirmez. Temel olmayan bilinmeyenler 0'dır. Demek ki parantezin değeri $\bar x_v$'dir. Bu, $\lfloor \bar x_v \rfloor$'den büyüktür, dolayısıyla kesme ihlal edilir.
:::

Bu kesmelerle kurulan @alg:pldy-cutting-loop döngüsüne **kesme düzlemi yöntemi** (cutting-plane method) denir: gevşetmeyi çözün, çözüm tam sayılıysa durun, değilse bir kesme ekleyin ve çözümü C4'ün dual simpleks yöntemiyle onarın. Atölye için satırın seçimi önemlidir. $y$'nin satırından bir kesme yeter. $x$'in satırından program üç kesme gerektirir:

| şimdiye kadarki kesmeler | değer |
| --- | --- |
| hiçbiri | $41.25$ |
| $4x + 7y \le 35$ | $41$ |
| ve $3x + 5y \le 25$ | $40.5$ |
| ve $2x + 3y \le 15$ | $40$ |

Satırların ve pivotların dikkatli bir seçimiyle yöntem sonlu sayıda kesmeden sonra durur. Bunu ispatsız veriyoruz [@schrijver1986, Bölüm 23].

## Kaç tur?

Turlar her zaman biter mi? Evet. Bir politop için bu, Chvátal'ın bir teoremidir [@chvatal1973a] ve Schrijver onu bütün rasyonel çokyüzlüler için ispatladı [@schrijver1980]: *$P^{(t)} = P_I$ olan bir $t$ sayısı vardır*. Bunu ispatsız veriyoruz. @exr:tuni-cube-rounds, $0 \le x \le 1$ küpündeki çokyüzlüler için bir ispat boyunca yol gösterir; orada $t$, $n$'nin bir polinomuyla sınırlıdır [@eisenbrandschulz2003]. Küp olmadan yalnızca $n$'ye bağlı bir sınır yoktur. @exr:tuni-long-triangle alıştırmasında, düzlemde istediğiniz kadar çok tur gerektiren üçgenler bulursunuz.

::: pitfall pit:tuni-floor-sign (Sol tarafı yuvarlamak bir işaret gerektirir)
Soldaki katsayıları yalnızca $x \ge 0$ olduğu için aşağı yuvarlayabiliriz. Bir bilinmeyen negatif olabiliyorsa $yA$'daki katsayısı baştan tam sayı olmalıdır. Yoksa $x = -1$ bir çözüm olduğu hâlde $\frac12 x \le -\frac12$'den $0 \le -1$ elde ederdik.
:::

::: check chk:tuni-chvatal-gomory
1. $3x + 5y \le 11$'den $\frac13$ ağırlığıyla hangi kesmeyi elde edersiniz? $\frac15$ ile hangisini?
2. $(\frac34, \frac14)$ ağırlıkları atölyenin zarfını verdi. $(\frac74, \frac14)$ ağırlıkları hangi kesmeyi verir ve bu neden yeni bir şey söylemez?
3. $x(E) \le \frac12(k - 1)$ eşitsizliği, $x(\delta(v)) \le 1$'e göre hangi döngüler için yenidir?
4. $P$ tam sayılıysa neden $P' = P$'dir?
:::
