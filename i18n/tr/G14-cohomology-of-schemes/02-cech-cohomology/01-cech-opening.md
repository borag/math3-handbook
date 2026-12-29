---
title: "İki açık küme yeter"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/01-cech-opening.md
source_hash: "cfb10c3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğru

$k$ bir cisim ve $X = \mathbb{P}^1_k$, koordinatları $x$ ve $y$ olan doğru olsun. $t = y/x$ koyun. Doğru, $U_0 = \{x \neq 0\} = \operatorname{Spec} k[t]$ ile $U_1 = \{y \neq 0\} = \operatorname{Spec} k[t^{-1}]$'in birleşimidir ve kesişim $\operatorname{Spec} k[t, t^{-1}]$'dir. @thm:drvf-mayer-vietoris gereğince
$$ \Gamma(U_0, \mathcal{F}) \oplus \Gamma(U_1, \mathcal{F}) \xrightarrow{\ (g_0, g_1) \mapsto g_0 - g_1\ } \Gamma(U_0 \cap U_1, \mathcal{F}) \xrightarrow{\ \delta\ } H^1(X, \mathcal{F}) \to H^1(U_0, \mathcal{F}) \oplus H^1(U_1, \mathcal{F}) $$ {#eq:cech-two-sets}
dizisi her $\mathcal{F}$ demeti için tamdır. $\mathcal{F} = \mathcal{O}_X$ için birinci dönüşüm örtendir, çünkü $e \geq 0$ olan ve $e \leq 0$ olan $t^e$ kuvvetleri birlikte bütün kuvvetlerdir.

Şimdi bir $m$ tam sayısı için $\mathcal{F} = \mathcal{O}(m)$ alın. $U_0$ üzerindeki bir kesit, $g \in k[t]$ olmak üzere $x^m g(t)$'dir; $U_1$ üzerinde ise $y^m h(t^{-1})$'dir. $y^m = x^m t^m$ olduğundan bütün kesitler, $x^m$ ile $t^e$ kuvvetlerinin bir kombinasyonunun çarpımıdır. $U_0$ üzerinde $e \geq 0$, $U_1$ üzerinde $e \leq m$'dir ve kesişim üzerinde $e$ herhangi bir tam sayıdır (@fig:cech-line).

::: figure fig:cech-line {fig=g14-cech-line width=0.95}
$\mathcal{O}(m)$'nin $U_0$ ve $U_1$ üzerindeki kesitlerinde geçen $t^e$ kuvvetleri. $m = 2$ için üç kuvvet iki kümeye de aittir ve bunlar $\Gamma(X, \mathcal{O}(2))$'yi verir. $m = -1$ için her kuvvet kümelerin tam olarak birine aittir. $m = -4$ için $t^{-3}$, $t^{-2}$ ve $t^{-1}$ kuvvetleri hiçbirine ait değildir.
:::

İki kümeye de ait olan kuvvetler, $0 \leq e \leq m$ olan $t^e$'lerdir. Bunlar global kesitleri verir ve $m \geq -1$ için sayıları $m + 1$'dir. Hiçbir kümeye ait olmayan kuvvetlerde $m < e < 0$'dır. $m \leq -1$ için sayıları $-m - 1$'dir. $m = -4$ için bunlar, $e = -1, -2, -3$ olmak üzere $x^{-4}t^e$'dir, yani şu tek terimlilerdir:
$$ \frac{1}{x^3y} , \qquad \frac{1}{x^2y^2} , \qquad \frac{1}{xy^3} . $$

@eq:cech-two-sets gereğince eksik tek terimliler $H^1(X, \mathcal{O}(m))$'nin bir alt uzayını gerer. İki parçanın kendi $H^1$'i yoksa bu, grubun tamamıdır.

## Orijini çıkarılmış düzlem

$U = \mathbb{A}^2_k \setminus \{o\}$, orijini çıkarılmış düzlem olsun (@prop:aff-punctured). Bu, $D(x) = \operatorname{Spec} k[x, y, x^{-1}]$ ile $D(y) = \operatorname{Spec} k[x, y, y^{-1}]$'in birleşimidir ve kesişim $D(xy) = \operatorname{Spec} k[x, y, x^{-1}, y^{-1}]$'dir. Her küme üzerindeki fonksiyonlar, bazı tek terimlilerin kombinasyonlarıdır:

| Açık küme | $x^ay^b$ tek terimlileri |
| --- | --- |
| $D(x)$ | $b \geq 0$ |
| $D(y)$ | $a \geq 0$ |
| $D(xy)$ | bütün $(a, b) \in \mathbb{Z}^2$ |

Demek ki $\Gamma(D(x), \mathcal{O}) \oplus \Gamma(D(y), \mathcal{O}) \to \Gamma(D(xy), \mathcal{O})$'nun koçekirdeğinin tabanı şudur:
$$ x^{-a}y^{-b} \qquad (a \geq 1, \ b \geq 1) . $$ {#eq:cech-missing}
Bu, @fig:cech-punctured içindeki eksik çeyrektir. Bir $x^{-a}y^{-b}$ tek terimlisinin derecesi $-(a + b)$'dir. $-d$ derecesinde, $a = 1, \dots, d - 1$ olan $d - 1$ tek terimli vardır:

| $d$ | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- |
| eksik tek terimliler | 1 | 2 | 3 | 4 | 5 | 6 |

Bütün dereceler birlikte sonsuz boyutlu bir uzay verir. @eq:cech-two-sets gereğince bu, $H^1(U, \mathcal{O}_U)$'nun bir alt uzayıdır; $D(x)$ ve $D(y)$'nin $H^1$'i yoksa grubun tamamıdır.

## İki soru

İki örnek de aynı koşulla biter. Her $A$ halkası ve her $M$ $A$-modülü için $H^1(\operatorname{Spec} A, \widetilde{M}) = 0$ mıdır? @cor:qcoh-sections-exact gereğince $\Gamma$ funktörü, bir afin şemanın kuazi koherent demetleri üzerinde iki yandan tamdır. Bu iyi bir işarettir, ama henüz bir ispat değildir, çünkü $H^1$, kuazi koherent olmayan demetlerle tanımlanır. Kısım 2.3, bütün $i > 0$ dereceleri için ispatı verir.

İkinci soru, üç ya da daha çok parçayla ne yapılacağıdır. $\mathbb{A}^3_k \setminus \{0\}$ uzayı için $D(x)$, $D(y)$ ve $D(z)$ olmak üzere üç küme gerekir. O zaman parçalar, ikili kesişimler ve üçünün kesişimi üzerindeki kesitleri karşılaştırmamız gerekir. Sonraki kısmın [[cech-complex-cover|Čech kompleksi]] bunları bir diziye yerleştirir.

::: check chk:cech-opening

1. Hangi $m$'ler için hiçbir $t^e$ kuvveti eksik değildir? Hangi $m$'ler için hiçbir kuvvet iki kümeye birden ait değildir?
2. $D(xy)$ kesişimi üzerindeki hangi fonksiyonlar aynı anda $D(x)$'e ve $D(y)$'ye aittir? @prop:aff-punctured ile karşılaştırın.
3. $\dfrac{(x + y)^2}{x^2y}$'yi, $D(x)$ üzerindeki bir fonksiyon ile $D(y)$ üzerindeki bir fonksiyonun farkı olarak yazın.
:::
