---
title: Alıştırmalar
source: content/C1-numerical-analysis/06-quadrature/exercises.md
source_hash: "f38e4e96"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:qdr-central-sin {level=1}
$h = 0.1$, $0.01$ ve $0.001$ için $\frac{\sin(1 + h) - \sin(1 - h)}{2h}$ merkezi farkını ve $\cos 1$'e göre hatasını hesaplayın. Hataların, @prop:qdr-central-error ile öngörüldüğü gibi $-\frac{h^{2}}{6} \cos 1$'e yakın olduğunu kontrol edin.
:::

::: exercise exr:qdr-midpoint-degree {level=1}
$[a, b]$ üzerinde orta nokta kuralı $(b - a) f(\frac{a + b}{2})$ ile verilir.

1. Kesinlik derecesini bulun.
2. $[-1, 1]$ aralığına değişken değiştirdikten sonra bu kuralın tek düğümlü Gauss-Legendre kuralı olduğunu gösterin.
:::

::: exercise exr:qdr-two-point-gauss {level=1}
İki düğümlü Gauss-Legendre kuralı $f(-1/\sqrt{3}) + f(1/\sqrt{3})$ ile verilir.

1. Kuralın $1, x, x^{2}, x^{3}$ için kesin olduğunu doğrudan hesapla kontrol edin.
2. Kuralı $x^{4}$ üzerine uygulayın ve $\int_{-1}^{1} x^{4} = \frac{2}{5}$ ile karşılaştırın.
3. Kuralı $e^{x}$ üzerine uygulayın ve hatayı bulun.
:::

::: exercise exr:qdr-second-difference-step {level=2}
$\frac{f(x + h) - 2f(x) + f(x - h)}{h^{2}}$ ikinci farkı $f''(x)$ değerine yaklaşır.

1. @prop:qdr-best-step içindeki varsayımlarla ve $\lvert f^{(4)} \rvert \le M_4$ için, hesaplanan değerin hatasının en çok $\frac{M_4 h^{2}}{12} + \frac{4 \varepsilon M_0}{h^{2}}$ olduğunu gösterin.
2. En iyi adımı ve en küçük sınırı bulun. Sınırın $\sqrt{\varepsilon}$ mertebesinde olduğunu gösterin.
3. İkisini de $e^{x}$ fonksiyonu için $1$ noktasında çift duyarlıkla hesaplayın.
:::

::: exercise exr:qdr-open-two {level=2}
$[a, b]$ aralığını genişliği $h$ olan üç eşit parçaya bölün ve $a + h$ ile $a + 2h$ iç noktalarını düğüm olarak kullanın.

1. İnterpolasyona dayalı kuralı bulun. Kuralın $\frac{3h}{2} \bigl( f(a + h) + f(a + 2h) \bigr)$ olduğunu gösterin.
2. Kesinlik derecesini bulun.
3. $[0, 3]$ üzerinde 1. mertebeden Peano çekirdeğini bulun, işaretini koruduğunu gösterin ve $E(f) = \frac{3h^{3}}{4} f''(\xi)$ sonucunu çıkarın.
:::

::: exercise exr:qdr-midpoint-kernel {level=2}
Orta nokta kuralının $[0, 1]$ üzerinde 1. mertebeden Peano çekirdeğini bulun. Çekirdeğin $t \le \frac{1}{2}$ için $\frac{t^{2}}{2}$, $t \ge \frac{1}{2}$ için $\frac{(1 - t)^{2}}{2}$ olduğunu, $\int_0^1 K = \frac{1}{24}$ olduğunu gösterin ve $E(f) = \frac{1}{24} f''(\xi)$ sonucunu çıkarın.
:::

::: exercise exr:qdr-simpson-kernel {level=2}
1. Simpson kuralı için $[-1, 1]$ üzerinde 3. mertebeden çekirdeğin $0 \le t \le 1$ için $K(t) = -\frac{(1 - t)^{3}(1 + 3t)}{72}$ olduğunu gösterin.
2. $K$'nın çift olduğunu ve $\int_{-1}^{1} K = -\frac{1}{90}$ olduğunu gösterin.
:::

::: exercise exr:qdr-bernoulli-small {level=2}
1. @eq:qdr-bernoulli-recurrence bağıntısını kullanarak $B_1, B_2, B_3, B_4$ değerlerini hesaplayın.
2. $B_4(x) = \sum_j \binom{4}{j} B_j x^{4 - j}$ eşitliğinden $B_4(x)$'i bulun ve $\int_0^1 B_4 = 0$ olduğunu kontrol edin.
3. Bağıntıyı sürdürerek $B_6$'yı bulun.
:::

::: exercise exr:qdr-three-point-gauss {level=2}
1. $P_3(x) = \frac{1}{2}(5x^{3} - 3x)$ polinomunun sıfırlarını bulun.
2. Simetriyi kullanarak, $1$ ve $x^{2}$ için moment denklemlerinden ağırlıkları bulun.
3. Kuralı $\int_{-1}^{1} e^{x} \, dx$ üzerine uygulayın ve hatayı bulun.
:::

::: exercise exr:qdr-gauss-weights {level=2}
@prop:qdr-gauss-weights-positive, $w_j = \int \omega \ell_j^{2}$ eşitliğini verir. İnterpolasyona dayalı kuralın tanımı ise $w_j = \int \omega \ell_j$ eşitliğini verir.

1. İki formülü de $n = 2$ için Gauss-Legendre kuralında kontrol edin.
2. Simpson kuralı için $[-1, 1]$ üzerinde $\int_{-1}^{1} \ell_0$ ve $\int_{-1}^{1} \ell_0^{2}$ değerlerini hesaplayın. Burada $\ell_0$, $-1$ düğümüne aittir. Neden farklıdırlar?
:::

::: exercise exr:qdr-adaptive-hand {level=2}
@alg:qdr-adaptive-simpson algoritmasını $\int_0^1 \sqrt{x} \, dx = \frac{2}{3}$ integrali üzerinde, $\mathit{tol} = 10^{-3}$ ile, iki düzey boyunca elle ya da hesap makinesiyle çalıştırın.

1. $[0, 1]$ üzerinde $S_1$ ve $S_2$ değerlerini hesaplayın ve bölüp bölmeyeceğinize karar verin.
2. Aynısını $[0, \frac{1}{2}]$ ve $[\frac{1}{2}, 1]$ üzerinde $5 \cdot 10^{-4}$ toleransıyla yapın ve sonucu oluşturun.
3. Gerçek hatayı toleransla karşılaştırın ve farkı @eq:qdr-adaptive-estimate ile açıklayın.
:::

::: exercise exr:qdr-midpoint-euler-maclaurin {level=3}
$M_n(f) = h \sum_{k = 0}^{n - 1} f(a + (k + \frac{1}{2})h)$, $h = (b - a)/n$ olmak üzere bileşik orta nokta kuralı olsun.

1. $M_n = 2T_{2n} - T_n$ olduğunu gösterin.
2. @thm:qdr-euler-maclaurin teoremini kullanarak şunu gösterin:
$$ M_n(f) - \int_a^b f = \sum_{k = 1}^{m} \frac{(2^{1 - 2k} - 1) B_{2k}}{(2k)!} \, h^{2k} \bigl( f^{(2k - 1)}(b) - f^{(2k - 1)}(a) \bigr) + R , $$
Burada $\lvert R \rvert \le 3 C_m (b - a) h^{2m} \max \lvert f^{(2m)} \rvert$.
3. Orta nokta ve yamuk kurallarının baş hata terimlerinin ters işaretli olduğunu ve birincisinin ikincisinin yarısı kadar olduğunu sonuç olarak çıkarın.
:::

::: exercise exr:qdr-no-degree-2n {level=3}
1. $[a, b]$ üzerinde pozitif bir $\omega$ ağırlığıyla, $n$ düğümlü hiçbir $\sum_{j = 1}^{n} w_j f(x_j)$ kuralının derecesi $2n$ olan bütün polinomlar için kesin olamayacağını gösterin.
2. $n$ düğümlü bir kural $2n - 1$ derecesine kadar kesinse, $\prod_j (x - x_j)$ düğüm polinomunun derecesi $n$'den küçük her polinoma ortogonal olduğunu ve bu yüzden kuralın Gauss kuralı olduğunu gösterin.
:::

::: exercise exr:qdr-golub-welsch-weights {level=3}
@prop:qdr-golub-welsch içindeki ağırlık formülünü ispatlayın.

1. Gauss kuralını $k, l < n$ için $\pi_k \pi_l$ üzerine uygulayın ve elemanları $P_{kj} = \sqrt{w_j} \, \pi_k(x_j)$ olan $P$ matrisinin $P P^{T} = I$ eşitliğini sağladığını gösterin.
2. $P^{T} P = I$ sonucunu ve buradan $w_j \sum_{k = 0}^{n - 1} \pi_k(x_j)^{2} = 1$ eşitliğini çıkarın.
3. $v^{(j)} = \pi(x_j)/\lVert \pi(x_j) \rVert$ birim özvektörü için $w_j = (\int \omega) (v^{(j)}_1)^{2}$ sonucuna varın.
:::

::: exercise exr:qdr-complex-step-error {level=3}
$f$, $\lvert z - x \rvert < r$ diskinde analitik olsun, bu diskte $\lvert f \rvert \le M$ olsun ve gerçek eksende gerçek değerler alsın.

1. $0 < h < r$ için $\operatorname{Im} f(x + ih)/h = f'(x) - \frac{h^{2}}{6} f'''(x) + \frac{h^{4}}{120} f^{(5)}(x) - \dots$ olduğunu gösterin.
2. $\lvert f^{(k)}(x) \rvert \le M k!/r^{k}$ Cauchy kestirimlerini kullanarak hatanın en çok $\frac{M h^{2}}{r^{3}(1 - h^{2}/r^{2})}$ olduğunu gösterin.
:::

::: exercise exr:qdr-gauss-vs-cc-source {level=4 source=trefethen2008}
Trefethen'in Gauss ve Clenshaw-Curtis kuadratürü üzerine makalesini okuyun. Clenshaw-Curtis kuadratürünün, bir Bernstein elipsinde analitik olan fonksiyonlar için neden neredeyse Gauss kadar doğru olduğunu örtüşmeyle açıklayın ve her iki kural için sınırlarını $\rho$ cinsinden yazın.
:::

::: exercise exr:qdr-jacobi-source {level=4 source=golub1969}
Golub ve Welsch'i okuyun. $[0, \infty)$ üzerinde $e^{-x}$ Laguerre ağırlığı ve gerçek doğru üzerinde $e^{-x^{2}}$ Hermite ağırlığı için Jacobi matrislerini yazın ve $n = 10$ için Gauss kurallarını hesaplayın. Neden özvektörlerin yalnızca ilk elemanlarının gerektiğini açıklayın.
:::

::: exercise exr:qdr-compute-gauss-cc {level=2 compute=true}
`quad` paketinin Go örneğini çalıştırın. Örnek, $\int_{-1}^{1} \frac{dx}{1 + 16x^{2}} = \frac{1}{2} \arctan 4$ integrali için $n$ düğümlü Gauss-Legendre kuralının ve $n + 1$ noktalı Clenshaw-Curtis kuralının hatalarını yazdırır.

1. Tabloyu $n = 64$ ve $128$ değerlerine kadar genişletin.
2. $f$'nin kutupları $\pm i/4$ noktalarındadır. Bu noktalardan geçen Bernstein elipsinin $\rho$ parametresini bulun ve her iki hatanın azalışını $\rho^{-2n}$ ve $\rho^{-n}$ ile karşılaştırın.
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Simpson kuralı üçüncü dereceden polinomlar için kesindir, iki düğümlü Gauss kuralı da üçüncü dereceden polinomlar için kesindir, o hâlde ikisi eşit derecede iyidir.” Ne cevap verirsiniz?
- Her test integralinde doğru sonuç veren bir uyarlamalı program neden yine de bir garanti vermez? Hangi kanıt, cevabına güvenmenizi sağlar?
- Sonlu farklar basamakların yarısını kaybeder, karmaşık adım ise hiç kaybetmez. Karmaşık adım neden her yerde kullanılmıyor?
- Küçük proje: 7 ve 15 düğümlü çiftle ve aralıkların global bir listesiyle uyarlamalı bir Gauss-Kronrod programı yazın. Düğümleri ve ağırlıkları yayımlanmış bir tablodan alın. Programı Go testindeki beş integralde ve @fig:qdr-spike-miss içindeki sivri tepede uyarlamalı Simpson ile karşılaştırın.
