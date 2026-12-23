---
title: Yeniden determinant
source: content/A2-advanced-linear-algebra/12-exterior-algebra/03-wedge-determinant.md
source_hash: "d5e6edca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğrusal dönüşüm vektörleri taşır, dolayısıyla vektörlerin kama çarpımlarını da taşır. Bu, her dış kuvvet üzerinde bir doğrusal dönüşüm verir; en üst kuvvet olan $\Lambda^n V$ üzerinde bu dönüşüm determinanttır.

::: proposition prop:wedge-induced (Bir doğrusal dönüşümün dış kuvvetleri)
$T : V \to W$ doğrusal ve $k \ge 1$ olsun. Şu koşulu sağlayan tek bir $\Lambda^k T : \Lambda^k V \to \Lambda^k W$ doğrusal dönüşümü vardır:
$$ \Lambda^k T \, (v_1 \wedge \dots \wedge v_k) = T v_1 \wedge \dots \wedge T v_k \quad \text{şu vektörlerin her biri için: } v_1, \dots, v_k \in V . $$
$S : U \to V$ ve $T : V \to W$ doğrusal dönüşümleri için $\Lambda^k (T S) = \Lambda^k T \circ \Lambda^k S$ olur; ayrıca $\Lambda^k \mathrm{id}_V = \mathrm{id}$ olur.
:::

::: proof
$(v_1, \dots, v_k) \mapsto T v_1 \wedge \dots \wedge T v_k$ dönüşümü $k$-doğrusaldır, çünkü $T$ doğrusaldır ve kama çarpımı $k$-doğrusaldır; alternedir de, çünkü iki $v_i$ eşitse iki $T v_i$ de eşittir. @def:wedge-exterior-power içindeki evrensel özellik $\Lambda^k T$'yi verir. $\Lambda^k(TS) = \Lambda^k T \circ \Lambda^k S$ eşitliğinin iki tarafı da $u_1 \wedge \dots \wedge u_k$'yı $TSu_1 \wedge \dots \wedge TSu_k$'ya gönderir ve kama çarpımları $\Lambda^k U$'yu gerer, bu yüzden iki doğrusal dönüşüm eşittir. Aynı akıl yürütme $\Lambda^k \mathrm{id} = \mathrm{id}$ eşitliğini verir.
:::

::: lean prop:wedge-induced
:::

## En üst kuvvet

$\dim V = n$ olsun. @thm:wedge-basis gereğince $\Lambda^n V$ uzayının boyutu $\binom{n}{n} = 1$'dir. Bir doğrudan kendisine giden bir doğrusal dönüşüm, bir sayıyla çarpmadır. Bu yüzden $V$ üzerindeki bir $T$ operatörü için, $\Lambda^n T(\omega) = d\, \omega$ eşitliğini her $\omega \in \Lambda^n V$ için sağlayan tek bir $d$ sayısı vardır ve bu sayının tanımında hiçbir taban kullanılmaz.

::: theorem thm:wedge-det-top (Determinant, en üst kuvvet üzerindeki etkidir)
$T$, boyutu $n \ge 1$ olan bir $V$ uzayı üzerinde bir operatör, $A$ da $T$'nin bir $e_1, \dots, e_n$ tabanındaki matrisi olsun. Bu durumda şu geçerlidir:
$$ T v_1 \wedge \dots \wedge T v_n = \det A \; v_1 \wedge \dots \wedge v_n \quad \text{şu vektörlerin her biri için: } v_1, \dots, v_n \in V . $$ {#eq:wedge-det-top}
Dolayısıyla yukarıdaki $d$ sayısı $\det A$'dır ve $\det A$, $T$'nin bütün tabanlardaki matrisleri için aynıdır.
:::

::: proof
$A$'nın $j$. sütunu $T e_j$'nin koordinatlarını tutar. $k = n$ için @eq:wedge-coords eşitliğinde tek bir $S = \{1, \dots, n\}$ kümesi vardır ve $A_S = A$'dır, dolayısıyla $T e_1 \wedge \dots \wedge T e_n = \det A \; e_1 \wedge \dots \wedge e_n$ olur. $e_1 \wedge \dots \wedge e_n$ elemanı $\Lambda^n V$'yi gerdiği için $\Lambda^n T$ dönüşümü $\det A$ ile çarpmadır; bu da @eq:wedge-det-top eşitliğidir. $d$ sayısı bir taban kullanılmadan tanımlandı, bu yüzden her taban aynı $\det A$ değerini verir.
:::

::: lean thm:wedge-det-top
:::

Bir $T$ operatörünün $\det T$ determinantını bu sayı olarak tanımlarız. Böylece benzer matrislerin determinantları eşittir, çünkü determinant operatöre aittir. @fig:wedge-det-volume içindeki resim teoremi düzlemde gösteriyor: birim kare, işaretli alanı $\det T$ olan bir paralelkenara gider.

::: figure fig:wedge-det-volume {fig=a2-wedge-det-volume width=0.95}
(a) $T = \begin{bmatrix} 1.5 & 0.5 \\ 0.25 & 1.75 \end{bmatrix}$, gri renkteki birim kareyi $T e_1$ ve $T e_2$ üzerine kurulan paralelkenara götürür, bu yüzden $T e_1 \wedge T e_2 = 2.5\, e_1 \wedge e_2$ olur. (b) $S = \begin{bmatrix} 0.5 & 1.5 \\ 1.25 & 0.75 \end{bmatrix}$ için $S e_1 \wedge S e_2 = -1.5\, e_1 \wedge e_2$ olur: alan $1.5$'tir ve $S e_1$'den $S e_2$'ye dönüş saat yönündedir.
:::

::: corollary cor:wedge-det-rules (Determinantın kuralları)
$S$ ve $T$, $\dim V = n$ olan bir $V$ üzerinde operatörler olsun.

1. $\det(ST) = \det S \det T$ ve $\det \mathrm{id} = 1$ olur.
2. $T$ ancak ve ancak $\det T \ne 0$ ise tersinirdir.
:::

::: proof
@prop:wedge-induced gereğince $\Lambda^n(ST) = \Lambda^n S \circ \Lambda^n T$ olur. Sağ taraf önce $\det T$ ile, sonra $\det S$ ile çarpar, bu yüzden $\det(ST) = \det S \det T$ olur; $\Lambda^n \mathrm{id} = \mathrm{id}$ eşitliği de $\det \mathrm{id} = 1$ verir. $T$ tersinir ise $\det T \det T^{-1} = \det \mathrm{id} = 1$ olur, dolayısıyla $\det T \ne 0$'dır. $T$ tersinir değilse, bir $e_i$ tabanı için $T e_1, \dots, T e_n$ bağımlıdır, bu yüzden bunların kama çarpımı olan $\det T \; e_1 \wedge \dots \wedge e_n$, @prop:wedge-alternating-rules önermesinin 4. maddesi gereğince 0'dır.
:::

::: lean cor:wedge-det-rules
:::

A1'de @thm:det-product çarpım kuralı elemanter matrislere ve tekil matrisler için ayrı bir akıl yürütmeye ihtiyaç duyuyordu. Burada ise kural, $\Lambda^k(ST) = \Lambda^k S \circ \Lambda^k T$ eşitliğinin bir özel durumudur.

## Bileşik matrisler

$k < n$ için $\Lambda^k T$'nin de $e_S$ tabanlarında bir matrisi vardır. Bu matrisin elemanları, $T$'nin matrisinin minörleridir. $A$'nın $S$'deki satırları ile $T$'deki sütunları üzerindeki $k \times k$ alt matrisini $A[S, T]$ ile gösteririz.

::: proposition prop:wedge-compound ($\Lambda^k A$'nın matrisi) {lean="none: Mathlib has the basis of an exterior power, but not the compound matrix of a matrix"}
$A$, bir $F^n \to F^m$ dönüşümü olarak görülen $m \times n$ bir matris ve $1 \le k \le \min(m, n)$ olsun. $\Lambda^k F^n$'nin $e_T$ ve $\Lambda^k F^m$'nin $e_S$ tabanlarında, $\Lambda^k A$'nın matrisinin $S$ satırı ile $T$ sütunundaki elemanı $\det A[S, T]$'dir. Bu $\binom{m}{k} \times \binom{n}{k}$ matrise $k$. bileşik matris denir ve $C_k(A)$ ile gösterilir; ayrıca $C_k(AB) = C_k(A)\, C_k(B)$ olur.
:::

::: proof
$T = \{t_1 < \dots < t_k\}$ için $\Lambda^k A (e_T) = A e_{t_1} \wedge \dots \wedge A e_{t_k}$ olur; bu, $A$'nın $t_1, \dots, t_k$ sütunlarının kama çarpımıdır. @eq:wedge-coords gereğince bunun $e_S$ üzerindeki katsayısı, bu sütunların $S$ satırları üzerindeki minörü, yani $\det A[S, T]$'dir. Çarpım kuralı, $\Lambda^k(AB) = \Lambda^k A \circ \Lambda^k B$ eşitliğinin matrislerle yazılışıdır.
:::

@fig:wedge-compound içindeki resim, $3 \times 3$ bir matris için bir bileşik matrisin bir elemanını gösteriyor.

::: figure fig:wedge-compound {fig=a2-wedge-compound width=0.95}
(a) $\{1, 2\}$ satırları ve $\{1, 3\}$ sütunları gölgeli olan $A = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 1 & 2 \\ 0 & 1 & 1 \end{bmatrix}$. (b) $C_2(A)$ bileşik matrisi, yani $\Lambda^2 A$'nın $e_{12}, e_{13}, e_{23}$ tabanındaki matrisi. $12$ satırı ile $13$ sütunundaki gölgeli eleman, $\det \begin{bmatrix} 1 & 0 \\ 3 & 2 \end{bmatrix} = 2$ minörüdür. Burada $\det A = -7$ ve $\det C_2(A) = 49$'dur.
:::

Bileşik matrislerin çarpım kuralı klasik bir formülü içerir. $k$'yı çarpımın küçük olan boyutuna eşit alın.

::: corollary cor:wedge-cauchy-binet (Cauchy-Binet formülü) {lean="none: Mathlib has no Cauchy-Binet formula for the determinant of a product of rectangular matrices"}
$A$, $k \times n$ bir matris ve $B$, $n \times k$ bir matris olsun. Bu durumda şu geçerlidir:
$$ \det(AB) = \sum_{S} \det A[\{1, \dots, k\}, S] \; \det B[S, \{1, \dots, k\}] , $$ {#eq:wedge-cauchy-binet}
burada $S$, $\{1, \dots, n\}$ kümesinin $k$ elemanlı alt kümeleri üzerinde değişir. $k > n$ ise toplam boştur ve $\det(AB) = 0$ olur.
:::

::: proof
$\Lambda^k F^k$ uzayının tek taban elemanı $e_{\{1, \dots, k\}}$'dir, bu yüzden @thm:wedge-det-top gereğince $C_k(AB)$, $1 \times 1$ türündeki $\det(AB)$ matrisidir. $C_k(A)$ matrisi, elemanları $\det A[\{1, \dots, k\}, S]$ olan tek bir satırdır; $C_k(B)$ de elemanları $\det B[S, \{1, \dots, k\}]$ olan tek bir sütundur. Dolayısıyla @eq:wedge-cauchy-binet eşitliği $C_k(AB) = C_k(A) C_k(B)$ eşitliğidir. $k > n$ için $\Lambda^k F^n = 0$ olur ve $\Lambda^k(AB)$, $\{\mathbf{0}\}$ uzayı üzerinden çarpanlara ayrılır.
:::

::: check chk:wedge-determinant
1. $F^2$ üzerindeki $T(x, y) = (x + y, 2y)$ operatörü için $T e_1 \wedge T e_2$'yi hesaplayın ve $\det T$'yi okuyun.
2. $A$, $3 \times 3$ olsun. $C_2(A)$'nın boyutları nedir ve $C_3(A)$ nedir?
3. $A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \end{bmatrix}$ ve $B = A^{\mathsf T}$ için $\det(AB)$'yi @eq:wedge-cauchy-binet eşitliğiyle bulun.
:::
