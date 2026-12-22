---
title: Fonksiyon uzayları tamdır
source: content/N3-real-analysis/03-complete-spaces/03-cmpl-function-spaces.md
source_hash: "9197e9ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^m$ için yapılan ispat, limiti her seferinde bir koordinat için buldu ve sonra sonlu sayıda $N_k$ indisinin maksimumunu kullandı. Sonsuz bir küme üzerinde bir fonksiyonda ya da sonsuz terimli bir dizide sonsuz sayıda koordinat vardır ve sonsuz sayıda indisin maksimumu bulunmayabilir. Aşağıdaki akıl yürütme bundan kaçınır. $N$'yi önce Cauchy özelliğinden seçer ve öbür indisi bir eşitsizlikte sonsuza götürür.

::: theorem thm:cmpl-bounded-functions (Sınırlı fonksiyonlar uzayı tamdır)
Her $X$ kümesi için, $X \to \mathbb{R}$ sınırlı fonksiyonlarının düzgün uzaklık $d_\infty$ ile oluşturduğu $B(X)$ uzayı tamdır.
:::

::: proof
$(f_n)$, $B(X)$ uzayının bir Cauchy dizisi olsun. Her $x \in X$ için $|f_n(x) - f_m(x)| \le d_\infty(f_n, f_m)$ olduğundan $(f_n(x))$ gerçek sayıların bir Cauchy dizisidir. Cauchy ölçütüne göre bir limiti vardır ve bu limite $f(x)$ diyoruz. Bu, bir $f \colon X \to \mathbb{R}$ fonksiyonu tanımlar. Şimdi bu fonksiyonun $B(X)$ içinde olduğunu ve $f_n \to f$ olduğunu gösteriyoruz.

$\varepsilon > 0$ olsun ve $m, n \ge N$ için $d_\infty(f_n, f_m) < \varepsilon$ olacak biçimde $N$ seçin. $n \ge N$ ve $x \in X$ sabitleyin. Her $m \ge N$ için
$$ |f_n(x) - f_m(x)| < \varepsilon . $$
$m \to \infty$ olsun. Sol taraf $|f_n(x) - f(x)|$ değerine yakınsar, dolayısıyla $|f_n(x) - f(x)| \le \varepsilon$ olur. Bu, her $x$ için aynı $N$ ile geçerlidir. $n = N$ almak $|f(x)| \le |f_N(x)| + \varepsilon$ verir, yani $f$ sınırlıdır ve $B(X)$ içindedir. $x$ üzerinden supremum almak her $n \ge N$ için $d_\infty(f_n, f) \le \varepsilon$ verir. Böylece $B(X)$ içinde $f_n \to f$ olur.
:::

::: lean thm:cmpl-bounded-functions
:::

İspattaki $f$ limiti, $f_n$ fonksiyonlarının noktasal limitidir ve yakınsama düzgündür; N1'deki düzgün yakınsaklık için Cauchy ölçütünde (@prop:uniform-cauchy) olduğu gibi. @fig:cmpl-uniform-limit, $f_N$ etrafındaki yarı genişliği $\varepsilon$ olan ve sonraki tüm terimleri ile limiti içinde tutan bandı gösterir.

::: figure fig:cmpl-uniform-limit {fig=n3-cmpl-uniform-limit width=0.8}
$[0, 2\pi]$ üzerinde $f_n(x) = \sum_{k=1}^n \sin(kx)/k^2$ kısmi toplamları, düzgün uzaklık için bir Cauchy dizisi oluşturur. $f_3$ etrafında yarı genişliği $\varepsilon = \tfrac13$ olan bant gölgelenmiştir. Sonraki toplamlar $f_6$ ve $f_{40}$ bunun içinde kalır, limit de öyle, çünkü $\sum_{k > 3} 1/k^2 < \tfrac13$.
:::

Bölüm 1'deki iki uzay özel durumlardır. Sınırlı dizilerin $\ell^\infty$ uzayı $B(\mathbb{N})$'dir, dolayısıyla tamdır. Sürekli fonksiyonların düzgün uzaklıkla donatılmış $C[a, b]$ uzayı, $B([a, b])$ uzayının bir alt kümesidir, çünkü $[a, b]$ üzerinde sürekli bir fonksiyon sınırlıdır.

::: corollary cor:cmpl-continuous-functions ($C[a, b]$ uzayı tamdır)
Düzgün uzaklık $d_\infty$ ile $C[a, b]$ uzayı tamdır.
:::

::: proof
Sürekli fonksiyonların $B([a, b])$ içindeki bir limiti düzgün bir limittir, bu yüzden @thm:uniform-limit-continuous gereğince süreklidir. Böylece @thm:mtop-closed-sequential gereğince $C[a, b]$, $B([a, b])$ içinde kapalı bir kümedir ve @thm:cmpl-closed-subspace gereğince tamdır.
:::

::: lean cor:cmpl-continuous-functions
:::

$N$'yi sabitleyip öbür indisi sonsuza götürme fikri, $\ell^2$ içindeki kareler toplamı için de, her seferinde bir kısmi toplamla çalışır.

::: proposition prop:cmpl-l2-complete ($\ell^2$ uzayı tamdır)
Kareleri toplanabilir dizilerin $d_2$ metriğiyle oluşturduğu $\ell^2$ uzayı tamdır.
:::

::: proof
$(x^{(n)})$, $\ell^2$ uzayının bir Cauchy dizisi olsun ve $x^{(n)}$ dizisinin $k$. terimini $x^{(n)}_k$ ile yazalım. $|x^{(n)}_k - x^{(m)}_k| \le d_2(x^{(n)}, x^{(m)})$ olduğundan her $(x^{(n)}_k)_n$ dizisi gerçek sayıların bir Cauchy dizisidir ve bir $y_k$ limiti vardır. $y = (y_k)$ olsun.

$\varepsilon > 0$ olsun ve $m, n \ge N$ için $d_2(x^{(n)}, x^{(m)}) < \varepsilon$ olacak biçimde $N$ seçin. $n \ge N$ ve bir $K$ sayısı sabitleyin. $m \ge N$ için
$$ \sum_{k=1}^K \big( x^{(n)}_k - x^{(m)}_k \big)^2 \le d_2\big(x^{(n)}, x^{(m)}\big)^2 < \varepsilon^2 . $$
Bu sonlu toplamda $m \to \infty$ olsun: $\sum_{k=1}^K (x^{(n)}_k - y_k)^2 \le \varepsilon^2$. Sınır her $K$ için geçerlidir, bu yüzden $\sum_k (x^{(n)}_k - y_k)^2$ serisi yakınsar ve toplamı en çok $\varepsilon^2$'dir. Böylece $x^{(n)} - y$ dizisi $\ell^2$ içindedir. Gerçek $a$ ve $b$ için $(a - b)^2 \le 2a^2 + 2b^2$ olduğundan, $\ell^2$ içindeki iki dizinin farkı $\ell^2$ içindedir. Dolayısıyla $y = x^{(n)} - (x^{(n)} - y)$ dizisi $\ell^2$ içindedir. Son olarak her $n \ge N$ için $d_2(x^{(n)}, y) \le \varepsilon$ olur, yani $x^{(n)} \to y$.
:::

::: lean prop:cmpl-l2-complete
:::

Aynı ispat mutlak değerlerin toplamlarıyla yapılırsa $\ell^1$ uzayının tam olduğunu gösterir (@exr:cmpl-l1-complete).

## Tam olmayan bir fonksiyon uzayı

$C[0, 1]$ uzayı, Bölüm 1'den ikinci bir metrik taşır: @prop:ms-l1-distance içindeki $L^1$ uzaklığı $d_1(f, g) = \int_0^1 |f - g|$. Bu uzaklıkla uzay tam değildir. Nedeni, bir sıçramaya alan bakımından sürekli fonksiyonlarla yaklaşılabilmesidir.

::: proposition prop:cmpl-l1-incomplete ($L^1$ uzaklığı tam değildir)
$L^1$ uzaklığı $d_1$ ile $C[0, 1]$ uzayı tam değildir.
:::

::: proof
$n \ge 2$ için $f_n$, @fig:cmpl-tent-l1 içindeki gibi, $[0, \tfrac12]$ üzerinde $0$ olan, $[\tfrac12, \tfrac12 + \tfrac1n]$ üzerinde doğrusal olarak $0$'dan $1$'e yükselen ve $[\tfrac12 + \tfrac1n, 1]$ üzerinde $1$ olan rampa olsun. $m > n$ için $f_n$ ile $f_m$ grafikleri yalnızca $[\tfrac12, \tfrac12 + \tfrac1n]$ üzerinde farklıdır ve aralarındaki bölge yüksekliği $1$, tabanı $\tfrac1n - \tfrac1m$ olan bir üçgendir. Böylece şunu buluruz:
$$ d_1(f_n, f_m) = \tfrac12 \big( \tfrac1n - \tfrac1m \big) < \tfrac{1}{2n} , $$
ve $(f_n)$ bir Cauchy dizisidir.

Sürekli bir $f$ için $f_n \to f$ olduğunu varsayalım. Şu olguyu iki kez kullanırız: $g \ge 0$, $[c, e]$ aralığında sürekliyse ve $\int_c^e g = 0$ ise orada $g = 0$ olur. Gerçekten, bir $t$ noktasında $g(t) > 0$ ise $t$ etrafındaki küçük bir aralıkta $g > g(t)/2$ olur ve integral pozitif çıkar. Her $f_n$, $[0, \tfrac12]$ üzerinde $0$'dır, bu yüzden $\int_0^{1/2} |f| \le d_1(f_n, f) \to 0$ olur ve $[0, \tfrac12]$ üzerinde $f = 0$ bulunur. Her $\delta > 0$ ve her $n > 1/\delta$ için $f_n$, $[\tfrac12 + \delta, 1]$ üzerinde $1$'dir. Böylece $\int_{1/2 + \delta}^1 |1 - f| \le d_1(f_n, f) \to 0$ olur ve $[\tfrac12 + \delta, 1]$ üzerinde $f = 1$ bulunur. Bu her $\delta > 0$ için geçerlidir, dolayısıyla $(\tfrac12, 1]$ üzerinde $f = 1$ olur. O zaman $f(\tfrac12) = 0$ iken $x > \tfrac12$ için $f(x) = 1$ olur ve $f$, $\tfrac12$ noktasında sürekli değildir. Bu çelişki, $(f_n)$ dizisinin $C[0, 1]$ içinde limiti olmadığını gösterir.
:::

::: figure fig:cmpl-tent-l1 {fig=n3-cmpl-tent-l1 width=0.5}
@prop:cmpl-l1-incomplete içindeki $f_2$, $f_4$ ve $f_{16}$ rampaları. $x = \tfrac12$'ye kadar $0$'dırlar, sonra giderek daha hızlı $1$'e yükselirler. Bunlardan herhangi ikisi arasındaki alan ince bir üçgendir, bu yüzden $L^1$ uzaklığı için bir Cauchy dizisi oluştururlar. Alan bakımından, sürekli olmayan kesikli çizgili basamağa yaklaşırlar.
:::

Aynı rampalar düzgün uzaklık için bir Cauchy dizisi değildir, çünkü her $n$ için $d_\infty(f_n, f_{2n}) = \tfrac12$ olur. Yani $C[0, 1]$ üzerindeki iki metrik, $\mathbb{R}$ üzerindeki arctan metriği ile olağan metrik gibi, Cauchy dizileri bakımından farklıdır. Basamak fonksiyonu $C[0, 1]$ dışındadır ve $d_1$ için Cauchy dizilerinin birçok başka limiti de öyledir. Bölüm 13, bu dizilerin limitlerinin bulunduğu integrallenebilir fonksiyonlardan oluşan bir uzay kurar; bu, $L^1$ uzayının ilk biçimidir.

::: check chk:cmpl-function-spaces
1. $x^{(n)} = (1, \tfrac12, \dots, \tfrac1n, 0, 0, \dots)$ olsun. $(x^{(n)})$, $\ell^2$ uzayının bir Cauchy dizisi midir? Limitini bulun.
2. $[0, 1]$ üzerinde $f_n(x) = x^n$ olsun. $d_1(f_n, 0)$ ve $d_\infty(f_n, 0)$ değerlerini hesaplayın. $(f_n)$, $d_1$ için bir Cauchy dizisi midir? $d_\infty$ için?
3. $X$ tek noktalı bir küme olsun. $B(X)$ uzayı nedir?
:::
