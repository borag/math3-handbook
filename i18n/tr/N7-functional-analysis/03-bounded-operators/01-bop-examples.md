---
title: "Dört operatör"
source: content/N7-functional-analysis/03-bounded-operators/01-bop-examples.md
source_hash: "54a228c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N3, normlu uzaylar arasındaki sınırlı doğrusal bir $T \colon X \to Y$ dönüşümünü bir $\lVert T x \rVert \le C \lVert x \rVert$ sınırıyla tanımladı (@def:nsp-bounded-operator). Ona sınırlı operatör de deriz ve bu dönüşümlerin uzayı için $B(X, Y)$, $B(X, X)$ için de $B(X)$ yazarız. N3 bu uzayı $L(X, Y)$ ile gösterdi. Bu kısım kitabın dört operatörünü tanımlar ve onları birkaç fonksiyon ve dizi üzerinde hesaplar.

## İntegral operatörleri

Analizin birçok operatörü, bir fonksiyonun iki değişkenli bir fonksiyonla çarpımının integralini alır.

::: definition def:bop-integral-operator (İntegral operatörü)
$I$ ve $J$ aralıklar, $k$ da $J \times I$ üzerinde ölçülebilir bir fonksiyon olsun. Her $f \in L^2(I)$ için
$$ (T_k f)(x) = \int_I k(x, y) \, f(y) \, dy $$
integralinin hemen her $x \in J$ için mutlak yakınsadığını ve $T_k$'nin $L^2(I)$'dan $L^2(J)$'ye sınırlı bir operatör olduğunu varsayalım. O zaman $T_k$'ye, çekirdeği $k$ olan **integral operatörü** (integral operator) denir.
:::

::: lean def:bop-integral-operator
:::

Çekirdek sözcüğünün bu bölümde iki anlamı vardır. Bir integral operatörünün çekirdeği $k$ fonksiyonudur, doğrusal bir $T$ dönüşümünün çekirdeği ise $\ker T = \{ x : T x = 0 \}$ alt uzayıdır. Kısım 3.2, her $k \in L^2([0, 1]^2)$ fonksiyonunun $L^2[0, 1]$ üzerinde bir integral operatörü verdiğini gösterir (@prop:bop-kernel-bound).

::: definition def:bop-volterra (Volterra operatörü)
$L^2[0, 1]$ üzerinde aşağıdaki gibi tanımlanan $V$ operatörüne **Volterra operatörü** (Volterra operator) denir:
$$ (V f)(x) = \int_0^x f(y) \, dy . $$
Bu, çekirdeği $y < x$ için $k(x, y) = 1$ ve $y \ge x$ için $k(x, y) = 0$ olan integral operatörüdür.
:::

::: lean def:bop-volterra
:::

Cauchy-Schwarz eşitsizliği gereğince $|V f(x)| \le \sqrt{x} \, \lVert f \rVert$ olur, dolayısıyla $V f$, $V f(0) = 0$ koşulunu sağlayan sürekli bir fonksiyondur. $V$'nin her uygulanışı bir kuvvetin derecesini bir artırır:
$$ V 1 = x , \qquad V^2 1 = \frac{x^2}{2} , \qquad V^n 1 = \frac{x^n}{n!} . $$
$V^n 1$ fonksiyonları, her $\lambda > 0$ için $0$'a $\lambda^n$'den daha hızlı yakınsar. Kısım 3.3, bu azalmanın her $f$ ile $V^n f$ için geçerli olduğunu gösterir ve bunu $I - V$'nin tersini almak için kullanır.

Telin operatörü, $L^2[0, 1]$ üzerinde çekirdeği aşağıdaki fonksiyon olan $K$ integral operatörüdür:
$$ k(x, y) = \min(x, y) - x y = \begin{cases} y (1 - x), & y \le x, \\ x (1 - y), & y > x . \end{cases} $$
Çekirdek karenin kenarlarında $0$'dır, simetriktir ve en büyük değerini $(\frac12, \frac12)$ noktasında alır; bu değer $\frac14$'tür. @fig:bop-kernel içindeki resim çekirdeğin düzey eğrilerini gösteriyor. Bunların her biri iki hiperbol yayından oluşur: köşegenin altında $y (1 - x) = c$, üstünde $x (1 - y) = c$.

::: figure fig:bop-kernel {fig=n7-bop-kernel width=0.6}
$K$'nin çekirdeğinin birim karedeki $\min(x, y) - x y = c$ düzey eğrileri, $c = 0.02, 0.06, \dots, 0.22$ için. Çekirdek $(\frac12, \frac12)$ noktasında en büyüktür, kenarlarda $0$'dır ve köşegen boyunca bir sırtı vardır.
:::

Sürekli bir $f$ için $u = K f$ fonksiyonu şudur:
$$ u(x) = (1 - x) \int_0^x y \, f(y) \, dy + x \int_x^1 (1 - y) \, f(y) \, dy . $$
O zaman $u(0) = u(1) = 0$ olur. İki kez türev alın. Değişen sınırlardan gelen terimler $u'$ içinde birbirini götürür ve $u''(x) = -x f(x) - (1 - x) f(x) = -f(x)$ olur. Demek ki $u = K f$, $u(0) = u(1) = 0$ koşuluyla $-u'' = f$ denklemini, yani tel problemini çözer. $f = 1$ için $K 1 = x (1 - x)/2$ olur.

## Kaydırmalar ve çarpmalar

Diziler üzerindeki en basit operatörler terimlerin yerini değiştirir.

::: definition def:bop-shift (Kaydırma operatörü)
$1 \le p \le \infty$ olsun. $\ell^p$ üzerindeki $S$ **sağa kaydırma** (right shift) ve $S^*$ **sola kaydırma** (left shift) operatörleri şunlardır:
$$ S (x_1, x_2, x_3, \ldots) = (0, x_1, x_2, \ldots) , \qquad S^* (x_1, x_2, x_3, \ldots) = (x_2, x_3, x_4, \ldots) . $$
Bunların her birine **kaydırma operatörü** (shift operator) denir.
:::

::: lean def:bop-shift
:::

Sağa kaydırma normu korur, yani $\lVert S x \rVert_p = \lVert x \rVert_p$ olur; sola kaydırma ise normu ancak küçültebilir. İki dönüşüm birbirinin tersi değildir. $S^* S = I$ olur, ama $S S^* x = (0, x_2, x_3, \ldots)$ birinci terimin yerine $0$ koyar. $\ell^2$ içinde $\langle S x, y \rangle = \sum_k x_k y_{k+1} = \langle x, S^* y \rangle$ toplamları, A2'de bir matris için olduğu gibi (@def:cip-adjoint), $S^*$'ın $S$'nin eşlenik operatörü olduğunu gösterir. Bu, gösterimi açıklar.

::: example ex:bop-shift-geometric (Bir dizi ve kaydırmaları)
$x = (1, \frac12, \frac14, \ldots)$, yani $x_k = 2^{1-k}$ olsun. O zaman $S x = (0, 1, \frac12, \ldots)$ ve $S^* x = (\frac12, \frac14, \ldots) = \frac12 x$ olur. Demek ki $x$, $S^*$'ın $\frac12$ özdeğerine ait bir özvektörüdür. $\ell^2$ içinde $\lVert x \rVert_2^2 = \sum_{k \ge 0} 4^{-k} = \frac43$ olur. @fig:bop-shift içindeki resim $x$, $S x$ ve $S^* x$ dizilerini çubuklarla gösteriyor.
:::

::: figure fig:bop-shift {fig=n7-bop-shift width=0.8}
$k = 1, \dots, 8$ için çubuklarla gösterilen $x_k = 2^{1-k}$ dizisi, sağa kaydırılmışı $S x$ ve sola kaydırılmışı $S^* x$ ile birlikte. Sağa kaydırma başa $0$ koyar. Sola kaydırma birinci terimi atar ve burada diziyi yarıya indirir.
:::

::: definition def:bop-multiplication (Çarpma operatörü)
$g \in L^\infty[0, 1]$ olsun. $L^2[0, 1]$ üzerinde $(M_g f)(x) = g(x) f(x)$ ile verilen $M_g$ operatörüne **çarpma operatörü** (multiplication operator) denir. $g(x) = x$ iken $M_g$ yerine $M$ yazarız.
:::

::: lean def:bop-multiplication
:::

Hemen her yerde $|g f| \le \lVert g \rVert_\infty |f|$ olduğundan (@def:lsp-ess-sup) $\lVert M_g f \rVert \le \lVert g \rVert_\infty \lVert f \rVert$ olur ve $M_g$ sınırlıdır. Çarpma operatörü, köşegen elemanlarının yerinde $g(x)$ değerleri bulunan bir köşegen matrisin benzeridir.

## Bu bölümün soruları

Dört operatör beş soru doğurur ve her kısım bunlardan birini yanıtlar.

1. Her operatörün normu nedir? Kısım 3.2 $S$, $M$, $V$ ve $K$'nin normlarını bulur ve integral operatörleri için Schur testini verir.
2. Bir $T f = g$ denkleminin ne zaman $g$ ile sınırlanan tek bir $f$ çözümü vardır? Kısım 3.3 $I - \lambda V$'nin tersini alır.
3. Sınırlı bir doğrusal fonksiyonel neye benzer? Kısım 3.4 ve 3.5 bunu $\ell^p$, $c_0$ ve $C[0, 1]$ için yanıtlar.
4. Bir operatörün görüntü kümesi kapalı mıdır? Kısım 3.6, $V$ ve $M$'nin görüntü kümelerinin kapalı olmadığını gösterir.
5. İki normlu uzay ne zaman aynıdır? Kısım 3.7, $\ell^2$ ve $L^2[0, 1]$ uzaylarının aynı olduğunu gösterir.

::: check chk:bop-examples
1. $V x^2$, $M x^2$ ve $K x^2$ fonksiyonlarını bulun.
2. $x = (1, 2, 3, 0, 0, \ldots)$ için $S^* S x$ ve $S S^* x$ dizilerini bulun.
3. Her $f \in L^2[0, 1]$ için $V f$'nin sürekli olduğunu ve $|V f(x) - V f(y)| \le \sqrt{|x - y|} \, \lVert f \rVert$ olduğunu gösterin.
:::
