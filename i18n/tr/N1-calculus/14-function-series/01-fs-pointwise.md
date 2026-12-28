---
title: Noktasal yakınsaklık ve kaybettikleri
source: content/N1-calculus/14-function-series/01-fs-pointwise.md
source_hash: "15e619d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Geometrik serinin kısmi toplamları $s_n(x) = 1 + x + \cdots + x^{n-1}$ polinomlarıdır. @prop:ser-geometric gereğince, $|x| < 1$ olan her sabit $x$ için $s_n(x)$ sayıları $1/(1 - x)$'e yakınsar. Böylece $s_1, s_2, s_3, \dots$ diye bir fonksiyon dizimiz var ve $(-1, 1)$ aralığının her noktasında bu fonksiyonların değerleri yakınsak bir sayı dizisi oluşturur. İlk tanım tam olarak bunu ister.

::: definition def:pointwise-convergence (Noktasal yakınsaklık)
$D \subseteq \mathbb{R}$ olsun ve $n = 1, 2, 3, \dots$ için $f_n : D \to \mathbb{R}$ ile $f : D \to \mathbb{R}$ fonksiyonlar olsun. Her $x \in D$ için $f_n(x) \to f(x)$ ise $(f_n)$ dizisi $D$ üzerinde $f$'ye noktasal olarak yakınsar; buna **noktasal yakınsaklık** (pointwise convergence) denir. @def:sequence-limit ile açık yazılışı şöyledir: her $x \in D$ ve her $\varepsilon > 0$ için öyle bir $N$ vardır ki
$$ |f_n(x) - f(x)| < \varepsilon \quad\text{şu değerlerin her biri için: } n \ge N . $$ {#eq:fs-pointwise}
O zaman $f$, $(f_n)$ dizisinin noktasal limitidir ve $D$ üzerinde $f_n \to f$ yazarız.
:::

::: lean def:pointwise-convergence
:::

@eq:fs-pointwise içindeki $N$, $\varepsilon$'a ve $x$'e bağlı olabilir. Noktasal limit tektir, çünkü her $f_n(x)$ sayı dizisinin limiti tektir.

::: example ex:fs-pointwise (Noktasal limitler)
1. $[0, 1]$ üzerinde $f_n(x) = x^n$. $0 \le x < 1$ için @prop:geometric-sequence-limit gereğince $x^n \to 0$ olur ve $1^n = 1$'dir. Yani limit, $0 \le x < 1$ için $f(x) = 0$ ve $f(1) = 1$ olan fonksiyondur; bu, @fig:fs-xn-pointwise içindeki fonksiyondur. $N$, $x$'e bağlıdır: $x^n < 0.1$ koşulu $x = 0.5$ için $n = 4$'ten, $x = 0.9$ için $n = 22$'den, $x = 0.99$ için $n = 230$'dan itibaren sağlanır.
2. $\mathbb{R}$ üzerinde $f_n(x) = x/n$. Her sabit $x$ için $x/n \to 0$ olur, dolayısıyla $\mathbb{R}$ üzerinde $f_n \to 0$.
3. $(-1, 1)$ üzerinde $s_n(x) = 1 + x + \cdots + x^{n-1}$. Burada $s_n \to f$ olur ve $f(x) = 1/(1 - x)$'tir.
:::

Bir karşı örnek: $[0, 2]$ üzerinde $f_n(x) = x^n$ noktasal olarak yakınsamaz, çünkü $x > 1$ için $x^n \to \infty$ olur. $[-1, 1]$ üzerinde de yakınsamaz, çünkü $(-1)^n$'nin limiti yoktur. Tanım kümesi önermenin bir parçasıdır.

Her noktadaki eşitsizlikler limite geçer. Noktasal yakınsaklığın koruduğu yapı budur.

::: proposition prop:fs-pointwise-keeps (Noktasal limitlerin koruduğu özellikler)
$D$ üzerinde $f_n \to f$ ve $g_n \to g$ noktasal olarak olsun.

1. $D$ üzerinde $f_n + g_n \to f + g$ ve $f_n g_n \to fg$ noktasal olarak gerçekleşir.
2. Her $n$ ve her $x \in D$ için $f_n(x) \le g_n(x)$ ise her $x \in D$ için $f(x) \le g(x)$ olur.
3. Her $f_n$, $D$ üzerinde artan ise $f$ de $D$ üzerinde artandır.
:::

::: proof
$x \in D$ sabit olsun. Madde 1, $(f_n(x))$ ve $(g_n(x))$ dizilerine @thm:limit-algebra uygulanarak elde edilir. Madde 2, aynı dizilere @prop:limit-preserves-le uygulanarak elde edilir. Madde 3 için $D$ içinde $x < y$ alalım. O zaman her $n$ için $f_n(x) \le f_n(y)$ olur ve madde 2'yi bu iki nokta için kullanmak $f(x) \le f(y)$ verir.
:::

::: lean prop:fs-pointwise-keeps
:::

Kesin eşitsizlikler geçmez: $x \in (0, 1)$ ve her $n$ için $x^n > 0$ olur ama oradaki limit 0'dır. Başka üç özellik kaybolur ve her kayıp için basit bir örnek vardır.

İlk kayıp sürekliliktir. Her $x^n$, $[0, 1]$ üzerinde süreklidir ve noktasal limit 1'de sürekli değildir. Bu kayıp, iki limitin sırası hakkında bir sorudur. Önce $x$'te, sonra $n$'de limit alalım:
$$ \lim_{n \to \infty} \lim_{x \to 1^-} x^n = \lim_{n \to \infty} 1 = 1 , \qquad \lim_{x \to 1^-} \lim_{n \to \infty} x^n = \lim_{x \to 1^-} 0 = 0 . $$ {#eq:fs-two-orders}
Limitin 1'de sürekli olması iki sonucu eşit yapardı.

İkinci kayıp integraldir. $n \ge 1$ için $g_n$, $[0, 1/n]$ üzerinde, tepe noktası $1/(2n)$'de $2n$ olan çadır fonksiyonu olsun:
$$ g_n(x) = \begin{cases} 4n^2 x & 0 \le x \le \tfrac{1}{2n} , \\ 4n - 4n^2 x & \tfrac{1}{2n} \le x \le \tfrac1n , \\ 0 & \tfrac1n \le x \le 1 . \end{cases} $$
Her $g_n$ süreklidir ve grafiği tabanı $1/n$, yüksekliği $2n$ olan bir üçgeni sınırlar; bu yüzden @def:riemann-integral anlamında $\int_0^1 g_n = 1$ olur. Ama $[0, 1]$ üzerinde $g_n \to 0$ noktasal olarak gerçekleşir: her $n$ için $g_n(0) = 0$ olur ve $x > 0$ için $1/n \le x$ olur olmaz $g_n(x) = 0$ olur. Bu nedenle
$$ \lim_{n \to \infty} \int_0^1 g_n = 1 \ne 0 = \int_0^1 \lim_{n \to \infty} g_n . $$
@fig:fs-moving-bump çadırları ve bir noktadaki değerleri gösteriyor.

::: figure fig:fs-moving-bump {fig=n1-moving-bump width=1}
(a) $g_1$, $g_2$ ve $g_4$ çadırları. Her biri öncekinin iki katı yüksekliğinde ve yarı genişliğindedir, bu yüzden her birinin alanı 1'dir. (b) $n = 1, \dots, 10$ için $g_n(0.3)$ değerleri: $1.2$, $3.2$, $1.2$ ve sonra 0'dır, çünkü $n \ge 4$ için $0.3$ noktası $[0, 1/n]$ dışında kalır. İntegraller kesikli çizgi üzerinde, 1'de kalır.
:::

Üçüncü kayıp türevdir. $[0, 1]$ üzerinde $f_n(x) = x^n/n$ olsun. O zaman $0 \le f_n(x) \le 1/n$ olur, dolayısıyla $f_n \to 0$. @def:derivative ile tanımlanan türevle $f_n'(x) = x^{n-1}$ olur. Bu, ilk örnekteki sıçramalı fonksiyona yakınsar ve $x = 1$ için her $n$'de $f_n'(1) = 1$ olurken limit fonksiyon 0'ın türevi 0'dır. Yani türevlerin limiti, limitin türevi değildir.

::: pitfall pit:fs-n-depends-on-x
@eq:fs-pointwise içinde $N$, $x$'ten sonra seçilir. Tek bir $N$'nin bütün $x$'ler için işe yaradığını varsaymayın. $[0, 1)$ üzerinde $x^n$ ve $\varepsilon = 0.1$ için hiçbir $N$ bütün noktalarda işe yaramaz: her $N$ için $x = 0.1^{1/N}$ noktası $[0, 1)$ içindedir ve $x^N = 0.1$ olur. Yukarıdaki üç kayıpta bozulan ispatların hepsi bu adımda bozulur.
:::

::: check chk:fs-pointwise
1. $[0, \infty)$ üzerinde $f_n(x) = \dfrac{nx}{1 + nx}$ fonksiyonlarının noktasal limitini bulun. Limit sürekli mi?
2. $\mathbb{R}$ üzerinde $f_n(x) = \dfrac{1}{1 + nx^2}$ fonksiyonlarının noktasal limitini bulun.
3. $[0, 1]$ üzerinde her noktada 0'a yakınsayan ve her $n$ için $\int_0^1 f_n = n$ olan sürekli fonksiyonlardan oluşan bir dizi verin.
:::
