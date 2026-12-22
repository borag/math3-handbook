---
title: Cisim üzerinde projektif düzlem
source: content/T4-elliptic-curves/01-plane-cubics/02-cubc-projective.md
source_hash: "a07a391a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y^2 = x^3 - 2$ eğrisi üzerinde $x = 3$ doğrusunun üçüncü noktasını bulmak için, her cisim üzerinde, doğruların her yönü için sonsuzda bir nokta ekleriz.

## Orijinden geçen doğrular

A1, bir $(x, y)$ noktasını bir çarpan farkıyla $(x, y, 1)$ homojen koordinatlarıyla tanımladı (@def:homogeneous-coordinates). Yeni fikir, $K^3$ uzayının orijininden geçen bütün doğruları nokta olarak almaktır. Buna $z = 0$ düzlemindeki doğrular da dahildir.

::: definition def:cubc-projective-plane (Projektif düzlem)
$K$ bir cisim olsun. $K^3$ uzayının 1 boyutlu alt uzaylarından oluşan $\mathbb{P}^2(K)$ kümesine $K$ üzerindeki projektif düzlem denir; bu, **cisim üzerinde projektif düzlem** (projective plane over a field) kavramıdır. Sıfırdan farklı bir $p = (x, y, z)$ vektörünün gerdiği alt uzay $[p] = [x : y : z]$ diye yazılır ve $x$, $y$, $z$ onun homojen koordinatlarıdır. $\mathbb{P}^2(K)$ içindeki bir doğru, $K^3$ uzayının 2 boyutlu bir alt uzayında bulunan noktaların kümesidir. Yani bir $(a, b, c) \neq (0, 0, 0)$ için $aX + bY + cZ = 0$ koşulunu sağlayan $[x : y : z]$ noktalarının kümesidir.
:::

Böylece $\lambda \neq 0$ için $[x : y : z] = [\lambda x : \lambda y : \lambda z]$ olur ve $[0 : 0 : 0]$ bir nokta değildir. Projektif doğru $\mathbb{P}^1(K)$, $K^2$ uzayının 1 boyutlu alt uzaylarının kümesidir ve noktaları $[s : t]$ biçimindedir.

Birbirinden farklı iki $[p]$ ve $[q]$ noktası 2 boyutlu bir alt uzay gerer. Bu yüzden tek bir doğru üzerinde bulunurlar. Bu doğrunun noktaları, $[s : t] \in \mathbb{P}^1(K)$ için $[sp + tq]$ noktalarıdır. $K^3$ uzayının birbirinden farklı iki 2 boyutlu alt uzayı $2 + 2 - 3 = 1$ boyutta kesişir. Bu yüzden birbirinden farklı iki doğru tek bir noktada kesişir.

## Afin düzlem ve sonsuzdaki doğru

$z \neq 0$ olan bir $[x : y : z]$ noktası $[x/z : y/z : 1]$ noktasına eşittir. Bu yüzden $(x, y) \mapsto [x : y : 1]$ dönüşümü, $K^2$ kümesinden $z \neq 0$ olan noktalara, yani afin haritaya giden birebir örten bir dönüşümdür; afin haritayı $K^2$ ile özdeşleriz. Diğer noktalar $Z = 0$ doğrusunu, yani sonsuzdaki doğruyu oluşturur. Bu doğrunun $[x : y : 0]$ noktaları sonsuzdaki noktalardır (@fig:cubc-chart).

::: figure fig:cubc-chart {fig=t4-cubc-chart width=0.8}
$\mathbb{R}^3$ uzayının $y = 0$ düzlemiyle kesiti. Orijinden geçen her doğru projektif düzlemin bir noktasıdır. Yatay olmayan bir doğru $z = 1$ haritasını tek bir noktada keser; örneğin $[1 : 0 : 2] = (1/2, 0)$ ve $[-3 : 0 : 2] = (-3/2, 0)$. Yatay $z = 0$ doğrusu haritayı hiçbir yerde kesmez: o, sonsuzdaki $[1 : 0 : 0]$ noktasıdır. Birim çember her doğruyu zıt iki noktada keser.
:::

$ax + by + c = 0$ afin doğrusu $aX + bY + cZ = 0$ olur ve sonsuzda tek bir $[b : -a : 0]$ noktası vardır. Bu nokta yalnızca doğrunun yönüne bağlıdır, bu yüzden paralel doğrular sonsuzda kesişir. Bütün düşey doğrular $[0 : 1 : 0]$ noktasından geçer.

## Sonlu düzlemler

Her noktanın $[x : y : 1]$, $[x : 1 : 0]$ ya da $[1 : 0 : 0]$ biçiminde tek bir temsilcisi vardır: sıfırdan farklı son koordinata bölün.

::: proposition prop:cubc-fp-plane (İki elemanlı cisim üzerindeki düzlem)
$\mathbb{P}^2(\mathbb{F}_2)$ projektif düzleminin yedi noktası ve yedi doğrusu vardır. Her doğrunun üç noktası vardır ve her nokta üç doğru üzerindedir.
:::

::: proof
Sıfırdan farklı tek skaler 1'dir. Bu yüzden noktalar $2^3 - 1 = 7$ tane sıfırdan farklı vektördür ve doğrular yedi sıfırdan farklı $(a, b, c)$ üçlüsüdür. Bir doğru bir düzlemdir ve $2^2 - 1 = 3$ tane sıfırdan farklı vektör içerir. $[p]$ noktasından geçen doğrular, $ap_1 + bp_2 + cp_3 = 0$ düzlemindeki sıfırdan farklı $(a, b, c)$ üçlüleridir ve bunlar üç tanedir.
:::

$[p]$ ve $[q]$ noktalarından geçen doğrunun noktaları $[p]$, $[q]$ ve $[p + q]$ noktalarıdır (@fig:cubc-fano). $\mathbb{F}_q$ üzerinde düzlemin $q^2 + q + 1$ noktası vardır (@exr:cubc-pq-count).

::: figure fig:cubc-fano {fig=t4-cubc-fano width=0.6}
$\mathbb{P}^2(\mathbb{F}_2)$ düzleminin yedi noktası ve yedi doğrusu. Altı doğru düz çizilmiştir. Yedinci doğru olan $X + Y + Z = 0$, $[1 : 1 : 0]$, $[0 : 1 : 1]$ ve $[1 : 0 : 1]$ noktalarından geçen çemberdir. Sonsuzdaki $Z = 0$ doğrusu $[1 : 0 : 0]$, $[0 : 1 : 0]$ ve $[1 : 1 : 0]$ noktalarını taşır.
:::

## Homojen polinomlar ve eğriler

::: definition def:cubc-projective-curve (Projektif düzlem eğrisi)
$K[X, Y, Z]$ içinde $d$ dereceli bir **homojen polinom** (homogeneous polynomial), $i + j + k = d$ olan $cX^iY^jZ^k$ tek terimlilerinin sıfırdan farklı bir toplamıdır. $K$ üzerinde $d \geq 1$ dereceli bir $C$ **projektif düzlem eğrisi** (projective plane curve), $d$ dereceli bir $F$ homojen polinomuyla, $K$ içindeki sıfırdan farklı bir çarpan farkıyla verilir. $K$'yi içeren bir $L$ cismi için $C$'nin $L$ üzerindeki noktaları, $F(x, y, z) = 0$ olan $[x : y : z] \in \mathbb{P}^2(L)$ noktalarından oluşan $C(L)$ kümesidir. Derecesi 1 olan bir eğriye doğru, derecesi 2 olan bir eğriye konik, derecesi 3 olan bir eğriye **düzlem kübiği** (plane cubic) denir.
:::

$F(\lambda x, \lambda y, \lambda z) = \lambda^d F(x, y, z)$ olduğundan $F(x, y, z) = 0$ koşulu koordinatların seçimine bağlı değildir. Bunu $C : F = 0$ diye yazarız.

$d$ dereceli bir $f(x, y) = 0$ afin denklemi, $F(X, Y, Z) = Z^d f(X/Z, Y/Z)$ homojen polinomunu verir. Tersine $f(x, y) = F(x, y, 1)$ olur. $C$'nin sonsuzdaki noktaları, $F(x, y, 0) = 0$ olan $[x : y : 0]$ noktalarıdır.

::: example ex:cubc-weierstrass-infinity (Bir Weierstrass kübiğinin sonsuzdaki noktası)
*Weierstrass kübiği*, $y^2 = x^3 + ax + b$ biçiminde bir eğridir. Homojen biçimi $Y^2Z = X^3 + aXZ^2 + bZ^3$ olur. $Z = 0$ için $X^3 = 0$ çıkar, bu yüzden sonsuzdaki tek nokta $[0 : 1 : 0]$ noktasıdır ve ona $O$ deriz. Bu nokta her düşey doğru üzerindedir. Bu yüzden $x = 3$ doğrusu $y^2 = x^3 - 2$ eğrisini $(3, \pm 5)$ noktalarında ve $O$ noktasında keser.
:::

Aynısı $y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6$ biçimindeki her denklem için de geçerlidir.

## Sonlu cisim üzerindeki noktalar

::: algorithm alg:cubc-proj (Bir eğrinin asal cisim üzerindeki noktaları)
1. girdi: bir $F$ homojen polinomu ve bir $p$ asalı
2. $\mathbb{P}^2(\mathbb{F}_p)$ noktalarını listeleyin: $x, y \in \mathbb{F}_p$ için $[x : y : 1]$, sonra $x \in \mathbb{F}_p$ için $[x : 1 : 0]$, sonra $[1 : 0 : 0]$
3. listedeki her $[x : y : z]$ noktası için:
4. | $\mathbb{F}_p$ içinde $F(x, y, z) = 0$ ise $[x : y : z]$ noktasını çıktı olarak verin
:::

`examples/T4/cubic` paketinin `CurvePoints` fonksiyonu bunu yapar.

::: example ex:cubc-f5-points (Beş elemanlı cisim üzerinde altı nokta)
$\mathbb{F}_5$ üzerinde kareler $0$, $1$ ve $4$'tür ve $x^3 + 1$ ifadesi $x = 0, \ldots, 4$ için $1, 2, 4, 3, 0$ değerlerini alır. Bu yüzden $y^2 = x^3 + 1$ eğrisinin noktaları $(0, 1)$, $(0, 4)$, $(2, 2)$, $(2, 3)$, $(4, 0)$ ve $O$ olur. Paketin testi de bunu bulur.
:::

::: check chk:cubc-projective
1. $[2 : 4 : 6]$, $[1 : 2 : 3]$, $[-1 : -2 : 3]$ ve $[1/3 : 2/3 : 1]$ noktalarından hangileri $\mathbb{P}^2(\mathbb{Q})$ içinde aynı noktadır?
2. $2x - 3y + 1 = 0$ doğrusunun sonsuzdaki noktasını ve $x - y = 0$ ile $x - y + 1 = 0$ doğrularının kesiştiği noktayı bulun.
3. $y^2 = x^3 - x$ eğrisinin homojen biçimini yazın ve sonsuzdaki noktalarını bulun.
:::
