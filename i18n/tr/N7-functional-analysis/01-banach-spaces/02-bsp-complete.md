---
title: Tamlık
source: content/N7-functional-analysis/01-banach-spaces/02-bsp-complete.md
source_hash: "ec676683"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her Cauchy dizisinin yakınsadığı normlu bir uzaya [[banach-space|Banach uzayı]] denir (@def:nsp-banach-space). N3'te $C(K)$, $\ell^1$, $\ell^2$ ve $\ell^\infty$ uzaylarının Banach uzayı olduğu ispatlandı (@thm:nsp-ck-banach). Orada ayrıca Cauchy dizilerinden çoğu zaman daha kolay olan bir test verildi: normlu bir uzay, ancak ve ancak her mutlak yakınsak seri yakınsıyorsa tamdır ve bu durumda $\lVert \sum x_k \rVert \le \sum \lVert x_k \rVert$ olur (@thm:nsp-absolute-series).

::: example ex:bsp-geometric-series ($C[0, 1]$ içinde bir seri)
$k \ge 0$ için $u_k(x) = (x/2)^k$ olsun. O zaman $\lVert u_k \rVert_\infty = 2^{-k}$ ve $\sum 2^{-k} = 2$ olur, bu yüzden seri $C[0, 1]$ içinde mutlak yakınsaktır. Toplamı $f(x) = 2/(2 - x)$ fonksiyonudur. @thm:nsp-absolute-series teoremindeki kuyruk sınırı, $s_n = \sum_{k \le n} u_k$ kısmi toplamı için $\lVert f - s_n \rVert_\infty \le \sum_{k > n} 2^{-k} = 2^{-n}$ verir. $x = 1$ noktasında $f(1) - s_n(1) = 2^{-n}$ olur, yani sınır kesindir. @fig:bsp-absolute-series içindeki resim $s_0$'dan $s_3$'e kadar olan kısmi toplamları gösteriyor.
:::

::: figure fig:bsp-absolute-series {fig=n7-bsp-absolute-series width=0.7}
$n = 0, 1, 2, 3$ için $s_n(x) = \sum_{k = 0}^n (x/2)^k$ kısmi toplamları ve $[0, 1]$ üzerinde limitleri $f(x) = 2/(2 - x)$. $f - s_n$ farkı en büyük değerini $x = 1$ noktasında alır ve bu değer $2^{-n}$'dir.
:::

## $\ell^p$ uzayları

::: theorem thm:bsp-ellp-complete ($\ell^p$ uzayları tamdır)
$1 \le p \le \infty$ için $\ell^p$ bir Banach uzayıdır. $c_0$ ve $c$ alt uzayları $\ell^\infty$ içinde kapalıdır, bu yüzden onlar da Banach uzayıdır.
:::

::: proof
$1 \le p < \infty$ olsun; $p = \infty$ durumunu N3'te ispatladık. $\sum_n \lVert x^{(n)} \rVert_p < \infty$ olacak şekilde $x^{(n)} \in \ell^p$ alalım. @thm:nsp-absolute-series teoremini kullanırız.

1. Her $k$ konumu için $|x^{(n)}_k| \le \lVert x^{(n)} \rVert_p$ olur. Bu yüzden $\sum_n x^{(n)}_k$ serisi $\mathbb{R}$ içinde yakınsar. Bu toplam $y_k$ olsun ve $s^N = \sum_{n \le N} x^{(n)}$ olsun.
2. $K$ sayısını ve $N < L$ sayılarını sabitleyelim. $\mathbb{R}^K$ içindeki Minkowski eşitsizliği şunu verir:
$$ \Big( \sum_{k \le K} \Big| \sum_{N < n \le L} x^{(n)}_k \Big|^p \Big)^{1/p} \le \sum_{N < n \le L} \lVert x^{(n)} \rVert_p \le t_N , \qquad t_N = \sum_{n > N} \lVert x^{(n)} \rVert_p . $$
3. Önce $L \to \infty$, sonra $K \to \infty$ olsun. Bu, $\lVert y - s^N \rVert_p \le t_N$ eşitsizliğini verir. $N = 0$ için bu, $y \in \ell^p$ olduğunu gösterir. $t_N \to 0$ olduğundan seri $\ell^p$ içinde $y$'ye yakınsar.

N3'te $c_0$ uzayının $\ell^\infty$ içinde kapalı olduğunu ispatladık (@exr:nsp-c0-closed). $c$ için, $c$ içindeki $x^{(n)}$ dizisi $\ell^\infty$ içinde $x$'e yakınsasın. $|x_j - x_k| \le 2 \lVert x - x^{(n)} \rVert_\infty + |x^{(n)}_j - x^{(n)}_k|$ sınırı, $x$ dizisinin sayılardan oluşan bir Cauchy dizisi olduğunu gösterir. Bir Banach uzayının kapalı bir alt uzayı tamdır (@thm:cmpl-closed-subspace).
:::

::: lean thm:bsp-ellp-complete
:::

$\ell^p$ uzayı, $\mathbb{N}$ üzerindeki sayma ölçüsüne göre $L^p$ uzayıdır. Bu yüzden @thm:bsp-ellp-complete teoremi, Riesz-Fischer teoreminin de (@thm:lsp-riesz-fischer) bir durumudur. Bu teorem, N3, Bölüm 13'te söz verildiği gibi, $1 \le p \le \infty$ için her $L^p(\mu)$ uzayını bir Banach uzayı yapar. $c_{00}$ uzayı $\ell^\infty$ içinde kapalı değildir: kapanışı $c_0$'dır (@exr:nsp-c0-closed).

## Tamlama

Tam olmayan bir normlu uzay, $\mathbb{Q}$'nun $\mathbb{R}$ içinde durduğu gibi, bir Banach uzayı içinde yoğun olarak durur.

::: theorem thm:bsp-completion (Normlu bir uzayın tamlaması)
$X$ normlu bir uzay olsun. Bir $\widehat{X}$ Banach uzayı ve her $x$ için $\lVert \iota x \rVert = \lVert x \rVert$ olan, ayrıca $\iota(X)$ kümesi $\widehat{X}$ içinde yoğun olan bir $\iota \colon X \to \widehat{X}$ doğrusal dönüşümü vardır. $(Y, j)$ böyle ikinci bir çift ise, $\lVert \varphi z \rVert = \lVert z \rVert$ ve $\varphi \circ \iota = j$ koşullarını sağlayan tek bir $\varphi \colon \widehat{X} \to Y$ doğrusal birebir örten dönüşümü vardır.
:::

::: lean thm:bsp-completion
:::

İspat, noktaları $X$'in Cauchy dizilerinin sınıfları olan, @thm:cmpl-completion-exists teoremindeki metrik tamlamadan başlar. Toplamlar ve katlar terim terim alınır: $(x_n) + (y_n) = (x_n + y_n)$. $(x_n)$ sınıfının normu $\lim \lVert x_n \rVert$ olur. Asıl iş, bu işlemlerin bir sınıf içindeki seçime bağlı olmadığını ve @thm:cmpl-completion-exists teoremindeki teklik dönüşümünün doğrusal olduğunu göstermektir. Ayrıntılar @exr:bsp-completion-proof alıştırmasında isteniyor.

$X$, bir $Y$ Banach uzayının yoğun bir alt uzayı ise, içerme dönüşümüyle birlikte $Y$, $X$'in bir tamlamasıdır. Örneğin, $[0, 1]$ üzerinde sup normu verilmiş $P$ polinomlar uzayı tam değildir (@exr:nsp-polynomials-incomplete). Weierstrass yaklaşım teoremi gereğince (@thm:weierstrass-approximation), $P$ kümesi $C[0, 1]$ Banach uzayı içinde yoğundur. Bu yüzden $P$'nin tamlaması $C[0, 1]$'dir. Aynı biçimde, $\lVert \cdot \rVert_1$ normuyla $C[0, 1]$ uzayının tamlaması $L^1[0, 1]$'dir (@prop:cmpl-l1-incomplete). Gerçekten, $f \in L^1[0, 1]$ fonksiyonunu $\mathbb{R}$ üzerine $0$ ile genişletin, $L^1(\mathbb{R})$ içinde ona yakın, kompakt desteği olan sürekli bir $g$ alın (@thm:lsp-dense) ve $g$'yi $[0, 1]$ aralığına kısıtlayın.

::: example ex:bsp-c00-completion ($\ell^1$ içinde $c_{00}$ uzayının tamlaması)
Sonlu diziler uzayı $c_{00}$'a $\lVert \cdot \rVert_1$ normunu verin. $x^{(n)} = (1, \frac14, \frac19, \ldots, \frac1{n^2}, 0, 0, \ldots)$ olsun. $m > n$ için şu olur:
$$ \lVert x^{(m)} - x^{(n)} \rVert_1 = \sum_{k = n + 1}^{m} \frac1{k^2} < \sum_{k = n + 1}^{\infty} \frac1{k (k - 1)} = \frac1n , $$
yani $(x^{(n)})$ bir Cauchy dizisidir. Bu dizi $\ell^1$ içinde $x = (1/k^2)_k$ dizisine yakınsar ve $\lVert x - x^{(n)} \rVert_1 < 1/n$ olur. $x$'in her terimi sıfırdan farklıdır, bu yüzden $x \notin c_{00}$ olur ve dizinin $c_{00}$ içinde limiti yoktur. Her $y \in \ell^1$, $\sum_{k > n} |y_k| \to 0$ olduğundan kesilmiş dizilerinin limitidir. Demek ki $c_{00}$, Banach uzayı $\ell^1$ içinde yoğundur ve tamlaması $\ell^1$'dir.
:::

::: check chk:bsp-complete
1. $[0, 1]$ üzerinde $u_k(x) = x^k / k!$ olsun. $\sum u_k$ serisinin $C[0, 1]$ içinde mutlak yakınsak olduğunu gösterin ve $\lVert e^x - s_n \rVert_\infty$ için bir sınır verin.
2. $\lVert \cdot \rVert_2$ normuyla $c_{00}$ tam mıdır? Tamlaması nedir?
3. @thm:bsp-ellp-complete teoreminin ispatında neden $K \to \infty$ olmadan önce $L \to \infty$ yapıyoruz?
:::
