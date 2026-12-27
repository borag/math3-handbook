---
title: Merkezî basit cebirler
source: content/A6-modules/13-central-simple-algebras/02-csa-central-simple.md
source_hash: "61637ebd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kuaterniyon cebirleri, $M_n(k)$ matris halkalarıyla iki özelliği paylaşır: basittirler ve merkezleri (@def:rng-center) $k$'dir.

## Tanım

::: definition def:csa-central-simple (Merkezî basit cebir)
$k$ üzerinde bir $A$ cebiri $k$ üzerinde sonlu boyutlu ise, $A$ bir basit halka (@def:artw-simple-ring) ise ve $A$'nın merkezi $k = k \cdot 1$ ise $A$'ya $k$ üzerinde **merkezî basit cebir** (central simple algebra) denir. $k$ üzerinde sonlu boyutlu olan ve bir bölme halkası olan cebire $k$ üzerinde **bölme cebiri** (division algebra) denir. Merkezi $k$ ise bu cebir merkezîdir.
:::

::: lean def:csa-central-simple
:::

Böylece $M_n(k)$, @thm:artw-matrix-simple ve @exr:artw-center-mnd gereğince $k$ üzerinde merkezî basittir. Her $(a, b)_k$ kuaterniyon cebiri, @prop:csa-quaternion-simple gereğince merkezî basittir. $\mathbb{C}$ cismi basittir ama merkezi $\mathbb{C}$'dir, bu yüzden $\mathbb{R}$ üzerinde merkezî basit değildir. $k \times k$ cebirinin merkezi $k \times k$'dir ve bu cebir basit değildir.

$A$, $k$ üzerinde merkezî basit olsun. Sol idealleri alt uzaylar olduğundan $A$ sol Artin halkasıdır. Bu yüzden @thm:artw-wedderburn gereğince bir $D$ bölme halkası için $A \cong M_n(D)$ olur. $M_n(D)$'nin merkezi, @exr:artw-center-mnd gereğince $D$'nin merkezidir. İzomorfizma $k$-doğrusal olduğundan $k \subseteq Z(D)$ ve $Z(D) \cong Z(A) = k$ olur. Yani $D$, $k$ üzerinde merkezî bir bölme cebiridir ve
$$ \dim_k A = n^2 \dim_k D . $$ {#eq:csa-dim-mnd}
Tersine, her merkezî $D$ bölme cebiri için $M_n(D)$ halkası $k$ üzerinde merkezî basittir. $n$ tam sayısı ve $D$'nin sınıfı @thm:artw-wedderburn gereğince tek türlü belirlidir ve $D$'ye $A$'nın bölme cebiri deriz. Her sol $A$-modülü, $D^n$ sütun modülünün kopyalarının direkt toplamıdır (@thm:ssm-ring-modules). Bu yüzden $k$ üzerinde sonlu boyutlu iki sol $A$-modülü, ancak ve ancak boyutları aynı ise izomorftur.

## Tensör çarpımları

İki cebirin tensör çarpımı, @thm:tnsm-algebra gereğince bir cebirdir. Bu bölümde $\otimes$, $\otimes_k$ anlamına gelir. @thm:tnsm-algebra teoreminin 3. maddesi, değişmeli cebirler için $A \otimes B$'den çıkan dönüşümler kurar. İspat, iki görüntü birbiriyle değişmeli olduğu her durumda işler.

::: lemma lem:csa-commuting (Birbiriyle değişmeli görüntüler)
$A$, $B$ ve $C$ cebir olsun ve $f : A \to C$ ile $g : B \to C$, her $a \in A$ ve $b \in B$ için $f(a)g(b) = g(b)f(a)$ olacak şekilde cebir homomorfizmaları olsun. $h(a \otimes b) = f(a)g(b)$ olacak şekilde tek bir $h : A \otimes B \to C$ cebir homomorfizması vardır.
:::

::: proof
$(a, b) \mapsto f(a)g(b)$ dönüşümü çift doğrusaldır, bu yüzden @thm:tnsm-universal bir $h$ doğrusal dönüşümü verir. O zaman $h(1 \otimes 1) = 1$ ve
$$ h(a \otimes b)\, h(a' \otimes b') = f(a)g(b)f(a')g(b') = f(a)f(a')g(b)g(b') = h(aa' \otimes bb') . $$
$h(xy) = h(x)h(y)$ eşitliğinin iki tarafı da $x$ ve $y$ içinde çift doğrusaldır ve saf tensörler $A \otimes B$'yi gerer. Bu yüzden $h$ bir homomorfizmadır. Saf tensörler üzerindeki değerleri belli olduğundan tektir.
:::

::: lean lem:csa-commuting
:::

Sonraki teoremde $B$ sonsuz boyutlu olabilir, örneğin bir $K \supseteq k$ cismi.

::: theorem thm:csa-tensor (Merkezî basit bir cebirle tensör çarpımları) {lean="none: the ideals and the center of the tensor product need a shortest sum argument on tensors, a long argument that is not in Lean yet"}
$A$, $k$ üzerinde merkezî basit olsun ve $B$, $k$ üzerinde bir cebir olsun.

1. $A \otimes B$'nin her iki yanlı $J$ ideali $A \otimes I$ biçimindedir. Burada $I = \{ b \in B : 1 \otimes b \in J \}$, $B$'nin iki yanlı bir idealidir.
2. $A \otimes B$'nin merkezi $1 \otimes Z(B)$'dir. Burada $Z(B)$, $B$'nin merkezidir.

Böylece $B$ basit ise $A \otimes B$ basittir ve $B$ merkezî basit ise $A \otimes B$ merkezî basittir.
:::

::: proof
@thm:tnsm-free içindeki bir olguyu kullanırız. $b_1, \dots, b_r \in B$ doğrusal bağımsız ve $\sum_t a_t \otimes b_t = 0$ ise bütün $a_t = 0$ olur.

**Madde 1.** $1 \otimes bb'c = (1 \otimes b)(1 \otimes b')(1 \otimes c)$ olduğundan $I$ kümesi iki yanlı bir idealdir. $a \otimes b = (a \otimes 1)(1 \otimes b)$ olduğundan $A \otimes I \subseteq J$ olur. $B = I \oplus W$ olacak şekilde bir $W$ alt uzayı seçin. O zaman @prop:tnsm-direct-sums gereğince $A \otimes B = (A \otimes I) \oplus (A \otimes W)$ olur. $J \neq A \otimes I$ olsun. $J$'nin $A \otimes I$ dışında kalan bir elemanından, $A \otimes I$ içindeki kısmını çıkarırsak $0 \neq x \in J \cap (A \otimes W)$ elde ederiz.

$w_t \in W$ olmak üzere $x = \sum_{t=1}^r a_t \otimes w_t$ biçiminde ve $r$ en küçük olacak şekilde böyle bir $x$ alın. O zaman $w_t$ elemanları doğrusal bağımsızdır ve $a_1 \neq 0$ olur. $A$ basit olduğundan $A a_1 A$ ideali $A$'dır, yani bazı $c_s, d_s \in A$ için $1 = \sum_s c_s a_1 d_s$ olur. $x' = \sum_s (c_s \otimes 1)\, x\, (d_s \otimes 1) = \sum_t a'_t \otimes w_t$ olsun. O zaman $x' \in J \cap (A \otimes W)$ ve $a'_1 = 1$ olur, dolayısıyla $x' \neq 0$.

$c \in A$ için $(c \otimes 1)x' - x'(c \otimes 1) = \sum_{t \geq 2} (ca'_t - a'_t c) \otimes w_t$ elemanı $J \cap (A \otimes W)$ içindedir ve $r$'den az terimi vardır. Bu yüzden $0$'dır ve her $a'_t$, her $c$ ile değişmelidir. $A$'nın merkezi $k$ olduğundan her $a'_t = \lambda_t \in k$ olur. O zaman $x' = 1 \otimes w$ ve $w = \sum_t \lambda_t w_t \neq 0$ olur. Yani $w \in I \cap W = 0$ çıkar, bu bir çelişkidir.

**Madde 2.** $z$ merkezî olsun ve $b_t$ elemanları doğrusal bağımsız olacak şekilde $z = \sum_t a_t \otimes b_t$ yazın. $c \in A$ için $0 = (c \otimes 1)z - z(c \otimes 1) = \sum_t (ca_t - a_tc) \otimes b_t$ olur, dolayısıyla 1. maddedeki gibi her $a_t \in k$ olur. Yani bir $b \in B$ için $z = 1 \otimes b$ olur. $b' \in B$ için $1 \otimes (bb' - b'b) = 0$ olduğundan $bb' = b'b$ ve $b \in Z(B)$ olur. Tersine $1 \otimes Z(B)$ merkezîdir.

$B$ basit ise 1. madde yalnızca $0$ ve $A \otimes B$ ideallerini bırakır. Ayrıca $Z(B) = k$ ise 2. madde merkez olarak $k$'yi verir.
:::

$A$'nın merkezi üzerindeki koşul 1. maddede gereklidir. $\mathbb{R}$-cebiri $\mathbb{C}$ basittir ama @prop:tnsm-cc gereğince $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$ olur ve bu halka basit değildir. İspat $a'_t \in k$ adımında bozulur.

$K \supseteq k$ bir cisim olsun ve $A_K = A \otimes K$ olsun. $K$ cismi sağ çarpana etki eder, bu yüzden $A_K$, $K$ üzerinde bir cebirdir ve $A$'nın $k$ üzerindeki bir tabanı, $A_K$'nın $K$ üzerindeki bir tabanıdır (@thm:tnsm-free). @thm:csa-tensor gereğince $A_K$ basittir ve merkezi $1 \otimes K$'dır. Yani $A_K$, $K$ üzerinde merkezî basittir ve $\dim_K A_K = \dim_k A$ olur. Örneğin $(a, b)_k \otimes K \cong (a, b)_K$ olur. Bunu, $K$ üzerinde @lem:csa-quaternion-maps ile $i \mapsto i \otimes 1$ ve $j \mapsto j \otimes 1$ alarak elde ederiz: $(a, b)_K$ basit olduğundan dönüşüm birebirdir ve iki tarafın boyutu $4$'tür.

## Karşıt cebir

$A^{\mathrm{op}}$ karşıt halkası (@def:lmod-opposite-ring) aynı skalerlerle $k$ üzerinde bir cebirdir. İki yanlı idealleri ve merkezi $A$'nınkilerle aynıdır, bu yüzden $A$ merkezî basit ise $A^{\mathrm{op}}$ de merkezî basittir.

::: proposition prop:csa-opposite (Merkezî basit bir cebir ve karşıtı) {lean="none: the proof rests on the simplicity of a tensor product with a central simple algebra, which is not in Lean yet"}
$A$, $k$ üzerinde merkezî basit olsun ve $\dim_k A = N$ olsun. $a \otimes b \mapsto (x \mapsto axb)$ ile tanımlanan $A \otimes A^{\mathrm{op}} \to \operatorname{End}_k(A)$ dönüşümü bir cebir izomorfizmasıdır. Yani $A \otimes A^{\mathrm{op}} \cong M_N(k)$ olur.
:::

::: proof
$f(a)$, $x \mapsto ax$ dönüşümü ve $g(b)$, $x \mapsto xb$ dönüşümü olsun. O zaman $f$, $A \to \operatorname{End}_k(A)$ homomorfizmasıdır. $g$ dönüşümü ise $A^{\mathrm{op}} \to \operatorname{End}_k(A)$ homomorfizmasıdır, çünkü $g(b)g(b')$, $x$'i $xb'b$'ye götürür; bu da $g(b'b)$'dir ve $b'b$, $A^{\mathrm{op}}$ içinde $b$ ile $b'$'nin çarpımıdır. Ayrıca $(ax)b = a(xb)$ olduğundan $f(a)g(b) = g(b)f(a)$ olur. Böylece @lem:csa-commuting $h$ dönüşümünü verir. Tanım kümesi @thm:csa-tensor gereğince basittir ve $\ker h$, $1$ içermeyen bir idealdir, bu yüzden $h$ birebirdir. İki tarafın boyutu $N^2$'dir.
:::

## Boyut bir karedir

::: proposition prop:csa-dimension-square (Boyut bir karedir) {lean="none: the proof needs the base change of a central simple algebra to an algebraic closure, a long argument that is not in Lean yet"}
$A$, $k$ üzerinde merkezî basit olsun. O zaman bir $n \geq 1$ tam sayısı için $\dim_k A = n^2$ olur. $\bar k$, $k$'nin bir cebirsel kapanışı ise $A \otimes \bar k \cong M_n(\bar k)$ olur.
:::

::: proof
@thm:aclo-existence gereğince bir $\bar k$ cebirsel kapanışı vardır. $A_{\bar k}$ cebiri $\bar k$ üzerinde merkezî basittir ve $\dim_{\bar k} A_{\bar k} = \dim_k A$ olur. Bir $D$ bölme halkası için $M_n(D)$ biçimindedir ve bu yüzden @thm:artw-matrix-simple gereğince yarı basittir. @cor:artw-closed gereğince $A_{\bar k} \cong M_{n_1}(\bar k) \times \dots \times M_{n_r}(\bar k)$ olur. $r \geq 2$ tane halkanın çarpımında $M_{n_1}(\bar k) \times 0 \times \dots \times 0$ ideali vardır, bu yüzden $r = 1$ ve $\dim_k A = n_1^2$ olur.
:::

$n = \sqrt{\dim_k A}$ tam sayısı $A$'nın derecesidir. Bir kuaterniyon cebirinin derecesi $2$'dir. @eq:csa-dim-mnd gereğince merkezî bir $D$ bölme cebirinin de boyutu bir $d^2$ karesidir ve $A = M_n(D)$ cebirinin derecesi $nd$'dir.

::: check chk:csa-central-simple
1. Üst üçgen $2 \times 2$ matrislerin cebiri $k$ üzerinde merkezî basit midir?
2. $(a, b)_k \otimes (c, d)_k$ cebirinin boyutu nedir ve merkezî basit midir?
3. $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{H}$ neden basittir?
:::
