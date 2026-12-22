---
title: R[x] bir UFD'dir
source: content/A4-rings/05-polynomial-rings/06-pring-ufd.md
source_hash: "a041c959"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Z}[x]$ halkası bir PID değildir, çünkü $(2, x)$ ideali esas değildir (@exr:pring-two-x). Bu yüzden Bölüm 4'teki Öklid bölgesinden PID'ye, oradan UFD'ye giden zincir, $\mathbb{Z}[x]$ halkasında tek türlü çarpanlama olduğunu gösteremez. Gauss lemması doğrudan bir ispat verir. İspat, her $R$ UFD'si üzerindeki $R[x]$ için çalışır ve tümevarımla çok değişkenli polinomlar için de çalışır.

Daha önceki gibi $R$ bir UFD'dir ve $K = \operatorname{Frac} R$ olur. @cor:ufd-polynomial-field gereğince $K[x]$ bir PID'dir, dolayısıyla bir UFD'dir ve indirgenemez elemanları asaldır (@prop:ufd-ufd-irreducible-prime). İspat bu olguyu $K[x]$ halkasından $R[x]$ halkasına taşır.

## R[x] halkasının indirgenemez elemanları

::: proposition prop:pring-irreducibles (R[x] halkasının indirgenemez elemanları)
$R[x]$ halkasının bir elemanı, ancak ve ancak şu iki türden birinde ise indirgenemezdir:

1. $R$ içinde indirgenemez olan bir $p \in R$ sabiti;
2. derecesi en az $1$ olan ve $K[x]$ içinde indirgenemez olan bir ilkel polinom.

Her iki türden her eleman $R[x]$ içinde asaldır.
:::

::: proof
$f$, $R[x]$ içinde indirgenemez olsun. $\deg f = 0$ ise $f = p \in R$ olur. $R$ içindeki bir $p = ab$ çarpanlaması $R[x]$ içinde de bir çarpanlamadır ve $R[x]$ halkasının tersinir elemanları $R$ halkasınınkilerdir (@prop:pring-units). Bu yüzden $p$, $R$ içinde indirgenemezdir. $\deg f \geq 1$ ise $f = \operatorname{cont}(f) f_1$ yazın. $f_1$ çarpanı tersinir değildir, çünkü derecesi en az $1$'dir. Bu yüzden $\operatorname{cont}(f)$ tersinirdir ve $f$ ilkeldir. O zaman @prop:pring-irreducible-over-fraction-field gereğince $f$, $K[x]$ içinde indirgenemezdir.

Tersine, $p \in R$ elemanı $R$ içinde indirgenemez olsun ve $R[x]$ içinde $p = gh$ olsun. Dereceler toplamı $0$ eder (@prop:pring-degree), bu yüzden $g$ ve $h$, $R$ içinde yer alır ve biri tersinirdir. 2. türden elemanlar @prop:pring-irreducible-over-fraction-field gereğince $R[x]$ içinde indirgenemezdir.

Şimdi her elemanın asal olduğunu gösterelim. $p \in R$ indirgenemez olsun. @prop:ufd-ufd-irreducible-prime gereğince $p$, $R$ içinde asaldır. Bir sabit, $R[x]$ içindeki bir polinomu ancak ve ancak içeriği böldüğünde böler. $R[x]$ içinde $p \mid gh$ ise $p$, $\operatorname{cont}(gh) \sim \operatorname{cont}(g) \operatorname{cont}(h)$ elemanını böler (@prop:pring-content-product). Böylece $p$, $\operatorname{cont}(g)$ ya da $\operatorname{cont}(h)$ elemanını böler ve o zaman $p \mid g$ ya da $p \mid h$ olur.

$f$, 2. türden olsun ve $R[x]$ içinde $f \mid gh$ olsun. O zaman $K[x]$ içinde $f \mid gh$ olur ve orada $f$ indirgenemez, dolayısıyla asaldır. Bu yüzden $f$, $K[x]$ içinde $g$ ya da $h$ elemanını böler; bu eleman $g$ olsun. $f$ ilkel olduğundan, @lem:pring-divides-primitive gereğince $f$, $R[x]$ içinde $g$ elemanını böler.
:::

::: lean prop:pring-irreducibles
:::

$\mathbb{Z}[x]$ halkasında indirgenemez elemanlar, $\pm 2, \pm 3, \pm 5, \dots$ asalları ve $\mathbb{Q}$ üzerinde indirgenemez olan ilkel polinomlardır. $x + 1$, $2x + 3$ ve $x^2 + 1$ bunlara örnektir. $2x + 2$ polinomu iki türden de değildir.

## Teorem

::: theorem thm:pring-ufd (R[x] bir UFD'dir)
$R$ bir UFD ise $R[x]$ de bir UFD'dir.
:::

::: proof
$R[x]$ halkası bir tamlık bölgesidir (@prop:pring-degree). @prop:ufd-prime-criterion ve @prop:pring-irreducibles gereğince, $R[x]$ halkasının sıfırdan farklı ve tersinir olmayan her $f$ elemanının indirgenemez elemanların çarpımı olduğunu göstermek yeterlidir.

$c = \operatorname{cont}(f)$ ve $f_1$ ilkel olmak üzere $f = c f_1$ yazın. $c$ tersinir değilse, $R$ içindeki indirgenemez elemanların çarpımıdır ve bu elemanlar $R[x]$ içinde de indirgenemezdir. $\deg f_1 \geq 1$ iken $f_1$ elemanını çarpanlarına ayırmak kalıyor. Derece üzerinden tümevarım kullanırız. $f_1$ indirgenemezse işimiz biter. Değilse $g$ ve $h$ tersinir olmamak üzere $f_1 = gh$ olur. Çarpanların hiçbiri sabit değildir: bir sabit çarpan $f_1$ elemanının bütün katsayılarını böler, $f_1$ ilkel olduğundan bu sabit tersinirdir. Bu yüzden $g$ ve $h$ polinomlarının dereceleri en az $1$ ve $\deg f_1$ değerinden küçüktür. İkisi de ilkeldir, çünkü $g$ polinomunun bütün katsayılarını bölen bir asal, $f_1$ polinomunun bütün katsayılarını da böler. Tümevarım gereğince $g$ ve $h$ indirgenemezlerin çarpımıdır, dolayısıyla $f_1$ de öyledir.
:::

::: lean thm:pring-ufd
:::

İspat, $R[x]$ içinde $f$ elemanını nasıl çarpanlarına ayıracağımızı da söyler. İçeriği $R$ içinde çarpanlarına ayırın, ilkel kısmı $K[x]$ içinde çarpanlarına ayırın. Sonra $K$ üzerindeki çarpanları, @prop:pring-irreducible-over-fraction-field içindeki gibi $R$ üzerinde ilkel polinomlara ölçekleyin.

::: example ex:pring-ufd-factor (Z[x] içinde bir çarpanlama)
$f = 4x^4 - 4$ olsun. İçeriği $4 = 2 \cdot 2$, ilkel kısmı $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$ olur. İkinci dereceden çarpanın derecesi $2$'dir ve rasyonel kökü yoktur, çünkü $x^2 + 1 > 0$'dır. Bu yüzden $\mathbb{Q}$ üzerinde indirgenemezdir. Böylece
$$ 4x^4 - 4 = 2 \cdot 2 \cdot (x - 1)(x + 1)(x^2 + 1) $$
ifadesi, $f$ elemanının $\mathbb{Z}[x]$ halkasının indirgenemez elemanlarının çarpımı olarak yazılışıdır. $(-2) \cdot 2 \cdot (1 - x)(x + 1)(x^2 + 1)$ gibi başka bir çarpanlama bundan yalnızca $\pm 1$ tersinir elemanları ve çarpanların sırası bakımından ayrılır.
:::

## Birden çok değişken

$R[x, y] = R[x][y]$ olduğundan (@sec:pring-several) teorem yeniden uygulanır.

::: corollary cor:pring-z-ufd (UFD olan polinom halkaları)
$R$ bir UFD ise her $n$ için $R[x_1, \dots, x_n]$ bir UFD'dir. Özellikle $\mathbb{Z}[x_1, \dots, x_n]$ ve bir $F$ cismi için $F[x_1, \dots, x_n]$ birer UFD'dir. $\mathbb{Z}[x]$ ve $F[x, y]$ halkaları, PID olmayan UFD'lerdir.
:::

::: proof
$R[x_1, \dots, x_n] = R[x_1, \dots, x_{n-1}][x_n]$ eşitliği ve @thm:pring-ufd ile $n$ üzerinden tümevarım kullanın. $\mathbb{Z}$ halkası F1 gereğince bir UFD'dir ve bir cisim, sıfırdan farklı ve tersinir olmayan elemanı bulunmayan bir UFD'dir. $\mathbb{Z}[x]$ halkasının $(2, x)$ ideali ve $F[x, y]$ halkasının $(x, y)$ ideali esas değildir (@exr:pring-two-x ve @prop:pring-not-principal).
:::

::: lean cor:pring-z-ufd
:::

@fig:pring-hierarchy içindeki resim, bu halkaları Bölüm 4'teki zincirin içine yerleştirir. PID olmayan bir UFD'de en büyük ortak bölenler yine vardır ama Bézout özdeşliği geçersiz olabilir. $\mathbb{Z}[x]$ içinde $\gcd(2, x) = 1$ olur, ancak $1$, $(2, x)$ idealinde değildir. Bu yüzden $\mathbb{Z}[x]$ içindeki hiçbir $g$ ve $h$ için $1 = 2g + xh$ olmaz.

::: figure fig:pring-hierarchy {fig=a4-pring-hierarchy width=0.85}
Bölüm 4'teki tamlık bölgesi sınıfları zinciri ve içine yerleştirilmiş polinom halkaları. Solda: iç içe sınıflar; Öklid bölgeleri arasında $\mathbb{Z}$ ve $F[x]$, PID olmayan UFD'ler arasında $\mathbb{Z}[x]$ ve $F[x, y]$ yer alır. Sağda: @thm:pring-ufd teoreminin bir $R$ UFD'sinden $R[x]$ halkasına ve $R[x]$ halkasından $R[x, y]$ halkasına çizdiği oklar.
:::

::: example ex:pring-circle (İki değişkenli indirgenemez bir polinom)
$\mathbb{R}[x, y] = \mathbb{R}[x][y]$ içinde $f = x^2 + y^2 - 1$ olsun. $R = \mathbb{R}[x]$ üzerinde bir $y$ polinomu olarak monik, dolayısıyla ilkeldir. $y$ cinsinden derecesi $2$'dir. Bu yüzden $K = \mathbb{R}(x)$ üzerinde ancak ve ancak $K$ içinde bir $y = r$ kökü varsa, yani $1 - x^2 = r^2$ ise indirgenebilirdir. @cor:pring-rational-roots gereğince böyle bir kök $R$ içinde yer alırdı. Ama $1 - x^2 = (1 - x)(1 + x)$ ifadesinin, her biri $1$ üslü iki farklı indirgenemez çarpanı vardır. Bu yüzden $\mathbb{R}[x]$ UFD'sinde bir kare değildir. Böylece $f$, $\mathbb{R}[x, y]$ içinde indirgenemezdir ve $(x^2 + y^2 - 1)$ ideali asaldır.
:::

::: check chk:pring-ufd
1. $6x^2 - 6$ ifadesini $\mathbb{Z}[x]$ halkasının indirgenemez elemanlarının çarpımı olarak yazın.
2. $3$, $3x$, $3x + 3$ ve $3x + 1$ ifadelerinden hangileri $\mathbb{Z}[x]$ içinde indirgenemezdir?
3. $x - y$ ifadesinin $\mathbb{Q}[x, y]$ içinde indirgenemez olduğunu gösterin.
:::
