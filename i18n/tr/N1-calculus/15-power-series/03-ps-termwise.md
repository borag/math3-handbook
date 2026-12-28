---
title: Terim terim türev ve integral
source: content/N1-calculus/15-power-series/03-ps-termwise.md
source_hash: "406c3272"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Geometrik seriyi her seferinde bir terimini alarak türevleyin:
$$ \frac{d}{dx} \bigl(1 + x + x^2 + x^3 + \cdots\bigr) \overset{?}{=} 1 + 2x + 3x^2 + \cdots . $$
Sol taraf $1/(1 - x)$ fonksiyonunun türevidir ve @thm:derivative-rules gereğince $1/(1 - x)^2$'dir. Sağ taraf $\sum (n + 1) x^n$ serisidir ve @ex:ser-cauchy-geometric gereğince $|x| < 1$ için toplamı $1/(1 - x)^2$'dir. Bu kural genel fonksiyon serileri için geçerli değildir (Bölüm 14), ama kuvvet serilerinde yakınsaklık yarıçapının içinde işe yarar.

$\sum_{n=1}^\infty n c_n x^{n-1}$ serisine $\sum_{n=0}^\infty c_n x^n$ serisinin türev serisi diyoruz; bu, terimlerin türevlerinden oluşan seridir. İntegral serisi $\sum_{n=0}^\infty c_n x^{n+1}/(n + 1)$, terimlerin 0'da sıfır olan ters türevlerinden oluşan seridir.

::: lemma lem:ps-derived-radius (Aynı yarıçap)
Bir kuvvet serisinin, türev serisinin ve integral serisinin yakınsaklık yarıçapı aynıdır.
:::

::: proof
$x \ne 0$ için türev serisi $\frac1x \sum n c_n x^n$, integral serisi ise $x \sum c_n x^n/(n + 1)$ biçimindedir. Bu yüzden $\sum c_n x^n$, $\sum n c_n x^n$ ve $\sum c_n x^n/(n + 1)$ serilerinin yarıçaplarını karşılaştırmak yeterlidir. @thm:cauchy-hadamard gereğince şunları karşılaştırırız:
$$ \rho = \limsup \sqrt[n]{|c_n|} , \qquad \limsup \sqrt[n]{n} \sqrt[n]{|c_n|} , \qquad \limsup \frac{\sqrt[n]{|c_n|}}{\sqrt[n]{n + 1}} . $$
Burada @prop:seq-nth-root-n gereğince $\sqrt[n]{n} \to 1$'dir. Ayrıca $\sqrt[n]{n} \le \sqrt[n]{n + 1} \le \sqrt[n]{2} \sqrt[n]{n}$ olduğundan ve @prop:seq-root-of-constant gereğince $\sqrt[n]{2} \to 1$ olduğundan $\sqrt[n]{n + 1} \to 1$'dir.

Şunu ispatlamak kalıyor: $u_n \ge 0$ ve $v_n \to 1$ ise $\limsup u_n v_n = \limsup u_n = \rho$. $0 < \varepsilon < 1$ olsun. Belli bir indisten itibaren $(1 - \varepsilon) u_n \le u_n v_n \le (1 + \varepsilon) u_n$ olur. Bu yüzden $\rho < \infty$ iken $(1 - \varepsilon)\rho \le \limsup u_n v_n \le (1 + \varepsilon)\rho$ elde edilir ve $\varepsilon$ keyfîdir. $\rho = \infty$ iken soldaki eşitsizlik, ikisinin de $\infty$ olduğunu gösterir.
:::

::: lean lem:ps-derived-radius
:::

::: theorem thm:power-series-differentiable (Terim terim türev)
$f(x) = \sum_{n=0}^\infty c_n x^n$ serisinin yakınsaklık yarıçapı $R > 0$ olsun. O zaman $f$, $(-R, R)$ üzerinde türevlenebilirdir ve şu eşitlik geçerlidir:
$$ f'(x) = \sum_{n=1}^\infty n c_n x^{n-1} \qquad\text{şu değerler için: } |x| < R , $$ {#eq:ps-derivative}
burada türev serisinin yarıçapı da aynı $R$'dir.
:::

::: proof
$|x_0| < R$ olan bir $x_0$ seçin ve $|x_0| < r < R$ olacak şekilde bir $r$ alın. $s_N(x) = \sum_{n=0}^N c_n x^n$ kısmi toplamının türevi, türev serisinin $s_N'$ kısmi toplamıdır. Bu serinin yarıçapı @lem:ps-derived-radius gereğince $R$'dir, bu yüzden @thm:ps-uniform gereğince $s_N'$ kısmi toplamları $[-r, r]$ üzerinde bu serinin toplamı olan $g$'ye düzgün yakınsar. Ayrıca $s_N(0) = c_0$ yakınsar. Bu yüzden @thm:uniform-limit-derivative, $f = \lim s_N$ fonksiyonunun $[-r, r]$ üzerinde türevlenebilir olduğunu ve $f' = g$ olduğunu verir. $x_0$, $(-r, r)$ aralığının içinde olduğundan bu, $f$'nin $x_0$'daki türevidir.
:::

::: lean thm:power-series-differentiable
:::

Türev serisi yine yarıçapı $R$ olan bir kuvvet serisidir, bu yüzden teorem ona yeniden uygulanabilir.

::: corollary cor:ps-smooth (Kuvvet serileri pürüzsüzdür)
$f(x) = \sum c_n x^n$ serisinin yarıçapı $R > 0$ olsun. O zaman $f$'nin $(-R, R)$ üzerinde her mertebeden türevi vardır, bu yüzden her $k$ için $C^k$ sınıfındandır (@def:class-ck) ve şu eşitlik geçerlidir:
$$ f^{(k)}(x) = \sum_{n=k}^\infty n(n - 1) \cdots (n - k + 1) \, c_n x^{n-k} . $$
Özel olarak $f^{(k)}(0) = k! \, c_k$ olur, yani
$$ c_k = \frac{f^{(k)}(0)}{k!} \qquad\text{şu değerler için: } k = 0, 1, 2, \dots $$ {#eq:ps-coefficient}
:::

::: proof
@thm:power-series-differentiable ile $k$ üzerinden tümevarım uygulayın. Her $f^{(k)}$ türevlenebilirdir, dolayısıyla süreklidir. $x = 0$ noktasında yalnızca $n = k$ terimi sıfırdan farklıdır ve değeri $k!\, c_k$'dir.
:::

::: lean cor:ps-smooth
:::

::: corollary cor:ps-uniqueness (Katsayıların tekliği)
$\sum a_n x^n$ ve $\sum b_n x^n$ serileri yakınsıyorsa ve $\delta > 0$ olmak üzere $(-\delta, \delta)$ aralığında aynı toplama sahipse, her $n$ için $a_n = b_n$ olur.
:::

::: proof
Ortak toplam $f$ için @eq:ps-coefficient gereğince $a_n = f^{(n)}(0)/n! = b_n$ olur. 0'daki türevler yalnızca $f$'nin 0 yakınındaki değerlerini kullanır.
:::

::: lean cor:ps-uniqueness
:::

Teklik, bir fonksiyon için kuvvet serisi bulmanın her yolunun aynı katsayıları verdiği anlamına gelir. Terim terim integral alma, terim terim türev almadan çıkar.

::: proposition prop:ps-integrate (Terim terim integral)
$f(x) = \sum c_n x^n$ serisinin yarıçapı $R > 0$ olsun. $|x| < R$ için
$$ \int_0^x f(t) \, dt = \sum_{n=0}^\infty \frac{c_n}{n + 1} x^{n+1} . $$
:::

::: proof
$F$, integral serisinin toplamı olsun. Serinin yarıçapı @lem:ps-derived-radius gereğince $R$'dir ve türev serisi $\sum c_n x^n$ olduğundan @thm:power-series-differentiable gereğince $(-R, R)$ üzerinde $F' = f$ olur. $f$ süreklidir ve @thm:ftc-second, $\int_0^x f = F(x) - F(0) = F(x)$ eşitliğini verir.
:::

::: lean prop:ps-integrate
:::

@thm:uniform-limit-integral ikinci bir ispat verir. Geometrik serinin integrali iki yeni seri verir.

::: example ex:ps-log-arctan (İntegralle iki seri)
1. $|t| < 1$ için @prop:ser-geometric, $\frac{1}{1 + t} = \sum_{n=0}^\infty (-1)^n t^n$ eşitliğini verir. @prop:ps-integrate ile 0'dan $x$'e kadar integral alın ve indisi kaydırın:
$$ L(x) = \int_0^x \frac{dt}{1 + t} = \sum_{n=1}^\infty \frac{(-1)^{n+1}}{n} x^n = x - \frac{x^2}{2} + \frac{x^3}{3} - \cdots \qquad\text{şu değerler için: } |x| < 1 . $$ {#eq:ps-log-series}
Bölüm 16, $L(x) = \ln(1 + x)$ olduğunu gösterir.
2. Aynı biçimde, $|t| < 1$ için $\frac{1}{1 + t^2} = \sum (-1)^n t^{2n}$ eşitliği şunu verir:
$$ A(x) = \int_0^x \frac{dt}{1 + t^2} = \sum_{n=0}^\infty \frac{(-1)^n}{2n + 1} x^{2n+1} = x - \frac{x^3}{3} + \frac{x^5}{5} - \cdots \qquad\text{şu değerler için: } |x| < 1 . $$ {#eq:ps-arctan-series}
Bölüm 16, $A(x) = \arctan x$ olduğunu gösterir.
:::

@fig:ps-termwise geometrik serinin türev serisini çizer.

::: figure fig:ps-termwise {fig=n1-termwise-derivative width=1}
Geometrik serinin terim terim türevi. (a) $f(x) = 1/(1 - x)$ ve kısmi toplamları $s_4$ ile $s_8$. (b) $f'(x) = 1/(1 - x)^2$ ve türev serisinin kısmi toplamları olan $s_4'$ ile $s_8'$ türevleri. İkisi de $(-1, 1)$ üzerinde yakınsar; türevler uç noktalara yakın yerlerde daha yavaş yaklaşır.
:::

@eq:ps-log-series serisi $x = -\frac12$ noktasında $\ln 2$ için hızlı bir seri verir, çünkü $L(-\tfrac12) = \ln \tfrac12 = -\ln 2$'dir:
$$ \ln 2 = \sum_{n=1}^\infty \frac{1}{n \, 2^n} = \frac12 + \frac18 + \frac{1}{24} + \cdots . $$

::: example ex:ps-ln2 (ln 2 için on terim)
$N$ terimden sonraki kuyruk şudur:
$$ \sum_{n > N} \frac{1}{n \, 2^n} \le \frac{1}{N + 1} \sum_{n > N} \frac{1}{2^n} = \frac{1}{(N + 1) \, 2^N} . $$
$N = 10$ için kısmi toplam $0.693064856\dots$ ve sınır $8.88 \times 10^{-5}$'tir. $\ln 2 = 0.693147180\dots$ olduğundan hata $8.23 \times 10^{-5}$'tir ve sınıra yakındır. Yirmi terim, $4.6 \times 10^{-8}$'den küçük bir hata verir.
:::

::: pitfall pit:ps-termwise-ends
Uç noktalarda bir seri ile türev serisi farklı davranabilir. $\sum x^n/n^2$ serisi $[-1, 1]$ üzerinde yakınsar, ama türev serisi $\sum x^{n-1}/n$, $x = 1$ noktasında ıraksar. İntegral bir uç nokta ekleyebilir: $\sum (-1)^n x^n$ serisi $x = 1$ noktasında ıraksar, ama @eq:ps-log-series orada yakınsar. İndise de dikkat edin: türev serisi $n = 1$ ile başlar.
:::

::: check chk:ps-termwise
1. $2/(1 - x)^3$ için bir kuvvet serisi bulmak üzere $\sum_{n=0}^\infty x^n$ serisini iki kez türevleyin.
2. $f(x) = \sum_{n=0}^\infty (n + 1)^2 x^n$ için $f^{(5)}(0)$ değerini bulun.
3. $(-1, 1)$ üzerinde $\int_0^x \frac{dt}{1 - t^2}$ için bir kuvvet serisi bulun.
:::
