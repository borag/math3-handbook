---
title: Koordinatlar
source: content/A1-linear-algebra/05-dimension/05-coordinate-vectors.md
source_hash: "64db67eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir taban her vektöre sayılardan oluşan bir ad verir. @prop:unique-combination gereğince her $\mathbf{x}$ vektörü taban vektörlerinin tek bir bileşimidir, bu yüzden bu bileşimin ağırlıkları $\mathbf{x}$'i belirler. Bu ağırlıklarla $n$ boyutlu herhangi bir uzaydaki bir hesap, $\mathbb{R}^n$ içinde ya da bir $\mathbb{F}$ cismi üzerinde $\mathbb{F}^n$ içinde bir hesap olur.

::: definition def:coordinates (Koordinat vektörü)
$\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_n)$, $V$'nin bir tabanı olsun ve $\mathbf{x} = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$ olsun. $\mathbf{x}$'in $\mathcal{B}$ tabanındaki **koordinat vektörü** (coordinate vector) şudur:
$$ [\mathbf{x}]_{\mathcal{B}} = (c_1, \dots, c_n) . $$
$c_i$ sayıları $\mathbf{x}$'in $\mathcal{B}$ içindeki koordinatlarıdır.
:::

Koordinatlar tabanın sırasına bağlıdır: $\mathbf{v}_1$ ile $\mathbf{v}_2$'nin yerlerini değiştirirsek $c_1$ ile $c_2$ de yer değiştirir. $\mathbb{R}^n$'nin standart tabanında $\mathbf{x}$'in koordinatları onun elemanlarıdır: $[\mathbf{x}]_{\mathcal{E}} = \mathbf{x}$, burada $\mathcal{E} = (\mathbf{e}_1, \dots, \mathbf{e}_n)$. $\mathcal{P}_n$ uzayında $1, x, \dots, x^n$ tabanıyla bir polinomun koordinatları onun katsayılarıdır.

## Düzlemde koordinatlar

$\mathbb{R}^2$'nin $\mathbf{b}_1 = (2, 1)$, $\mathbf{b}_2 = (1, 2)$ tabanını ve $\mathbf{x} = (4, 5)$ vektörünü alın. O zaman $\mathbf{x} = \mathbf{b}_1 + 2\mathbf{b}_2$ olur, yani $[\mathbf{x}]_{\mathcal{B}} = (1, 2)$. @fig:basis-grid, $c_1$'in tam sayı olduğu doğruları ve $c_2$'nin tam sayı olduğu doğruları çiziyor. Bu doğrular paralelkenarlardan bir ızgara oluşturur ve $\mathbf{x}$'in koordinatları, $\mathbf{0}$'dan $\mathbf{x}$'e ızgara boyunca atılan adımları sayar.

::: figure fig:basis-grid {fig=a1-basis-grid width=0.9}
$\mathbf{b}_1 = (2, 1)$, $\mathbf{b}_2 = (1, 2)$ tabanının ızgarası, standart tabanın ızgarasının üzerinde. (a) $\mathbf{x} = (4, 5)$ vektörü $\mathbf{b}_1$ boyunca bir, $\mathbf{b}_2$ boyunca iki adımdır, yani $[\mathbf{x}]_{\mathcal{B}} = (1, 2)$. (b) Standart tabanda aynı vektörün koordinatları $(4, 5)$'tir.
:::

$\mathbb{R}^n$'deki bir vektörün koordinatlarını bulmak için bir doğrusal denklem sistemi çözeriz. $B$, sütunları $\mathbf{b}_1, \dots, \mathbf{b}_n$ olan $n \times n$ matris olsun. O zaman $c_1\mathbf{b}_1 + \dots + c_n\mathbf{b}_n = B\mathbf{c}$ olur, yani koordinatlar $B\mathbf{c} = \mathbf{x}$ sisteminin çözümüdür. $B$'nin sütunları bağımsızdır, bu yüzden @thm:invertible-elementary gereğince $B$ tersinirdir ve
$$ [\mathbf{x}]_{\mathcal{B}} = B^{-1}\mathbf{x} , \qquad \mathbf{x} = B\,[\mathbf{x}]_{\mathcal{B}} . $$ {#eq:coordinates-inverse}
Resimdeki taban için
$$ B^{-1}\mathbf{x} = \frac{1}{3}\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}\begin{bmatrix} 4 \\ 5 \end{bmatrix} = \frac{1}{3}\begin{bmatrix} 3 \\ 6 \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \end{bmatrix} . $$
Uygulamada $B\mathbf{c} = \mathbf{x}$ sistemini yok etme ile çözeriz ve $B^{-1}$'i hesaplamayız. $\mathbb{R}^n$'nin $B$ ve $C$ matrisleriyle verilen iki tabanı $\mathcal{B}$ ve $\mathcal{C}$ için, @eq:coordinates-inverse bağıntısı $C[\mathbf{x}]_{\mathcal{C}} = B[\mathbf{x}]_{\mathcal{B}}$ verir, yani $[\mathbf{x}]_{\mathcal{C}} = C^{-1}B\,[\mathbf{x}]_{\mathcal{B}}$. Bölüm 6 bu taban değiştirmeyi inceler.

## Koordinatlar doğrusaldır

Bir toplamın koordinatları, koordinatların toplamıdır. $V$ yerine $\mathbb{F}^n$ içinde hesap yapmamızı sağlayan olgu budur.

::: proposition prop:coordinates-linear (Koordinatlar işlemlere uyar)
$\mathcal{B}$, $V$'nin bir tabanı olsun. $V$'nin her $\mathbf{x}$, $\mathbf{y}$ vektörü ve her $c$ skaleri için
$$ [\mathbf{x} + \mathbf{y}]_{\mathcal{B}} = [\mathbf{x}]_{\mathcal{B}} + [\mathbf{y}]_{\mathcal{B}} , \qquad [c\mathbf{x}]_{\mathcal{B}} = c\,[\mathbf{x}]_{\mathcal{B}} . $$
$\mathbb{F}^n$ içindeki her $(c_1, \dots, c_n)$ listesi, $V$'nin tek bir vektörünün koordinat vektörüdür.
:::

::: proof
$\mathbf{x} = \sum a_i\mathbf{v}_i$ ve $\mathbf{y} = \sum b_i\mathbf{v}_i$ olsun. Vektör uzayının kurallarına göre $\mathbf{x} + \mathbf{y} = \sum (a_i + b_i)\mathbf{v}_i$ ve $c\mathbf{x} = \sum (ca_i)\mathbf{v}_i$ olur. @prop:unique-combination gereğince koordinatları veren bileşimler bunlardır, bu yüzden $\mathbf{x} + \mathbf{y}$'nin koordinatları $a_i + b_i$, $c\mathbf{x}$'in koordinatları $ca_i$'dir. $(c_1, \dots, c_n)$ listesi $\sum c_i\mathbf{v}_i$ vektörünün koordinat vektörüdür ve başka hiçbir vektörün değildir. Bu da yine @prop:unique-combination sonucudur.
:::

::: lean prop:coordinates-linear
:::

Demek ki $\mathbf{x} \mapsto [\mathbf{x}]_{\mathcal{B}}$, $V$ ile $\mathbb{F}^n$ arasında toplamlara ve katlara uyan birebir bir eşlemedir. $V$ içindeki bir doğrusal bileşim, koordinat vektörlerinin aynı doğrusal bileşimine gider ve $\mathbf{0}$, $\mathbf{0}$'a gider. Böylece $V$'nin vektörleri ancak ve ancak koordinat vektörleri bağımsız olduğunda bağımsızdır ve bir vektör ancak ve ancak koordinat vektörü diğerlerinin koordinat vektörlerinin germesinde olduğunda diğerlerinin germesindedir. Bu bölümün $n$ boyutlu bir uzay hakkındaki her sorusu $\mathbb{F}^n$ hakkında bir soruya dönüşür ve yok etme onu yanıtlar. Bölüm 6 böyle bir eşlemeye izomorfizma der.

::: example ex:polynomials-by-coordinates (Yok etme ile polinomlar)
$p_1 = 1 + 2x + x^2$, $p_2 = 2 + 5x + 3x^2$ ve $p_3 = x + x^2$, $\mathcal{P}_2$'nin bir tabanı mıdır? $1, x, x^2$ tabanında koordinat vektörleri $(1, 2, 1)$, $(2, 5, 3)$ ve $(0, 1, 1)$'dir. Bunları sütun olarak yazın ve indirgeyin:
$$ \begin{bmatrix} 1 & 2 & 0 \\ 2 & 5 & 1 \\ 1 & 3 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & -2 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{bmatrix} . $$
Rank 2'dir, bu yüzden üç polinom bağımlıdır ve bir taban değildir. İndirgenmiş biçimin üçüncü sütunu $p_3 = -2p_1 + p_2$ bağımlılığını verir ve gerçekten $-2 - 4x - 2x^2 + 2 + 5x + 3x^2 = x + x^2$ olur.
:::

## İkinci bir polinom tabanı

Tek terimliler $\mathcal{P}_2$ için her zaman en iyi taban değildir. $0$, $1$, $2$ noktalarını ve şu polinomları alın:
$$ L_0 = \tfrac{1}{2}(x - 1)(x - 2), \qquad L_1 = -x(x - 2), \qquad L_2 = \tfrac{1}{2}x(x - 1) . $$
@fig:polynomial-basis içindeki resmin gösterdiği gibi her $L_j$ polinomu $j$ noktasında 1, diğer iki noktada 0 değerini alır. Bunlar bağımsızdır: $a L_0 + b L_1 + c L_2 = 0$ ise $0$, $1$, $2$ noktalarındaki değerler $a = 0$, $b = 0$, $c = 0$ verir. Böylece @cor:n-vectors-basis gereğince bunlar $\mathcal{P}_2$'nin bir tabanıdır. Bu taban, bu noktalar için Lagrange tabanıdır.

::: figure fig:polynomial-basis {fig=a1-polynomial-basis width=0.95}
$\mathcal{P}_2$'nin iki tabanı. (a) Tek terimliler $1$, $x$, $x^2$. (b) $0$, $1$, $2$ noktaları için Lagrange tabanı $L_0$, $L_1$, $L_2$: her $L_j$, $j$ noktasında 1, diğer iki noktada 0'dır.
:::

Lagrange tabanındaki koordinatlar değerlerdir. $\mathcal{P}_2$ içindeki bir $p$ için $p(0)L_0 + p(1)L_1 + p(2)L_2$ polinomu, üç noktada $p$ ile aynı değerleri alır. İkisinin farkının derecesi en çok 2'dir ve üç kökü vardır, bu yüzden sıfır polinomudur. Böylece
$$ [p]_{\mathcal{L}} = \bigl( p(0), p(1), p(2) \bigr) . $$
$p = 1 + x + x^2$ için tek terimli koordinatlar $(1, 1, 1)$, Lagrange koordinatları $(1, 3, 7)$'dir. “Verilen üç noktadan geçen, derecesi en çok 2 olan polinomu bulun” gibi değerlerle ilgili bir sorunun yanıtı Lagrange tabanında hemen çıkar. Katsayılarla ilgili bir sorunun yanıtı tek terimliler tabanındadır. Bölüm 2'nin @exr:interpolation alıştırması böyle bir parabolü bir doğrusal denklem sistemiyle buldu. Lagrange tabanı yanıtı çözülecek bir sistem olmadan verir.

Bu kitabın Lean kütüphanesi, bir Mathlib tabanı `b` için $[\mathbf{x}]_{\mathcal{B}}$'yi, Mathlib'in her tabana bağladığı dönüşüm olan `b.repr` ile tanımlar. Koordinatların $\mathbf{x}$'i yeniden kurduğunu, bunu yapan tek ağırlıkların onlar olduğunu ve @prop:coordinates-linear önermesini ispatlar.

::: lean def:coordinates
:::

::: check chk:coordinates
1. $(3, 3)$ vektörünün $\mathbb{R}^2$'nin $(2, 1)$, $(1, 2)$ tabanındaki koordinatlarını bulun.
2. $x^2$ polinomunun $\mathcal{P}_2$'nin $1$, $1 + x$, $(1 + x)^2$ tabanındaki koordinatlarını bulun.
3. $L_1$'in tek terimliler tabanındaki koordinatları nedir?
:::
