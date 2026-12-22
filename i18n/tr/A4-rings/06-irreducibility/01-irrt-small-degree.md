---
title: Küçük dereceli polinomlar
source: content/A4-rings/06-irreducibility/01-irrt-small-degree.md
source_hash: "e4b32e7d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir cisim üzerinde birinci dereceden her polinom indirgenemezdir. İkinci ve üçüncü derece için tek bir soru işi çözer: polinomun bir kökü var mı? Bu kısım testi ispatlar, onu $\mathbb{Q}$ üzerinde ve $\mathbb{F}_p$ üzerinde uygular ve testin nerede durduğunu gösterir.

## Kökler ve birinci dereceden çarpanlar

::: theorem thm:irrt-degree-three (İkinci ve üçüncü derece)
$F$ bir cisim olsun ve $f \in F[x]$ polinomunun derecesi 2 ya da 3 olsun. O zaman $f$, ancak ve ancak $F$ içinde kökü yoksa $F$ üzerinde indirgenemezdir.
:::

::: proof
$f$ polinomunun $F$ içinde bir $c$ kökü olsun. Çarpan teoremi (@prop:pring-factor-theorem) gereğince $f = (x - c)q$ olur ve $q$ polinomunun derecesi $\deg f - 1 \geq 1$ olur. Böylece $f$, daha küçük dereceli iki polinomun çarpımıdır ve $f$ indirgenebilirdir.

Tersine, $1 \leq \deg g$ ve $1 \leq \deg h$ olmak üzere $f = gh$ olsun. Dereceler toplamı 2 ya da 3 eder, bu yüzden çarpanlardan biri birinci derecedendir; bu çarpan $g$ olsun. O zaman $a \neq 0$ olmak üzere $g = ax + b$ olur ve $c = -b/a$, $g$ polinomunun köküdür. Böylece $f(c) = g(c) h(c) = 0$ olur ve $f$ polinomunun bir kökü vardır.
:::

::: lean thm:irrt-degree-three
:::

İspat yalnızca şunu kullanır: derecesi en çok 3 olan bir polinomun çarpanlara ayrılışında birinci dereceden bir çarpan vardır. Dördüncü derecede çarpanların dereceleri 2 ve 2 olabilir ve kök araması onları görmez.

$\mathbb{Q}$ üzerinde kökleri rasyonel kök testiyle buluruz. $f = a_n x^n + \dots + a_0$ polinomunun katsayıları tam sayı ise ve $r/s$ en sade biçimde yazılmış bir kökse, $r \mid a_0$ ve $s \mid a_n$ olur (@cor:pring-rational-roots). Yani yalnızca sonlu sayıda kesrin denenmesi gerekir.

::: example ex:irrt-cubic-q (Q üzerinde bir üçüncü derece polinom)
$f = x^3 - 3x - 1$ olsun. Rasyonel bir $r/s$ kökü için $r \mid -1$ ve $s \mid 1$ olur, yani kök $1$ ya da $-1$'dir. Ama $f(1) = -3$ ve $f(-1) = 1$ olur. Bu yüzden $f$ polinomunun rasyonel kökü yoktur ve @thm:irrt-degree-three gereğince $\mathbb{Q}$ üzerinde indirgenemezdir. İçeriği 1'dir, bu yüzden $\mathbb{Z}[x]$ içinde de indirgenemezdir (@prop:pring-irreducible-over-fraction-field). Bu üçüncü derece polinomun üç gerçek kökü vardır, bunlardan biri $2\cos 20^\circ$'dir ve indirgenemezliği, $60^\circ$'lik açının cetvel ve pergelle üç eşit parçaya bölünememesinin nedenidir.
:::

$\mathbb{Q}[x]$ ve $\mathbb{Z}[x]$ halkaları sabitler konusunda ayrışabilir. $2x^2 + 4$ polinomunun rasyonel kökü yoktur, bu yüzden $\mathbb{Q}$ üzerinde indirgenemezdir. $\mathbb{Z}[x]$ içinde ise $2 \cdot (x^2 + 2)$ olur ve $2$, $\mathbb{Z}[x]$ halkasının tersinir elemanı değildir, bu yüzden orada indirgenebilirdir. İlkel bir polinom için iki halka, Gauss lemması gereğince uyuşur. Bu bölümde asıl soru “$\mathbb{Q}$ üzerinde indirgenemez” olmaktır ve $\mathbb{Z}[x]$ içindeki bir polinomu önce içeriğine böleriz.

## Sonlu bir cisim üzerinde küçük derece

$\mathbb{F}_p$ üzerinde bir kök için yalnızca $p$ aday vardır ve hepsini deneyebiliriz. Bu, bölümün ilk sonlu testidir.

::: example ex:irrt-cubics-f5 ($\mathbb{F}_5$ üzerinde üç üçüncü derece polinom)
$p = 5$ alın ve şu üç polinomu düşünün:
$$ f_1 = x^3 + x + 1 , \qquad f_2 = x^3 + 2x + 1 , \qquad f_3 = x^3 + x + 2 . $$
Bunların $0, 1, 2, 3, 4$ noktalarındaki değerleri, $5$ modülünde, şöyledir:
$$ f_1 : 1, 3, 1, 1, 4 ; \qquad f_2 : 1, 4, 3, 4, 3 ; \qquad f_3 : 2, 4, 2, 2, 0 . $$
Yani $f_1$ ve $f_2$ polinomlarının kökü yoktur ve $\mathbb{F}_5$ üzerinde indirgenemezdir. $f_3$ polinomunun $4 = -1$ kökü vardır ve $x + 1$ ile bölmek $f_3 = (x + 1)(x^2 - x + 2)$ verir. $x^2 - x + 2$ ikinci derece polinomu $2, 2, 4, 3, 4$ değerlerini alır, bu yüzden kökü yoktur ve indirgenemezdir (@fig:irrt-roots-cubic).
:::

::: figure fig:irrt-roots-cubic {fig=a4-irrt-roots-cubic width=0.95}
$\mathbb{F}_5$ üzerinde üç üçüncü derece polinomun, $\mathbb{F}_5$ içindeki beş noktadaki değerleri, $0, 1, 2, 3, 4$ üzerinde sütunlar olarak çizilmiştir. Solda: $x^3 + x + 1$. Ortada: $x^3 + 2x + 1$. Sağda: $x^3 + x + 2$. Yalnızca sağdaki polinom $x = 4$ noktasında $0$ değerini alır, bu yüzden üçü arasında birinci dereceden çarpanı olan tek polinom odur.
:::

Dördüncü ve beşinci derecede aynı fikir bir adım daha ile işler. Derecesi 4 ya da 5 olan bir polinomun çarpanlara ayrılışında birinci dereceden bir çarpan ya da ikinci dereceden bir çarpan vardır. Yani $f$, kökü yoksa ve ikinci dereceden indirgenemez çarpanı yoksa indirgenemezdir. $\mathbb{F}_2$ üzerinde indirgenemez tek ikinci derece polinom $x^2 + x + 1$'dir, çünkü $x^2$, $x^2 + 1 = (x + 1)^2$ ve $x^2 + x = x(x + 1)$ polinomlarının kökleri vardır.

::: example ex:irrt-quintic-f2 ($\mathbb{F}_2$ üzerinde bir beşinci derece polinom)
$\mathbb{F}_2$ üzerinde $f = x^5 + x^2 + 1$ olsun. O zaman $f(0) = 1$ ve $f(1) = 1$ olur, bu yüzden $f$ polinomunun kökü yoktur. $q = x^2 + x + 1$ ile bölmek için $x^3 - 1 = (x - 1)q$ olduğuna dikkat edin, yani $q$ modülünde $x^3 \equiv 1$ olur. O zaman $x^5 = x^2 \cdot x^3 \equiv x^2$ ve
$$ f \equiv x^2 + x^2 + 1 = 1 \pmod q . $$
Yani $q$, $f$ polinomunu bölmez ve $f$, $\mathbb{F}_2$ üzerinde indirgenemezdir.
:::

## Testin durduğu yer

::: pitfall pit:irrt-degree-four (Kökün olmaması indirgenemez olmak demek değildir)
Derecesi 4 ya da daha büyük bir polinomun kökü olmayabilir ve yine de çarpanlarına ayrılabilir. $\mathbb{Q}$ üzerinde
$$ x^4 + 4 = (x^2 + 2x + 2)(x^2 - 2x + 2) , $$
ve ikinci dereceden iki polinomun da gerçek kökü yoktur, çünkü diskriminantları $-4$'tür. $\mathbb{F}_2$ üzerinde $x^4 + x^2 + 1$ polinomunun kökü yoktur ama bu polinom $(x^2 + x + 1)^2$'ye eşittir. @thm:irrt-degree-three testi yalnızca ikinci ve üçüncü derece için geçerlidir.
:::

$x^4 + 4$ özdeşliği Sophie Germain'e aittir. Bu özdeşlik, iki kare farkı olan $x^4 + 4 = (x^2 + 2)^2 - (2x)^2$ ifadesinden gelir. Aynı biçimde $x^4 + 4a^4$ her $a$ için çarpanlarına ayrılır.

Daha büyük dereceler için $\mathbb{Z}$ üzerinde çarpanların tam bir araması ilke olarak mümkündür. @sec:irrt-factoring bir çarpanın katsayılarını sınırlar ve geriye yalnızca sonlu sayıda aday kalır. Ama adayların sayısı hızla büyür ve sonraki iki kısmın testleri, uygulanabildikleri zaman çok daha hızlıdır.

::: check chk:irrt-small-degree
1. $x^3 + 2x + 3$ polinomu $\mathbb{Q}$ üzerinde indirgenemez mi? $\mathbb{F}_5$ üzerinde?
2. $\mathbb{F}_3$ üzerinde monik indirgenemez ikinci derece polinomları bulun.
3. $x^4 + 2$ polinomunun rasyonel kökü olmadığını gösterin. Bu, polinomun indirgenemez olduğunu neden ispatlamaz?
4. $x^3 + 1$ polinomunu $\mathbb{F}_2$ üzerinde ve $\mathbb{F}_3$ üzerinde çarpanlarına ayırın.
:::
