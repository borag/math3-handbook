---
title: Dış kuvvetler
source: content/A2-advanced-linear-algebra/12-exterior-algebra/02-wedge-powers.md
source_hash: "3d8369b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:wedge-top-forms önermesinin ispatı, alterne bir formu taban vektörlerinden oluşan diziler üzerinde açar. Aynısını $k < n$ olmak üzere $F^n$'nin $k$ vektörü için yapın. $f$ alterne ve $k$-doğrusal ise ve $j = 1, \dots, k$ için $v_j = \sum_i a_{ij} e_i$ ise şu olur:
$$ f(v_1, \dots, v_k) = \sum_{i_1, \dots, i_k} a_{i_1 1} \cdots a_{i_k k} \, f(e_{i_1}, \dots, e_{i_k}) . $$
Tekrarlanan indisi olan terimler 0'dır. Diğer her terimde indisler, bir sırayla, bir $S = \{s_1 < \dots < s_k\}$ kümesini oluşturur ve @prop:wedge-alternating-rules önermesinin 2. maddesi onları bir işaret karşılığında artan sıraya koyar. Aynı $S$ kümesine ait terimleri bir araya toplayın. Katsayılarının toplamı, $S$'nin permütasyonları üzerinden alınan işaretli toplamdır; bu da $A = [v_1 \; \cdots \; v_k]$ matrisinin $s_1, \dots, s_k$ satırlarından oluşan $k \times k$ matrisin determinantıdır. Bu matrisi $A_S$ ile gösteririz. Böylece şu elde edilir:
$$ f(v_1, \dots, v_k) = \sum_{S} \det(A_S) \, f(e_{s_1}, \dots, e_{s_k}) , $$ {#eq:wedge-expand}
burada $S$, $\{1, \dots, n\}$ kümesinin $k$ elemanlı alt kümeleri üzerinde değişir. Alterne bir dönüşüm, taban vektörlerinin artan dizileri üzerindeki $\binom{n}{k}$ değeriyle belirlenir. Şimdi bu değerlerin bulunduğu uzayı kuruyoruz.

::: definition def:wedge-exterior-power (Dış kuvvet)
$V$, $F$ üzerinde bir vektör uzayı ve $k \ge 1$ olsun. $(v_1, \dots, v_k) \mapsto v_1 \wedge \dots \wedge v_k$ biçiminde yazılan alterne $k$-doğrusal bir $V^k \to \Lambda^k V$ dönüşümüyle birlikte verilen ve şu evrensel özelliği taşıyan bir $\Lambda^k V$ vektör uzayına **dış kuvvet** (exterior power) denir: her $W$ vektör uzayı ve her alterne $k$-doğrusal $f : V^k \to W$ dönüşümü için, şu koşulu sağlayan tek bir $L : \Lambda^k V \to W$ doğrusal dönüşümü vardır:
$$ L(v_1 \wedge \dots \wedge v_k) = f(v_1, \dots, v_k) \quad \text{şu vektörlerin her biri için: } v_1, \dots, v_k \in V . $$
$\Lambda^0 V = F$ ve $\Lambda^1 V = V$ olarak tanımlarız. $\Lambda^k V$'nin elemanlarına $k$-vektör denir; $v_1 \wedge \dots \wedge v_k$ elemanları da $k$ vektörün kama çarpımlarıdır.
:::

::: lean def:wedge-exterior-power
:::

@thm:tp-universal teoreminde olduğu gibi, iki dış kuvvet arasında kama çarpımlarını kama çarpımlarına götüren tek bir izomorfizma vardır; bu yüzden dış kuvvetten tek bir nesne olarak söz edebiliriz.

::: proposition prop:wedge-construction ($\Lambda^k V$'nin kuruluşu) {lean="none: Mathlib builds the exterior power inside the exterior algebra, not as this quotient of the tensor power"}
$A_k$, $V^{\otimes k} = V \otimes \dots \otimes V$ uzayının, bazı $i \ne j$ için $v_i = v_j$ olan $v_1 \otimes \dots \otimes v_k$ tensörlerinin gerdiği alt uzayı olsun. $v_1 \wedge \dots \wedge v_k$, $v_1 \otimes \dots \otimes v_k$ tensörünün sınıfı olarak tanımlanırsa, $V^{\otimes k} / A_k$ bölüm uzayı $V$'nin bir dış kuvvetidir.
:::

::: proof
$(v_1, \dots, v_k) \mapsto v_1 \otimes \dots \otimes v_k$ dönüşümü ile $\pi$ bölüm dönüşümünün bileşkesi $k$-doğrusaldır; alternedir de, çünkü iki çarpanı eşit olan bir tensör $A_k$ içindedir. Alterne bir $f$, tensör çarpımının evrensel özelliğiyle $V^{\otimes k}$ üzerinde bir $\tilde L$ doğrusal dönüşümü verir. Bu dönüşüm $A_k$'yı geren tensörler üzerinde 0'dır, bu yüzden @thm:quo-universal bölüm uzayı üzerinde $L$'yi verir. Kama çarpımları bölüm uzayını gerdiği için $L$ tektir. @exr:wedge-symmetric-construction alıştırması aynı akıl yürütmeyi simetrik dönüşümler için yazar.
:::

Kama çarpımı her vektörde doğrusaldır ve alternedir, bu yüzden @prop:wedge-alternating-rules önermesinin kuralları onun için de geçerlidir. Özellikle $v \wedge u = -u \wedge v$ ve $v \wedge v = 0$ olur ve bağımlı vektörlerin kama çarpımı 0'dır. Bu kurallarla, taban vektörlerinin her kama çarpımı ya $0$ ya da $s_1 < \dots < s_k$ olmak üzere $\pm e_{s_1} \wedge \dots \wedge e_{s_k}$ olur. Bir $S = \{s_1 < \dots < s_k\}$ kümesi için şunu yazarız:
$$ e_S = e_{s_1} \wedge e_{s_2} \wedge \dots \wedge e_{s_k} , $$
ve $e_{\emptyset} = 1 \in \Lambda^0 V$ olarak alırız. Örneğin $e_3 \wedge e_1 \wedge e_2 = -e_1 \wedge e_3 \wedge e_2 = e_1 \wedge e_2 \wedge e_3$ olur: çarpanları artan sıraya koyun ve yer değiştirmeleri sayın.

::: theorem thm:wedge-basis (Dış kuvvetin tabanı)
$e_1, \dots, e_n$, $V$'nin bir tabanı ve $0 \le k \le n$ olsun. $\{1, \dots, n\}$ kümesinin $k$ elemanlı $S$ alt kümeleri için alınan $\binom{n}{k}$ tane $e_S$ elemanı $\Lambda^k V$'nin bir tabanını oluşturur. Dolayısıyla $\dim \Lambda^k V = \binom{n}{k}$ olur ve $k > n$ için $\Lambda^k V = 0$ olur. Bu tabanda, koordinat matrisi $A = [v_1 \; \cdots \; v_k]$ olan $v_1, \dots, v_k$ vektörleri için şu geçerlidir:
$$ v_1 \wedge \dots \wedge v_k = \sum_{S} \det(A_S) \, e_S . $$ {#eq:wedge-coords}
:::

::: proof
$(v_1, \dots, v_k) \mapsto v_1 \wedge \dots \wedge v_k$ dönüşümü alterne olduğundan @eq:wedge-expand eşitliği ona $f(e_{s_1}, \dots, e_{s_k}) = e_S$ ile uygulanır. Bu, @eq:wedge-coords eşitliğini verir. Kama çarpımları $\Lambda^k V$'yi gerer ve her kama çarpımı $e_S$'lerin bir bileşimidir, bu yüzden $e_S$'ler gerer. $k > n$ için $k$ elemanlı alt küme yoktur ve $\Lambda^k V = 0$ olur.

Bağımsızlık için $k$ elemanlı bir $T$ kümesi sabitleyin. $T$ satırları üzerindeki $\det(A_T)$ minörü $v_1, \dots, v_k$'da $k$-doğrusal ve alternedir, bu yüzden $\Lambda^k V$ üzerinde bir $L_T$ doğrusal formu verir. $v_j = e_{s_j}$ için $A_T$ matrisi, $S = T$ ise birim matristir, $S \ne T$ ise bir sıfır satırı vardır. Dolayısıyla $L_T(e_S)$, $S = T$ için 1, diğer durumlarda 0'dır. $\sum_S c_S e_S = 0$ ise $L_T$'yi uygulayınca her $T$ için $c_T = 0$ bulunur.
:::

::: lean thm:wedge-basis
:::

@eq:wedge-coords eşitliğindeki katsayıların $\mathbb{R}^n$ içinde bir anlamı vardır. $k = 2$ için $e_i \wedge e_j$'nin katsayısı $u_i v_j - u_j v_i$'dir; bu, düzlemin $(u_i, u_j)$ ve $(v_i, v_j)$ vektörleri üzerine kurulan paralelkenarın işaretli alanıdır. Bu paralelkenar, $u$ ve $v$ üzerine kurulan paralelkenarın $i$ ve $j$ koordinatlarının düzlemi üzerindeki gölgesidir.

::: example ex:wedge-r3 ($\mathbb{R}^3$ içinde bir kama çarpımı)
$u = (1, 2, 0)$ ve $v = (0, 1, 3)$ olsun. $A = [u \; v]$ matrisinin satırları $(1, 0)$, $(2, 1)$, $(0, 3)$'tür ve üç $2 \times 2$ minörü şunu verir:
$$ u \wedge v = \det \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix} e_1 \wedge e_2 + \det \begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix} e_1 \wedge e_3 + \det \begin{bmatrix} 2 & 1 \\ 0 & 3 \end{bmatrix} e_2 \wedge e_3 = e_1 \wedge e_2 + 3\, e_1 \wedge e_3 + 6\, e_2 \wedge e_3 . $$
@fig:wedge-projections içindeki resim üç gölgeyi gösteriyor. @sec:wedge-volume kısmında paralelkenarın kendi alanının $\sqrt{1^2 + 3^2 + 6^2} = \sqrt{46}$ olduğu gösterilir.
:::

::: figure fig:wedge-projections {fig=a2-wedge-projections width=1}
$u = (1, 2, 0)$ ve $v = (0, 1, 3)$ üzerine kurulan paralelkenar (kesik çizgiyle) ve onun üç koordinat düzlemi üzerindeki gölgeleri. Gölgelerin alanları 1, 3 ve 6'dır; bunlar $u \wedge v$'nin $e_1 \wedge e_2$, $e_1 \wedge e_3$ ve $e_2 \wedge e_3$ üzerindeki katsayılarıdır.
:::

$\binom{n}{k}$ boyutları Pascal üçgeninin bir satırını oluşturur ve toplamları, $\{1, \dots, n\}$ kümesinin alt kümelerinin sayısı olan $2^n$'dir. @fig:wedge-subsets içindeki resim $n = 3$ için tabanı gösteriyor. İki uçtaki $\Lambda^0 V = F$ ve $\Lambda^n V$ uzayları birer doğrudur.

::: figure fig:wedge-subsets {fig=a2-wedge-subsets width=1}
(a) $V = F^3$ için $e_S$ taban elemanları: $\{1, 2, 3\}$ kümesinin her $S$ alt kümesi için bir tane, $S$'nin eleman sayısına göre satırlara dizilmiş. $T$'nin $S$'den bir fazla elemanı varsa $e_S$ ile $e_T$ bir çizgiyle birleştirilir. Satırlarda $1, 3, 3, 1$ eleman vardır. (b) $n = 0, \dots, 6$ için $\binom{n}{k}$ boyutları; $n = 3$ satırı (a) içindeki satırdır ve sağdaki sayılar $2^n$ toplamlarıdır.
:::

::: pitfall pit:wedge-not-every (Her $k$-vektör bir kama çarpımı olmak zorunda değildir)
$\Lambda^k V$'nin bir elemanı kama çarpımlarının bir toplamıdır ve tek bir kama çarpımı olmak zorunda değildir. $\Lambda^2 F^4$ içinde $e_1 \wedge e_2 + e_3 \wedge e_4$ elemanı hiçbir $u, v$ için $u \wedge v$'ye eşit değildir: @thm:wedge-decomposable bunun için bir test verir. $k = 1$ ve $k = n - 1$ için her eleman bir kama çarpımıdır (@exr:wedge-n-minus-one).
:::

::: check chk:wedge-powers
1. $(e_1 - e_3) \wedge (2e_1 + e_2 + e_3)$ ifadesini $\Lambda^2 F^3$'ün $e_1 \wedge e_2$, $e_1 \wedge e_3$, $e_2 \wedge e_3$ tabanında yazın.
2. $k = 0, \dots, 5$ için $\Lambda^k F^5$'in boyutları nedir?
3. $e_4 \wedge e_2 \wedge e_1 \wedge e_3$'ü $\pm e_1 \wedge e_2 \wedge e_3 \wedge e_4$ biçiminde yazın.
:::
