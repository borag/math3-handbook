---
title: "Alıştırmalar"
source: content/N23-special-functions-asymptotics-approximation/03-summability/exercises.md
source_hash: "e721513a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:smby-odd-numbers {level=1}
$1 - 3 + 5 - 7 + \cdots = \sum_{n \ge 0} (-1)^n (2n + 1)$ serisini ele alın.

1. $|x| < 1$ için $\sum_{n \ge 0} (-1)^n (2n + 1) x^n = \frac{1 - x}{(1 + x)^2}$ olduğunu gösterin ve Abel toplamını bulun.
2. Kısmi toplamları ve 1. mertebeden Cesàro ortalamalarını hesaplayın. Seri $(C, 1)$ toplanabilir midir?
:::

::: exercise exr:smby-negative-entries {level=1}
$\sigma_n = \frac{s_0 + \dots + s_n}{n + 1}$ ve $t_n = 2 \sigma_n - s_n$ olsun.

1. Bu yöntemin matrisini yazın ve düzenli olduğunu gösterin.
2. Bir $j \ge 0$ tam sayısı için $k = 2^j$ ise $s_k = 1$, bütün öbür $k$'ler için $s_k = 0$ olsun. $\liminf t_n = -1$ olduğunu gösterin. @prop:smby-core önermesinin hangi varsayımı sağlanmaz?
:::

::: exercise exr:smby-first-mean {level=1}
1. @eq:smby-cesaro-order tanımından $\sigma_n^1 = \sum_{j=0}^{n} \big( 1 - \frac{j}{n + 1} \big) a_j$ olduğunu ve bunun $\sigma_0^0, \dots, \sigma_n^0$'ın ortalaması olduğunu gösterin.
2. $a_n = 2^{-n}$ olsun. $\sigma_n^0$ ve $\sigma_n^1$'i hesaplayın. $n = 9$'da her birinin hatası ne kadardır?
:::

::: exercise exr:smby-product {level=2}
$A$ ve $B$, satırları sonlu olan düzenli matrisler olsun: her satırda 0 olmayan yalnızca sonlu sayıda eleman vardır. $AB$, elemanları $\sum_j a_{nj} b_{jk}$ olan matris olsun.

1. $AB$'nin yönteminin önce $B$, sonra $A$ olduğunu ve $AB$'nin düzenli olduğunu gösterin.
2. $AB$'nin yönteminin, $B$'nin yönteminin topladığı her diziyi aynı sayıya topladığını gösterin.
3. $B$, Cesàro ortalamalarının matrisi, $A$ da $t_n = s_{2n}$'nin matrisi olsun. $AB$ ve $BA$, $1, 0, 1, 0, \dots$ dizisine hangi sayıları verir?
:::

::: exercise exr:smby-weighted-mean {level=2}
$p_0 > 0$, $n \ge 1$ için $p_n \ge 0$ ve $P_n = p_0 + \dots + p_n$ olsun. $(s_n)$'nin ağırlıklı ortalamaları $t_n = \frac{1}{P_n} \sum_{k=0}^{n} p_k s_k$'dir.

1. Bu yöntemin ancak ve ancak $P_n \to \infty$ ise düzenli olduğunu gösterin. Koşulu @thm:smby-norlund-regular teoremindekiyle karşılaştırın ve iki yöntemden yalnızca birinin düzenli olduğu ağırlıklar bulun.
2. $p_n = \frac{1}{n + 1}$ olsun. $s$'ye $(C, 1)$ toplanabilir bir dizinin ağırlıklı ortalamalarının $s$'ye yakınsadığını gösterin.
:::

::: exercise exr:smby-cosines {level=2}
$\theta$ gerçek olsun ve $2\pi$'nin bir katı olmasın.

1. $\sum_{n \ge 0} e^{in\theta}$ serisinin Abel toplamının $\frac{1}{1 - e^{i\theta}}$ olduğunu gösterin ve bundan $\sum_{n \ge 1} \cos n\theta$ ile $\sum_{n \ge 1} \sin n\theta$ serilerinin Abel toplamlarını çıkarın.
2. Serinin $(C, 1)$ toplanabilir olduğunu ve $\sigma_n$ ile toplam arasındaki farkın en çok $\frac{2}{(n + 1) \, |1 - e^{i\theta}|^2}$ olduğunu gösterin.
3. $\theta = 0$ için ne olur?
:::

::: exercise exr:smby-doubling-blocks {level=2}
$s_0 = 0$ olsun. $n \ge 1$ için $2^m$, 2'nin en çok $n$ olan en büyük kuvveti olsun; $m$ çift sayıysa $s_n = 1$, $m$ tek sayıysa $s_n = 0$ olsun.

1. $n = 2^{m+1} - 1$ için $\sigma_n$'yi hesaplayın ve $m$ çift sayıyken ve $m$ tek sayıyken limitleri bulun.
2. $(\sigma_n)$'nin yığılma noktalarının tam olarak $[\frac13, \frac23]$'teki sayılar olduğunu gösterin.
3. $P_n = \sum_{k \le n} \frac{1}{k + 1}$ ile $\frac{1}{P_n} \sum_{k \le n} \frac{s_k}{k + 1}$ logaritmik ortalamalarının $\frac12$'ye yakınsadığını gösterin.
:::

::: exercise exr:smby-abel-not-cesaro {level=3}
$|x| < 1$ için $f(x) = e^{1/(1 + x)} = \sum_{n \ge 0} a_n x^n$ olsun.

1. $\sum a_n$'nin Abel toplamının $\sqrt e$ olduğunu gösterin.
2. Bir $K \ge 0$ tam sayısıyla, bütün $n$'ler için $|a_n| \le C (n + 1)^K$ olduğunu varsayın. $-1 < x < 0$ için $|f(x)|$'i sınırlayın ve $x \to -1$ iken bir çelişki bulun.
3. $\sum a_n$'nin hiçbir $k > -1$ için $(C, k)$ toplanabilir olmadığı sonucuna varın.
:::

::: exercise exr:smby-cauchy-product {level=2}
$\sum a_n = A$ ve $\sum b_n = B$ yakınsasın ve $c_n = \sum_{j \le n} a_j b_{n-j}$, [[cauchy-product|Cauchy çarpımının]] terimleri olsun.

1. $A_n$, $B_n$ ve $C_n$ üç serinin kısmi toplamları olsun. $C_0 + \dots + C_n = \sum_{j=0}^{n} A_j B_{n-j}$ olduğunu gösterin.
2. $\sum c_n$'nin $AB$'ye $(C, 1)$ toplanabilir olduğunu gösterin. $\sum c_n$ yakınsıyorsa toplamının $AB$ olduğu sonucuna varın.
3. $\sum \frac{(-1)^n}{\sqrt{n + 1}}$'in kendisiyle çarpımı ıraksar (@ex:ser-cauchy-fails). Çarpımın $(C, 1)$ toplamını dört ondalık basamağa kadar bulun.
:::

::: exercise exr:smby-lambert {level=2}
$\mu(1) = 1$ olsun. $n > 1$ için, $n$ birbirinden farklı $r$ asalın çarpımıysa $\mu(n) = (-1)^r$, bir asalın karesi $n$'yi bölüyorsa $\mu(n) = 0$ olsun.

1. Her $m > 1$ tam sayısı için $\sum_{d | m} \mu(d) = 0$ olduğunu gösterin.
2. $\sum_{n \ge 1} \frac{\mu(n)}{n}$'nin Lambert fonksiyonuyla ortalamalarının her $\varepsilon > 0$ için $\varepsilon e^{-\varepsilon}$ olduğunu gösterin. Lambert yöntemiyle toplam nedir?
3. $\sum \frac{\mu(n)}{n}$'nin yakınsadığını bilseydik onun hakkında ne çıkardı?
:::

::: exercise exr:smby-log-means {level=2}
$t \ne 0$ gerçek olsun ve $n \ge 1$ için $s_n = n^{it}$ olsun.

1. $N \to \infty$ iken $\sum_{n \le N} n^{-1 + it}$'nin sınırlı olduğunu gösterin. $n^{-1+it}$'yi $\int_n^{n+1} x^{-1+it} \, dx$ ile karşılaştırın.
2. $\frac{1}{\ln N} \sum_{n=1}^{N} \frac{s_n}{n}$ logaritmik ortalamalarının 0'a yakınsadığı sonucuna varın.
3. $\frac1N \sum_{n=1}^{N} s_n = \frac{N^{it}}{1 + it} + O \big( \frac{\ln N}{N} \big)$ olduğunu ve bu ortalamaların limitinin olmadığını gösterin.
:::

::: exercise exr:smby-euler-composition {level=2}
$q, r > 0$ olsun.

1. Bir dizinin $(E, r)$ ortalamalarının $(E, q)$ ortalamalarının, dizinin $(E, q + r + qr)$ ortalamaları olduğunu gösterin.
2. $0 < q < r$ olsun. $s$'ye $(E, q)$ toplanabilir bir serinin $s$'ye $(E, r)$ toplanabilir olduğunu gösterin.
3. İki kez uygulanan $(E, 1)$ yöntemi hangi $q$ için $(E, q)$ yöntemidir? Cevabı @prop:smby-euler-geometric içindeki disklerle kontrol edin.
:::

::: exercise exr:smby-euler-borel {level=3}
$q > 0$ olsun ve $\sum a_n$, $s$'ye $(E, q)$ toplanabilir olsun; kısmi toplamları $s_n$, $(E, q)$ ortalamaları $t_n$ olsun.

1. $s_n = \sum_{k=0}^{n} \binom nk (-q)^{n-k} (1 + q)^k \, t_k$ olduğunu gösterin. Bütün $n$'ler için $|a_n| \le C R^n$ olan $C$ ve $R$ sayılarının var olduğu, dolayısıyla $a(t) = \sum \frac{a_n t^n}{n!}$'nin bütün $t$'ler için yakınsadığı sonucuna varın.
2. $u \ge 0$ için $e^{-u} \sum_{n \ge 0} \frac{s_n u^n}{n!} = e^{-(1+q) u} \sum_{n \ge 0} \frac{t_n \, ((1 + q) u)^n}{n!}$ olduğunu gösterin.
3. $\sum a_n$'nin $s$'ye Borel toplanabilir olduğu sonucuna varın.
4. Hiçbir $q > 0$ için $(E, q)$ toplanabilir olmayan Borel toplanabilir bir seri bulun.
:::

::: exercise exr:smby-holder-means {level=3}
$\sigma_n$, $(s_n)$'nin bilinen Cesàro ortalamaları olsun ve $h_n = \frac{\sigma_0 + \dots + \sigma_n}{n + 1}$ bu ortalamaların ortalamaları olsun. Bu, 2. mertebeden Hölder yöntemidir.

1. $\sigma_n^2 = \frac{2(n + 1)}{n + 2} h_n - \frac{2}{(n + 1)(n + 2)} \sum_{m=0}^{n-1} (m + 1) h_m$ olduğunu gösterin.
2. $h_n = \frac{n + 2}{2(n + 1)} \sigma_n^2 + \frac{1}{2(n + 1)} \sum_{m=0}^{n-1} \sigma_m^2$ olduğunu gösterin.
3. Ancak ve ancak $\sigma_n^2 \to s$ ise $h_n \to s$ olduğu sonucuna varın.
:::

::: exercise exr:smby-tauberian-needed {level=1}
$n \ge 0$ için $m = \lfloor \sqrt n \rfloor$ ile $s_n = (-1)^m$ olsun.

1. $(s_n)$'nin sınırlı ve ıraksak olduğunu ve 0'a $(C, 1)$ toplanabilir olduğunu gösterin.
2. Serinin terimleri $a_0 = 1$ ve $n \ge 1$ için $a_n = s_n - s_{n-1}$'dir. $n a_n$'nin sınırlı olmadığını gösterin. (Bölüm 4, $(C, 1)$ toplanabilir bir serinin $n a_n$ sınırlıysa yakınsadığını ispatlar.)
:::

::: exercise exr:smby-mazur-orlicz {level=4 source=mazurorlicz1954}
Mazur ve Orlicz'in şu teoremini ispatlayın: düzenli bir $A$ matrisi sınırlı ve ıraksak bir dizi topluyorsa sınırsız bir dizi de toplar. $C$, mutlak satır toplamlarının bir sınırı olsun.

1. $z_n = \sum_k a_{nk} x_k \to 0$ olan sınırlı ve ıraksak bir $(x_k)$'nin var olduğunu gösterin. $H = \sup_k |x_k|$ olsun ve sonsuz çoklukta $k$ için $|x_k| \ge \delta$ olan bir $\delta > 0$'ın var olduğunu gösterin.
2. $\varepsilon > 0$ ve $K \ge 0$ olsun. $v_k = \frac1m \cdot \#\{ j : \kappa_j < k \}$ dizisi bütün $n \ge 0$ için $\big| \sum_k a_{nk} v_k x_k \big| \le \varepsilon$ koşulunu sağlayacak biçimde $K \le \kappa_1 < \kappa_2 < \dots < \kappa_m$ sayıları kurun.
3. Böyle $v^{(1)}, v^{(2)}, \dots$ dizilerini $\varepsilon = 2^{-i}$ ve $K_i \to \infty$ sayılarıyla seçin. $y_k = x_k \sum_{i \ge 1} v_k^{(i)}$ olsun. $(y_k)$'nin sınırsız olduğunu ve $K_i$'lerin, her $n$ için $\sum_k |a_{nk} y_k| < \infty$ olacak biçimde seçilebileceğini gösterin.
4. $n \to \infty$ iken $\sum_k a_{nk} y_k \to 0$ olduğunu gösterin.
:::

::: exercise exr:smby-zeta-3 {level=2 compute=true}
$0 \le x < 1$ için $\eta(x) = (1 - x^2)^7$ ve $x \ge 1$ için $\eta(x) = 0$ olsun. $N \ge 1$ tam sayıları için $r_N = \sum_{n \ge 1} n^3 \eta(\frac nN) - N^4 \int_0^\infty x^3 \eta(x) \, dx$ olsun.

1. İntegralin $\frac{1}{144}$ olduğunu gösterin.
2. Euler-Maclaurin formülünü kullanarak $r_N = \frac{1}{120} + \frac{1}{36 N^2} + O(\frac{1}{N^4})$ olduğunu gösterin. Sabit neden $\zeta(-3)$'tür?
3. $N = 10, 20, 40$ için $r_N$'yi hesaplayın ve $\frac{1}{N^2}$'li terimi $\frac{4 r_{2N} - r_N}{3}$ birleşimiyle yok edin.
:::

::: exercise exr:smby-lean {level=2 lean=true}
$s_n \to s$ yakınsak bir gerçek sayı dizisi olsun. $\frac{1}{n + 1} \sum_{k \le n} s_k$ ortalamalarının $s$'ye yakınsadığını Lean'de ispatlayın. Mathlib'in `Filter.Tendsto.cesaro` teoremindeki ortalamalar $\frac1n \sum_{k < n} s_k$'dir, dolayısıyla indis bir kaydırılmalıdır.
:::

## Konuşalım

- İki kişi $1 - 1 + 1 - 1 + \cdots$ serisi üzerine anlaşamıyor. Biri toplamının olmadığını, öteki toplamının $\frac12$ olduğunu söylüyor. Cümlesinin doğru olması için her biri ona ne eklemelidir?
- Bir videoda $1 + 2 + 3 + \cdots = -\frac{1}{12}$ eşitliğini görüyorsunuz. Bunda neyin yanlış olduğunu ve arkasında hangi iki doğru ifadenin bulunduğunu üç dakikada açıklayın. @fig:smby-parabola kullanın.
- Daha güçlü bir yöntem daha çok seriyi toplar. Neden her zaman bildiğimiz en güçlü yöntemi kullanmayız? Yakınsak serilerdeki hızı (@ex:smby-jump) ve güçlü bir yöntemle bulunan bir toplamın kısmi toplamlar hakkında ne söylediğini düşünün.
