---
title: "Euler çarpımları"
source: content/T3-analytic-number-theory/01-dirichlet-series/05-ands-euler-product.md
source_hash: "a211dc64"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yalnızca, 2 ve 3'ten başka asal çarpanı olmayan tam sayıları alın. $1 + 2^{-s} + 4^{-s} + \cdots$ ile $1 + 3^{-s} + 9^{-s} + \cdots$ çarpımı, her $2^i 3^j$ sayısını tam olarak bir kez içerir. Bütün asallarla her tam sayıyı bir kez elde ederiz, çünkü asal çarpanlara ayrılış biriciktir. Bu, Euler'in $\zeta(s)$ için çarpımıdır (@thm:gz-euler-product). Katsayılar çarpımsal olduğunda (@def:arf-multiplicative) aynısı işe yarar.

::: theorem thm:ands-euler-product (Çarpımsal bir fonksiyonun Euler çarpımı)
$f$ çarpımsal bir fonksiyon olsun ve $F(s) = \sum f(n) n^{-s}$, $s$'de mutlak yakınsasın. O zaman
$$ F(s) = \prod_p \Big( 1 + \frac{f(p)}{p^s} + \frac{f(p^2)}{p^{2s}} + \cdots \Big) , $$ {#eq:ands-euler-product}
olur; burada asallar üzerinden çarpım mutlak yakınsar. $f$ tam çarpımsalsa
$$ F(s) = \prod_p \frac{1}{1 - f(p) p^{-s}} , $$ {#eq:ands-euler-complete}
ve $F(s) \ne 0$'dır.
:::

::: proof
$u_p = \sum_{k \ge 1} f(p^k) p^{-ks}$ olsun. Asal kuvvetleri birbirinden farklı tam sayılardır, dolayısıyla $\sum_p \lvert u_p \rvert \le \sum_n \lvert f(n) \rvert n^{-\sigma} < \infty$ olur. @thm:ent-product-convergence gereğince $1 + u_p$ çarpanlarının çarpımı yakınsar ve çarpanlardan biri 0 olmadıkça 0 değildir.

$N \ge 2$ olsun ve $p \le N$ olan çarpanları çarpın. Bu, mutlak yakınsak serilerin sonlu bir çarpımıdır, dolayısıyla çarpımı açabilir ve terimleri istediğimiz gibi sıralayabiliriz. $p \le N$ için $k_p \ge 0$ üslerinin bir seçimi, $f(p^{k_p}) p^{-k_p s}$ sayılarının çarpımını verir; bu, $n = \prod_{p \le N} p^{k_p}$ için $f(n) n^{-s}$'dir. @thm:fundamental-theorem-arithmetic gereğince, bütün asal çarpanları en çok $N$ olan her $n$ tam sayısı tam olarak bir kez ortaya çıkar. Bütün $n \le N$ bunların arasındadır. Demek ki sonlu çarpım $F(s)$'den en çok $\sum_{n > N} \lvert f(n) \rvert n^{-\sigma}$ kadar farklıdır ve bu 0'a yakınsar.

$f$ tam çarpımsalsa $f(p^k) p^{-ks} = (f(p) p^{-s})^k$'dir. Geometrik seri yakınsar, dolayısıyla $\lvert f(p) p^{-s} \rvert < 1$'dir ve çarpan $\frac{1}{1 - f(p) p^{-s}} \ne 0$'dır.
:::

## Bir seri tablosu

Çarpımsal bir $f$'nin fonksiyonunu bulmak için $X = p^{-s}$ yazın ve $p$'deki çarpanın serisini toplayın. Onu, $\zeta(s)$ için $\frac{1}{1 - X}$'in, $\zeta(s - 1)$ için $\frac{1}{1 - pX}$'in ve $\zeta(2s)$ için $\frac{1}{1 - X^2}$'nin kuvvetleriyle karşılaştırın.

::: example ex:ands-two-omega (İki çarpan)
$2^{\omega(n)}$ fonksiyonu, $k \ge 1$ olan her $p^k$ asal kuvvetinde 2'dir. Çarpanı $1 + 2X + 2X^2 + \cdots = \frac{1 + X}{1 - X} = \frac{1 - X^2}{(1 - X)^2}$'dir. Demek ki fonksiyonu $\sigma > 1$ için $\frac{\zeta(s)^2}{\zeta(2s)}$'dir. $\sigma(n)$ fonksiyonu $p^k$'de $1 + p + \cdots + p^k$'dir. $1 + X + X^2 + \cdots$ ile $1 + pX + p^2X^2 + \cdots$ çarpımının katsayıları bunlardır, dolayısıyla seri $\sigma > 2$ için $\zeta(s)\, \zeta(s - 1)$'dir.
:::

| $f(n)$ | $X = p^{-s}$ ile $p$'deki çarpan | seri | mutlak yakınsaklık |
| --- | --- | --- | --- |
| $1$ | $\frac{1}{1 - X}$ | $\zeta(s)$ | $\sigma > 1$ |
| $\mu(n)$ | $1 - X$ | $\frac{1}{\zeta(s)}$ | $\sigma > 1$ |
| $\mu(n)^2$ | $1 + X$ | $\frac{\zeta(s)}{\zeta(2s)}$ | $\sigma > 1$ |
| $\lambda(n)$ | $\frac{1}{1 + X}$ | $\frac{\zeta(2s)}{\zeta(s)}$ | $\sigma > 1$ |
| $\tau(n)$ | $\frac{1}{(1 - X)^2}$ | $\zeta(s)^2$ | $\sigma > 1$ |
| $2^{\omega(n)}$ | $\frac{1 + X}{1 - X}$ | $\frac{\zeta(s)^2}{\zeta(2s)}$ | $\sigma > 1$ |
| $\varphi(n)$ | $\frac{1 - X}{1 - pX}$ | $\frac{\zeta(s - 1)}{\zeta(s)}$ | $\sigma > 2$ |
| $\sigma(n)$ | $\frac{1}{(1 - X)(1 - pX)}$ | $\zeta(s)\, \zeta(s - 1)$ | $\sigma > 2$ |
| $\log n$ | çarpımsal değil | $-\zeta'(s)$ | $\sigma > 1$ |
| $\Lambda(n)$ | çarpımsal değil | $-\frac{\zeta'(s)}{\zeta(s)}$ | $\sigma > 1$ |

$\mu(n)^2$ ve $\lambda(n)$ satırları @exr:ands-squarefree-series alıştırmasıdır.

Bir $\zeta(2s)$ çarpanı ne demektir? $\zeta(2s) = \sum m^{-2s}$ serisinin katsayısı karelerde 1, başka yerlerde 0'dır. Her tam sayı tam olarak bir yolla bir kare ile karesiz bir sayının çarpımıdır, dolayısıyla $\zeta(s) = \zeta(2s) \cdot \frac{\zeta(s)}{\zeta(2s)}$. Paydadaki bir $\zeta(2s)$ çarpanı, @fig:ands-table içindeki resmin gösterdiği gibi, kareleri dışarı alır.

::: figure fig:ands-table {fig=t3-ands-table width=1}
Beş serinin $n \le 30$ için katsayıları. Koyu bir kare $1$ katsayısıdır, içi boş bir kare $-1$'dir, bir nokta ise $0$'dır. Son satırda daha büyük bir katsayı karenin içine yazılmıştır.
:::

## Zeta fonksiyonunun logaritması

Çarpım, logaritma için bir seri verir ve bunun ilk parçası asallar üzerinden bir toplamdır. @eq:gz-log-zeta gereğince, gerçek $\sigma > 1$ için,
$$ \log \zeta(\sigma) = \sum_p \sum_{k = 1}^{\infty} \frac{1}{k p^{k\sigma}} = \sum_p \frac{1}{p^\sigma} + \sum_p \sum_{k \ge 2} \frac{1}{k p^{k\sigma}} . $$ {#eq:ands-log-zeta}
$k \ge 2$ olan çift toplam, $\sigma = 1$'de de, en çok $\sum_p \frac{1}{2 p (p - 1)} < \frac12$'dir. $1 < \sigma \le 2$ için sol taraf $\log \frac{1}{\sigma - 1} + O(\sigma - 1)$'dir. Demek ki $\sum p^{-\sigma} = \log \frac{1}{\sigma - 1} + O(1)$'dir ve bu, $\sigma \to 1$ iken sınırsızdır. Euler $\sum \frac1p$'nin ıraksadığını bu yolla gördü, T1'de ise başka bir ispat vardır (@prop:cheb-reciprocals). @sec:ands-mertens kısmında aynı eşitlik, $\frac1p$'nin $p \le x$ için toplamındaki sabiti verir.

::: check chk:ands-euler-product
1. $n$ tek sayıysa $f(n) = 1$, $n$ çift sayıysa $f(n) = 0$ olsun. Serisini $\zeta(s)$ ile yazın.
2. Hangi çarpımsal fonksiyonun çarpanı $1 + X^2 + X^4 + \cdots$'tür?
3. $\mu(n)^2$'yi iki fonksiyonun bir evrişimi olarak yazmak için tabloyu kullanın.
:::
