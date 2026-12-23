---
title: Rasyonel kanonik biçim
source: content/A2-advanced-linear-algebra/07-rational-form/05-rcf-rational-form.md
source_hash: "bb4fdb0f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi değişmez çarpanların benzerliği belirlediğini ispatlayacağız. İspat, $V_A$ modülünü $xI - A$ matrisinden okur. $n$ polinomdan oluşan sütunların $F[x]^n$ uzayı, $F[x]$ üzerinde bir modüldür. Bir polinomun bir sütunla çarpımı eleman eleman hesaplanır. Bu uzay, $x^k e_i$ tabanıyla $F$ üzerinde sonsuz boyutlu bir vektör uzayıdır.

::: lemma lem:rcf-presentation ($V_A$ için bir sunum) {lean="none: Mathlib has the module over F[x] given by an operator, but not this presentation by the matrix x I minus A"}
$A$, $F$ üzerinde $n \times n$ bir matris olsun ve $\varphi: F[x]^n \to F^n$ dönüşümünü şöyle tanımlayın:
$$ \varphi(f_1, \dots, f_n) = f_1(A) e_1 + \dots + f_n(A) e_n . $$
O zaman $\varphi$ doğrusal ve örtendir, $\varphi(x f) = A \varphi(f)$ olur ve $\varphi$'nin çekirdeği $(xI - A) F[x]^n$ kümesidir. Bu küme, $g$ elemanı $F[x]^n$ içinde olmak üzere $(xI - A) g$ sütunlarının kümesidir. Dolayısıyla $V_A$, bir modül olarak $F[x]^n / (xI - A) F[x]^n$ bölüm modülüne izomorftur.
:::

::: proof
Doğrusallık ve $\varphi(xf) = A\varphi(f)$ açıktır, sabit sütunlar da $F^n$ üzerine gider. $xI - A$ matrisinin $j$. sütunu $x e_j - \sum_i a_{ij} e_i$ olur ve $\varphi$ onu $A e_j - \sum_i a_{ij} e_i = 0$ değerine götürür. $\varphi(xf) = A\varphi(f)$ olduğundan $\varphi$, bu sütunların her polinom katını da sıfırlar. Böylece $(xI - A)F[x]^n \subseteq \ker \varphi$ olur.

Ters yön için $K = (xI - A)F[x]^n$ olsun. $K$'ya göre denklikte $x e_j$ yerine $\sum_i a_{ij} e_i$ sabit sütununu koyabiliriz. Bunu en yüksek dereceli terim üzerinde tekrarlayın. O zaman her $f$, $K$'ya göre bir $c$ sabit sütununa denktir ve $\varphi(f) = \varphi(c) = c$ olur. Dolayısıyla $\varphi(f) = 0$ ise $c = 0$ olur ve $f$, $K$ içinde yer alır. Birinci izomorfizma teoremi (@thm:quo-first-isomorphism) izomorfizmayı verir. Bu izomorfizma $x$ ile uyumludur, çünkü $\varphi$ öyledir.
:::

Böylece $xI - A$ matrisi modülü tanımlar: $F[x]^n$ üreteçleri $e_1, \dots, e_n$ verir, $xI - A$ matrisinin sütunları da bunlar arasındaki bağıntıları verir. Elemanter işlemler üreteçleri ve bağıntıları değiştirir ama modülü değiştirmez.

::: definition def:rcf-rational-form (Rasyonel kanonik biçim)
$d_1, \dots, d_s$ derecesi en az $1$ olan monik polinomlar ve $d_1 \mid d_2 \mid \dots \mid d_s$ olmak üzere, $C(d_1) \oplus C(d_2) \oplus \dots \oplus C(d_s)$ biçimindeki bir matrise **rasyonel kanonik biçim**de (rational canonical form) denir.
:::

::: lean def:rcf-rational-form
:::

::: theorem thm:rcf-rational-form (Rasyonel kanonik biçim) {lean="none: Mathlib has the structure theorem for finitely generated torsion modules over a principal ideal domain, but not the invariant factors of a matrix or the rational canonical form"}
$A$, $F$ üzerinde $n \times n$ bir matris olsun ve değişmez çarpanları $d_1 \mid \dots \mid d_s$ olsun. O zaman $A$, $C(d_1) \oplus \dots \oplus C(d_s)$ matrisine benzerdir ve rasyonel kanonik biçimde olan başka hiçbir matrise benzer değildir. Ayrıca $m_A = d_s$ ve $\chi_A = d_1 \cdots d_s$ olur.
:::

::: proof
$P(xI - A)Q = D = \operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ olsun. $f \mapsto Pf$ dönüşümü, tersi $f \mapsto P^{-1} f$ olan, $F[x]^n$'nin kendi üzerine bir modül izomorfizmasıdır. Bu dönüşüm $(xI - A)F[x]^n$ kümesini $P(xI - A)F[x]^n = P(xI - A)Q F[x]^n = D F[x]^n$ kümesi üzerine götürür, çünkü $Q$, $F[x]^n$'yi kendi üzerine götürür. Böylece @lem:rcf-presentation gereğince şu izomorfizma vardır:
$$ V_A \cong F[x]^n / D F[x]^n . $$
$Dg$ sütunları, $i$. elemanı $D$'nin $i$. köşegen elemanının katı olan sütunlardır. Dolayısıyla bölüm modülü, eleman eleman $F[x]/(1) = 0$ ve $F[x]/(d_i)$ bölüm modüllerinin direkt toplamına ayrışır. @prop:quo-polys-mod-p gereğince $F[x]/(d_i)$, $k = \deg d_i$ olmak üzere $1, x, \dots, x^{k-1}$ tabanına sahiptir. $x$ ile çarpma her taban vektörünü bir sonrakine götürür ve $x^{k-1}$'i $x^k$'ya götürür. $x^k$, $d_i$ modülünde $-a_0 - a_1 x - \dots - a_{k-1} x^{k-1}$'e eşittir. Dolayısıyla matrisi $C(d_i)$ olur ve şunu elde ederiz:
$$ V_A \cong V_{C(d_1)} \oplus \dots \oplus V_{C(d_s)} = V_R, \qquad R = C(d_1) \oplus \dots \oplus C(d_s). $$
@prop:rcf-dictionary içindeki madde 3 gereğince $A$, $R$'ye benzerdir.

$A$ ayrıca rasyonel kanonik biçimdeki $C(e_1) \oplus \dots \oplus C(e_t)$ matrisine de benzerse, @prop:rcf-similar-same ve @prop:rcf-block-companion gereğince $A$'nın değişmez çarpanları $e_1, \dots, e_t$ olur. Dolayısıyla $t = s$ ve $e_i = d_i$ olur.

Çarpım formülü @eq:rcf-product eşitliğidir. Bir blok köşegen matrisin minimal polinomu, bloklarının minimal polinomlarının EKOK'udur. @thm:rcf-cyclic-companion gereğince bloklarda $m = d_i$ olur. $d_1 \mid \dots \mid d_s$ polinomlarının EKOK'u $d_s$'dir.
:::

Böylece değişmez çarpanlar, benzerlik için tam bir değişmezler listesidir ve rasyonel kanonik biçim, her benzerlik sınıfında seçilmiş tek bir matristir.

::: theorem thm:rcf-similarity (Benzerlik testi) {lean="none: Mathlib has no invariant factors of a matrix and no rational canonical form"}
$F$ üzerinde $n \times n$ türünde $A$ ve $B$ matrisleri için şunlar denktir:

1. $A$ ve $B$ benzerdir;
2. $F[x]$ üzerinde $xI - A \approx xI - B$;
3. $A$ ile $B$'nin değişmez çarpanları aynıdır;
4. $A$ ile $B$'nin rasyonel kanonik biçimleri aynıdır.
:::

::: proof
@prop:rcf-similar-same gereğince 1'den 2 çıkar. Smith biçiminin tekliği gereğince 2'den 3, tanım gereğince de 3'ten 4 çıkar. 4 doğruysa $A$ ve $B$ aynı matrise benzerdir, dolayısıyla birbirlerine benzerdir (A1, @prop:similar-equivalence).
:::

::: corollary cor:rcf-cyclic-test (Devirli operatörler) {lean="none: Mathlib has no invariant factors of an operator, and the proof needs the rational canonical form"}
Bir $T$ operatörü, ancak ve ancak $m_T = \chi_T$ ise, yani $T$'nin tek bir değişmez çarpanı varsa devirlidir.
:::

::: proof
$T$'nin tek bir $d_1$ değişmez çarpanı varsa, $T$'nin bir tabanda matrisi $C(d_1)$ olur, dolayısıyla o tabanın $e_1$ vektörü bir devirli vektördür. $T$ devirliyse @thm:rcf-cyclic-companion gereğince $m_T = \chi_T$ olur. $m_T = \chi_T$ ise $d_s = d_1 \cdots d_s$ olur, dolayısıyla $s = 1$ olur.
:::

::: example ex:rcf-rational-jordan (Bir rasyonel kanonik biçim)
$J = J_2(2) \oplus J_1(2)$ matrisinin değişmez çarpanları $x - 2$ ve $(x - 2)^2 = x^2 - 4x + 4$'tür (@ex:rcf-invariant-jordan). Böylece şu benzerlik elde edilir:
$$ J \sim C(x - 2) \oplus C(x^2 - 4x + 4) = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & -4 \\ 0 & 1 & 4 \end{bmatrix}. $$
Bu matris devirli değildir: $m_J = (x - 2)^2$ ve $\chi_J = (x - 2)^3$.
:::

Smith biçimi elde edildikten sonra algoritmalar kısadır. Rasyonel kanonik biçim, değişmez çarpanların eşlik matrislerini köşegene yerleştirir.

::: algorithm alg:rcf-rational-form (Rasyonel kanonik biçim)
1. @alg:rcf-smith ile $xI - A$ matrisinin Smith biçimini hesaplayın
2. derecesi en az $1$ olan köşegen elemanları tutun: bunlar değişmez çarpanlardır
3. bunların eşlik matrislerinden oluşan blok köşegen matrisi döndürün
:::

```go file=examples/A2/smith/smith.go region=rational
var blocks []minpoly.Matrix
for _, f := range InvariantFactors(a) {
    blocks = append(blocks, Companion(f))
}
return BlockDiagonal(blocks)
```

Benzerlik testi iki polinom listesini karşılaştırır. $B = SAS^{-1}$ koşulunu sağlayan bir $S$ matrisini hiçbir zaman bulmaz. Böyle bir matris bulmak için, @ex:rcf-cyclic-three içindeki gibi devirli vektörlerden $S_A^{-1} A S_A = R = S_B^{-1} B S_B$ olacak biçimde $S_A$ ve $S_B$ matrislerini hesaplayın. Sonra $S = S_B S_A^{-1}$ olur.

::: algorithm alg:rcf-similarity-test (Benzerlik testi)
1. boyutlar farklıysa yanlış döndürün
2. $A$ ve $B$ matrislerinin değişmez çarpanlarını hesaplayın
3. iki liste eşitse doğru, değilse yanlış döndürün
:::

```go file=examples/A2/smith/smith.go region=similar
if len(a) != len(b) {
    return false
}
fa, fb := InvariantFactors(a), InvariantFactors(b)
if len(fa) != len(fb) {
    return false
}
for i := range fa {
    if !poly.Equal(fa[i], fb[i]) {
        return false
    }
}
return true
```

::: pitfall pit:rcf-same-min-char (Aynı m ve aynı chi yetmez)
$n \leq 3$ için $m_A$ ve $\chi_A$ değişmez çarpanları belirler, dolayısıyla benzerliği de belirler. $n = 4$'ten itibaren belirlemezler. $J_2(0) \oplus J_2(0)$ ve $J_2(0) \oplus J_1(0) \oplus J_1(0)$ matrislerinin ikisinde de $m = x^2$ ve $\chi = x^4$ olur. Değişmez çarpanları ise $x^2, x^2$ ve $x, x, x^2$'dir.
:::

::: check chk:rcf-rational-form
$\operatorname{diag}(1, 1, 2)$ matrisinin değişmez çarpanlarını ve rasyonel kanonik biçimini bulun. Matris devirli midir?
:::
