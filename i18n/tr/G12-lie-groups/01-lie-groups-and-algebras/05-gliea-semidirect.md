---
title: "Yarı direkt çarpımlar"
source: content/G12-lie-groups/01-lie-groups-and-algebras/05-gliea-semidirect.md
source_hash: "1f712247"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A3, iki soyut grubun [[semidirect-product|yarı direkt çarpımını]] kurdu. Burada yeni olanlar, bunun pürüzsüz sürümü, onun Lie cebiri ve kitabın tümünde geri gelen dört gruptur.

Düzlemin bir hareketi, $R \in O(2)$ ve $b \in \mathbb{R}^2$ olmak üzere $x \mapsto Rx + b$'dir. Önce $x \mapsto R'x + b'$, sonra $x \mapsto Rx + b$ yapmak $x \mapsto RR'x + (b + Rb')$ verir. Dönmeler ötelemeler üzerinde etki eder (@fig:gliea-semidirect).

::: definition def:gliea-semidirect (Lie gruplarının yarı direkt çarpımı) {lean="none: Mathlib has the semidirect product of groups, but not of Lie groups"}
$N$ ve $H$ Lie grupları olsun. Her $h \in H$ için $\alpha_h$, $N$'nin bir otomorfizması olsun; $\alpha_{hh'} = \alpha_h \circ \alpha_{h'}$ olsun ve $(h, n) \mapsto \alpha_h(n)$ pürüzsüz olsun. $N \times H$ manifoldunun aşağıdaki çarpımla birlikte oluşturduğu $N \rtimes H$ grubuna **Lie gruplarının yarı direkt çarpımı** (semidirect product of Lie groups) denir:
$$ (n, h)(n', h') = \big( n \, \alpha_h(n'), \, hh' \big) . $$ {#eq:gliea-semidirect}
:::

A3 grup yasalarını kontrol etti (@thm:sdp-semidirect-group). Çarpım pürüzsüzdür, $(n, h)^{-1} = (\alpha_{h^{-1}}(n^{-1}), h^{-1})$ de öyledir. $(n, e)$ elemanları kapalı normal bir alt grup, $(e, h)$ elemanları kapalı bir alt grup oluşturur ve
$$ (e, h)(n, e)(e, h)^{-1} = (\alpha_h(n), e) . $$ {#eq:gliea-conjugation}

::: figure fig:gliea-semidirect {fig=g12-gliea-semidirect width=0.95}
$(b, R)$ ikilileri olarak düzlemin iki hareketi ve bunların çarpımı. Orijindeki bir bayrak birim elemanı işaretler. $(b, R)$ hareketi bayrağı $R$ ile döndürür, sonra dibini $b$'ye taşır. $(b, R)(b', R')$ çarpımı dibi $b + Rb'$'ye taşır: ikinci öteleme $R$ ile döndürülür.
:::

$a_h = d(\alpha_h)_e$ diferansiyelleri $N$'nin $\mathfrak{n}$ Lie cebirinin otomorfizmalarıdır ve $a_{hh'} = a_h a_{h'}$'dür. $h \mapsto a_hY$ dönüşümü pürüzsüzdür: $a_hY$, $(h, n) \mapsto \alpha_h(n)$'nin diferansiyelinin, $(h, e)$ üzerindeki $(0, Y)$ vektöründe aldığı değerdir (@prop:tgt-global-differential). Demek ki $a \colon H \to GL(\mathfrak{n})$, Lie gruplarının bir homomorfizmasıdır. $\delta = da_e \colon \mathfrak{h} \to \mathfrak{gl}(\mathfrak{n})$ olsun.

::: proposition prop:gliea-semidirect-algebra (Bir yarı direkt çarpımın Lie cebiri) {lean="none: Mathlib has no semidirect product of Lie algebras"}
Her $\delta(A)$, $\mathfrak{n}$'nin bir [[lie-derivation|türetmesidir]]. $N \rtimes H$'nin Lie cebiri, aşağıdaki parantezle birlikte $\mathfrak{n} \oplus \mathfrak{h}$'dir:
$$ [(X, A), (Y, B)] = \big( [X, Y] + \delta(A)Y - \delta(B)X, \; [A, B] \big) . $$ {#eq:gliea-semidirect-bracket}
:::

::: proof
$a_h[X, Y] = [a_hX, a_hY]$ eşitliğinde $h = \exp(tA)$ koyun. $t = 0$'daki türev $\delta(A)[X, Y] = [\delta(A)X, Y] + [X, \delta(A)Y]$'dir. Demek ki $\delta(A)$ bir türetmedir.

$n \mapsto (n, e)$ ve $h \mapsto (e, h)$ içerme dönüşümleri homomorfizmadır. Demek ki $A = B = 0$ ya da $X = Y = 0$ ise formül geçerlidir. Geriye $[(0, A), (Y, 0)] = (\delta(A)Y, 0)$ olduğunu göstermek kalır.

Sol değişmez alanları $(n, h)$'de hesaplarız. $(n, h)(e, \exp tA) = (n, h\exp tA)$ olduğundan $(0, A)$'nın alanı $(0, A^L)$'dir. $(n, h)(\exp tY, e) = (n\alpha_h(\exp tY), h)$ olduğundan $(Y, 0)$'ın alanı $\big( (a_hY)^L(n), 0 \big)$'dır. $\mathfrak{n}$'nin bir $Y_i$ tabanını seçin ve $a_hY = \sum_i c_i(h) Y_i$ yazın. O zaman, $W_i$, $(Y_i^L(n), 0)$ alanı olmak üzere, ikinci alan $\sum_i c_i(h) W_i$'dir. $(0, A^L)$ alanı ile $W_i$ farklı çarpanlar üzerinde etki eder, dolayısıyla @eq:vff-bracket-coordinates gereğince parantezleri $0$'dır. @thm:vff-bracket-jacobi teoreminin 3. maddesi gereğince $(0, A^L)$ ile $\sum_i c_iW_i$'nin parantezi $\sum_i (A^Lc_i) W_i$'dir. $(e, e)$'de bu şudur:
$$ \sum_i \frac{d}{dt}\Big|_{t=0} c_i(\exp tA) \, Y_i = \frac{d}{dt}\Big|_{t=0} a_{\exp tA}Y = \delta(A)Y . $$
:::

$N$ bir $V$ vektör uzayı ise ve $H$ bir $H \to GL(V)$ homomorfizmasıyla etki ediyorsa $\alpha_h$ doğrusaldır, $\mathfrak{n} = V$'nin parantezi $0$'dır ve $\delta(A)$, $A$'nın $V$ üzerindeki etkisidir.

## Dört grup

**$\mathbb{R}^n$'nin hareketleri.** $E(n) = \mathbb{R}^n \rtimes O(n)$'nin boyutu $n + n(n-1)/2$'dir. Bu, $\mathbb{R}^n$'nin uzaklıkları koruyan bütün dönüşümlerinin grubudur: $f(0) = 0$ olan böyle bir dönüşüm standart iç çarpımları korur, dolayısıyla $\sum x_ie_i$'yi $\sum x_if(e_i)$'ye götürür ve ortogonaldir. $n = 2$ için $P_1, P_2$ ötelemeler, $\Theta$ dönmelerin üreteci olsun. O zaman $[\Theta, P_1] = P_2$, $[\Theta, P_2] = -P_1$ ve $[P_1, P_2] = 0$'dır.

**$a > 0$ olan $x \mapsto ax + b$ dönüşümleri.** Bu, $a$'nın $\mathbb{R}$ üzerinde $a$ ile çarpma olarak etki ettiği $\mathbb{R} \rtimes \mathbb{R}_{>0}$'dır. $(a, b)$'nin $\begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix}$ matrisi olduğu G4'teki gibi, ölçeği başa koyarak $(a, b)$ yazarız. Lie cebirinin $v_1$ (ölçek) ve $v_2$ (kaydırma) tabanı vardır ve $[v_1, v_2] = v_2$'dir. @fig:gliea-axb içindeki resim onun alanlarını gösterir.

::: figure fig:gliea-axb {fig=g12-gliea-axb width=1.0}
$ax + b$ dönüşümlerinin grubu, $b$ sağa ve $a$ yukarı olmak üzere, $a > 0$ yarı düzlemi olarak. (a) $v_1^L = a \, \partial_a$ ve $v_2^L = a \, \partial_b$ sol değişmez alanlarının uzunlukları $a$ ile birlikte büyür. (b) Sağ değişmez alanlar $v_1^R = a \, \partial_a + b \, \partial_b$ ve $v_2^R = \partial_b$'dir. İşaretli nokta olan $e = (1, 0)$'da iki çift uyuşur.
:::

**Poincaré grubu.** $\mathbb{R}^{1,3}$, $I_{1,3}$ formuyla ve $x_0$ (zaman), $x_1, x_2, x_3$ koordinatlarıyla $\mathbb{R}^4$ olsun. Boyutu $4 + 6 = 10$ olan $\mathbb{R}^{1,3} \rtimes O(1, 3)$ grubuna **Poincaré grubu** (Poincaré group) denir. Bazı kitaplar bu adı onun birim bileşeni için kullanır.

**Heisenberg grubu.** Aşağıdaki çarpımla birlikte $\mathbb{R}^3$'e **Heisenberg grubu** (Heisenberg group) denir ve bu grup $\mathrm{Heis}$ ile gösterilir:
$$ (x, y, z)(x', y', z') = (x + x', \, y + y', \, z + z' + xy') , $$ {#eq:gliea-heisenberg}
bu, $\begin{pmatrix} 1 & x & z \\ 0 & 1 & y \\ 0 & 0 & 1 \end{pmatrix}$ matrislerinin çarpımıdır. Grup, $x$'in $\alpha_x(y, z) = (y, z + xy)$ ile etki ettiği $\mathbb{R}^2 \rtimes \mathbb{R}$'dir. Lie cebiri, üç taban vektörü için $[x, y] = z$ olan, A9'daki $\mathfrak{n}_3$'tür (@def:lalg-heisenberg).

::: example ex:gliea-poincare (Bir boost dönüşümü ve bir öteleme)
$P_0, \dots, P_3$, $\mathbb{R}^{1,3}$'ün eksenleri boyunca ötelemeler olsun. $B_s$ boost dönüşümünün, $x_0, x_1$ koordinatlarında, köşegendeki elemanları $\cosh s$, köşegenin dışındaki elemanları $\sinh s$'dir. Üreteci $K_1$, $e_0$'ı $e_1$'e ve $e_1$'i $e_0$'a götürür. Demek ki @eq:gliea-semidirect-bracket şunu verir:
$$ [K_1, P_1] = P_0 , \qquad [K_1, P_0] = P_1 . $$
$T_c$, $c$ kadar öteleme olsun. Grupta @eq:gliea-conjugation, $c = (\sinh s, \cosh s, 0, 0)$ ile $B_sT_{e_1}B_s^{-1} = T_c$ verir. Boost dönüşümü, uzaydaki bir kaydırmayı zamanda da bir parçası olan bir kaydırmaya çevirir. Fizikte $P_1$, $x_1$ boyunca momentumu, $P_0$ ise enerjiyi temsil eder. Demek ki bir boost dönüşümünün momentumla parantezi enerjiyi verir.
:::

::: check chk:gliea-semidirect
1. $E(n)$'de $(b, R)^{-1}$'i bulun.
2. Hangi $\alpha$ etkileri için $N \rtimes H$, izomorfizma olarak birim dönüşümle, grupların $N \times H$ çarpımıdır?
3. $E(n)$'nin Lie cebirinde $[(b, A), (b', A')]$'yü @eq:gliea-semidirect-bracket ile hesaplayın.
:::
