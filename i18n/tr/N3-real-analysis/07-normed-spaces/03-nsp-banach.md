---
title: Banach uzayları
source: content/N3-real-analysis/07-normed-spaces/03-nsp-banach.md
source_hash: "3dc7a559"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'teki tamlık sonuçları metrik uzaylar hakkındaydı. Bu uzayların çoğu bir norm taşır ve bu uzaylar için tamlığın kendine ait bir adı vardır.

::: definition def:nsp-banach-space (Banach uzayı)
$d(x, y) = \lVert x - y \rVert$ metriğine göre tam olan normlu uzaya **Banach uzayı** (Banach space) denir.
:::

::: lean def:nsp-banach-space
:::

Bir Banach uzayının her kapalı alt uzayı, @thm:cmpl-closed-subspace gereğince bir Banach uzayıdır. Bir uzayda iki denk norm aynı Cauchy dizilerini verir, bu yüzden uzay ya her iki norm için de Banach uzayıdır ya da hiçbiri için değildir. Sonraki teorem önceki bölümlerdeki Banach uzaylarını toplar ve yenisini ekler: bir metrik uzay üzerindeki sınırlı sürekli fonksiyonların uzayı.

::: theorem thm:nsp-ck-banach (Fonksiyon ve dizi uzayları tamdır)
Şu normlu uzaylar Banach uzaylarıdır:

1. bir $X$ kümesi üzerindeki sınırlı fonksiyonların $B(X)$ uzayı, sup normuyla;
2. bir $X$ metrik uzayı üzerindeki sınırlı sürekli fonksiyonların $C_b(X)$ uzayı, sup normuyla;
3. kompakt bir $K$ metrik uzayı üzerindeki sürekli fonksiyonların $C(K)$ uzayı, maksimum normuyla;
4. $\ell^\infty$, $\ell^2$ ve $\ell^1$ uzayları.
:::

::: proof
Madde 1, @thm:cmpl-bounded-functions içindeki teoremdir. Madde 2 için, sınırlı sürekli fonksiyonların toplamları ve katları sınırlı ve süreklidir, dolayısıyla $C_b(X)$, $B(X)$'in bir alt uzayıdır. $f_n \in C_b(X)$ dizisi $B(X)$'te $f$'ye yakınsasın. Bu, $f_n \to f$ yakınsamasının $X$ üzerinde düzgün olduğu anlamına gelir, bu yüzden $f$, @thm:nsp-uniform-limit gereğince süreklidir. Böylece $C_b(X)$, $B(X)$'te kapalıdır ve @thm:cmpl-closed-subspace gereğince tamdır. Madde 3, $X = K$ alınmış madde 2'dir, çünkü $K$ üzerindeki her sürekli fonksiyon sınırlıdır. $\ell^\infty$ uzayı, $X = \{ 1, 2, 3, \dots \}$ için $B(X)$'tir ve $\ell^2$, @prop:cmpl-l2-complete gereğince tamdır.

$\ell^1$ için $(x^{(n)})$ bir Cauchy dizisi olsun ve $\varepsilon > 0$ alın. $m, n \ge N$ için $\lVert x^{(n)} - x^{(m)} \rVert_1 < \varepsilon$ olacak biçimde bir $N$ seçin. Her $k$ için terimler $|x^{(n)}_k - x^{(m)}_k| \le \lVert x^{(n)} - x^{(m)} \rVert_1$ eşitsizliğini sağlar, bu yüzden gerçek sayılardan oluşan bir Cauchy dizisi oluştururlar; bu dizinin limiti $x_k$ olsun. $n \ge N$ ve bir $K$ tam sayısı seçin. $m \ge N$ için
$$ \sum_{k = 1}^{K} \big| x^{(n)}_k - x^{(m)}_k \big| < \varepsilon . $$
Bu sonlu toplamda $m \to \infty$, sonra $K \to \infty$ yapın. Bu, $\sum_k |x^{(n)}_k - x_k| \le \varepsilon$ sonucunu verir. Yani $x^{(n)} - x$, $\ell^1$ içindedir ve $x = x^{(n)} - (x^{(n)} - x)$ de öyledir. Ayrıca her $n \ge N$ için $\lVert x^{(n)} - x \rVert_1 \le \varepsilon$ olur ve $\ell^1$ içinde $x^{(n)} \to x$ olur.
:::

::: lean thm:nsp-ck-banach
:::

Aynı ispat, $1 \le p < \infty$ için $\ell^p$ uzayının, @exr:ms-lp-spaces içindeki normla bir Banach uzayı olduğunu gösterir. @exr:nsp-c0-closed, $c_0$ uzayının $\ell^\infty$'un kapalı bir alt uzayı olduğunu gösterir, dolayısıyla o da bir Banach uzayıdır.

Bazı normlu uzaylar tam değildir. $\lVert \cdot \rVert_1$ ile $C[0, 1]$ uzayı, @prop:cmpl-l1-incomplete gereğince tam değildir. $c_{00}$ uzayı, @chk:nsp-normed gereğince $\ell^\infty$'da kapalı değildir, bu yüzden tam değildir. $[0, 1]$ üzerindeki polinomlar sup normuyla $C[0, 1]$'in bir alt uzayını oluşturur ve $\sum_{k \le n} x^k/k!$ Taylor polinomları orada $e^x$'e düzgün yakınsar. $e^x$ fonksiyonu bir polinom değildir, çünkü türevlerinin hiçbiri $0$ değildir. Dolayısıyla polinomların alt uzayı kapalı değildir ve tam değildir. N1'in Weierstrass yaklaşım teoremi (@thm:weierstrass-approximation) daha fazlasını söyler: bu alt uzayın kapanışı $C[0, 1]$'in tamamıdır.

## Normlu uzayda seriler

Normlu bir uzayda sonlu sayıda vektörü toplayabiliriz ve limit alabiliriz. Dolayısıyla bir serinin anlamı vardır. $(x_k)$, normlu bir $V$ uzayında bir dizi olsun ve kısmi toplamlar $s_n = x_1 + \dots + x_n$ olsun. $(s_n)$ dizisi $V$ içinde yakınsıyorsa $\sum x_k$ serisi [yakınsar]{.idx} ve toplamı bu limittir. $\sum \lVert x_k \rVert$ gerçek serisi yakınsıyorsa seri [mutlak yakınsar]{.idx}. $\mathbb{R}$ içinde mutlak yakınsak bir seri yakınsar. Normlu bir uzayın bu özelliği, onun tamlığıyla aynıdır.

::: theorem thm:nsp-absolute-series (Mutlak yakınsak seriler)
Normlu bir $V$ uzayı ancak ve ancak $V$ içindeki her mutlak yakınsak seri $V$ içinde yakınsıyorsa bir Banach uzayıdır. Bir Banach uzayındaki mutlak yakınsak bir serinin toplamı şu eşitsizliği sağlar:
$$ \Big\lVert \sum_{k = 1}^\infty x_k \Big\rVert \le \sum_{k = 1}^\infty \lVert x_k \rVert . $$
:::

::: proof
$V$ tam olsun ve $\sum \lVert x_k \rVert$ yakınsasın. $m > n$ için üçgen eşitsizliği şunu verir:
$$ \lVert s_m - s_n \rVert = \Big\lVert \sum_{k = n+1}^{m} x_k \Big\rVert \le \sum_{k = n+1}^{m} \lVert x_k \rVert \le \sum_{k = n+1}^{\infty} \lVert x_k \rVert . $$
Sağ taraf, yakınsak bir gerçek sayı serisinin kuyruğudur, bu yüzden $n \to \infty$ iken $0$'a yakınsar. Böylece $(s_n)$ bir Cauchy dizisidir ve $V$ tam olduğu için yakınsar. Her $n$ için $\lVert s_n \rVert \le \sum_{k \le n} \lVert x_k \rVert$ eşitsizliği geçerlidir ve norm süreklidir, bu yüzden toplam için sınır $n \to \infty$ iken çıkar. Karşıtı @exr:nsp-absolute-series alıştırmasındadır.
:::

::: lean thm:nsp-absolute-series
:::

N1'in M-testi (@thm:weierstrass-m-test), bu teoremin $B(X)$ Banach uzayındaki hâlidir. $X$ artık herhangi bir küme olabilir ve fonksiyonlar $\mathbb{R}^m$'ye ya da başka bir Banach uzayına giden dönüşümler olabilir.

::: proposition prop:nsp-m-test (Weierstrass M-testi)
$X$ bir küme olsun, $u_k \in B(X)$ olsun ve $M_k$, $\lVert u_k \rVert_\infty \le M_k$ koşulunu sağlayan, $\sum M_k$ serisi yakınsak olan sayılar olsun. O zaman $\sum u_k$, $X$ üzerinde sınırlı bir $f$ fonksiyonuna düzgün yakınsar ve
$$ \Big\lVert f - \sum_{k = 1}^{n} u_k \Big\rVert_\infty \le \sum_{k = n+1}^{\infty} M_k \quad \text{şu değerlerin her biri için: } n . $$
$X$ bir metrik uzaysa ve her $u_k$ sürekliyse, $f$ süreklidir.
:::

::: proof
$\sum \lVert u_k \rVert_\infty \le \sum M_k$ olduğundan $\sum u_k$ serisi $B(X)$ içinde mutlak yakınsar. $B(X)$ tamdır, bu yüzden seri @thm:nsp-absolute-series gereğince $B(X)$ içinde yakınsar ve $B(X)$ içindeki yakınsama düzgün yakınsamadır. $f - s_n$ farkı, $\sum_{k > n} u_k$ serisinin toplamıdır ve @thm:nsp-absolute-series içindeki sınır kuyruk sınırını verir. Her $u_k$ sürekliyse kısmi toplamlar kapalı $C_b(X)$ alt uzayında yer alır ve limitleri $f$ de öyledir.
:::

::: lean prop:nsp-m-test
:::

::: example ex:nsp-cosine-series (Kosinüslerden bir seri)
$[0, 2\pi]$ üzerinde $u_k(x) = \cos(kx)/k^2$ olsun. O zaman $\lVert u_k \rVert_\infty = 1/k^2 = M_k$ ve $\sum 1/k^2$ yakınsar. Yani seri düzgün yakınsar ve toplamı $f$ süreklidir. $s_n$ kısmi toplamı, $f$ çevresinde yarı genişliği $t_n = \sum_{k > n} 1/k^2$ olan bandın içinde kalır. N8'in Fourier serileri teorisi toplamı kapalı biçimde verir:
$$ f(x) = \sum_{k = 1}^{\infty} \frac{\cos kx}{k^2} = \frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4} \qquad (0 \le x \le 2\pi) . $$
$x = 0$ noktasında bütün terimler $M_k$'ye eşittir, bu yüzden $s_n$'den $f$'ye uzaklık $t_n$'ye eşittir ve M-testinin sınırı kesin uzaklıktır. @fig:nsp-m-test, $n = 2$ için bandı gösteriyor; burada $t_2 = \pi^2/6 - \tfrac54 \approx 0.395$.
:::

::: figure fig:nsp-m-test {fig=n3-nsp-m-test width=0.85}
$[0, 2\pi]$ üzerinde $\sum \cos(kx)/k^2$ serisinin toplamı olan $f$ parabolü, yarı genişliği $t_2 \approx 0.395$ olan bandın içinde. $s_2$ kısmi toplamı bandın içinde kalır ve $0$ ile $2\pi$ noktalarında alt kenarına değer. $t_8 \approx 0.118$ olan kesikli çizgili $s_8$ kısmi toplamı $f$'ye daha yakındır.
:::

M-testi, normların mutlak yakınsaklığını ister. Bazı fonksiyon serileri bu koşul olmadan da düzgün yakınsar; örneğin terimlerinin normları $1/k$ olan $[0, 1]$ üzerindeki $\sum (-1)^k x^k/k$ serisi. Orada alterne seri testi (@thm:alternating-series-test), her noktada $x^{n+1}/(n+1) \le 1/(n+1)$ kuyruk sınırını verir.

::: check chk:nsp-banach
1. Sup normuyla $\{ f \in C[0, 1] : f(0) = 0 \}$ bir Banach uzayı mıdır? $\{ f \in C[0, 1] : f(0) > 0 \}$ bir alt uzay mıdır?
2. M-testini kullanarak $\sum_{k \ge 1} x^k/k^2$ serisinin $[-1, 1]$ üzerinde düzgün yakınsadığını gösterin. $f$'den $s_{10}$ kısmi toplamına olan uzaklık için bir üst sınır bulun.
3. $x_k \in \ell^1$, $k$ numaralı yerinde $2^{-k}$ terimi, başka yerlerde $0$ olan dizi olsun. $\sum x_k$ serisi $\ell^1$ içinde yakınsar mı? Toplamı nedir?
:::
