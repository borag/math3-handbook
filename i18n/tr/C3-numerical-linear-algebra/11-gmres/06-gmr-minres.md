---
title: Simetrik belirsiz sistemler
source: content/C3-numerical-linear-algebra/11-gmres/06-gmr-minres.md
source_hash: "b1b35cc6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eşlenik gradyan yöntemi simetrik pozitif tanımlı bir matris ister. Hem pozitif hem negatif özdeğerleri olan simetrik bir matris için yaklaşık çözümü var olmayabilir, çünkü $T_k$ tekil olabilir. GMRES çalışır ve simetrik bir matris için kısa bir indirgeme bağıntısına sahiptir.

## MINRES

$A$ simetrik olsun. O zaman $H_k = V_k^{\mathsf T} A V_k$ simetrik ve Hessenberg'dir, yani Lanczos sürecinin (@def:arn-lanczos) üç köşegenli matrisi $T_k$'dir. Arnoldi bağıntısı $A V_k = V_{k + 1} \tilde{T}_k$ olur. Burada $\tilde{T}_k$, $T_k$ matrisine $\beta_k e_k^{\mathsf T}$ satırı eklenerek elde edilir. $\tilde{T}_k$ matrisinin her sütununda en çok üç eleman vardır. Bu yüzden dönmelerden sonra üçgen $R_k$ matrisinde yalnızca köşegen ve onun üstündeki iki köşegen kalır.

::: definition def:gmr-minres (MINRES) {lean="none: an informal definition of an algorithm by reference to GMRES, the Lanczos process and an update in pseudocode"}
Simetrik bir matris için, Arnoldi yerine Lanczos süreciyle ve aşağıdaki güncellemeyle yapılan GMRES'e **MINRES** denir.
:::

$D_k = V_k R_k^{-1}$ olsun ve sütunları $d_1, \dots, d_k$ olsun. O zaman $D_k R_k = V_k$ olur. $R_k$ üç köşegenli olduğu için bu eşitliğin $j$. sütunu şunu verir:
$$ d_j = \bigl( v_j - r_{j - 1, j} \, d_{j - 1} - r_{j - 2, j} \, d_{j - 2} \bigr) / r_{jj} . $$ {#eq:gmr-minres-d}
$g_1, \dots, g_{k - 1}$ elemanları $k$. adımda değişmez (@prop:gmr-givens-residual). Dolayısıyla $x_k = x_0 + D_k g = x_{k - 1} + g_k d_k$ olur.

::: algorithm alg:gmr-minres (MINRES)
1. $\gamma_1 \leftarrow \lVert r_0 \rVert$, $v_1 \leftarrow r_0 / \gamma_1$, $d_0 = d_{-1} \leftarrow 0$
2. $k = 1, 2, \dots$ için:
3. | bir Lanczos adımı yapın: $\alpha_k$, $\beta_k$, $v_{k + 1}$
4. | $G_{k - 2}$ ve $G_{k - 1}$ matrislerini $(\beta_{k - 1}, \alpha_k, \beta_k)$ sütununa uygulayın; $\beta_k$'yi sıfırlayan $G_k$'yi seçin
5. | $d_k$'yi @eq:gmr-minres-d ile bulun; $\ x_k \leftarrow x_{k - 1} + c_k \gamma_k d_k$; $\ \gamma_{k + 1} \leftarrow -s_k \gamma_k$
6. | $\lvert \gamma_{k + 1} \rvert \le \mathrm{tol} \cdot \lVert b \rVert$ ise durun
:::

Bir adım bir çarpıma ve yaklaşık $15 n$ işleme mal olur. MINRES birkaç vektör saklar (yaklaşık yedi). Kesin aritmetikte yaklaşık çözümleri GMRES'inkilerle aynıdır. `TestMINRES` Go testi iki artık eğrisini $10^{-12}$ düzeyinde eşit bulur. MINRES, Paige ve Saunders'a aittir [@paige1975].

## İki aralık

Simetrik $A$ için @thm:gmr-diagonalizable, $\kappa(X) = 1$ ile geçerlidir. Bu yüzden problem, özdeğerler üzerinde polinom yaklaşımına iner. Özdeğerler, $0 < a < b$ olmak üzere $[-b, -a] \cup [a, b]$ içinde olsun ve $\kappa = b / a$ olsun. $T_k$ Lanczos matrisi olduğu için, $l$ dereceli Chebyshev polinomunu $C_l$ ile yazalım (@def:bap-chebyshev-t).

::: proposition prop:gmr-minres-intervals (İki aralıkta MINRES) {lean="none: the bound needs the eigenvalue bound, thm:gmr-diagonalizable, and a polynomial of the Chebyshev problem on two intervals, and neither is stated here"}
Simetrik $A$ matrisinin özdeğerleri $[-b, -a] \cup [a, b]$ içindeyse
$$ \frac{\lVert r_k \rVert}{\lVert r_0 \rVert} \le 2 \Bigl( \frac{\kappa - 1}{\kappa + 1} \Bigr)^{\lfloor k / 2 \rfloor} . $$ {#eq:gmr-two-intervals}
:::

::: proof
$l = \lfloor k / 2 \rfloor$ ve $t_0 = (b^2 + a^2) / (b^2 - a^2)$ olsun. Şu polinom
$$ q(x) = \frac{C_l \bigl( (b^2 + a^2 - 2 x^2) / (b^2 - a^2) \bigr)}{C_l(t_0)} $$
$2 l \le k$ dereceli ve $q(0) = 1$'dir, yani $q \in \mathcal{P}_k^0$ olur. $a^2 \le x^2 \le b^2$ için $C_l$'nin argümanı $[-1, 1]$ içinde kalır, dolayısıyla $\lvert q(x) \rvert \le 1 / C_l(t_0)$ olur. @eq:bap-chebyshev-outside gereğince $C_l(t_0) \ge \frac12 \bigl( t_0 + \sqrt{t_0^2 - 1} \bigr)^l$ ve
$$ t_0 + \sqrt{t_0^2 - 1} = \frac{\kappa^2 + 1 + 2 \kappa}{\kappa^2 - 1} = \frac{\kappa + 1}{\kappa - 1} . $$
Şimdi @thm:gmr-diagonalizable sonucunu $\kappa(X) = 1$ ile kullanın.
:::

$x \mapsto x^2$ dönüşümü iki aralığı da, koşul sayısı $\kappa^2$ olan $[a^2, b^2]$ aralığına gönderir. Yani iki aralıkta atılan iki adım, koşul sayısı $\kappa^2$ olan tek bir aralıkta atılan bir adımın kazandığını kazandırır. Özdeğerleri $[a, b]$ içinde olan pozitif tanımlı bir matris için adım başına hız $(\sqrt{\kappa} - 1) / (\sqrt{\kappa} + 1)$'dir. İki aralıkta bu hız yaklaşık $((\kappa - 1) / (\kappa + 1))^{1/2}$ olur; yakınsama çok daha yavaştır. Aynı uzunlukta iki aralık için, yani $\alpha < \beta < 0 < \gamma < \delta$ olmak üzere $[\alpha, \beta] \cup [\gamma, \delta]$ için, aynı fikir şu sınırı verir [@greenbaum1997]:
$$ 2 \Bigl( \frac{\sqrt{\lvert \alpha \delta \rvert} - \sqrt{\lvert \beta \gamma \rvert}}{\sqrt{\lvert \alpha \delta \rvert} + \sqrt{\lvert \beta \gamma \rvert}} \Bigr)^{\lfloor k / 2 \rfloor} . $$

@fig:gmr-minres-intervals, sınırın $2 (1/3)^{\lfloor k / 2 \rfloor}$ olduğu $a = 1$, $b = 2$ durumunu gösteriyor. Artık sınırı yakından izler ve numarası tek olan adımlarda yerinden oynamaz. Spektrum 0'a göre simetriktir ve $r_0$, $\pm \lambda$ üzerinde eşit ağırlıklara sahiptir. Bu yüzden bir polinomun çift kısmı $(p(x) + p(-x))/2$ polinomun kendisi kadar iyidir. MINRES, artığı $10^{-6}$ katına indirmek için 26 adım ister. $[1, 2]$ üzerinde 8 adım yeter.

::: figure fig:gmr-minres-intervals {fig=c3-gmr-minres-intervals width=0.9}
$[-2, -1]$ ve $[1, 2]$ aralıklarının her birinde eşit aralıklı 100 özdeğeri olan köşegen bir matriste MINRES. (a) İspattaki $q$ polinomu, $k = 6$ için. (b) Artıklar, $2 (1/3)^{\lfloor k / 2 \rfloor}$ sınırı ve $[1, 2]$ içindeki 200 özdeğer üzerinde MINRES.
:::

::: check chk:gmr-minres
1. $A$ simetrik olduğunda $H_k$ neden üç köşegenlidir?
2. MINRES neden yalnızca birkaç vektör saklamak zorundadır?
3. 0'ın iki yanında olan bir spektrum, neden tek yanında olandan daha zordur?
:::
