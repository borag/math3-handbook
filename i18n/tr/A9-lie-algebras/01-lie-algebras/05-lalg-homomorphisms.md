---
title: "Homomorfizmalar"
source: content/A9-lie-algebras/01-lie-algebras/05-lalg-homomorphisms.md
source_hash: "44f04577"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Homomorfizmalar ve çekirdekler

::: definition def:lalg-homomorphism (Lie cebirlerinin homomorfizması)
$L$ ve $L'$, $k$ üzerinde Lie cebirleri olsun. Bütün $x, y \in L$ için $\varphi([x, y]) = [\varphi(x), \varphi(y)]$ olan bir $\varphi : L \to L'$ doğrusal dönüşümüne **Lie cebirlerinin homomorfizması** (homomorphism of Lie algebras) denir. Lie cebirlerinin izomorfizması, birebir örten bir homomorfizmadır.
:::

::: lean def:lalg-homomorphism
:::

Bir izomorfizma varsa $L \cong L'$ yazarız. Alt cebirlerin içermeleri ve bölüm dönüşümleri homomorfizmalardır. $\operatorname{tr}[x, y] = 0$ olduğundan, $k$ değişmeli olmak üzere $\mathfrak{gl}_n \to k$ izi de öyledir. @prop:lalg-so3-cross gereğince $\mathbf{v} \mapsto \hat{\mathbf{v}}$, vektörel çarpımla birlikte $\mathbb{R}^3$'ten $\mathfrak{so}_3$ üzerine bir izomorfizmadır.

Bir homomorfizmanın çekirdeği bir idealdir, çünkü $\varphi(y) = 0$, $\varphi([x, y]) = [\varphi(x), 0] = 0$ verir. Görüntü bir Lie alt cebiridir.

İki Lie cebiri $L$ ve $M$ için $L \times M$ çarpımı, $[(x, y), (x', y')] = ([x, x'], [y, y'])$ paranteziyle birlikte ikililerin uzayıdır. $L \times 0$ ve $0 \times M$ kopyaları idealdir ve birbirleriyle değişmelidir. Tersine, $I$ ve $J$ idealleriyle $L = I \oplus J$ ise $[I, J] \subseteq I \cap J = 0$'dır, dolayısıyla $L \cong I \times J$ olur.

## İzomorfizma teoremleri

::: theorem thm:lalg-isomorphism (İzomorfizma teoremleri) {lean="none: this library has only the first of the four parts, not the other three"}
$L$ bir Lie cebiri olsun.

1. $\varphi : L \to L'$ bir homomorfizma ise $x + \ker \varphi \mapsto \varphi(x)$ bir $L / \ker \varphi \cong \operatorname{im} \varphi$ izomorfizmasıdır.
2. $I \subseteq J$, $L$'nin idealleri ise $J/I$, $L/I$'nın bir idealidir ve $(L/I)/(J/I) \cong L/J$'dir.
3. $I$, $L$'nin bir ideali ve $K$ bir Lie alt cebiri ise $I + K$ bir Lie alt cebiridir, $I \cap K$, $K$'nin bir idealidir ve $(I + K)/I \cong K/(I \cap K)$'dir.
4. $I$, $L$'nin bir ideali ise $J \mapsto J/I$, $L$'nin $I$'yı içeren ideallerinden $L/I$'nın ideallerinin üzerine birebir örten bir dönüşümdür ve kapsamayı korur.
:::

::: proof
Birinci madde için, @thm:quo-first-isomorphism $\bar{\varphi}(x + \ker \varphi) = \varphi(x)$'in $\operatorname{im} \varphi$ üzerine birebir örten bir doğrusal dönüşüm olduğunu söyler. Bu dönüşüm parantezleri korur, çünkü $\bar{\varphi}([x, y] + \ker \varphi) = \varphi([x, y]) = [\varphi(x), \varphi(y)]$'dir.

İkinci madde için, $x + I \mapsto x + J$, $L/J$'nin üzerine giden, iyi tanımlı bir $L/I \to L/J$ homomorfizmasıdır ve çekirdeği $J/I$'dır. İzomorfizmayı birinci madde verir.

Üçüncü madde için $a, b \in I$ ve $x, y \in K$ alın. O zaman $[a + x, b + y] = ([a, b] + [a, y] + [x, b]) + [x, y]$ olur; burada ilk üç terim $I$ içinde, sonuncusu $K$ içindedir. Demek ki $I + K$ bir Lie alt cebiridir. $K \to (I + K)/I$, $x \mapsto x + I$ homomorfizması örtendir ve çekirdeği $I \cap K$'dir; birinci madde ispatı bitirir.

Dördüncü madde için $q : L \to L/I$ bölüm dönüşümü olsun. @thm:quo-correspondence gereğince $J \mapsto q(J) = J/I$ ve $S \mapsto q^{-1}(S)$, $L$'nin $I$'yı içeren alt uzayları ile $L/I$'nın alt uzayları arasında birbirinin tersi olan birebir örten dönüşümlerdir ve kapsamayı korurlar. $q([x, y]) = [q(x), q(y)]$ olduğundan ve $q$ örten olduğundan, bunlar idealleri ideallere götürür.
:::

::: example ex:lalg-gl-mod-sl
İz $k$'nin üzerine örtendir ve çekirdeği $\mathfrak{sl}_n$'dir, dolayısıyla birinci madde $\mathfrak{gl}_n / \mathfrak{sl}_n \cong k$ verir. Dördüncü madde gereğince $\mathfrak{gl}_n$'nin $\mathfrak{sl}_n$'yi içeren idealleri yalnızca $\mathfrak{sl}_n$ ve $\mathfrak{gl}_n$'dir, çünkü $k$'nin idealleri yalnızca $0$ ve $k$'dir.
:::

## Karmaşık sayılar üzerinde küçük ortogonal cebirler

$\mathbb{C}$ üzerinde $\mathfrak{so}_3$'ün tabanı hâlâ $L_1$, $L_2$, $L_3$'tür; $[L_1, L_2] = L_3$, $[L_2, L_3] = L_1$ ve $[L_3, L_1] = L_2$'dir.

$a \ne b$ için $M_{ab} = E_{ba} - E_{ab} = -M_{ba}$ koyun. Birbirinden farklı $a$, $b$, $c$ için @eq:lalg-matrix-units, $[M_{ab}, M_{bc}]$'nin terimlerinden yalnızca $[E_{ba}, E_{cb}] = -E_{ca}$ ve $[E_{ab}, E_{bc}] = E_{ac}$'yi bırakır. Demek ki
$$ [M_{ab}, M_{bc}] = M_{ca} \quad (a, b, c \text{ birbirinden farklı}), \qquad [M_{ab}, M_{cd}] = 0 \quad (\{a, b\} \cap \{c, d\} = \emptyset) . $$ {#eq:lalg-so-rule}
$a < b$ olan $M_{ab}$'ler, karakteristik $2$ dışında $\mathfrak{so}_n$'nin bir tabanını oluşturur.

::: proposition prop:lalg-so4 (Karmaşık sayılar üzerinde $\mathfrak{so}_3$ ve $\mathfrak{so}_4$) {lean="none: isomorphisms of matrix Lie algebras over ℂ that Mathlib does not have; the proof is a long computation"}
$\mathbb{C}$ üzerinde $\mathfrak{so}_3 \cong \mathfrak{sl}_2$ ve $\mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$'dir.
:::

::: proof
$\mathfrak{so}_3$'te $h' = 2iL_3$, $e' = L_1 + iL_2$ ve $f' = -L_1 + iL_2$ koyun. Bunlar bağımsızdır, çünkü $L_1 = (e' - f')/2$, $L_2 = -i(e' + f')/2$ ve $L_3 = -ih'/2$'dir. $[L_3, L_1] = L_2$ ve $[L_3, L_2] = -L_1$ ile,
$$ \begin{aligned} [h', e'] &= 2i(L_2 - iL_1) = 2(L_1 + iL_2) = 2e', \\ [h', f'] &= 2i(-L_2 - iL_1) = 2L_1 - 2iL_2 = -2f', \\ [e', f'] &= i[L_1, L_2] - i[L_2, L_1] = 2iL_3 = h'. \end{aligned} $$
Demek ki $e \mapsto e'$, $h \mapsto h'$, $f \mapsto f'$, @eq:lalg-sl2-table tablosunu korur ve bir $\mathfrak{sl}_2 \to \mathfrak{so}_3$ izomorfizmasıdır.

$\mathfrak{so}_4$'te $P_1 = M_{23}$, $P_2 = M_{31}$, $P_3 = M_{12}$ koyun; bunlar sol üst köşedeki $L_i$ matrisleridir. Ayrıca $Q_i = M_{i4}$ koyun. $(i, j, k)$, $(1, 2, 3)$'ün devirli bir sırası olmak üzere @eq:lalg-so-rule kuralı şunu verir:
$$ [P_i, P_j] = P_k, \qquad [P_i, Q_j] = [Q_i, P_j] = Q_k, \qquad [Q_i, Q_j] = P_k, \qquad [P_i, Q_i] = 0 . $$
Örneğin $[P_1, Q_2] = [M_{23}, M_{24}] = -[M_{32}, M_{24}] = -M_{43} = Q_3$ ve $[Q_1, Q_2] = -[M_{14}, M_{42}] = -M_{21} = P_3$'tür. Ayrıca $[P_1, Q_1] = [M_{23}, M_{14}] = 0$'dır.

Şimdi $X_i = \tfrac12 (P_i + Q_i)$ ve $Y_i = \tfrac12 (P_i - Q_i)$ koyun. Devirli $(i, j, k)$ için
$$ [X_i, X_j] = \tfrac14 (P_k + Q_k + Q_k + P_k) = X_k, \qquad [Y_i, Y_j] = \tfrac14 (P_k - Q_k - Q_k + P_k) = Y_k . $$
Bütün $i$ ve $j$ için $[X_i, Y_j] = \tfrac14 ([P_i, P_j] - [P_i, Q_j] + [Q_i, P_j] - [Q_i, Q_j]) = 0$'dır, çünkü ilk ve son terim birbirini götürür, ortadaki iki terim de birbirini götürür. Demek ki $X_i$'lerin germesi ve $Y_i$'lerin germesi, $L_i$'lerin tablosunu taşıyan ideallerdir ve $\mathfrak{so}_4$ bunların direkt toplamıdır. O hâlde $\mathfrak{so}_4 \cong \mathfrak{so}_3 \times \mathfrak{so}_3 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$ olur.
:::

İspatın ikinci yarısı $\mathbb{R}$ üzerinde de geçerlidir, dolayısıyla orada da $\mathfrak{so}_4 \cong \mathfrak{so}_3 \times \mathfrak{so}_3$'tür (@fig:lalg-so4). @exr:lalg-so4, $\mathfrak{sl}_2 \times \mathfrak{sl}_2$'yi $2 \times 2$ matrisler üzerinde etki ettirerek ikinci bir ispat verir.

::: figure fig:lalg-so4 {fig=a9-lalg-so4 width=0.95}
$\mathfrak{so}_4$'ün altı taban matrisi: üstte $P_1$, $P_2$, $P_3$, altta $Q_1$, $Q_2$, $Q_3$. $X_i = \frac12(P_i + Q_i)$ üçlüsünün ve $Y_i = \frac12(P_i - Q_i)$ üçlüsünün her birinin tablosu $\mathfrak{so}_3$'ün tablosudur ve bu üçlüler birbiriyle değişmelidir.
:::

@def:tp-complexification tanımındaki karmaşıklaştırma, bir $L$ gerçek Lie cebirini aynı yapı sabitleriyle $L_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} L$'ye dönüştürür. Demek ki $\mathfrak{so}_3$ ve $\mathfrak{sl}_2(\mathbb{R})$ gerçek cebirlerinin karmaşıklaştırmaları @prop:lalg-so4 gereğince izomorftur. Kendileri izomorf değildir. $\mathfrak{sl}_2(\mathbb{R})$'de $y \mapsto [h, y]$ dönüşümünün $2$, $0$ ve $-2$ gerçek özdeğerleri vardır, $\mathfrak{so}_3$'te ise böyle hiçbir dönüşümün $0$'dan farklı bir gerçek özdeğeri yoktur. @exr:lalg-so3-sl2r bunu ispatlar, Bölüm 4 ise Killing formuyla açıklar.

::: check chk:lalg-homomorphisms
1. $\mathfrak{gl}_2 \to k$ determinantı Lie cebirlerinin bir homomorfizması mıdır?
2. Bir matrisi iki köşegen elemanına gönderen $\mathfrak{b}_2 \to k \times k$ dönüşümünün çekirdeğini bulun.
3. @prop:lalg-so4 önermesinin ispatındaki $[L_3, L_2] = -L_1$ eşitliğini devirli kurallardan kontrol edin.
:::
