---
title: Bir operatörde değerlendirme
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/02-minp-evaluation.md
source_hash: "3896752f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bundan sonra $V$, $F$ üzerinde sonlu boyutu $n \geq 1$ olan bir vektör uzayıdır ve $T$, $V$ üzerinde bir operatördür. Operatörleri toplayabilir, skalerlerle çarpabilir ve bileşkesini alabiliriz. Böylece $T$'yi bir polinomun içine koyabiliriz.

::: definition def:minp-evaluation (Operatörün polinomu)
$p(x) = a_0 + a_1 x + \dots + a_m x^m$, $F$ üzerinde bir polinom olsun. $T$ operatörü için şu operatöre
$$ p(T) = a_0 I + a_1 T + a_2 T^2 + \dots + a_m T^m $$
$p$ ile verilen **operatörün polinomu** (polynomial of the operator) denir. Burada $T^k$, $T$'nin kendisiyle $k$ kez bileşkesidir ve $T^0 = I$. $n \times n$ bir $A$ matrisi için $p(A)$ matrisi aynı biçimde tanımlanır.
:::

::: lean def:minp-evaluation
:::

Sabit terim $a_0$ olmaz, $a_0 I$ olur. Bölümün başındaki $A$ matrisi ve $p(x) = x^2 - 5x - 2$ için $p(A) = A^2 - 5A - 2I = 0$ olur. $[T]$, $T$'nin bir tabandaki matrisi ise $p(T)$'nin matrisi $p([T])$'dir, çünkü operatörlerin toplamı, skaler katları ve çarpımları, matrislerinde aynı işlemlere karşılık gelir.

::: proposition prop:minp-evaluation (Değerlendirme toplamları ve çarpımları korur)
$F$ üzerindeki $p$ ve $q$ polinomları ve bir $c$ skaleri için:
$$ (p + q)(T) = p(T) + q(T), \qquad (cp)(T) = c\,p(T), \qquad (pq)(T) = p(T)\,q(T). $$
Özel olarak $p(T)$ ile $q(T)$ değişmelidir.
:::

::: proof
İlk iki kural geçerlidir, çünkü $p + q$ ve $cp$ polinomlarının katsayıları $a_i + b_i$ ve $c a_i$'dir. Çarpım için, ilk iki kurala göre iki taraf da $p$'de ve $q$'da doğrusaldır. Bu yüzden $p = x^i$ ve $q = x^j$ için kontrol etmek yeter. Bu durumda iki taraf da $T^{i+j}$'dir. $pq = qp$ olduğundan $p(T) q(T) = (pq)(T) = (qp)(T) = q(T) p(T)$ buluruz.
:::

::: lean prop:minp-evaluation
:::

Önerme çarpanlara ayırmamıza izin verir. Örneğin $T^2 - 5T + 6I = (T - 2I)(T - 3I) = (T - 3I)(T - 2I)$ olur, tıpkı sayılarda olduğu gibi. Ama operatörler genel olarak değişmeli değildir: $S$ ve $T$ gibi iki operatör için $p(S, T)$ biçiminde bir ifadede böyle kurallar yoktur. İspat yalnızca tek bir operatörün kuvvetlerini kullanır ve bunlar değişmelidir.

::: corollary cor:minp-kernel-invariant (T'nin polinomlarının çekirdekleri)
Her $p$ polinomu için $\ker p(T)$ ve $\operatorname{im} p(T)$ alt uzayları, $T$ altında ve $T$ ile değişmeli olan her operatör altında değişmezdir.
:::

::: proof
$ST = TS$ ise $S$, $T$'nin her kuvvetiyle, dolayısıyla $p(T)$ ile değişmelidir. Bölüm 4'teki @prop:inv-commuting-eigenspaces gereğince bir operatör, değişmeli olduğu her operatörün çekirdeğini ve görüntüsünü korur.
:::

::: lean cor:minp-kernel-invariant
:::

$E_\lambda = \ker(T - \lambda I)$ özuzayı, $p = x - \lambda$ durumudur. Kitabın bu kesimindeki değişmez alt uzayların çoğu, $T$'nin polinomlarının çekirdekleridir.

## Özvektörler ve polinomlar

Bir özvektör üzerinde, $T$'nin bir polinomu bir sayı gibi davranır.

::: proposition prop:minp-eigen-poly (Özvektörler üzerinde polinomlar)
$Tv = \lambda v$ ise her $p$ polinomu için $p(T)v = p(\lambda) v$ olur.
:::

::: proof
Tümevarımla $T^k v = \lambda^k v$ olur: $T^{k+1} v = T(\lambda^k v) = \lambda^k Tv = \lambda^{k+1} v$. Sonra $p(T)v = \sum a_k T^k v = \sum a_k \lambda^k v = p(\lambda) v$ olur.
:::

::: lean prop:minp-eigen-poly
:::

Dolayısıyla $T$'nin, özdeğerleri $\lambda_1, \dots, \lambda_n$ olan $v_1, \dots, v_n$ özvektörlerinden oluşan bir tabanı varsa, $p(T)$'nin özvektörleri aynıdır ve özdeğerleri $p(\lambda_1), \dots, p(\lambda_n)$ olur (@fig:minp-functional-calculus). Matris biçiminde, $D$ köşegen olmak üzere $A = SDS^{-1}$ ise
$$ p(A) = S\,p(D)\,S^{-1}, \qquad p(D) = \operatorname{diag}(p(\lambda_1), \dots, p(\lambda_n)). $$
İlk eşitlik her tersinir $S$ ve her $D$ için geçerlidir, çünkü $(SDS^{-1})^k = SD^kS^{-1}$.

::: figure fig:minp-functional-calculus {fig=a2-minp-functional-calculus width=0.9}
$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ matrisinin özvektörleri $(1, 1)$ ve $(1, -1)$, özdeğerleri $3$ ve $1$'dir. $p(x) = x^2 - 3x + 1$ için $p(A)$ matrisinin özvektörleri aynıdır, özdeğerleri ise $p(3) = 1$ ve $p(1) = -1$'dir. Solda: bir çember ve $A$ altındaki görüntüsü. Sağda: aynı çember ve $p(A)$ altındaki görüntüsü.
:::

Aynısı üçgen matrisler için de geçerlidir. Üst üçgen matrislerin çarpımının köşegen elemanları, köşegen elemanlarının çarpımlarıdır. Dolayısıyla $A$ köşegeni $\lambda_1, \dots, \lambda_n$ olan bir üst üçgen matris ise $p(A)$, köşegeni $p(\lambda_1), \dots, p(\lambda_n)$ olan bir üst üçgen matristir. Bölüm 4'teki üçgen biçimle (@thm:inv-triangularization) bu, bir sonraki sonucu verir.

::: proposition prop:minp-spectral-mapping (p(T)'nin özdeğerleri) {lean="none: Mathlib has the spectral mapping theorem for polynomials over an algebraically closed field, but not the characteristic polynomial of p(T)"}
$T$'nin karakteristik polinomu $\chi_T = (x - \lambda_1) \cdots (x - \lambda_n)$ biçiminde parçalansın. O zaman $p(T)$'nin karakteristik polinomu $(x - p(\lambda_1)) \cdots (x - p(\lambda_n))$ olur. Özel olarak $p(T)$'nin özdeğerleri, $T$'nin $\lambda$ özdeğerleri için $p(\lambda)$ sayılarıdır.
:::

::: proof
$T$'nin matrisinin, köşegeni $\lambda_1, \dots, \lambda_n$ olan üst üçgen bir $A$ matrisi olduğu bir taban seçin. O zaman $p(A)$, köşegeni $p(\lambda_1), \dots, p(\lambda_n)$ olan bir üst üçgen matristir ve üçgen bir matrisin karakteristik polinomu, $x - a_{ii}$ çarpanlarının çarpımıdır.
:::

::: example ex:minp-nilpotent-shift (Türev ve kaydırma)
1. $D$, derecesi en çok $n - 1$ olan polinomların $\mathcal{P}_{n-1}$ uzayında türev olsun. Her türev dereceyi düşürür, bu yüzden $D^n = 0$ olur ama $D^{n-1} x^{n-1} = (n-1)!$ değeri $\mathbb{Q}$, $\mathbb{R}$ ya da $\mathbb{C}$ üzerinde $0$ değildir. Böylece $p = x^n$ için $p(D) = 0$ olur ve $k < n$ olan hiçbir $x^k$ polinomu için olmaz.
2. $N$, $F^n$ üzerinde $Ne_1 = 0$ ve $j \geq 2$ için $Ne_j = e_{j-1}$ olan kaydırma olsun. Matrisinin köşegeninin hemen üstünde birler vardır. O zaman $j > k$ için $N^k e_j = e_{j-k}$ olur, aksi hâlde $N^k e_j = 0$ olur. Dolayısıyla $N^n = 0$ ve $N^{n-1} e_n = e_1 \neq 0$.
:::

::: check chk:minp-evaluation
$A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ ve $p(x) = x^2 - 3x$ olsun. $p(A)$'yı iki yolla hesaplayın: $A^2$'den ve $A(A - 3I)$ olarak.
:::
