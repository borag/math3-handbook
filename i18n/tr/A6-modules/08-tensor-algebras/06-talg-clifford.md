---
title: Clifford cebirleri
source: content/A6-modules/08-tensor-algebras/06-talg-clifford.md
source_hash: "4f317267"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Karesi bir forma eşit olan elemanlar

Clifford, $v^2$ ifadesini $v$'ye bağlı bir sayıya eşitledi [@clifford1878]. Bu kısımda $V$, $F$ cismi üzerinde $n$ boyutlu bir vektör uzayıdır. Üzerinde bir kuadratik form $q$ (@def:form-quadratic-field) ve $B_q(u, v) = q(u + v) - q(u) - q(v)$ vardır.

::: definition def:talg-clifford-algebra (Clifford cebiri)
$(V, q)$ çiftinin **Clifford cebiri** (Clifford algebra) $\operatorname{Cl}(V, q) = T(V)/J_q$ cebiridir. Burada $J_q$, $v \in V$ için $v \otimes v - q(v) \cdot 1$ elemanlarının ürettiği idealdir. Yani $\operatorname{Cl}(V, q)$ içinde $v^2 = q(v)$ olur.
:::

::: lean def:talg-clifford-algebra
:::

$(u + v)^2 = q(u + v)$ eşitliğini açarsak şu kuralı elde ederiz:
$$ uv + vu = B_q(u, v) \qquad (u, v \in V) . $$ {#eq:talg-clifford-rule}
$q = 0$ için $\Lambda(V)$ çıkar. $q \neq 0$ için $J_q$ idealinin üreteçleri homojen değildir, bu yüzden $\operatorname{Cl}(V, q)$ dereceye göre derecelendirilmiş değildir. @thm:talg-universal gereğince, $f(v)^2 = q(v) \cdot 1$ koşulunu sağlayan ve bir $F$-cebirine giden doğrusal dönüşüm $f: V \to A$, tek bir $\operatorname{Cl}(V, q) \to A$ homomorfizmasına genişler. $V = \mathbb{R}$ ve $q(x) = -x^2$ için $T(\mathbb{R}) = \mathbb{R}[x]$ içinde $J_q = (x^2 + 1)$ olur. Bu yüzden $\operatorname{Cl}(\mathbb{R}, -x^2) \cong \mathbb{C}$ elde edilir (@ex:rquo-reals-mod-x2).

## Kuaterniyonlar

::: proposition prop:talg-clifford-quaternions (Clifford cebiri olarak kuaterniyonlar)
$\mathbb{R}^2$ üzerinde $q(x, y) = -x^2 - y^2$ olsun. $e_1 \mapsto i$, $e_2 \mapsto j$ dönüşümü, $e_1 e_2 \mapsto k$ olacak biçimde bir $\operatorname{Cl}(\mathbb{R}^2, q) \cong \mathbb{H}$ izomorfizmasına genişler.
:::

::: proof
Burada $e_1^2 = e_2^2 = -1$ ve $B_q(e_1, e_2) = q(1, 1) + 2 = 0$ olur, dolayısıyla $e_2 e_1 = -e_1 e_2$ elde ederiz. Böylece $1$, $e_1$, $e_2$, $e_1 e_2$ cebiri gerer ve boyut en çok $4$'tür.

$f(a, b) = ai + bj \in \mathbb{H}$ olsun. @eq:rng-hamilton-rules gereğince şu eşitlik vardır:
$$ f(a, b)^2 = a^2 i^2 + ab(ij + ji) + b^2 j^2 = -a^2 - b^2 = q(a, b) . $$
Böylece $f$, $\Phi(e_1 e_2) = k$ olan bir $\Phi: \operatorname{Cl}(\mathbb{R}^2, q) \to \mathbb{H}$ dönüşümüne genişler. $\Phi$, boyutu $4$ olan $\mathbb{H}$ üzerine örtendir, dolayısıyla bir izomorfizmadır.
:::

::: lean prop:talg-clifford-quaternions
:::

@fig:talg-clifford iki tabloyu karşılaştırıyor. Soldaki tablo Hamilton'ın hiçbir kuralını kullanmaz: örneğin $(e_1 e_2)^2 = -e_1 e_1 e_2 e_2 = -1$.

::: figure fig:talg-clifford {fig=a6-talg-clifford width=0.95}
(a) $\operatorname{Cl}(\mathbb{R}^2, -x^2 - y^2)$ içindeki çarpımlar, satır çarpı sütun, $e_{12} = e_1 e_2$. (b) $\mathbb{H}$ içindeki çarpımlar. $e_1 \mapsto i$, $e_2 \mapsto j$ altında bu iki tablo örtüşür.
:::

## Boyut

$e_1, \dots, e_n$ bir ortogonal taban olsun, yani $i \neq j$ için $B_q(e_i, e_j) = 0$ ve $a_i = q(e_i)$ alalım. $S = \{s_1 < \dots < s_k\}$ için $e_S = e_{s_1} \cdots e_{s_k}$ yazalım. $e_S e_T$ çarpımını @ex:talg-lambda-r3 içindeki gibi sıralarız. Bu kez her $e_i e_i$ yerine $a_i$ gelir:
$$ e_S \, e_T = (-1)^{N(S, T)} \Big( \prod_{i \in S \cap T} a_i \Big) e_{S \triangle T} , $$ {#eq:talg-blade}
Burada $S \triangle T$, $S$ ile $T$'nin yalnızca birinde bulunan elemanları içerir.

::: theorem thm:talg-clifford-dimension (Clifford cebirinin bir tabanı)
$e_1, \dots, e_n$, $(V, q)$ için bir ortogonal taban olsun. O zaman $\{1, \dots, n\}$ kümesinin alt kümeleri $S$ için $2^n$ tane $e_S$ çarpımı $\operatorname{Cl}(V, q)$ için bir taban oluşturur. $F$ içinde $1 + 1 \neq 0$ ise her $(V, q)$ çiftinin bir ortogonal tabanı vardır, dolayısıyla $\dim \operatorname{Cl}(V, q) = 2^{\dim V}$ olur.
:::

::: proof
@eq:talg-blade gereğince $e_S$ elemanları cebiri gerer. Bağımsızlık için cebiri $\Lambda(V)$ üzerinde etki ettirelim ve @thm:talg-exterior-basis içindeki $e_S$ tabanını kullanalım. $c_i$, $\Lambda(V)$ üzerinde şu kuralla tanımlanan doğrusal dönüşüm olsun:
$$ c_i(e_S) = (-1)^{|\{s \in S : s < i\}|} \, b \, e_{S \triangle \{i\}} , \qquad b = a_i \text{ şu durumda: } i \in S , \quad b = 1 \text{ şu durumda: } i \notin S . $$
$c_i^2$ içinde işaret iki kez, $a_i$ bir kez görünür, dolayısıyla $c_i^2 = a_i$ olur. $i < j$ için $c_i$ önce etki ettiğinde $c_j$'nin işareti $i$'yi sayar, $c_i$'nin işareti ise $j$'yi hiç saymaz. Bu yüzden $c_i c_j = -c_j c_i$ olur. Böylece $f(\sum_i x_i e_i) = \sum_i x_i c_i$ için şu eşitlik vardır:
$$ f(v)^2 = \sum_i a_i x_i^2 + \sum_{i < j} x_i x_j (c_i c_j + c_j c_i) = q(v) . $$
Dolayısıyla $f$, bir $\Phi: \operatorname{Cl}(V, q) \to \operatorname{End}(\Lambda(V))$ dönüşümüne genişler. Her $c_{s_l}$, $e_{\{s_{l+1}, \dots, s_k\}}$ üzerine $+1$ işaretiyle ve hiçbir $a_i$ çarpanı olmadan etki eder, yani $\Phi(e_S)(1) = e_S$ olur. Böylece $\operatorname{Cl}(V, q)$ içindeki bir $\sum_S \lambda_S e_S = 0$ bağıntısı aynı bağıntıyı $\Lambda(V)$ içinde de verir ve her $\lambda_S = 0$ olur. $1 + 1 \neq 0$ ise @thm:form-orthogonal-basis bir ortogonal taban verir.
:::

::: lean thm:talg-clifford-dimension
:::

$\mathbb{R}^2$ üzerinde $q = x^2 + y^2$ için $e_1^2 = e_2^2 = 1$ ve $e_{12}^2 = -1$ olur. Ayrıca $\operatorname{Cl}(\mathbb{R}^2, q) \cong M_2(\mathbb{R})$ elde edilir, burada $e_1 \mapsto \operatorname{diag}(1, -1)$ ve $e_2 \mapsto E_{12} + E_{21}$ olur.

## Bıçaklarla hesap

$e_S$ çarpımlarına bıçak denir.

::: algorithm alg:talg-clifford (İki bıçağın çarpımı) {lean="none: the proof needs the basis of products of generators of a Clifford algebra, which is not in Lean yet"}
Girdi: $a_1, \dots, a_n$ ve $\{1, \dots, n\}$ kümesinin iki alt kümesi $S$, $T$. Çıktı: $\sum_i a_i x_i^2$ formunun Clifford cebirinde $e_S e_T = c\, e_{S \triangle T}$ olacak biçimde $c$.

1. $c \gets 1$
2. her $i \in T$ için:
3. $\quad$ $S$'nin $i$'den büyük elemanlarının sayısı tek sayıysa $c \gets -c$ yapın
4. $\quad$ $i \in S$ ise $c \gets a_i c$ yapın
5. $c$ ile $S \triangle T$'yi döndürün
:::

3\. adım, $N(S, T)$ çiftlerinden $i$'yi içerenleri sayar. 4. adım ise $S \cap T$ üzerindeki çarpımı oluşturur. `examples/A6/algebras` içindeki `BladeMul` fonksiyonu bir kümeyi bit maskesi olarak saklar. Testleri, @fig:talg-clifford içindeki $16$ hücrenin hepsini ve @exr:talg-clifford1878 alıştırmasını kontrol eder.

```go file=examples/A6/algebras/algebras.go region=blade
c := int64(1)
for i := range q {
    if t>>uint(i)&1 == 0 {
        continue
    }
    if bits.OnesCount(s>>uint(i+1))%2 == 1 {
        c = -c // e_i moves left past an odd number of e_a with a > i
    }
    if s>>uint(i)&1 == 1 {
        c *= q[i] // e_i meets e_i, and e_i e_i = q_i
    }
}
return c, s ^ t
```

::: check chk:talg-clifford
1. $\operatorname{Cl}(\mathbb{R}^3, -x^2 - y^2 - z^2)$ içinde @eq:talg-blade ile $e_{12} e_{23}$ ve $e_{123}^2$ değerlerini hesaplayın.
2. $\operatorname{Cl}(\mathbb{R}^2, x^2 + y^2)$ içinde $(1 + e_1)^2 = 2(1 + e_1)$ olduğunu gösterin. $1 + e_1$ tersinir eleman mıdır?
3. $F^2$ üzerinde $q(x, y) = xy$ olsun. $\operatorname{Cl}(F^2, q)$ içinde $e_1^2$, $e_2^2$ ve $e_1 e_2 + e_2 e_1$ değerlerini bulun.
:::
