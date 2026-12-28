---
title: Düzgün yakınsaklık
source: content/N1-calculus/14-function-series/02-fs-uniform.md
source_hash: "c7d06264"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1]$ üzerinde $f_n(x) = x/n$ için tek bir sınır bütün noktalara yeter: her $x \in [0, 1]$ için $|f_n(x) - 0| \le 1/n$. Bu yüzden her $\varepsilon > 0$ için $N > 1/\varepsilon$ olan her $N$ bütün noktalarda aynı anda işe yarar. $[0, 1)$ üzerinde $x^n$ için @pit:fs-n-depends-on-x işe yarayan tek bir $N$ olmadığını gösterdi. Fark yine niceleyicilerin sırasıdır, tıpkı Bölüm 6'daki düzgün süreklilikte olduğu gibi.

::: definition def:uniform-convergence (Düzgün yakınsaklık)
$f_n, f : D \to \mathbb{R}$ olsun. Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $N$ varsa, $(f_n)$ dizisi $D$ üzerinde $f$'ye düzgün yakınsar; buna **düzgün yakınsaklık** (uniform convergence) denir. Koşul şudur:
$$ |f_n(x) - f(x)| < \varepsilon \quad\text{şu değerlerin her biri için: } n \ge N \text{ ve } x \in D . $$ {#eq:fs-uniform}
:::

::: lean def:uniform-convergence
:::

Burada $N$ yalnızca $\varepsilon$'a bağlıdır. Düzgün yakınsaklık, aynı $f$'ye noktasal yakınsaklığı verir: @eq:fs-uniform içinde $x$'i sabitleyin. Resimde, bütün $n \ge N$ için $f_n$'nin grafiği, $D$'nin tamamı üzerinde, $f$'nin grafiği çevresindeki $\varepsilon$ yarı yüksekliğindeki şeridin içinde kalır. @fig:fs-uniform-band, her şeride giren bir diziyi ve her $n$ için şeridi terk eden bir diziyi gösteriyor.

::: figure fig:fs-uniform-band {fig=n1-uniform-band width=1}
(a) $[-1, 1]$ üzerinde $|x|$ çevresindeki $\varepsilon = 0.25$ yarı yüksekliğindeki şerit ve $n = 2$ (kesikli) ile $n = 5$ için $f_n(x) = \sqrt{x^2 + 1/n^2}$. Hata en çok $1/n$'dir, bu yüzden $f_5$ şeritte kalır; $f_2$ ise 0 yakınında şeridi terk eder. (b) $[0, 1)$ üzerinde $x^n$'nin $0$ limiti çevresindeki $0.2$ yarı yüksekliğindeki şerit. $x^n$'nin grafiği şeridi $x = 0.2^{1/n}$ noktasında terk eder: $n = 5$ için $0.7248$'de, $n = 20$ için $0.9227$'de. $n$ ne kadar büyük olursa olsun her $x^n$ şeridi terk eder.
:::

$D$ üzerindeki en büyük hata sonucu belirler, bu yüzden ona bir ad veririz.

::: definition def:uniform-norm (Düzgün norm)
$g : D \to \mathbb{R}$ sınırlı olsun. $g$'nin $D$ üzerindeki **düzgün norm**u (uniform norm) şudur:
$$ \lVert g \rVert_D = \sup_{x \in D} |g(x)| . $$
$D$ açıkça belliyse $\lVert g \rVert$ yazarız.
:::

::: lean def:uniform-norm
:::

$\{|g(x)| : x \in D\}$ kümesi sınırlı ve boş olmadığından, supremum tamlık aksiyomuyla (@def:reals-supremum) vardır. $[a, b]$ üzerinde sürekli $g$ için supremum, @thm:extreme-value gereğince bir maksimumdur. Norm fonksiyonlar arasındaki uzaklığı ölçer: $\lVert f - g \rVert_D$, iki grafik arasındaki $D$ üzerindeki en büyük dikey açıklıktır; hiçbir açıklık en büyük değilse açıklıkların supremumudur.

::: proposition prop:fs-norm-rules (Düzgün normun kuralları)
$g, h : D \to \mathbb{R}$ sınırlı ve $c \in \mathbb{R}$ olsun. O zaman $\lVert g \rVert_D \ge 0$ olur ve eşitlik yalnızca $g = 0$ için sağlanır; $\lVert cg \rVert_D = |c|\,\lVert g \rVert_D$ olur; ayrıca
$$ \lVert g + h \rVert_D \le \lVert g \rVert_D + \lVert h \rVert_D . $$
:::

::: proof
İlk iki kural, her noktada $|g(x)|$ için geçerli aynı kurallardan çıkar. Üçüncüsü için, her $x \in D$ olmak üzere @thm:reals-triangle gereğince $|g(x) + h(x)| \le |g(x)| + |h(x)| \le \lVert g \rVert_D + \lVert h \rVert_D$ olur. Böylece sağ taraf, $\{|g(x) + h(x)| : x \in D\}$ kümesinin bir üst sınırıdır ve supremum bu sınırdan büyük olamaz.
:::

::: lean prop:fs-norm-rules
:::

::: proposition prop:fs-uniform-norm (Norm yoluyla düzgün yakınsaklık)
$f_n, f : D \to \mathbb{R}$ olsun. O zaman $D$ üzerinde $f_n \to f$ düzgün yakınsaklığı, ancak ve ancak yeterince büyük her $n$ için $f_n - f$ sınırlıysa ve $\lVert f_n - f \rVert_D \to 0$ ise gerçekleşir.
:::

::: proof
$f_n \to f$ düzgün olsun ve $\varepsilon > 0$ verilsin. @eq:fs-uniform içindeki gibi $N$ alın. $n \ge N$ için $\varepsilon$ sayısı, $D$ üzerinde $|f_n(x) - f(x)|$ değerlerinin bir üst sınırıdır; bu yüzden $f_n - f$ sınırlıdır ve $\lVert f_n - f \rVert_D \le \varepsilon$ olur. Dolayısıyla $\lVert f_n - f \rVert_D \to 0$ olur. Tersine, $n \ge N$ için $\lVert f_n - f \rVert_D < \varepsilon$ olsun. O zaman bütün $x \in D$ ve $n \ge N$ için $|f_n(x) - f(x)| \le \lVert f_n - f \rVert_D < \varepsilon$ olur.
:::

::: lean prop:fs-uniform-norm
:::

Bu, verilen bir dizi için yöntemi verir. Önce noktasal limit $f$'yi bulun. Sonra $M_n = \lVert f_n - f \rVert_D$ sayısını hesaplayın ya da sınırlayın. $M_n \to 0$ ise yakınsaklık düzgündür. $M_n \not\to 0$ ise düzgün değildir. Bunu göstermek için, sonsuz sayıda $n$ için $|f_n(x_n) - f(x_n)| \ge \varepsilon$ olacak biçimde $x_n \in D$ noktaları ve bir $\varepsilon > 0$ bulmak yeter.

::: example ex:fs-uniform (Düzgün yakınsaklığa karar vermek)
1. $0 < a < 1$ için $[0, a]$ üzerinde $x^n$. Limit 0'dır ve $x^n$ artan olduğundan $\lVert x^n \rVert_{[0, a]} = a^n \to 0$ olur. Yakınsaklık düzgündür. $[0, 1)$ üzerinde norm her $n$ için 1'dir, bu yüzden orada yakınsaklık düzgün değildir.
2. $[-1, 1]$ üzerinde $f_n(x) = \sqrt{x^2 + 1/n^2}$, limiti $|x|$. İfadeyi $\sqrt{x^2 + 1/n^2} + |x| \ge 1/n$ ile çarpın ve bölün:
$$ 0 \le f_n(x) - |x| = \frac{1/n^2}{\sqrt{x^2 + 1/n^2} + |x|} \le \frac{1/n^2}{1/n} = \frac1n , $$
eşitlik $x = 0$ noktasında sağlanır. Böylece $\lVert f_n - |x| \rVert = 1/n \to 0$ olur ve yakınsaklık düzgündür.
3. $[0, 1]$ üzerinde $h_n(x) = \dfrac{nx}{1 + n^2x^2}$. $x = 0$ noktasında bütün değerler 0'dır ve $x > 0$ için $0 \le h_n(x) \le nx/(n^2x^2) = 1/(nx) \to 0$ olur. Yani $h_n \to 0$ noktasal olarak gerçekleşir. Ama her $n$ için $h_n(1/n) = \tfrac12$ olduğundan, $x_n = 1/n$ noktaları ve $\varepsilon = \tfrac12$, yakınsaklığın düzgün olmadığını gösterir. $a > 0$ olmak üzere $[a, 1]$ üzerinde $1/(nx) \le 1/(na)$ sınırı $\lVert h_n \rVert_{[a, 1]} \le 1/(na) \to 0$ verir, yani orada yakınsaklık düzgündür.
:::

Üçüncü örnekte 0 limiti süreklidir, ama yakınsaklık yine de düzgün değildir: sabit yükseklikteki bir tümsek 0 noktasına doğru koşar. Limiti bilmeden düzgün yakınsaklığı ispatlamak için, Bölüm 4'teki serilerde olduğu gibi bir Cauchy ölçütü kullanırız.

::: proposition prop:uniform-cauchy (Düzgün yakınsaklık için Cauchy ölçütü)
Bir $f_n : D \to \mathbb{R}$ fonksiyon dizisi, $D$ üzerinde bir fonksiyona ancak ve ancak şu koşul sağlanıyorsa düzgün yakınsar: her $\varepsilon > 0$ için öyle bir $N$ vardır ki
$$ |f_n(x) - f_m(x)| < \varepsilon \quad\text{şu değerlerin her biri için: } m, n \ge N \text{ ve } x \in D . $$ {#eq:fs-uniform-cauchy}
:::

::: proof
$f_n \to f$ düzgün olsun ve $n \ge N$ ile bütün $x$ için $|f_n(x) - f(x)| < \varepsilon/2$ olacak biçimde $N$ alın. $m, n \ge N$ için $|f_n(x) - f_m(x)| \le |f_n(x) - f(x)| + |f(x) - f_m(x)| < \varepsilon$ olur.

Tersine, @eq:fs-uniform-cauchy sağlansın. Her sabit $x \in D$ için $(f_n(x))$, sayılardan oluşan bir Cauchy dizisidir; bu yüzden @thm:cauchy-criterion gereğince bir limiti vardır. Ona $f(x)$ deyin. $\varepsilon > 0$ olsun ve @eq:fs-uniform-cauchy içinde $\varepsilon/2$ için $N$ alın. $n \ge N$ ve $x \in D$ sabit olsun. Bütün $m \ge N$ için $|f_n(x) - f_m(x)| < \varepsilon/2$ olur. $m \to \infty$ yapın: @prop:limit-preserves-le gereğince $|f_n(x) - f(x)| \le \varepsilon/2 < \varepsilon$ olur. Bu, bütün $n \ge N$ ve bütün $x \in D$ için geçerlidir, yani $f_n \to f$ düzgündür.
:::

::: lean prop:uniform-cauchy
:::

::: pitfall pit:fs-uniform-pieces
Bir kümeler ailesinin her kümesi üzerinde düzgün yakınsaklık, onların birleşimi üzerinde düzgün yakınsaklığı vermez. $x^n$ kuvvetleri, $a < 1$ olan her $[0, a]$ üzerinde düzgün yakınsar ama bu aralıkların birleşimi olan $[0, 1)$ üzerinde düzgün yakınsamaz: $a^n$ sınırı, $a$ 1'e yaklaştıkça kötüleşir. İki kümenin ya da sonlu sayıda kümenin birleşimi için önerme doğrudur; $N$'lerin en büyüğünü alın.
:::

::: check chk:fs-uniform
1. $\lVert x - x^2 \rVert_{[0, 1]}$ değerini hesaplayın.
2. $f_n(x) = \dfrac{x}{1 + nx}$, $[0, \infty)$ üzerinde düzgün olarak 0'a yakınsar mı?
3. $f_n(x) = x/n$, $\mathbb{R}$ üzerinde düzgün olarak 0'a yakınsar mı? $[-5, 5]$ üzerinde?
:::
