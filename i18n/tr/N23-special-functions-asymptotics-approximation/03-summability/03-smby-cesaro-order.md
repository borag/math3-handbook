---
title: "Her mertebeden Cesàro ortalamaları"
source: content/N23-special-functions-asymptotics-approximation/03-summability/03-smby-cesaro-order.md
source_hash: "316b22cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

Cesàro ortalamaları $1 - 2 + 3 - 4 + \cdots$ serisini toplamaz, ama toplamaya yaklaşır: yığılma noktaları $\frac12$ ve $0$'dır ve bunların ortalaması $\frac14$'tür. Bu yüzden yeniden ortalama alırız. Bunu yapmanın iki yolu vardır. Biri ortalamaların ortalamalarını almaktır; bu, Hölder yöntemidir. Öteki yinelenen toplamlarla çalışır ve yalnızca en sonda böler. Daha basit formüller verir ve tam sayı olmayan mertebeler için de anlamlıdır.

Bir $k$ gerçek sayısı ve bir $n \ge 0$ tam sayısı için şu olsun:
$$ A_n^k = \frac{(k + 1)(k + 2) \cdots (k + n)}{n!} = \frac{(k + 1)_n}{n!} , \qquad A_0^k = 1 . $$ {#eq:smby-binomials}
Burada $(s)_n = s (s + 1) \cdots (s + n - 1)$'dir. $k$ üst indisi bir kuvvet değildir. $k \ge 0$ tam sayısı için bu, $\binom{n + k}{k}$ binom katsayısıdır, dolayısıyla $A_n^0 = 1$ ve $A_n^1 = n + 1$'dir. $k > -1$ için bütün çarpanlar pozitiftir, dolayısıyla $A_n^k > 0$'dır. Binom serisi (@prop:cps-binomial) şunu söyler:
$$ \sum_{n=0}^{\infty} A_n^k x^n = (1 - x)^{-k-1} , \qquad |x| < 1 , $$ {#eq:smby-generating}
çünkü $\binom{-k-1}{n} (-1)^n = A_n^k$'dir. Bu serilerden ikisini @thm:cauchy-product ile çarpar ve katsayıları karşılaştırırız:
$$ \sum_{j=0}^{n} A_{n-j}^{a} A_j^{b} = A_n^{a + b + 1} , \qquad a, b \in \mathbb{R} . $$ {#eq:smby-convolution}
Bu sayıların büyüklüğü için Gauss'un @eq:gz-gauss limitini $z = k + 1$'de kullanırız. Şunu verir:
$$ A_n^k \sim \frac{n^k}{\Gamma(k + 1)} , \qquad n \to \infty , \quad k \ne -1, -2, \dots $$ {#eq:smby-binomial-size}

::: definition def:smby-cesaro-order (k. mertebeden Cesàro ortalamaları) {lean="none: Mathlib has only the Cesàro means of order 1"}
$k > -1$ bir gerçek sayı olsun. Şu sayıya $\sum a_n$ serisinin **$k$. mertebeden Cesàro ortalaması** (Cesàro mean of order $k$) denir:
$$ \sigma_n^k = \frac{1}{A_n^k} \sum_{j=0}^{n} A_{n-j}^k a_j . $$ {#eq:smby-cesaro-order}
$n \to \infty$ iken $\sigma_n^k \to s$ oluyorsa seri $s$'ye *$(C, k)$ toplanabilirdir*.
:::

$\sigma_n^k$'deki $k$ indisi mertebedir, kuvvet değildir. Pay için $S_n^k = \sum_{j \le n} A_{n-j}^k a_j$ yazarız, dolayısıyla $S_n^0 = s_n$ kısmi toplamdır. Payların ne yaptığını üreteç fonksiyonu gösterir. $\sum a_n x^n$ küçük $|x|$ için yakınsıyorsa
$$ \sum_{n=0}^{\infty} S_n^k x^n = (1 - x)^{-k-1} \sum_{n=0}^{\infty} a_n x^n . $$ {#eq:smby-numerators}
Demek ki bir $(1 - x)^{-1}$ çarpanı daha, bir toplama daha demektir: $S_n^{k+1} = S_0^k + S_1^k + \dots + S_n^k$. Bu, $a = 0$ ve $b = k$ ile @eq:smby-convolution eşitliğidir. Aynı eşitlik $a = k - 1$ ve $b = 0$ ile, ortalamayı kısmi toplamların bir ortalaması olarak verir:
$$ \sigma_n^k = \frac{1}{A_n^k} \sum_{j=0}^{n} A_{n-j}^{k-1} s_j . $$ {#eq:smby-cesaro-partial}
$k = 0$ için ortalama $s_n$'dir, dolayısıyla $(C, 0)$ yakınsaklıktır. $k = 1$ için ortalama, bilinen [[cesaro-mean|Cesàro ortalamasıdır]].

::: example ex:smby-orders (1 - 2 + 3 - 4 + ... için 1. ve 2. mertebe)
Kısmi toplamlar $1, -1, 2, -2, 3, -3, \dots$'tür. Bunların toplamları $S_n^1 = 1, 0, 2, 0, 3, 0, \dots$'dır. Dolayısıyla $S_n^2$, $m = \lfloor \frac n2 \rfloor$ ile $1 + 2 + \dots + (m + 1)$'dir ve şu elde edilir:
$$ \sigma_n^2 = \frac{(m + 1)(m + 2)}{2} \cdot \frac{2}{(n + 1)(n + 2)} = \frac{(m + 1)(m + 2)}{(n + 1)(n + 2)} \to \frac14 . $$
Seri $\frac14$'e, yani Abel ortalamalarıyla bulduğumuz sayıya $(C, 2)$ toplanabilirdir. 999 terimle ($n = 998$) 1. mertebeden ortalama $\frac{500}{999} = 0.5005$, 2. mertebeden ortalama $\frac{250\,500}{999\,000} = 0.25075$'tir. 1000 terimle bu iki sayı $0$ ve $\frac{250\,500}{1\,001\,000} = 0.25025$'tir. @fig:smby-orders 0'dan 3'e kadar olan mertebelerden ortalamaları gösterir.
:::

::: figure fig:smby-orders {fig=n23-smby-orders width=1}
$1 - 2 + 3 - 4 + \cdots$ serisinin $0 \le n \le 30$ için $\sigma_n^k$ ortalamaları: (a) $k = 0$, (b) $k = 1$, (c) $k = 2$ ve (d) $k = 3$. (a)'daki kısmi toplamlar büyür ve resim $|s_n| \le 3$ olanları gösterir. 1. mertebeden ortalamaların yığılma noktaları $0$ ve $\frac12$'dir. 2. ve 3. mertebeden ortalamalar $\frac14$'e (kesikli doğru) yakınsar.
:::

## Daha büyük bir mertebe daha çok seriyi toplar

::: theorem thm:smby-cesaro-inclusion (Mertebelerin kapsaması) {lean="none: Mathlib has only the Cesàro means of order 1"}
$-1 < k < l$ olsun. Bir seri $s$'ye $(C, k)$ toplanabilirse $s$'ye $(C, l)$ toplanabilirdir.
:::

::: proof
$a = l - k - 1$ ve $b = k$ ile @eq:smby-convolution gereğince $S_n^l = \sum_{j \le n} A_{n-j}^{l-k-1} S_j^k$'dir. Bu, $(1 - x)^{-l-1} = (1 - x)^{-(l-k)} (1 - x)^{-k-1}$ eşitliğinde katsayıların karşılaştırılmasıdır ve her $(a_n)$ dizisi için doğrudur, çünkü $S_n^l$ yalnızca $a_0, \dots, a_n$'ye bağlıdır. $S_j^k = A_j^k \sigma_j^k$ ile şunu elde ederiz:
$$ \sigma_n^l = \sum_{j=0}^{n} c_{nj} \, \sigma_j^k , \qquad c_{nj} = \frac{A_{n-j}^{l-k-1} A_j^k}{A_n^l} . $$ {#eq:smby-order-change}
Bu üçgensel matris için @thm:smby-silverman-toeplitz teoreminin koşullarını kontrol ederiz. $l - k - 1 > -1$ ve $k > -1$ olduğundan bütün $c_{nj}$'ler pozitiftir. $j$ üzerinden toplamları @eq:smby-convolution gereğince 1'dir. Bu, koşul 1 ve 3'tür. Sabit $j$ ve $n \to \infty$ için @eq:smby-binomial-size şunu verir:
$$ c_{nj} \sim A_j^k \, \frac{\Gamma(l + 1)}{\Gamma(l - k)} \cdot \frac{(n - j)^{l-k-1}}{n^l} , $$
ve bu, $n^{-k-1}$ büyüklüğündedir. $k > -1$ olduğundan, $l < 1$ ya da $k < 0$ iken bile 0'a yakınsar. Demek ki matris düzenlidir ve $\sigma_n^l \to s$ olur.
:::

$k = 0$ ile teorem, $(C, l)$'nin her $l > 0$ için düzenli olduğunu söyler. $-1 < k < 0$ için durum tersinedir: $(C, k)$ toplanabilir bir seri yakınsar, ama her yakınsak seri $(C, k)$ toplanabilir değildir. Gerçekten, @eq:smby-cesaro-partial eşitliğinde $s_n$'nin ağırlığı $\frac{1}{A_n^k}$'dir. Bu sonsuza ıraksar, çünkü $k < 0$ için $A_n^k \to 0$'dır. Dolayısıyla @thm:smby-silverman-toeplitz teoreminin 1. koşulu sağlanmaz.

## Cesàro ortalamaları ve Abel limiti

N8, bilinen Cesàro ortalamalarıyla Abel ortalamalarının aynı toplamı verdiğini gösterir (@prop:fejr-cesaro-abel). Aynısı her mertebe için doğrudur.

::: theorem thm:smby-cesaro-abel (Her mertebeden Cesàro, Abel'i gerektirir) {lean="none: Mathlib has only the Cesàro means of order 1"}
$k > -1$ olsun ve $\sum a_n$, $s$'ye $(C, k)$ toplanabilir olsun. O zaman $\sum a_n x^n$, $|x| < 1$ için mutlak yakınsar ve toplamı $x \to 1-$ iken $s$'ye yakınsar.
:::

::: proof
*Yakınsaklık.* $\sigma_n^k$ ortalamaları yakınsar, dolayısıyla sınırlıdır ve bir $C$ sabiti için $|S_n^k| \le C A_n^k$'dir. @eq:smby-generating gereğince $g(x) = \sum S_n^k x^n$ serisi $|x| < 1$ için mutlak yakınsar. Bu seriyi, yine mutlak yakınsayan $(1 - x)^{k+1} = \sum A_n^{-k-2} x^n$ serisiyle çarparız. Çarpımda $x^n$'nin katsayısı $\sum_{j \le n} A_{n-j}^{-k-2} S_j^k$'dir. @eq:smby-convolution gereğince bu $\sum_{i \le n} A_{n-i}^{-1} a_i = a_n$'dir, çünkü $A_0^{-1} = 1$ ve $m \ge 1$ için $A_m^{-1} = 0$'dır. @thm:cauchy-product gereğince $\sum a_n x^n$ mutlak yakınsar ve şu geçerlidir:
$$ \sum_{n=0}^{\infty} a_n x^n = (1 - x)^{k+1} \sum_{n=0}^{\infty} S_n^k x^n , \qquad |x| < 1 . $$ {#eq:smby-abel-cesaro}

*Limit.* $0 < x < 1$ olsun. @eq:smby-generating gereğince, pozitif gerçek kuvvetle, $1 = (1 - x)^{k+1} \sum A_n^k x^n$'dir. Dolayısıyla
$$ \sum_{n=0}^{\infty} a_n x^n - s = \sum_{n=0}^{\infty} w_n(x) (\sigma_n^k - s) , \qquad w_n(x) = (1 - x)^{k+1} A_n^k x^n . $$
$w_n(x)$ ağırlıkları pozitiftir ve toplamları 1'dir. Sabit $n$ için $x \to 1-$ iken 0'a yakınsarlar, çünkü $k + 1 > 0$'dır. $(0, 1)$ içinde $x_m \to 1$ olan her dizi için $(w_n(x_m))_{m, n}$ matrisi @thm:smby-silverman-toeplitz teoreminin 1. ve 2. koşullarını sağlar ve $\sigma_n^k - s$ sıfıra yakınsayan bir dizidir. Demek ki toplam 0'a yakınsar.
:::

Demek ki Abel yöntemi bütün $(C, k)$ yöntemlerinin hepsinden birden daha güçlüdür. Kesin olarak daha güçlüdür: @exr:smby-abel-not-cesaro alıştırmasında, Abel toplamı olan ve hiçbir $k$ için $(C, k)$ toplanabilir olmayan bir seri vardır. Sonraki sonuç böyle bir iddia için hızlı bir test verir.

::: proposition prop:smby-cesaro-growth (Terimlerin büyüklüğü) {lean="none: Mathlib has only the Cesàro means of order 1"}
$k \ge 0$ bir tam sayı olsun. $\sum a_n$, $(C, k)$ toplanabilirse $n \to \infty$ iken $a_n = o(n^k)$ olur.
:::

::: proof
Toplam $s$ olsun ve $\varepsilon_n \to 0$ ile $S_n^k = A_n^k (s + \varepsilon_n)$ yazın. Son ispatta $a_n = \sum_{j=0}^{n} A_j^{-k-2} S_{n-j}^k$ olduğunu gördük. Burada $A_j^{-k-2} = (-1)^j \binom{k+1}{j}$'dir ve $j > k + 1$ için bu 0'dır. Dolayısıyla $n \ge k + 1$ için
$$ a_n = s \sum_{j=0}^{k+1} (-1)^j \binom{k + 1}{j} A_{n-j}^k + \sum_{j=0}^{k+1} (-1)^j \binom{k + 1}{j} A_{n-j}^k \, \varepsilon_{n-j} . $$
Birinci toplam @eq:smby-convolution gereğince $\sum_j A_j^{-k-2} A_{n-j}^k = A_n^{-1} = 0$'dır. İkinci toplamın $k + 2$ terimi vardır. Her terim, bir sabit ile $A_{n-j}^k \, \varepsilon_{n-j}$'nin çarpımıdır ve $A_{n-j}^k \le A_n^k = O(n^k)$'dir. Demek ki her biri $o(n^k)$'dir.
:::

$k = 0$ için bu, yakınsak bir serinin terimlerinin 0'a yakınsadığı yolundaki iyi bilinen olgudur. $k = 1$ için, $\sum (-1)^n (n + 1)$'in $(C, 1)$ toplanabilir olmadığına yeni bir ispat verir, çünkü $n + 1$, $o(n)$ değildir. Genel olarak $m \ge 0$ tam sayısı için $\sum (-1)^n (n + 1)^m$, $(C, m)$ toplanabilir değildir.

::: pitfall pit:smby-growth-converse (Küçük terimler yetmez)
$a_n = o(n^k)$ koşulu gereklidir ama yeterli değildir. $\sum \frac{1}{n + 1}$ serisinin terimleri 0'a yakınsar, ama seri hiçbir $k$ için $(C, k)$ toplanabilir değildir. Olsaydı @thm:smby-cesaro-abel gereğince bir Abel toplamı olurdu; oysa $x \to 1-$ iken $\sum \frac{x^n}{n + 1} = \frac1x \ln \frac{1}{1 - x} \to \infty$ olur.
:::

::: check chk:smby-cesaro-order
1. $n = 0, 1, 2, 3$ için $A_n^{1/2}$'yi hesaplayın ve @eq:smby-convolution eşitliğini $a = b = -\frac12$ ve $n = 2$ için kontrol edin.
2. Bir seri $(C, \frac12)$ toplanabilirdir. @thm:smby-cesaro-inclusion ve @prop:smby-cesaro-growth terimleri hakkında ne söyler?
3. @thm:smby-cesaro-abel ispatında neden $k > -1$ gerekir ve bu nerede devreye girer?
:::
