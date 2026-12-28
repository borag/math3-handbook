---
title: T = x φ(T) biçimindeki denklemler
source: content/D2-combinatorics/12-lagrange-inversion/01-lgi-equations.md
source_hash: "b8162307"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7 ve 8, her ağaç sınıfı için bir denklem buldu. Bir düzlem ağacı, bir kök ile düzlem ağaçlarından oluşan bir diziden oluşur, bu yüzden serisi @eq:smb-plane-trees gereğince $P = x/(1 - P)$ denklemini sağlar. Bir köklü etiketli ağaç, bir kök ile köklü etiketli ağaçlardan oluşan bir kümeden oluşur, bu yüzden üstel serisi @thm:lbl-tree-equation gereğince $T = x \, e^{T}$ denklemini sağlar. Bir üçlü ağaç, alt ağaçlar için üç yeri olan bir köktür ve her yer boş ya da doludur. Düğüm sayısına göre sayıldığında serisi $T = x \, (1 + T)^3$ denklemini sağlar. Üç denklemin de biçimi şudur:
$$ T = x \, \phi(T) , $$ {#eq:lgi-equation}
burada $\phi(w) = \sum_{k \ge 0} \phi_k w^k$ bir formal kuvvet serisidir. $\phi_k$ katsayısı, $k$ çocuğu olan bir düğümün ağırlığıdır: düzlem ağaçları için 1, etiketli ağaçlar için $1/k!$, üçlü ağaçlar için $\binom{3}{k}$.

## Tek çözüm

D1'in gösterdiği gibi, $T$'nin sabit terimi 0 ise $\phi(T)$ bileşkesi anlamlıdır: o zaman $T^k$ içinde $x^k$'den küçük dereceli terim yoktur ve $\sum_k \phi_k T^k$ toplamının her katsayısı sonlu bir toplamdır.

::: theorem thm:lgi-unique-solution (Denklemin tek bir çözümü vardır) {lean="none: this library has only the compositional inverse, not the solution of the equation"}
$\phi$ bir formal kuvvet serisi olsun.

1. @eq:lgi-equation denkleminin $T(0) = 0$ koşulunu sağlayan tek bir $T$ çözümü vardır. Bu çözümün $t_n$ katsayısı, $\phi_0, \dots, \phi_{n-1}$ cinsinden tam sayı katsayılı bir polinomdur.
2. $F$, $F(0) = 0$ ve $f_1 \ne 0$ koşullarını sağlayan bir formal kuvvet serisi olsun. O zaman $G(0) = 0$ olan ve $F(G(x)) = x$ eşitliğini sağlayan tek bir $G$ serisi vardır. Bu seri ayrıca $G(F(x)) = x$ eşitliğini de sağlar.
:::

::: proof
1. $T = \sum_{n \ge 1} t_n x^n$ yazalım. $x \, \phi(T)$ içindeki $x^n$ katsayısı, $\sum_k \phi_k T^k$ içindeki $x^{n-1}$ katsayısıdır. $T^k$ kuvvetinde $x^k$'den küçük dereceli terim yoktur ve onun $x^{n-1}$ katsayısı, $j_1 + \dots + j_k = n - 1$ olan $t_{j_1} \cdots t_{j_k}$ çarpımlarının toplamıdır, dolayısıyla her $j_i \le n - 1$ olur. Böylece denklem şöyle yazılır:
$$ t_n = \sum_{k = 0}^{n-1} \phi_k \sum_{j_1 + \dots + j_k = n - 1} t_{j_1} \cdots t_{j_k} , $$
burada bütün $j_i \ge 1$ olur ve sağ taraf yalnızca $t_1, \dots, t_{n-1}$ değerlerini içerir. Demek ki denklem $t_1, t_2, \dots$ değerlerini birbiri ardına belirler ve $n$ üzerinden tümevarımla her $t_n$, $\phi_0, \dots, \phi_{n-1}$ cinsinden tam sayı katsayılı bir polinomdur.

2. $\phi(w) = w/F(w) = 1/(f_1 + f_2 w + f_3 w^2 + \dots)$ alalım. $f_1 \ne 0$ olduğu için bu bir formal kuvvet serisidir ve $F(w) = w/\phi(w)$ olur. $G(0) = 0$ olan bir $G$ serisi için $F(G) = x$ denklemi $G/\phi(G) = x$ olarak, yani $G = x \, \phi(G)$ olarak yazılır. 1. madde gereğince bunun tek bir çözümü vardır. Bu çözümün $g_1 = \phi_0 = 1/f_1$ katsayısı 0 değildir, bu yüzden aynı yolla $G$ için $G(H(x)) = x$ eşitliğini sağlayan bir $H$ serisi vardır. Bileşke, polinomlarda olduğu gibi birleşmelidir. Böylece $F = F(G(H)) = (F \circ G)(H) = H$ olur ve $G(F(x)) = G(H(x)) = x$ bulunur.
:::

İlk terimler $t_1 = \phi_0$, $t_2 = \phi_0 \phi_1$ ve $t_3 = \phi_0 \phi_1^2 + \phi_0^2 \phi_2$ olur. Katsayıların her çarpımı bir ağaçtır: $\phi_0 \phi_1^2$ üç düğümlü yoldur ve düğümlerinin çocuk sayıları 1, 1 ve 0'dır, $\phi_0^2 \phi_2$ ise iki yaprağı olan köktür. @sec:lgi-plane-trees kısmında bu okuma, Lagrange formülünün ikinci ispatı olur. $\phi_0 = 0$ ise tek çözüm $T = 0$'dır, çünkü bir ağacın bir yaprağa ihtiyacı vardır.

::: definition def:lgi-compositional-inverse (Bileşke tersi)
$F$, $F(0) = 0$ olan bir formal kuvvet serisi olsun. $G(0) = 0$ olan ve $F(G(x)) = x$ eşitliğini sağlayan bir $G$ formal kuvvet serisine $F$'nin **bileşke tersi** (compositional inverse) denir.
:::

::: lean def:lgi-compositional-inverse
:::

@thm:lgi-unique-solution gereğince, $F(0) = 0$ olan bir $F$ serisinin ancak ve ancak $f_1 \ne 0$ ise bileşke tersi vardır ve bu ters tektir. $f_1 = 0$ ise $F(G)$ serisinde $x$ terimi yoktur, bu yüzden hiçbir $G$ işe yaramaz. 2. maddenin ispatı, $F(w) = w/\phi(w)$ serisinin tersini bulmanın ve $T = x \, \phi(T)$ denklemini çözmenin aynı iş olduğunu gösterir. Bundan sonra $\psi(w) = w/\phi(w)$ yazarız, böylece $T$, $\psi$'nin bileşke tersi olur.

::: example ex:lgi-inverse-plane-trees (İki ters)
Düzlem ağaçları $P = x/(1 - P)$ denklemini, yani $P - P^2 = x$ denklemini sağlar. Demek ki $P$, $\psi(w) = w - w^2$ serisinin bileşke tersidir ve $\phi(w) = 1/(1 - w)$ olur. İkinci dereceden denklemin kök formülünü $P(0) = 0$ veren işaretle uygularsak $P = \bigl(1 - \sqrt{1 - 4x}\bigr)/2$ bulunur. Bu, D1'de Catalan sayıları için bulunan seridir: $P = x + x^2 + 2x^3 + 5x^4 + \dots$.

Köklü etiketli ağaçlar $T e^{-T} = x$ denklemini sağlar. Demek ki $T$, $\psi(w) = w \, e^{-w}$ serisinin bileşke tersidir. Kök ya da logaritma içeren hiçbir formül $T$'yi vermez. Katsayıları @sec:lgi-cayley kısmındaki Lagrange formülünden gelir.
:::

## Yineleme

@thm:lgi-unique-solution ispatı $t_n$ değerini önceki katsayılardan hesaplar ama her adımda $\phi(T)$ yeniden açılır. Daha basit bir yöntem denklemin kendisini yineler. $T_0 = 0$ olsun ve şunu alalım:
$$ T_{j+1} = x \, \phi(T_j) \qquad (j \ge 0) . $$ {#eq:lgi-iteration}

::: proposition prop:lgi-iteration (Yineleme) {lean="none: needs the solution `T` of `T = x φ(T)`, which is not stated yet (part 1 of thm:lgi-unique-solution)"}
Her $j \ge 0$ için $T_j$ ve $T$ serilerinin $x^0, x^1, \dots, x^j$ katsayıları aynıdır.
:::

::: proof
$j = 0$ için ikisinin de sabit terimi 0'dır. $T_j - T$ içinde $x^{j+1}$'den küçük dereceli terim olmadığını varsayalım. O zaman $T_j^k - T^k = (T_j - T)(T_j^{k-1} + \dots + T^{k-1})$ içinde de bu dereceden küçük terim yoktur ve $\phi(T_j) - \phi(T)$ içinde de yoktur. $x$ ile çarpmak her dereceyi bir artırır, bu yüzden $T_{j+1} - T = x \bigl(\phi(T_j) - \phi(T)\bigr)$ içinde $x^{j+2}$'den küçük dereceli terim yoktur.
:::

Her adım en az bir katsayıyı daha sabitler. @fig:lgi-iteration içindeki resim, düzlem ağaçları için yinelemeyi gösterir. Orada $T_1 = x$, $T_2 = x/(1 - x)$ ve $T_3 = x(1 - x)/(1 - 2x)$ olur. Bu örnekte her adım tek bir katsayıyı daha sabitler.

::: figure fig:lgi-iteration {fig=d2-lgi-iteration width=0.9}
$\phi(w) = 1/(1 - w)$ için $T_1, \dots, T_7$ yinelemelerindeki $x^1, \dots, x^8$ katsayıları; her $T_j$ için bir satır. Renkli elemanlar, son satır olan çözümün $C_{n-1}$ Catalan sayısına eşittir. $T_j$ satırı, çözümle $x^j$ terimine kadar aynıdır.
:::

Yineleme $n$ katsayı için $n$ adım sürer ve her adım iki serinin bileşkesini alır. `examples/D2/lagrange` içindeki Go fonksiyonu `Iterate` bunu `examples/D2/series` içindeki tam serilerle yapar. Sonraki kısımdaki Lagrange formülü her katsayıyı tek başına verir.

::: check chk:lgi-equations
1. $T = x \, (1 + T)^2$ için $t_1, t_2, t_3, t_4$ değerlerini yineleme ile bulun.
2. $F(w) = w/(1 + w)$ serisinin bileşke tersini bulun ve $G(F(x)) = x$ eşitliğini kontrol edin.
3. $w + w^2$, $w^2 + w^3$ ve $e^w - 1$ serilerinden hangilerinin bileşke tersi vardır?
:::
