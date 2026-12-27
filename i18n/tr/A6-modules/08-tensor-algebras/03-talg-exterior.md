---
title: Halka üzerinde dış cebir
source: content/A6-modules/08-tensor-algebras/03-talg-exterior.md
source_hash: "78371e9c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Karesi sıfır olan elemanlar

@prop:wedge-construction ile verilen kurulum her değişmeli halka üzerinde çalışır. A2, herhangi bir yerde iki eşit çarpanı olan tensörlere böler. Burada komşu çarpanların karelerini kullanırız. @eq:talg-anticommute gereğince bunlar aynı ideali verir. $J$, $T(M)$ içinde $x \in M$ için $x \otimes x$ karelerinin ürettiği ideal olsun. $I$ için olduğu gibi, $J$ de $k$ dereceli $J_k$ parçalarının toplamıdır ve $J_0 = J_1 = 0$ olur.

::: definition def:talg-exterior-algebra (Halka üzerinde dış cebir)
$M$ modülünün [[exterior-algebra|dış cebiri]] $\Lambda(M) = T(M)/J$ cebiridir. $x_1 \otimes \dots \otimes x_k$ elemanının sınıfını $x_1 \wedge \dots \wedge x_k$ ile yazarız. $k$ dereceli kısım, $\Lambda^k(M) = T^k(M)/J_k$ [[exterior-power|dış kuvvetidir]].
:::

::: lean def:talg-exterior-algebra
:::

$\Lambda(M)$ içinde $x \wedge x = 0$ olur. $(x + y) \wedge (x + y) = 0$ ifadesini açarsak şu eşitliği elde ederiz:
$$ x \wedge y = -\, y \wedge x \qquad (x, y \in M) . $$ {#eq:talg-anticommute}
Yani komşu iki çarpanın yerini değiştirmek işareti değiştirir ve tekrarlanan bir çarpan $0$ verir.

::: pitfall pit:talg-characteristic-two (Karakteristik 2'de ters değişmelilik daha zayıftır)
$\Lambda(M)$'yi @eq:talg-anticommute ile tanımlamayın. $\mathbb{F}_2$ üzerinde $x \otimes y + y \otimes x$ bağıntısı $x \otimes y - y \otimes x$ ile aynıdır. Bu yüzden o bölüm cebiri $S(M)$ olur ve orada $x^2 \neq 0$ geçerlidir. Tuzak, $2$'nin tersinir olmamasıdır: $M = \mathbb{Z}$ için o bölüm cebiri $\mathbb{Z}[x]/(2x^2)$ olur ve orada $x^2 \neq 0$ geçerlidir, oysa $\Lambda(\mathbb{Z}) = \mathbb{Z} \oplus \mathbb{Z}$'dir.
:::

Bir $k$-doğrusal $f$ dönüşümü, iki komşu değişken eşit olduğunda $f(x_1, \dots, x_k) = 0$ oluyorsa [[alternating-map|alternedir]]. Böyle bir $f$, $J_k$ üzerinde sıfır olur. Bu yüzden $\Lambda^k(M)$ üzerinde doğrusal bir dönüşüm verir.

## Halka üzerinde determinantlar

@eq:det-formula formülü yalnızca toplama ve çarpma kullanır. Bu yüzden değişmeli bir halka üzerinde $\det A$'yı tanımlar. Formül sütunlarda $n$-doğrusal ve alternedir: $i$ ve $j$ sütunları eşitse her çift $\sigma$ permütasyonunu $(i\ j) \circ \sigma$ ile eşleyin. Her eşlemedeki iki terimin çarpımları eşit, işaretleri zıttır. Bu yüzden birbirini götürürler.

::: theorem thm:talg-exterior-basis (Dış kuvvetlerin tabanı)
$M$, $e_1, \dots, e_n$ tabanıyla serbest olsun. $\{1, \dots, n\}$ kümesinin $S = \{s_1 < \dots < s_k\}$ alt kümesi için $e_S = e_{s_1} \wedge \dots \wedge e_{s_k}$ olsun ve $e_\varnothing = 1$ alınsın. O zaman $\Lambda^k(M)$ serbesttir ve tabanı, $|S| = k$ olan $e_S$ elemanlarıdır. Yani $\Lambda^k(M)$'nin rankı $\binom{n}{k}$'dir, $k > n$ için $\Lambda^k(M) = 0$ olur ve $\Lambda(M)$'nin rankı $2^n$'dir.
:::

::: proof
@lem:talg-words gereğince $e_{i_1} \wedge \dots \wedge e_{i_k}$ çarpımları $\Lambda^k(M)$'yi gerer. İndisi tekrarlanan çarpımlar $0$'dır. Diğerleri @eq:talg-anticommute gereğince $\pm e_S$'dir. Bağımsızlık için $L_S(x_1, \dots, x_k)$, sütunları $x_1, \dots, x_k$ olan matrisin $s_1, \dots, s_k$ satırlarının determinantı olsun. $L_S$ alternedir, bu yüzden $\Lambda^k(M)$ üzerinde doğrusal bir formdur ve $T = S$ ise $L_S(e_T) = 1$, $T \neq S$ ise $0$ olur. $\sum_T c_T e_T = 0$ bağıntısına $L_S$'yi uygularsak $c_S = 0$ buluruz.
:::

::: lean thm:talg-exterior-basis
:::

Aynı germe argümanı şunu gösterir: $M$'nin $n$ üreteci varsa $k > n$ için $\Lambda^k(M) = 0$ olur.

## Üç harf

::: example ex:talg-lambda-r3 ($R^3$'ün dış cebiri, alt kümelerle)
$M = R^3$ olsun. @thm:talg-exterior-basis gereğince $\Lambda(R^3)$'ün tabanı şu $8$ çarpımdır:
$$ 1, \quad e_1, e_2, e_3, \quad e_{12}, e_{13}, e_{23}, \quad e_{123} , $$
$\{1, 2, 3\}$'ün her alt kümesi için bir tane. $S$ ve $T$ kesişiyorsa $e_S \wedge e_T = 0$ olur. Kesişmiyorlarsa çarpanları komşu yer değiştirmeleriyle sıralayın. $s > t$ olan her $s \in S$, $t \in T$ çifti bir yer değiştirme ister. Dolayısıyla şu eşitlik vardır:
$$ e_S \wedge e_T = (-1)^{N(S, T)} e_{S \cup T} , \qquad N(S, T) = |\{(s, t) \in S \times T : s > t\}| . $$ {#eq:talg-subset-sign}
Örneğin $e_2 \wedge e_{13} = -e_{123}$ ve $e_3 \wedge e_{12} = e_{123}$ olur (@fig:talg-exterior).
:::

::: figure fig:talg-exterior {fig=a6-talg-exterior width=0.95}
(a) $\Lambda(R^3)$ içinde $e_S \wedge e_T$ çarpımları. Boş hücre $0$'dır ve $\pm e_{S \cup T}$ olan hücre, @eq:talg-subset-sign işaretini taşır. (b) Alt kümeler, bir küpün köşeleri olarak.
:::

Yani $\Lambda^2(R^3)$ içinde $x \wedge y$'nin katsayıları, sütunları $x$ ve $y$ olan matrisin $2 \times 2$ minörleridir.

## Direkt toplamlar ve üç seri

::: proposition prop:talg-exterior-sum (Bir direkt toplamın dış cebiri) {lean="none: Mathlib has no splitting of the exterior algebra of a direct sum into tensor products of exterior powers"}
$M$ ve $N$ sonlu ranklı serbest modüller olsun. O zaman her $k$ için şu izomorfizma vardır:
$$ \Lambda^k(M \oplus N) \cong \bigoplus_{i + j = k} \Lambda^i(M) \otimes \Lambda^j(N) , $$
Bu izomorfizma $(x_1 \wedge \dots \wedge x_i) \otimes (y_1 \wedge \dots \wedge y_j) \mapsto x_1 \wedge \dots \wedge x_i \wedge y_1 \wedge \dots \wedge y_j$ ile verilir.
:::

::: proof
$M$'nin $e_1, \dots, e_m$ tabanını ve $N$'nin $e_{m+1}, \dots, e_{m+n}$ tabanını alın. $S$'yi $A = S \cap \{1, \dots, m\}$ ve $B = S \setminus A$ olarak ayırın. O zaman $e_A \otimes e_B \mapsto e_A \wedge e_B = e_S$ olur. Bu yüzden @thm:tnsm-free ve @thm:talg-exterior-basis gereğince bir taban bir tabana gider.
:::

Sonuç bütün $M$ ve $N$ modülleri için geçerlidir [@bourbaki1989]. Tek bir kuvvet serisi üç cebirin ranklarını kaydeder (@fig:talg-hilbert).

::: proposition prop:talg-hilbert-series (Hilbert serisi) {lean="none: the proof needs the ranks of the graded parts and identities of power series, a long computation that is not in Lean yet"}
$M$, rankı $n$ olan serbest bir modül olsun. $A^k = T^k(M)$, $S^k(M)$ ve $\Lambda^k(M)$ için $\sum_k (\operatorname{rank} A^k)\, t^k$ kuvvet serileri sırasıyla şunlardır:
$$ \frac{1}{1 - nt} , \qquad \frac{1}{(1 - t)^n} , \qquad (1 + t)^n . $$ {#eq:talg-hilbert}
:::

::: proof
Ranklar $n^k$, $\binom{n+k-1}{k}$ ve $\binom{n}{k}$'dir (@lem:talg-words, @thm:talg-polynomials, @thm:talg-exterior-basis). $1/(1 - t)^n = (1 + t + t^2 + \dots)^n$ ifadesinde $t^k$'nin katsayısı, $k$ dereceli tek terimlileri sayar. Diğer ikisi geometrik seri ve binom teoremidir.
:::

::: figure fig:talg-hilbert {fig=a6-talg-hilbert width=0.85}
$k \leq 4$ için $R^2$'nin $T^k$, $S^k$ ve $\Lambda^k$ rankları: $1/(1 - 2t)$, $1/(1 - t)^2$ ve $(1 + t)^2$'nin katsayıları.
:::

::: check chk:talg-exterior
1. $\Lambda(\mathbb{Z}^3)$ içinde $(e_1 + e_3) \wedge (e_2 - e_1)$ ve $e_{13} \wedge e_2$ çarpımlarını hesaplayın.
2. $\Lambda^2(\mathbb{Z}^4)$'ün rankını ve çift kısım $\bigoplus_k \Lambda^{2k}(\mathbb{Z}^4)$'ün rankını bulun.
3. $\mathbb{Z}$ üzerinde $\Lambda^2(\mathbb{Z}/6) = 0$ olduğunu gösterin.
:::
