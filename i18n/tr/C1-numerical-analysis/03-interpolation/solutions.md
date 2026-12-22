---
title: Çözümler
source: content/C1-numerical-analysis/03-interpolation/solutions.md
source_hash: "b51f7e51"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:itp-problem
1. $\det V = (1 - 0)(3 - 0)(3 - 1) = 6$.
2. $\ell_1(x) = \frac{(x - 0)(x - 3)}{(1 - 0)(1 - 3)} = -\frac{1}{2} x (x - 3)$ ve bu polinom $0$ ile $3$'te $0$, $1$'de $1$ değerini alır.
3. $q$ polinomunun kendisi $\mathcal{P}_n$ içindedir ve verilen değerleri alır, interpolasyon polinomu ise tektir.
:::

::: answer chk:itp-barycentric
1. $\ell(x) = x^2 - 1$, $w_0 = -\frac{1}{2}$, $w_1 = \frac{1}{2}$. İkinci biçimin paydası $1/(x^2 - 1)$, payı $\bigl( f_1 (x + 1) - f_0 (x - 1) \bigr)/(2(x^2 - 1))$ olur. Böylece $p(x) = \frac{1}{2} \bigl( f_0 (1 - x) + f_1 (1 + x) \bigr)$ bulunur, bu da bir doğrudur.
2. Yaklaşık $5n$ işlem gerekir: $n + 1$ fark, $n + 1$ bölme ve iki toplam. Yeni bir $x_{n + 1}$ düğümü her eski $w_j$'yi $x_j - x_{n + 1}$'e böler ve bir yeni ağırlık ister, yani $O(n)$ işlem gerekir.
3. Ağırlıklar hem payın hem de paydanın içinde bulunur, bu yüzden ortak bir çarpan sadeleşir.
:::

::: answer chk:itp-newton
1. $f[1, 2] = -\frac{1}{2}$, $f[2, 4] = -\frac{1}{8}$, dolayısıyla $f[1, 2, 4] = (-\frac{1}{8} + \frac{1}{2})/3 = \frac{1}{8}$.
2. $f[0, 1] = 1$, $f[1, 2] = 3$, $f[0, 1, 2] = 1$, dolayısıyla $p(x) = 1 + x + x(x - 1) = 1 + x^2$.
3. Değeri $0$'dır: interpolasyon polinomu $f$'nin kendisidir ve $x^{n}$ katsayısı $0$'dır.
:::

::: answer chk:itp-error
1. Burada $\lvert \ell(x) \rvert = \lvert (x - x_0)(x - x_1) \rvert \le h^2/4$ olur, bu yüzden hata en çok $\lVert f'' \rVert_\infty h^2/8$ kadardır.
2. $n = 2$, $h = \pi/4$ ve $\lVert \sin''' \rVert_\infty = 1$ ile sınır $\frac{1}{3!} \cdot \frac{2! \, h^3}{4} = \frac{h^3}{12} \approx 0.040$ olur.
3. Baş katsayısı $c$ olan $f \in \mathcal{P}_{n + 1}$ için $f - p_n$ polinomu $\mathcal{P}_{n + 1}$ içindedir, düğümlerde sıfır olur ve baş katsayısı $c$'dir. Bu yüzden $c \, \ell$'ye eşittir. $f^{(n + 1)} = (n + 1)! \, c$ olduğundan her $\xi$ işe yarar.
:::

::: answer chk:itp-runge
1. $\lambda_n(x) = \sum_j \lvert \ell_j(x) \rvert \ge \bigl\lvert \sum_j \ell_j(x) \bigr\rvert = 1$.
2. Noktalar $1, 0, -1$ ve ağırlıklar $\frac{1}{2}, -1, \frac{1}{2}$ ile orantılıdır. Dolayısıyla $p(x) = \Bigl( \frac{f_0}{2(x - 1)} - \frac{f_1}{x} + \frac{f_2}{2(x + 1)} \Bigr) \Big/ \Bigl( \frac{1}{2(x - 1)} - \frac{1}{x} + \frac{1}{2(x + 1)} \Bigr)$.
3. Go örneğine göre $\Lambda_{40} \approx 3.31$ olduğundan $1 + \Lambda_{40}$ çarpanı en çok yaklaşık $4.3$ olur.
:::

::: answer chk:itp-hermite
1. @eq:itp-hermite-error ve $f^{(4)} = 24$ ile $x^4 - p(x) = x^2 (x - 1)^2$ olur, dolayısıyla $p(x) = 2x^3 - x^2$.
2. $\frac{1}{2}$'deki hata $\frac{1}{16}$'dır. Formül $\frac{24}{4!} \ell(\frac{1}{2})^2 = \frac{1}{16}$ verir, aynı değerdir, çünkü $f^{(4)}$ sabittir.
3. $3(n + 1)$ koşul vardır ve $p \in \mathcal{P}_{3n + 2}$.
:::

::: answer chk:itp-splines
1. $s(x) = x$ doğrusu. Sağ taraflar $6(d_i - d_{i - 1})$ sıfırdır, bu yüzden bütün $M_i = 0$.
2. Evet. $x = 1$'de iki parçanın da değeri $1$, eğimi $3$ ve ikinci türevi $6$'dır.
3. Doğal spline için $s''(a) = 0 \ne f''(a)$ olur, bu yüzden $s \ne f$.
:::

## Alıştırmalar

::: hint exr:itp-three-forms
$0, 1, 2, 3$ düğümlerinin ağırlıkları $-\frac{1}{6}, \frac{1}{2}, -\frac{1}{2}, \frac{1}{6}$'dır.
:::

::: solution exr:itp-three-forms
1. $a_0 = 1$ olur, diğer satırlar $a_1 + a_2 + a_3 = -1$, $2a_1 + 4a_2 + 8a_3 = 2$, $3a_1 + 9a_2 + 27a_3 = 3$ verir. Böylece $p(x) = 1 - 5x + 5x^2 - x^3$.
2. Lagrange: $f_1 = 0$ olduğundan $p(x) = -\frac{1}{6}(x - 1)(x - 2)(x - 3) - \frac{3}{2} x (x - 1)(x - 3) + \frac{2}{3} x (x - 1)(x - 2)$. Newton: tablonun ilk farkları $-1, 3, 1$, sonra $2, -1$, sonra $-1$ olur, dolayısıyla $p(x) = 1 - x + 2x(x - 1) - x(x - 1)(x - 2)$.
3. Üçü de $p(1.5) = 1.375$ verir: örneğin Newton biçiminde $1 - 1.5 + 1.5 + 0.375$.
:::

::: hint exr:itp-weights-three
$w_j = 1/\prod_{k \ne j} (x_j - x_k)$.
:::

::: solution exr:itp-weights-three
1. $w_0 = 1/((-1)(-3)) = \frac{1}{3}$, $w_1 = 1/((1)(-2)) = -\frac{1}{2}$, $w_2 = 1/((3)(2)) = \frac{1}{6}$.
2. $x = 1$'de $w_j/(1 - x_j)$ terimleri $\frac{1}{6}, -\frac{1}{2}, -\frac{1}{6}$'dır. Pay $\frac{3}{6} - \frac{1}{2} - \frac{3}{6} = -\frac{1}{2}$, payda $-\frac{1}{2}$ olur, dolayısıyla $p(1) = 1$.
3. $p(x) = 1 + bx + cx^2$ için $-b + c = 2$ ve $2b + 4c = 2$ denklemleri $p(x) = x^2 - x + 1$ verir ve $p(1) = 1$.
:::

::: hint exr:itp-table-power
3\. madde için $k$ üzerinden tümevarımla $f[j, \dots, j + k] = 2^{j}/k!$ olduğunu gösterin.
:::

::: solution exr:itp-table-power
1. Sütunlar $1, 2, 4, 8$; sonra $1, 2, 4$; sonra $\frac{1}{2}, 1$; sonra $\frac{1}{6}$.
2. $p(1.5) = 1 + 1.5 + \frac{1}{2} \cdot 1.5 \cdot 0.5 + \frac{1}{6} \cdot 1.5 \cdot 0.5 \cdot (-0.5) = 2.8125$, oysa $\sqrt{8} = 2.8284$.
3. $k = 0$ için değer $2^{j}$'dir. @eq:itp-divided-rec ile $f[j, \dots, j + k] = \bigl( 2^{j + 1} - 2^{j} \bigr)/((k - 1)! \, k) = 2^{j}/k!$. $j = 0$ alın.
:::

::: hint exr:itp-lebesgue-small
Üç nokta için $\lambda_2$ çifttir, bu yüzden yalnızca $\ell_0$'ın işaret değiştirdiği $[0, 1]$ aralığına bakın.
:::

::: solution exr:itp-lebesgue-small
1. $\ell_0 = (b - x)/(b - a)$ ve $\ell_1 = (x - a)/(b - a)$ polinomları $[a, b]$ üzerinde negatif değildir ve toplamları $1$'dir.
2. $\ell_0 = \frac{1}{2} x (x - 1)$, $\ell_1 = 1 - x^2$, $\ell_2 = \frac{1}{2} x (x + 1)$. $[0, 1]$ üzerinde $\lambda_2(x) = \frac{1}{2} x(1 - x) + 1 - x^2 + \frac{1}{2} x (x + 1) = 1 + x - x^2$. Simetri nedeniyle $\lambda_2(x) = 1 + \lvert x \rvert - x^2$ olur ve en büyük değeri $x = \pm \frac{1}{2}$'de $\frac{5}{4}$'tür.
:::

::: hint exr:itp-vandermonde-columns
İşlemlerden sonra $i$. satırın $j \ge 1$ sütunu $x_i^{j - 1}(x_i - x_0)$ değerini taşır.
:::

::: solution exr:itp-vandermonde-columns
Sağdan sola gidildiğinde, $j$ sütunu $j - 1$ sütununu kullandığı anda o sütun hâlâ değişmemiştir ve işlemler determinantı değiştirmez. $0$. satır $(1, 0, \dots, 0)$ olur, dolayısıyla determinant, elemanları $x_i^{j - 1}(x_i - x_0)$, $j = 1, \dots, n$ olan $i = 1, \dots, n$ satırlarının determinantına eşittir. Her satırdan $x_i - x_0$ çarpanını dışarı alın. Geriye $x_1, \dots, x_n$ için Vandermonde determinantı kalır, yani $\det V = \prod_{i \ge 1} (x_i - x_0) \det V(x_1, \dots, x_n)$ olur ve tümevarım çarpım formülünü verir.
:::

::: hint exr:itp-sin-five
$\lvert \sin^{(5)} \rvert = \lvert \cos \rvert \le 1$. $n! / 4 = 6$ değerini, $[0, 4]$ üzerinde $\lvert t (t - 1)(t - 2)(t - 3)(t - 4) \rvert$ ifadesinin en büyük değeriyle karşılaştırın.
:::

::: solution exr:itp-sin-five
1. $n = 4$ ve $h = \pi/8$ ile sınır $\frac{1}{5!} \cdot \frac{4! \, h^5}{4} = \frac{h^5}{20} \approx 4.7 \cdot 10^{-4}$ olur.
2. $[0, 4]$ üzerinde $\lvert t (t - 1) \cdots (t - 4) \rvert$ ifadesinin en büyük değeri $6$ değil, yaklaşık $3.63$'tür. Bu yüzden $\lvert \ell \rvert$'nin gerçek büyüklüğü $3.63 h^5/120 \approx 2.8 \cdot 10^{-4}$ verir. Aradaki farkın geri kalanı $\lvert \cos \xi \rvert < 1$ olmasından gelir.
:::

::: hint exr:itp-powers
Derecesi en çok $n$ olan bir polinomun interpolasyon polinomu, polinomun kendisidir.
:::

::: solution exr:itp-powers
1. $x^{m}$, $m \le n$ için interpolasyon polinomu $x^{m}$'dir ve $x^{n}$ katsayısı $m = n$ için $1$, $m < n$ için $0$'dır.
2. $\ell(x) = x^{n + 1} - (x_0 + \dots + x_n) x^{n} + \dots$ olduğundan $q = x^{n + 1} - \ell$ polinomu $\mathcal{P}_n$ içindedir ve $q(x_i) = x_i^{n + 1}$ sağlar. Dolayısıyla $q$ interpolasyon polinomudur ve $x^{n}$ katsayısı $x_0 + \dots + x_n$'dir.
:::

::: hint exr:itp-cheb-first
$T_{n + 1}$ polinomunun baş katsayısı $2^{n}$'dir ve $T_{n + 1}'(\cos \theta) = (n + 1) \sin((n + 1)\theta)/\sin \theta$.
:::

::: solution exr:itp-cheb-first
1. $T_{n + 1}(\cos \theta) = \cos (n + 1) \theta$ ifadesi $n + 1$ farklı $x_j$ noktasında sıfırdır ve baş katsayısı $2^{n}$'dir. Bu yüzden $\ell = 2^{-n} T_{n + 1}$ olur ve $[-1, 1]$ üzerinde $\lvert T_{n + 1} \rvert \le 1$'dir.
2. $\ell'(x_j) = 2^{-n} (n + 1) \sin((n + 1)\theta_j)/\sin \theta_j$ ve $\sin((2j + 1)\pi/2) = (-1)^{j}$. Dolayısıyla $w_j = 1/\ell'(x_j) = \frac{2^{n}}{n + 1} (-1)^{j} \sin \theta_j$.
:::

::: hint exr:itp-spline-three
Simetriden $s(x) = s(2 - x)$ olur. Tek bilinmeyen $M_1$'dir.
:::

::: solution exr:itp-spline-three
1. Burada $h = 1$, $d_0 = 1$, $d_1 = -1$ olur ve @eq:itp-spline-system denklemi $4 M_1 = -12$ biçimini alır, yani $M_1 = -3$. @eq:itp-spline-piece ile $[0, 1]$ üzerinde $s(x) = \frac{1}{2}(3x - x^3)$ ve $[1, 2]$ üzerinde $s(x) = s(2 - x)$ bulunur.
2. $[0, 1]$ üzerinde $s'' = -3x$ olduğundan $\int_0^2 s''^2 = 2 \int_0^1 9 x^2 \, dx = 6$. İkinci dereceden polinom $2x - x^2$ olup ikinci türevi $-2$'dir ve $\int_0^2 4 \, dx = 8 > 6$.
:::

::: hint exr:itp-hermite-recip
$0, 0, 1, 1$ üzerindeki tablo $f[0, 0] = -1$, $f[0, 1] = -\frac{1}{2}$, $f[1, 1] = -\frac{1}{4}$ ile başlar.
:::

::: solution exr:itp-hermite-recip
1. Sonraki sütun $\frac{1}{2}, \frac{1}{4}$ olur ve son eleman $-\frac{1}{4}$'tür, dolayısıyla $p(x) = 1 - x + \frac{1}{2} x^2 - \frac{1}{4} x^2 (x - 1)$.
2. $p(\frac{1}{2}) = \frac{21}{32}$ ve $f(\frac{1}{2}) = \frac{2}{3}$, yani hata $\frac{1}{96}$'dır. $f^{(4)}(x) = 24 (1 + x)^{-5}$ ve $\ell(\frac{1}{2})^2 = \frac{1}{16}$ ile @eq:itp-hermite-error formülü $(1 + \xi)^{-5}/16$ verir ve bu değer $\frac{1}{512}$ ile $\frac{1}{16}$ arasındadır.
3. $(1 + \xi)^{-5} = \frac{1}{6}$ olur, dolayısıyla $\xi = 6^{1/5} - 1 \approx 0.431$.
:::

::: hint exr:itp-abs-rate
Çift $n$ için $0$ bir düğümdür, bu yüzden $0$'a komşu iki aralıkta sık örnekleme yapın. $\log$ hata ile $\log n$ arasına bir doğru uydurun.
:::

::: solution exr:itp-abs-rate
1. $n \lVert f - p_n \rVert_\infty$ çarpımları $n = 100, 200, 500$ için $0.59688$, $0.59692$, $0.59693$, $n = 1000$ için $0.59693$ olur. Dolayısıyla $\alpha = 1$ ve $C \approx 0.597$.
2. Hata, $0$'a komşu aralıklarda, aralığın yaklaşık $0.4$'ünde en büyüktür. $0$'dan uzakta fonksiyon analitiktir ve oradaki hata çok daha küçüktür. $0$'daki kırılma hızı $1/n$ ile sınırlar.
:::

::: hint exr:itp-holladay-clamped
@thm:itp-holladay teoreminin ispatını izleyin. Sınır teriminin hangi çarpanı şimdi sıfır olur?
:::

::: solution exr:itp-holladay-clamped
$e = g - s$ alın. @thm:itp-holladay ispatındaki gibi $\int_a^b s'' e'' = 0$ olması yeter. Kısmi integrasyon $\bigl[ s'' e' \bigr]_a^b - \sum_i c_i \bigl( e(x_{i + 1}) - e(x_i) \bigr)$ verir. Şimdi $g$ ve $s$ uç eğimleri aynı olduğundan $e'(a) = e'(b) = 0$ olur ve $e(x_i) = 0$'dır. Eşitlik $e'' = 0$ olmasını gerektirir, yani $e$ doğrusaldır ve düğümlerde sıfırdır. Dolayısıyla $e = 0$.
:::

::: hint exr:itp-lebesgue-lower
$h = 1$ alın. O zaman $\lvert \ell'(x_j) \rvert = j! \, (n - j)!$ ve $\lvert \ell(\frac{1}{2}) \rvert = (2n)!/(2 \cdot 4^{n} \, n!)$.
:::

::: solution exr:itp-lebesgue-lower
$\Lambda_n$ sabiti $x \mapsto a + hx$ dönüşümüyle değişmez, bu yüzden $h = 1$ alın. Önce $\lvert \ell(\frac{1}{2}) \rvert = \frac{1}{2} \prod_{k = 1}^{n} \frac{2k - 1}{2} = (2n)!/(2 \cdot 4^{n} \, n!)$. @eq:itp-lj-from-ell ile $\lvert \ell_j(\frac{1}{2}) \rvert = \lvert \ell(\frac{1}{2}) \rvert / (\lvert \frac{1}{2} - j \rvert \, j! \, (n - j)!)$ ve $\lvert \frac{1}{2} - j \rvert \le n$. $\sum_j \frac{1}{j! (n - j)!} = \frac{2^{n}}{n!}$ ile toplayınca şu bulunur:
$$ \Lambda_n \ge \lambda_n(\tfrac{1}{2}) \ge \binom{2n}{n} \frac{2^{n}}{2n \cdot 4^{n}} \ge \frac{2^{n}}{2n (2n + 1)} \ge \frac{2^{n}}{8 n^2} . $$
:::

::: hint exr:itp-derivative-node
Düğüm olmayan $x$ için $f(x) - p_n(x) = f[x_0, \dots, x_n, x] \, \ell(x)$ yazın, $x - x_k$'ye bölün ve $x \to x_k$ alın.
:::

::: solution exr:itp-derivative-node
$f(x_k) = p_n(x_k)$ olduğundan $f'(x_k) - p_n'(x_k) = \lim_{x \to x_k} (f(x) - p_n(x))/(x - x_k)$. @thm:itp-error ispatına göre $f(x) - p_n(x) = g(x) \, \ell(x)$ ve bir $\xi_x \in [a, b]$ için $g(x) = f^{(n + 1)}(\xi_x)/(n + 1)!$. Ayrıca $\ell(x)/(x - x_k) \to \ell'(x_k) \ne 0$. Böylece $g(x)$'in bir $L$ limiti vardır ve $L$, $f^{(n + 1)}/(n + 1)!$ fonksiyonunun $[a, b]$ üzerindeki en küçük ve en büyük değerleri arasındadır. Ara değer teoremine göre bir $\xi \in [a, b]$ için $L = f^{(n + 1)}(\xi)/(n + 1)!$.
:::

::: hint exr:itp-clamped-system
Uç satırlarda $2h_0 > h_0$ ve $2h_{n - 1} > h_{n - 1}$ vardır. 2. madde için teklikten yararlanın.
:::

::: solution exr:itp-clamped-system
1. İlk satırda köşegen elemanı $2h_0$, $h_0$'ı aşar. Son satırda $2h_{n - 1}$, $h_{n - 1}$'i aşar. İç satırlar @prop:itp-spline-system içindekilerdir. O ispattaki en büyük $\lvert M_i \rvert$ ile yapılan akıl yürütme matrisin tekil olmadığını gösterir, dolayısıyla $M_i$ değerleri ve spline vardır ve tektir.
2. Bir kübik $f$ fonksiyonu $C^2$ sınıfındadır, her parçada bir kübiktir, $y_i$ değerlerini alır ve uç eğimleri $\alpha, \beta$'dır. Dolayısıyla veri için kenetli bir spline'dır ve 1. madde gereğince $s$'dir.
:::
