---
title: Alıştırmalar
source: content/D12-algorithms/03-divide-conquer/exercises.md
source_hash: "7e2b8be8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dac-tree-draw {level=1}
$n = 4^k$ için $T(n) = 3T(n/4) + n$ bağıntısının özyineleme ağacının ilk üç düzeyini, her düğümün büyüklüğünü ve her düzeyin toplamını göstererek çizin. Hangi düzey baskındır ve $T(n)$'nin mertebesi nedir?
:::

::: exercise exr:dac-exponents {level=1}
Her indirgeme bağıntısı için @thm:dac-akra-bazzi içindeki $p$ üssünü ve $T(x)$'in mertebesini bulun. ($z = 2^{-p}$ alın.)

1. $T(x) = T(x/2) + 2T(x/4) + x$.
2. $T(x) = 4T(x/2) + T(x/4) + x$.
3. $T(x) = 2T(x/2) + 8T(x/4) + x^2$.
:::

::: exercise exr:dac-karatsuba-hand {level=1}
$1234 \cdot 5678$ çarpımını 10 tabanında Karatsuba yöntemiyle hesaplayın: sayıları iki basamaklı yarılara tek kez bölün ve üç çarpım için okul yöntemini kullanın. Sonucu kontrol edin.
:::

::: exercise exr:dac-transform-4 {level=1}
$(2, -1, 0, 1)$ vektörünün $\omega = i$ ile dönüşümünü bir kez tanımdan, bir kez de @alg:dac-fft algoritmasının iki yarısından hesaplayın.
:::

::: exercise exr:dac-count-run {level=2}
@alg:dac-count-inversions algoritmasını $6, 3, 8, 1, 5, 2, 7, 4$ üzerinde çalıştırın. Her birleştirmenin sayısını yazın ve toplamı bütün ikililerin sayımıyla kontrol edin.
:::

::: exercise exr:dac-n-log-n {level=2}
$T(x) = 2T(x/2) + x \ln x$ bağıntısını @thm:dac-akra-bazzi ile çözün. Sonra aynı mertebeyi $n = 2^k$ için özyineleme ağacının düzey toplamlarından bulun.
:::

::: exercise exr:dac-closest-line {level=2}
$x_1, \dots, x_n$ noktaları bir doğru üzerinde duruyor. En yakın ikilinin, sıralı düzende komşu olan bir ikili olduğunu ve bu yüzden en yakın ikiliyi bulmanın $O(n \log n)$ adım aldığını gösterin. $x$ ekseni üzerindeki noktalar için @alg:dac-closest-pair algoritmasında, şerit $y$ değeri en çok $y_p + \delta$ olan kaç nokta içerebilir?
:::

::: exercise exr:dac-inverse-4 {level=2}
@prop:dac-inverse-transform ile, $\omega = i$ ile dönüşümü $(0, 4, 0, 0)$ olan, uzunluğu 4 olan $a$ vektörünü bulun. Sonra cevabınızı tanımla kontrol edin.
:::

::: exercise exr:dac-product-values {level=2}
$A(x) = x^3 + 1$ ve $B(x) = x^3 - 1$ polinomlarını, $x = 0, \pm 1, \pm 2, \pm 3$ noktalarındaki değerleriyle çarpın. $x^6 - 1$ polinomunun değerlerinin bu çarpımlar olduğunu gösterin ve derecesi en çok 6 olan başka hiçbir polinomun bu değerlere sahip olmadığını açıklayın.
:::

::: exercise exr:dac-akra-power {level=3}
@thm:dac-akra-bazzi ispatında $g(x) = x^c$ olsun ve $c \ge 0$ olsun. $c \ne p$ ise $E(x) = d x^c$ ve $d = (1 - \sum_i a_i b_i^c)/(c - p)$ olduğunu, $c = p$ ise $d = \sum_i a_i b_i^p \ln(1/b_i)$ olduğunu gösterin. Her durumda $d > 0$ olduğunu gösterin ve ispatın tümevarımını bu sabitlerle tamamlayın.
:::

::: exercise exr:dac-seven-points {level=3}
1. @alg:dac-closest-pair algoritmasının 8. satırını, şeridin sonraki yedi noktasını $s_{i+1}, \dots, s_{i+7}$ (sonda daha azını) deneyecek biçimde değiştirin. Algoritmanın doğru kaldığını ispatlayın.
2. Birçok noktanın $x = x_m$ değeri olabilir. Algoritma neden noktaları $x < x_m$ ve $x \ge x_m$ olarak değil, $x$ sırasındaki $m$ konumuna göre böler?
:::

::: exercise exr:dac-toom-3 {level=3}
$n$ basamaklı iki sayıyı üç parçaya bölün: bunlar derecesi 2 olan $a(t)$ ve $b(t)$ polinomlarının katsayılarıdır. $c = ab$ çarpımını beş çarpımdan hesaplayın: $a(0)b(0)$, $a(1)b(1)$, $a(-1)b(-1)$, $a(2)b(2)$ ve baş katsayıların çarpımı $a_2 b_2$. $c$'nin beş katsayısını bu çarpımların bileşimleri olarak yazın ve yöntemin $\Theta(n^{\log_3 5})$ adım aldığını gösterin.
:::

::: exercise exr:dac-padding {level=3}
1. Derecesi $n$'den küçük iki polinomu çarpmak için @thm:dac-convolution teoremi 2'nin bir kuvvetine kadar sıfır ekler. $N < 4n$ olduğunu ve eklemenin maliyeti en çok sabit bir çarpanla büyüttüğünü gösterin.
2. $n = 3^k$ için katsayıları indislerinin 3'e bölümünden kalana göre bölün ve dönüşümün, uzunluğu $n/3$ olan üç çağrıyla $O(n \log n)$ işlem aldığını gösterin.
3. $a$ vektörünü $N$ uzunluğuna kadar sıfırlarla doldurmak, $n$ uzunluklu dönüşümü vermez. Hangi değerleri verir?
:::

::: exercise exr:dac-real-transform {level=3}
$a$ gerçek bir vektör ve $y$ onun dönüşümü olsun. $0 < k < n$ için $y_{n-k} = \overline{y_k}$ olduğunu gösterin. $a$ ve $b$ iki gerçek vektör olsun ve $Y$, $c = a + ib$ vektörünün dönüşümü olsun. $a$'nın dönüşümünün $(Y_k + \overline{Y_{n-k}})/2$ olduğunu gösterin ve $b$'nin dönüşümünü bulun. Demek ki bir karmaşık dönüşüm iki gerçek dönüşüm verir.
:::

::: exercise exr:dac-akra-sum {level=4 source=akra1998}
Akra ve Bazzi sınırlarını @thm:dac-akra-bazzi içindeki integralle ifade etti [@akra1998]. Lean kütüphanesi bunun yerine tam sayılar üzerinde $\sum_{1 \le u < x} g(u)/u^{p+1}$ toplamını kullanır. Polinom büyümeli $g$ için iki biçimin aynı büyüme mertebesini verdiğini gösterin. Sonra $T(x) = T(x/2) + T(x/3) + x^2$ bağıntısını iki biçimde de çözün.
:::

::: exercise exr:dac-gauss-split {level=4 source=heideman1984}
J. W. Cooley ve J. W. Tukey [@cooley1965], uzunluğu $n = r_1 r_2$ olan bir dönüşümü uzunlukları $r_1$ ve $r_2$ olan dönüşümlere böldü. M. T. Heideman, D. H. Johnson ve C. S. Burrus bu fikri Gauss'un yaklaşık 1805 tarihli bir notunda buldu [@heideman1984]. $0 \le j_1, k_1 < r_1$ ve $0 \le j_2, k_2 < r_2$ olmak üzere $j = j_1 + r_1 j_2$ ve $k = k_2 + r_2 k_1$ yazın. $y_k$ değerinin, uzunluğu $r_2$ olan $r_1$ tane dönüşümden, sonra $\omega$ kuvvetleriyle $n$ çarpımdan, sonra uzunluğu $r_1$ olan $r_2$ tane dönüşümden elde edildiğini gösterin. $n = 12$ için işlemleri küçük dönüşümlerin tanımlarıyla sayın ve $144$ ile karşılaştırın.
:::

::: exercise exr:dac-binary-carry {level=4 source=karatsuba1962}
Karatsuba ve Ofman [@karatsuba1962] polinomları değil, sayıların kendilerini çarptı. 2 tabanında $x_0, y_0 < 2^h$ olmak üzere $x = x_1 2^h + x_0$ ve $y = y_1 2^h + y_0$ olsun. $x_0 + x_1$ ve $y_0 + y_1$ toplamları $h + 1$ bitlik olabilir. $x_0 + x_1 = \alpha 2^h + u$ yazın; burada $\alpha \in \{0, 1\}$ ve $u < 2^h$ olsun, $y$ için de aynısını yapın. $(x_0 + x_1)(y_0 + y_1)$ çarpımının $h$ bitlik sayıların bir çarpımını ve $O(h)$ ek bit işlemini gerektirdiğini gösterin. Bundan, $n$ bitlik iki sayının $O(n^{\log_2 3})$ bit işleminde çarpıldığını çıkarın.
:::

::: exercise exr:dac-crossover {level=2 compute=true}
`examples/D12/divide` içindeki `BenchmarkMul` kıyaslamasını, okul yöntemi ve @alg:dac-karatsuba algoritmasının $s = 1$ ve $s = 32$ büyüklükleriyle `Karatsuba` için, $10^4$ tabanında $n = 16, 32, \dots, 4096$ basamak üzerinde çalıştırın. Karatsuba yöntemi hangi $n$ değerinde okul yönteminden hızlı olur? $s = 1$ büyüklüğü neden bu kadar yavaştır?
:::
