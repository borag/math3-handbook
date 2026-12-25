---
title: Çift merkezleyen teoremi
source: content/A6-modules/13-central-simple-algebras/04-csa-centralizer.md
source_hash: "839c8022"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A3, sınıf denklemi (@thm:act-class-equation) için bir grupta bir elemanın [[centralizer|merkezleyenini]] tanımlar. Aynı fikir alt cebirlere uygulanınca bir alt cebirin merkezî basit bir cebir içinde nasıl durduğunu ölçer.

## Merkezleyenler

::: definition def:csa-centralizer (Alt cebirin merkezleyeni)
$B$, bir $A$ cebirinin alt cebiri olsun. $B$'nin $A$ içindeki merkezleyeni, yani **alt cebirin merkezleyeni** (centralizer of a subalgebra), şu kümedir:
$$ C_A(B) = \{ x \in A : xb = bx \text{ şu elemanların her biri için: } b \in B \} . $$
:::

::: lean def:csa-centralizer
:::

$C_A(B)$ kümesi $A$'nın bir alt cebiridir. Ayrıca $C_A(A)$, $A$'nın merkezidir, $C_A(k) = A$ olur ve $B \subseteq B'$ ise $C_A(B') \subseteq C_A(B)$ elde edilir. Her alt cebir, kendi merkezleyeninin merkezleyeni içinde yer alır: $B \subseteq C_A(C_A(B))$. $B$ değişmeli ise $B \subseteq C_A(B)$ olur.

**Kuaterniyonlarda karmaşık sayılar.** $\mathbb{H}$ içinde $\mathbb{C} = \mathbb{R} + \mathbb{R}i$ olsun. @prop:csa-quaternion-simple ispatı, $a = -1$ için $ix - xi = 2x_2\, ij - 2x_3\, j$ verir. Demek ki $x$, $i$ ile ancak ve ancak $x_2 = x_3 = 0$ ise değişmelidir ve $C_{\mathbb{H}}(\mathbb{C}) = \mathbb{C}$ olur. Burada $\dim \mathbb{C} \cdot \dim C_{\mathbb{H}}(\mathbb{C}) = 2 \cdot 2 = \dim \mathbb{H}$ eşitliği geçerlidir.

**$M_2(\mathbb{R})$ içinde karmaşık sayılar.** $\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$ matrisleri, $M_2(\mathbb{R})$ içinde $K \cong \mathbb{C}$ olan bir alt cisim oluşturur. $\begin{bmatrix} p & q \\ r & s \end{bmatrix}$ matrisi, $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ile ancak ve ancak $s = p$ ve $q = -r$ ise değişmelidir. Dolayısıyla $C(K) = K$ olur ve yine $2 \cdot 2 = 4$ elde edilir.

## Teorem

::: lemma lem:csa-centralizer-tensor (Tensör çarpımında merkezleyenler) {lean="none: the proof needs a basis of the field factor and a coordinate argument in the tensor product, a long argument that is not in Lean yet"}
$B$, $A$'nın bir alt cebiri olsun ve $E$ bir cebir olsun. $A \otimes E$ içinde şu eşitlik geçerlidir:
$$ C_{A \otimes E}(B \otimes 1) = C_A(B) \otimes E . $$
:::

::: proof
Sağ taraf sol tarafın içinde yer alır. $z = \sum_t a_t \otimes e_t$ elemanı $B \otimes 1$ ile değişmeli olsun ve $e_t$ elemanları doğrusal bağımsız olsun. Her $b \in B$ için $0 = \sum_t (ba_t - a_tb) \otimes e_t$ olur. Böylece @thm:tnsm-free gereğince her $ba_t = a_tb$ eşitliği sağlanır. Dolayısıyla her $a_t \in C_A(B)$ olur.
:::

::: theorem thm:csa-double-centralizer (Çift merkezleyen teoremi) {lean="none: the double centralizer theorem is not in Mathlib"}
$A$, $k$ üzerinde merkezî basit olsun, $B$, $A$'nın basit bir alt cebiri olsun ve $C = C_A(B)$ olsun.

1. $C$ basittir ve $\dim_k B \cdot \dim_k C = \dim_k A$ olur.
2. $C_A(C) = B$ olur ve $C$'nin merkezi, $B$'nin merkezidir.
3. $B$ merkezî basit ise $C$ merkezî basittir ve $b \otimes c \mapsto bc$ dönüşümü bir $B \otimes C \cong A$ izomorfizmasıdır.
:::

Bu teoreme **çift merkezleyen teoremi** (double centralizer theorem) denir. @fig:csa-centralizer teoremi bir alt cisim için gösterir.

::: proof
$m = \dim B$ ve $E = \operatorname{End}_k(B) \cong M_m(k)$ olsun. @thm:csa-tensor gereğince $A \otimes E$ cebiri merkezî basittir. $b \in B$ için $\lambda_b \in E$, $x \mapsto bx$ dönüşümü olsun. $f(b) = b \otimes 1$ ve $g(b) = 1 \otimes \lambda_b$ dönüşümleri $B \to A \otimes E$ homomorfizmalarıdır. @thm:csa-skolem-noether gereğince, bir tersinir $u$ elemanı için $g(b) = uf(b)u^{-1}$ olur. O zaman $u$ ile eşleme, $f(B)$'nin merkezleyenini $g(B)$'nin merkezleyenine örten biçimde götürür.

@lem:csa-centralizer-tensor gereğince $f(B)$'nin merkezleyeni $C \otimes E$'dir. $\varphi \in E$ dönüşümü her $\lambda_b$ ile ancak ve ancak $\varphi(bx) = b\varphi(x)$ ise, yani $\varphi(x) = x\varphi(1)$ ise değişmelidir. Dolayısıyla $C_E(\lambda_B)$, $c \in B$ olmak üzere $x \mapsto xc$ dönüşümlerinin kümesidir ve $B^{\mathrm{op}}$ ile izomorf bir cebirdir. @lem:csa-centralizer-tensor çarpanlar yer değiştirmiş biçimde uygulanınca $g(B)$'nin merkezleyeni $A \otimes C_E(\lambda_B)$ olur. Böylece şu izomorfizma elde edilir:
$$ C \otimes E \cong A \otimes B^{\mathrm{op}} . $$
Boyutları karşılaştırınca $\dim C \cdot m^2 = \dim A \cdot m$ elde edilir. Bu, 1. maddenin boyutlarla ilgili kısmıdır. @thm:csa-tensor gereğince sağ taraf basittir. $C$'nin bir $I$ ideali, $C \otimes E$'nin $I \otimes E$ idealini verir, dolayısıyla $C$ basittir.

Madde 2 için $B \subseteq C_A(C)$ olur. Basit $C$ alt cebiri için 1. madde $\dim C \cdot \dim C_A(C) = \dim A$ verir. Böylece $\dim C_A(C) = \dim B$ ve $C_A(C) = B$ olur. $C$'nin merkezi $C \cap C_A(C) = C \cap B$'dir ve $B$'nin merkezi $B \cap C_A(B) = B \cap C$'dir.

Madde 3 için $C$'nin merkezi artık $k$'dir. @lem:csa-commuting gereğince $b \otimes c \mapsto bc$ bir $B \otimes C \to A$ homomorfizmasıdır. @thm:csa-tensor gereğince tanım kümesi basittir, dolayısıyla dönüşüm birebirdir. 1. madde gereğince iki tarafın boyutu da $\dim A$'dır.
:::

## Maksimal alt cisimler

$A$'nın bir alt cismi, cisim olan bir alt cebirdir. Alt cebir olduğu için $k$'yi içerir.

::: proposition prop:csa-maximal-subfield (Maksimal alt cisimler) {lean="none: the proof rests on the double centralizer theorem, which is not in Lean yet"}
$A$, $k$ üzerinde derecesi $n$ olan merkezî basit bir cebir olsun ve $K$, $A$'nın bir alt cismi olsun. O zaman $[K : k] \leq n$ olur ve eşitlik ancak ve ancak $C_A(K) = K$ ise sağlanır. $A = D$ bir bölme cebiri ise $K$, ancak ve ancak $[K : k] = n$ ise $D$'nin bir maksimal alt cismidir (daha büyük hiçbir alt cismin içinde yer almayan bir alt cisim).
:::

::: proof
$K$ cismi basit ve değişmelidir, dolayısıyla $K \subseteq C_A(K)$ olur. @thm:csa-double-centralizer gereğince $[K : k] \cdot \dim C_A(K) = n^2$ olur. $[K : k] \leq \dim C_A(K)$ olduğundan $[K : k]^2 \leq n^2$ elde ederiz ve eşitlik ancak ve ancak $K = C_A(K)$ ise sağlanır.

$A = D$ olsun ve $K$ maksimal bir alt cisim olsun. $x \in C_D(K)$ için $K[x]$ halkası değişmelidir, sıfır bölen içermez ve $k$ üzerinde sonlu boyutludur. @cor:artw-closed ispatındaki gibi bu halka bir cisimdir. Böylece $K[x] = K$ ve $x \in K$ olur. Dolayısıyla $C_D(K) = K$ ve $[K : k] = n$ olur. Tersine, $[K : k] = n$ ise $L \supseteq K$ olan bir alt cisim için $n \leq [L : k] \leq n$ olur, yani $L = K$.
:::

Böylece $k \subset K \subset D$ zincirinin $k$ üzerindeki boyutları, @fig:csa-centralizer içindeki gibi, $1$, $n$ ve $n^2$'dir.

::: figure fig:csa-centralizer {fig=a6-csa-centralizer width=0.9}
Solda: derecesi $n$ olan merkezî bir $D$ bölme cebirinin maksimal bir $K$ alt cismi; $C_D(K) = K$ olur ve $k$ üzerindeki boyutlar $1$, $n$, $n^2$'dir. Sağda: boyutları $1$, $2$, $4$ olan $\mathbb{R} \subset \mathbb{C} \subset \mathbb{H}$ durumu; $C_{\mathbb{H}}(\mathbb{C}) = \mathbb{C}$ olur.
:::

**Kuaterniyonların alt cisimleri.** $N(w) = 1$ olan bir $w \in P$ alın. O zaman $w^2 = -1$ olur, dolayısıyla $\mathbb{R} + \mathbb{R}w \cong \mathbb{C}$ bir alt cisimdir. $K \neq \mathbb{R}$ olan bir alt cismin derecesi @prop:csa-maximal-subfield gereğince $2$'dir ve $K$, $0 \neq v \in P$ olan bir $x_0 + v$ elemanını içerir. Böylece $w = \pm v/\sqrt{N(v)}$ için $K = \mathbb{R} + \mathbb{R}w$ olur. Demek ki $\mathbb{H}$'nin $\mathbb{C}$ ile izomorf alt cisimleri, $P = \mathbb{R}^3$ içinde $0$'dan geçen doğrularla eşleşir (@fig:csa-maximal-subfields). @prop:csa-rotations gereğince bir doğruyu başka bir doğruya götüren dönme bir eşlemedir, dolayısıyla bu alt cisimlerin hepsi $\mathbb{H}$ içinde eşleniktir.

::: figure fig:csa-maximal-subfields {fig=a6-csa-maximal-subfields width=0.7}
$\mathbb{H}$'nin maksimal alt cisimleri. Saf kuaterniyonların birim küresi üzerindeki her $\pm w$ karşıt nokta çifti, $\mathbb{R} + \mathbb{R}w \cong \mathbb{C}$ alt cismini verir. Çizilen üç doğru, $i$'den, $j$'den ve $\frac{1}{\sqrt 3}(i + j + ij)$'den geçen alt cisimlerdir.
:::

::: check chk:csa-centralizer
1. $M_3(\mathbb{Q})$ içinde köşegen matrisler cebirinin merkezleyenini bulun. Bu cebir basit midir?
2. Merkezî bir bölme cebirinin $k$ üzerindeki boyutu $9$'dur. Maksimal bir alt cismin derecesi kaçtır?
3. $\mathbb{H}$ içinde $j$'nin merkezleyenini bulun.
:::
