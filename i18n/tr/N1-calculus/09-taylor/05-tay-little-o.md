---
title: Küçük o ve Peano kalanı
source: content/N1-calculus/09-taylor/05-tay-little-o.md
source_hash: "f04fac20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:tay-little-o içindeki resmin gösterdiği gibi, $a$ yakınında $(x - a)^n$ kuvvetleri $n$ büyüdükçe daha hızlı küçülür. Kısa bir gösterim, bir fonksiyonun büyüklüğünü bu kuvvetlerle karşılaştırır. Bu gösterim Taylor teoremini daha zayıf bir varsayımla ifade etmemizi sağlar ve Taylor polinomlarıyla yapılan hesapları kısaltır.

::: figure fig:tay-little-o {fig=n1-little-o width=0.9}
(a) $[-1, 1]$ üzerinde $h$, $h^2$ ve $h^3$ kuvvetleri. (b) Aynı kuvvetler $[-0.1, 0.1]$ üzerinde. Küçük aralıkta $h^2$ ve $h^3$, $h$ ile karşılaştırıldığında hemen hemen 0'dır: bunlar $h$'nin küçük o'sudur.
:::

::: definition def:little-o-at-point (Bir noktada küçük o ve büyük O)
$f$ ve $g$ bir $D$ kümesi üzerinde tanımlı olsun ve $a$, @def:function-limit içindeki gibi, $r > 0$ olan her $(a - r, a + r)$ aralığı $D$'nin $a$'dan farklı bir noktasını içerecek biçimde bir nokta olsun. Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $\delta > 0$ varsa, $x \to a$ iken $f$, $g$'nin **küçük o**'sudur (little o) deriz ve $f(x) = o(g(x))$ yazarız:
$$ |f(x)| \le \varepsilon\, |g(x)| \quad \text{şu koşulu sağlayan her } x \in D \text{ için: } 0 < |x - a| < \delta . $$
$0 < |x - a| < \delta$ olan her $x \in D$ için $|f(x)| \le C |g(x)|$ olacak biçimde $C > 0$ ve $\delta > 0$ varsa, $x \to a$ iken $f$, $g$'nin **büyük O**'sudur (big O) deriz ve $f(x) = O(g(x))$ yazarız.
:::

::: lean def:little-o-at-point
:::

$a$ yakınında $x \ne a$ için $g(x) \ne 0$ ise, $f(x) = o(g(x))$ ifadesi $x \to a$ iken $f(x)/g(x) \to 0$ demektir. $f(x) = O(g(x))$ ifadesi ise $f/g$'nin $a$ yakınında sınırlı olduğunu söyler. $o(g(x))$ belirli tek bir fonksiyon değildir. Buradaki $=$ işareti “şu türdendir” demenin kısa bir yoludur. $f(x) - h(x) = o(g(x))$ olduğunda $f(x) = h(x) + o(g(x))$ yazarız. Bu gösterimde, @prop:linear-approximation gereğince, $f$ ancak ve ancak $f(x) = f(a) + f'(a)(x - a) + o(x - a)$ ise $a$'da türevlenebilirdir.

::: proposition prop:tay-o-rules (Küçük o için kurallar)
$m$ ve $n$ doğal sayılar olsun ve bütün ifadeler $x \to a$ için olsun.

1. $f(x) = o\big((x - a)^n\big)$ ve $g(x) = o\big((x - a)^n\big)$ ise $f(x) + g(x) = o\big((x - a)^n\big)$.
2. $f(x) = o\big((x - a)^n\big)$ ve $g(x) = O\big((x - a)^m\big)$ ise $f(x)\, g(x) = o\big((x - a)^{m+n}\big)$.
3. $m > n$ ise $(x - a)^m = o\big((x - a)^n\big)$ olur ve $f(x) = o\big((x - a)^m\big)$ ise $f(x) = o\big((x - a)^n\big)$ olur.
:::

::: proof
1. $\varepsilon > 0$ verilsin. Hem $f$ hem $g$ için $\varepsilon/2$'ye karşılık gelen $\delta$'yı alın ve ikisinin küçüğünü seçin. O zaman $|f + g| \le \varepsilon |x - a|^n$ olur.
2. $0 < |x - a| < \delta_1$ için $|g(x)| \le C |x - a|^m$ olsun. $\varepsilon > 0$ verilsin ve $|f(x)| \le (\varepsilon/C) |x - a|^n$ olacak biçimde $\delta_2$'yi alın. $|x - a|$ ikisinden de küçük olduğunda $|f g| \le \varepsilon |x - a|^{m+n}$ olur.
3. $m - n \ge 1$ olduğundan, $|x - a| < \min(1, \varepsilon)$ iken $|x - a|^m = |x - a|^{m-n} |x - a|^n \le \varepsilon |x - a|^n$ olur. İkinci kısım, $|x - a| < 1$ için $|x - a|^m \le |x - a|^n$ olduğundan çıkar.
:::

::: lean prop:tay-o-rules
:::

Lagrange biçimi, $f^{(n+1)}$ fonksiyonu $a$ yakınında sınırlı olduğunda her $n$ için $R_n(x) = O\big((x - a)^{n+1}\big)$ verir ve dolayısıyla $R_n(x) = o\big((x - a)^n\big)$ olur. Sıradaki teorem aynı sonuca yalnızca $n$ türevle ulaşır ve bunların sonuncusunu yalnızca $a$ noktasında ister.

::: theorem thm:taylor-peano (Peano kalanlı Taylor teoremi)
$n \ge 1$ olsun. $f$, $a$'yı içeren bir $I$ açık aralığında $n - 1$ kez türevlenebilir olsun ve $f^{(n)}(a)$ var olsun. O zaman şu geçerlidir:
$$ f(x) = T_n(x) + o\big((x - a)^n\big) \quad \text{şu durumda: } x \to a . $$ {#eq:tay-peano}
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $n = 1$ için ifade $f(x) - f(a) - f'(a)(x - a) = o(x - a)$ olur ve bu, $f'(a)$'nın tanımıdır.

$n \ge 2$ olsun ve teorem $n - 1$ için, bütün fonksiyonlarda geçerli olsun. O zaman $f$, $I$ üzerinde türevlenebilirdir, $f'$ fonksiyonu $I$ üzerinde $n - 2$ kez türevlenebilirdir ve $(f')^{(n-1)}(a) = f^{(n)}(a)$ vardır. @eq:tay-polynomial eşitliğinin terim terim türevini alın: $f$'nin $T_n$ polinomunun türevi, $f'$'nin $T_{n-1}$ polinomudur. Böylece $R_n' = f' - T_{n-1} f'$, $f'$'nin $n - 1$. mertebeden kalanıdır ve $n - 1$ için teorem $R_n'(t) = o\big((t - a)^{n-1}\big)$ verir.

$\varepsilon > 0$ olsun. $0 < |t - a| < \delta$ için $|R_n'(t)| \le \varepsilon |t - a|^{n-1}$ olacak biçimde $\delta > 0$ alın. $0 < |x - a| < \delta$ olsun. $R_n(a) = 0$ olduğundan @thm:mean-value, $a$ ile $x$ arasında, ikisinden de farklı ve $R_n(x) = R_n'(\xi)(x - a)$ eşitliğini sağlayan bir $\xi$ verir. O zaman
$$ |R_n(x)| \le \varepsilon |\xi - a|^{n-1} |x - a| \le \varepsilon |x - a|^n . $$
Böylece $R_n(x) = o\big((x - a)^n\big)$ olur.
:::

::: lean thm:taylor-peano
:::

Peano biçimi, verilen bir $x$ için bir sınır vermez. Yalnızca $x \to a$ iken $R_n(x)$'in 0'a ne kadar hızlı yakınsadığını söyler. Karşılığında daha azını ister: $n = 2$ için $f'$ fonksiyonunun yalnızca $a$'da türevlenebilir olması yeter.

$f$'ye $o\big((x - a)^n\big)$ mertebesine kadar yaklaşan polinom, Taylor polinomudur. Bu, Taylor polinomlarını türev almadan bulmamızı sağlar.

::: proposition prop:taylor-uniqueness (Taylor polinomunun tekliği)
$p$ ve $q$, derecesi en çok $n$ olan polinomlar olsun ve $x \to a$ iken $p(x) - q(x) = o\big((x - a)^n\big)$ olsun. O zaman $p = q$ olur. Özel olarak, $f$ fonksiyonu @thm:taylor-peano içindeki varsayımları sağlıyorsa ve $f(x) = p(x) + o\big((x - a)^n\big)$ ise $p = T_n$ olur.
:::

::: proof
$p(x) - q(x) = \sum_{k=0}^{n} c_k (x - a)^k$ yazın ve en az bir $c_k \ne 0$ olduğunu varsayın. $m$, $c_k \ne 0$ olan en küçük $k$ olsun. O zaman $x \to a$ iken şu geçerlidir:
$$ \frac{p(x) - q(x)}{(x - a)^m} = c_m + c_{m+1}(x - a) + \dots + c_n (x - a)^{n-m} \to c_m \ne 0 $$
Ama sol taraf $(x - a)^{n-m} \big(p(x) - q(x)\big)/(x - a)^n$ ifadesidir ve bu 0'a yakınsar. Bu bir çelişkidir, dolayısıyla $p = q$ olur. İkinci ifade için, @thm:taylor-peano ve @prop:tay-o-rules gereğince $p - T_n = (f - T_n) - (f - p) = o\big((x - a)^n\big)$ olur.
:::

::: lean prop:taylor-uniqueness
:::

::: example ex:tay-uniqueness (Türevsiz Taylor polinomları)
1. $1/(1 - u) = 1 + u + \dots + u^m + u^{m+1}/(1 - u)$ içine $u = -x^2$ koyun. O zaman şunu buluruz:
$$ \frac{1}{1 + x^2} = 1 - x^2 + x^4 - \dots + (-1)^m x^{2m} + (-1)^{m+1} \frac{x^{2m+2}}{1 + x^2} . $$
Son terim $o(x^{2m+1})$'dir. @prop:taylor-uniqueness gereğince toplam, 0'da $T_{2m+1}$ olur, dolayısıyla $f^{(2m)}(0) = (-1)^m (2m)!$ ve $f^{(2m+1)}(0) = 0$ bulunur. Bu türevleri doğrudan hesaplamak uzundur.
2. @ex:tay-polynomials ve @thm:taylor-peano gereğince $\sqrt{1 + x} = 1 + \tfrac12 x - \tfrac18 x^2 + o(x^2)$ ve $1/(1 - x) = 1 + x + x^2 + o(x^2)$ olur. Çarpın ve @prop:tay-o-rules ile 3. ve 4. dereceden bütün terimleri $o(x^2)$ içine koyun:
$$ \frac{\sqrt{1 + x}}{1 - x} = 1 + \frac32 x + \frac{11}{8} x^2 + o(x^2) . $$
Demek ki bu, oranın 0'daki $T_2$ polinomudur.
:::

::: example ex:tay-limit (Taylor polinomlarından limitler)
@ex:tay-uniqueness gereğince $\sqrt{1 + x} - 1 - x/2 = -\tfrac18 x^2 + o(x^2)$ olur. Böylece şunu buluruz:
$$ \lim_{x \to 0} \frac{\sqrt{1 + x} - 1 - x/2}{x^2} = \lim_{x \to 0} \Big( -\frac18 + \frac{o(x^2)}{x^2} \Big) = -\frac18 . $$
@ex:mvt-lhopital bu limiti L'Hôpital kuralıyla iki adımda buldu. Taylor polinomu, limiti hangi terimin belirlediğini hemen gösterir.
:::

::: check chk:tay-little-o
1. $x \to 0$ iken $x^2 \sin(1/x)$, $o(x)$'e eşit midir? $O(x^2)$ midir?
2. @prop:taylor-uniqueness ile $(1 + x)^2 / (1 - x)$ fonksiyonunun 0'daki $T_2$ polinomunu bulun.
3. $\lim_{x \to 0} \big(1/(1 - x) - 1 - x\big)/x^2$ limitini bulun.
:::
