---
title: Sıfır olmayan bir değer
source: content/T8-diophantine-approximation/07-siegels-lemma/05-dsie-wronskian.md
source_hash: "44d064e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Thue'nun planının üçüncü adımı başarısız olabilir. @ex:dsie-cube-root içindeki $P = 2x^3 + 2 - 3x^2y$ polinomunu ve bu bölümün ilk iki kesrini alın. Newton yöntemi $\frac54$'i $\frac{63}{50}$'e gönderdiğinden
$$ P\bigl(\tfrac54, \tfrac{63}{50}\bigr) = 0 . $$
Demek ki iki iyi kesir $P = 0$ eğrisi üzerinde bulunabilir. $x$'e göre türev yardımcı olur. $\partial_{10}P = 6x(x - y)$ olur ve bu noktadaki değeri $-\frac3{40}$'tür. @fig:dsie-wronskian, $\alpha$ yakınında ne olduğunu gösteriyor.

::: figure fig:dsie-wronskian {fig=t8-dsie-wronskian width=0.85}
$P = 2x^3 + 2 - 3x^2y$ için iki grafik. Kesikli çizilen $P(x, \alpha)$ polinomunun $\alpha = \sqrt[3]{2}$ noktasında çift katlı bir sıfırı vardır. $P(x, \frac{63}{50})$ polinomunun bunun yakınında iki basit sıfırı vardır ve bunlardan biri $\frac54$'tir. Düşey ölçek büyütülmüştür.
:::

$P$'yi yalnızca Siegel lemmasından biliyoruz. Biri sıfırdan farklı olana kadar kaç türeve ihtiyacımız var? Cevap şu determinanttan gelir:
$$ W = P_0P_1' - P_0'P_1 . $$ {#eq:dsie-wronskian}
Bu, $P_0$ ile $P_1$'in *Wronskiyen*idir. $y$'yi içermez ve sabitlenmiş bir tam sayı katsayılı polinom olarak, paydası büyük olan bir kesirde yüksek mertebeden sıfır olamaz.

::: lemma lem:dsie-determinant (Determinant) {lean="none: Mathlib has Polynomial.wronskian, but not this bound for its coefficients"}
$P_0$, $P_1$, $k$ ve $c$, @prop:dsie-thue-polynomial içindeki gibi olsun. O hâlde $W \in \mathbb{Z}[x]$ polinomu $0$ değildir ve $H(W) \leq c^{3m}$ olur.
:::

::: proof
Özellik 4 gereğince $P_1 \neq 0$ olur. $W = 0$ ise $P_0/P_1$'in türevi $-W/P_1^2 = 0$ olur. Demek ki bu bir rasyonel sabittir ve bu, özellik 4 ile çelişir.

$W$ içinde $x^l$'nin katsayısı, $i + i' = l + 1$ olan ikililer üzerinden $\sum(i' - i)g_ih_{i'}$ toplamıdır. Böyle en çok $k + 1$ ikili vardır ve $\lvert i' - i\rvert \leq k$ olur. $k + 1 \leq nm \leq 2^{nm}$ olduğundan şunu elde ederiz:
$$ H(W) \leq (k+1)k\,c^{2m} \leq 4^{nm}c^{2m} \leq c^{3m} , $$
çünkü $c \geq 8^n$.
:::

::: lemma lem:dsie-nonvanishing (Sıfır olmayan bir türev) {lean="none: Mathlib has Gauss's lemma and Polynomial.wronskian, but no auxiliary polynomials in two variables"}
$P = P_0 - yP_1$ ve $c$, @prop:dsie-thue-polynomial içindeki gibi olsun. $p_1/q_1$, $q_1 \geq 2$ olan en sade biçimde bir kesir, $p_2/q_2$ de herhangi bir kesir olsun. O hâlde şu koşulları sağlayan bir $j$ tam sayısı vardır:
$$ 0 \leq j \leq 1 + \frac{3\log c}{\log q_1}\,m \qquad\text{ve}\qquad \partial_{j0}P\Bigl(\frac{p_1}{q_1}, \frac{p_2}{q_2}\Bigr) \neq 0 . $$ {#eq:dsie-order}
:::

::: proof
*$W$'nin mertebesi.* $t \geq 0$, $W$'nin $p_1/q_1$ noktasındaki sıfırının mertebesi olsun. O hâlde $(q_1x - p_1)^t$, $\mathbb{Q}[x]$ içinde $W$'yi böler. $q_1x - p_1$ polinomu ilkeldir ve Gauss lemması (A4, @thm:pring-gauss-lemma) gereğince kuvveti de ilkeldir. Dolayısıyla $(q_1x - p_1)^t$, $\mathbb{Z}[x]$ içinde $W$'yi böler (@lem:pring-divides-primitive). Baş katsayıları karşılaştırın: $q_1^t$, mutlak değeri en çok $H(W)$ olan sıfırdan farklı bir tam sayıyı böler. Demek ki
$$ q_1^t \leq c^{3m}, \qquad t \leq \frac{3\log c}{\log q_1}\,m . $$ {#eq:dsie-gauss}

*$W$'den $P$'ye.* $\eta = p_2/q_2$ ve $R(x) = P(x, \eta) = P_0(x) - \eta P_1(x)$ olsun. O hâlde
$$ RP_1' - R'P_1 = P_0P_1' - P_0'P_1 = W , $$
çünkü $\eta$ içeren terimler birbirini götürür. Bütün $j \leq t + 1$ için $\partial_{j0}P(p_1/q_1, \eta) = 0$ olduğunu varsayalım. O zaman $R$'nin $p_1/q_1$ noktasında mertebesi en az $t + 2$ olan bir sıfırı, $R'$'nün de mertebesi en az $t + 1$ olan bir sıfırı vardır. Demek ki $W$'nin orada mertebesi en az $t + 1$ olan bir sıfırı vardır ve bu, $t$'nin seçimine aykırıdır. Dolayısıyla $\partial_{j0}P(p_1/q_1, \eta) \neq 0$ olacak şekilde bir $j \leq t + 1$ vardır.
:::

$\log q_1$, $\log c$'ye kıyasla büyükse $j$ için sınır $m$'nin küçük bir parçasıdır.

::: example ex:dsie-determinant (2'nin küpkökü için determinant)
$P_0 = 2x^3 + 2$ ve $P_1 = 3x^2$ için şunu elde ederiz:
$$ W = (2x^3 + 2)6x - 6x^2 \cdot 3x^2 = -6x(x^3 - 2) . $$
Bunun yalnız bir rasyonel sıfırı vardır, o da $0$'dır ve basittir. Demek ki $p_1 \neq 0$ olan bir noktada, $p_2/q_2$ ne olursa olsun, $P$ polinomu ya da $\partial_{10}P$ sıfırdan farklıdır. $p_1 = 0$ için $P(0, y) = 2$ olur.
:::

$x^3 - 2$ çarpanı bir rastlantı değildir. $\eta$ yerine $\alpha$ konursa ispat, $R = P_0 - \alpha P_1$ için $W = RP_1' - R'P_1$ verir. Bu yüzden $f^{m-1}$, $W$'yi böler ve $W$'nin $p_1/q_1$ noktasındaki mertebesi en çok $\deg W - n(m - 1)$ olur. Böyle bir derece sayımı çok değişkende başarısız olur, ama Gauss lemması orada da işe yarar ve Bölüm 8'in buna ihtiyacı vardır.

::: check chk:dsie-wronskian
1. $P_0 = x^4 + 4x$ ve $P_1 = 2x^3 + 2$ için $W$'yi hesaplayın ve çarpanlarına ayırın.
2. İspat, $p_1/q_1$'in en sade biçimde olduğunu nerede kullanır?
3. $q_1 \geq c^{30}$ olsun. $m = 100$ için $j$ en çok kaç olabilir?
:::
