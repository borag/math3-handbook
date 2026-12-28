---
title: Chebyshev serisi
source: content/C1-numerical-analysis/04-best-approximation/05-bap-series.md
source_hash: "b163379c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$E_n(f)$ ne kadar hızlı azalır? $e^{x}$ için @sec:bap-near-best içindeki Go örneği $E_8 = 1.1 \cdot 10^{-8}$ verir; $\lvert x \rvert$ için $E_{10} = 0.028$ bulmuştuk. Runge fonksiyonu $1/(1 + 25 x^2)$ bütün gerçek sayı doğrusu üzerinde analitiktir, ama hataları $e^{x}$ fonksiyonunun hatalarından çok daha yavaş azalır. Chebyshev polinomlarıyla yapılan bir açılımın katsayıları, @fig:bap-coefficients içindeki resimde görüldüğü gibi, bu üç hızı bir bakışta gösterir.

::: figure fig:bap-coefficients {fig=c1-bap-coefficients width=0.95}
$e^{x}$ (siyah noktalar), Runge fonksiyonu $1/(1 + 25 x^2)$ (vurgulu) ve $\lvert x \rvert$ (içi boş) için Chebyshev katsayıları $\lvert a_k \rvert$, $k$'ye karşı, 10'un kuvvetleriyle ölçeklenmiş eksende. İki çift fonksiyonun tek numaralı katsayıları $0$'dır ve çizilmemiştir. $e^{x}$ katsayıları $k = 14$'e gelindiğinde $10^{-15}$'e inmiştir, Runge fonksiyonunun katsayıları $\rho = 1.2198$ olan kesikli $\rho^{-k}$ doğrusunu izler, $\lvert x \rvert$ katsayıları ise $k^{-2}$ gibi azalır.
:::

## Seri

$x = \cos \theta$ altında $f \in C[-1, 1]$ fonksiyonu, çift ve $2\pi$-periyodik olan $F(\theta) = f(\cos \theta)$ fonksiyonuna dönüşür. Fourier serisi yalnızca kosinüs içerir ve $\cos k\theta = T_k(x)$ olur.

::: definition def:bap-chebyshev-series (Chebyshev serisi)
$f \in C[-1, 1]$ fonksiyonunun Chebyshev katsayıları şunlardır:
$$ a_k = \frac{2}{\pi} \int_{-1}^{1} \frac{f(x) T_k(x)}{\sqrt{1 - x^2}} \, dx = \frac{2}{\pi} \int_0^{\pi} f(\cos \theta) \cos k\theta \, d\theta \qquad (k \ge 1) , $$ {#eq:bap-cheb-coeff}
ve $a_0$, bu ifadenin $k = 0$ için değerinin yarısıdır. $f$ fonksiyonunun **Chebyshev serisi** (Chebyshev series) $\sum_{k \ge 0} a_k T_k(x)$ serisidir ve $f_n = \sum_{k = 0}^{n} a_k T_k$ onun $n$. dereceden kesilmiş hâlidir.
:::

::: lean def:bap-chebyshev-series
:::

$a_k$ katsayıları, $F$ fonksiyonunun [[fourier-coefficient|Fourier katsayıları]]dır; bunlar A1 içindeki (@def:fourier-coefficient) ayrık katsayıların sürekli biçimidir. @eq:bap-chebyshev-orth gereğince bunlar aynı zamanda ortogonal taban $T_k$ için @eq:bap-ls-orth katsayılarıdır, dolayısıyla $f_n$, $(1 - x^2)^{-1/2}$ ağırlıklı 2-normunda $n$. dereceden en iyi yaklaşımdır. Örneğin $e^{x}$ için, Bessel fonksiyonu $I_k$ ile $a_k = 2 I_k(1)$ olur:
$$ e^{x} = 1.2661 + 1.1303 \, T_1(x) + 0.2715 \, T_2(x) + 0.0443 \, T_3(x) + 0.0055 \, T_4(x) + \cdots . $$
Bir karşı örnek: $e^{x}$ fonksiyonunun Taylor katsayıları $1, 1, \frac{1}{2}, \frac{1}{6}, \frac{1}{24}$ daha yavaş azalır. Taylor serisi tek bir nokta yakınında en iyi açılımdır, Chebyshev serisi ise doğruluğu aralık boyunca yayar.

Uygulamada katsayıları örneklerden hesaplarız. $\theta_j = j\pi/n$ olan $n + 1$ noktayla $\theta$ üzerinde yamuk kuralı şunu verir:
$$ c_k = \frac{2}{n} \sum_{j = 0}^{n}{}'' f(\cos \theta_j) \cos k\theta_j , $$ {#eq:bap-coeff-sum}
burada çift üs işareti $j = 0$ ve $j = n$ terimlerini yarıya böler, $c_0$ ve $c_n$ de yarıya bölünür. Kosinüslerin $\theta_j$ noktalarındaki ayrık ortogonalliği sayesinde bunlar, $f$ fonksiyonunun Chebyshev noktalarındaki interpolasyon polinomunun kesin katsayılarıdır: $\sum_k c_k T_k$ toplamı $f(\cos \theta_j)$ değerlerini alır. Go fonksiyonu toplamı doğrudan, $O(n^2)$ işlemle yapar; Bölüm 5 bunu FFT ile $O(n \log n)$ işlemle yapar.

```go file=examples/C1/approx/approx.go region=chebyshev-coeffs
fx := make([]float64, n+1)
for j := range fx {
    fx[j] = f(math.Cos(float64(j) * math.Pi / float64(n)))
}
c := make([]float64, n+1)
for k := 0; k <= n; k++ {
    s := 0.0
    for j := 0; j <= n; j++ {
        term := fx[j] * math.Cos(float64(j*k)*math.Pi/float64(n))
        if j == 0 || j == n {
            term /= 2 // the end points count half
        }
        s += term
    }
    c[k] = 2 * s / float64(n)
}
c[0] /= 2
c[n] /= 2
return c
```

## Azalma ve pürüzsüzlük

İlk hız, sonlu sayıda türevi olan fonksiyonlarla ilgilidir. $[-1, 1]$ üzerinde, sıçrayabileceği sonlu sayıda nokta dışında sürekli türevlenebilir olan bir $g$ fonksiyonu için $V(g)$, $\int_{-1}^{1} \lvert g' \rvert \, dx$ ile sıçramaların büyüklüklerinin toplamının toplamı olsun. Bu, $g$ fonksiyonunun toplam değişimidir.

::: proposition prop:bap-bv-decay (Sınırlı pürüzsüzlük için azalma) {lean="none: Mathlib has no Chebyshev series, and the proof needs integration by parts against a function of bounded variation"}
$\nu \ge 0$ olsun, $f, f', \dots, f^{(\nu - 1)}$ fonksiyonları $[-1, 1]$ üzerinde sürekli olsun ve $f^{(\nu)}$ yukarıdaki türden, toplam değişimi $V$ olan bir fonksiyon olsun. O zaman $k > \nu$ için şu eşitsizlik geçerlidir:
$$ \lvert a_k \rvert \le \frac{2V}{\pi \, k (k - 1) \cdots (k - \nu)} . $$
:::

::: proof
$\nu = 0$ durumunu ispatlıyoruz; $\nu = 1$ durumu bir alıştırmadır ve genel durum [@trefethen2019, Teorem 7.1] içindedir. $G(\theta) = f(\cos \theta)$ olsun ve $0 < \theta_1 < \dots < \theta_m < \pi$, $f$ fonksiyonunun sıçradığı ya da $f'$ türevinin bulunmadığı noktaların görüntüleri olsun. Aralarındaki her parçada kısmi integral alalım:
$$ \int G(\theta) \cos k\theta \, d\theta = \Bigl[ G(\theta) \frac{\sin k\theta}{k} \Bigr] - \frac{1}{k} \int G'(\theta) \sin k\theta \, d\theta . $$
$\theta = 0$ ve $\pi$ noktalarında sinüs $0$ olduğundan sınır terimlerinin toplamı $-\frac{1}{k} \sum_i J_i \sin k\theta_i$ olur; burada $J_i$, $G$ fonksiyonunun $\theta_i$ noktasındaki sıçramasıdır. $\lvert \sin \rvert \le 1$ olduğundan şu bulunur:
$$ \lvert a_k \rvert \le \frac{2}{\pi k} \Bigl( \sum_i \lvert J_i \rvert + \int_0^{\pi} \lvert G'(\theta) \rvert \, d\theta \Bigr) = \frac{2V}{\pi k} . $$
Son adım, $x = \cos \theta$ monoton olduğu için geçerlidir: sıçramalar aynıdır ve $\int_0^{\pi} \lvert G' \rvert \, d\theta = \int_{-1}^{1} \lvert f' \rvert \, dx$ olur.
:::

$\lvert x \rvert$ için $\nu = 1$ alabiliriz: türev $\operatorname{sign} x$ olup büyüklüğü $2$ olan bir sıçraması vardır ve $V = 2$ olur. Sınır $4/(\pi k (k - 1))$ olur ve gerçek çift katsayıların büyüklüğü $4/(\pi (k^2 - 1))$ olur. $\nu = 0$ ile sınır yalnızca $4/(\pi k)$ verirdi.

## Analitik fonksiyonlar

Runge fonksiyonu $[-1, 1]$ üzerinde pürüzsüzdür, ama katsayıları yalnızca $\rho^{-k}$ geometrik hızıyla azalır. Hızı, karmaşık düzlemdeki $\pm i/5$ kutupları, şu eğriler aracılığıyla belirler.

::: definition def:bap-bernstein-ellipse (Bernstein elipsi)
$\rho > 1$ için **Bernstein elipsi** (Bernstein ellipse) $E_\rho$, $\lvert z \rvert = \rho$ çemberinin $x = \frac{1}{2}(z + z^{-1})$ dönüşümü altındaki görüntüsüdür. Odakları $\pm 1$ ve yarı eksenleri $\frac{1}{2}(\rho + \rho^{-1})$ ile $\frac{1}{2}(\rho - \rho^{-1})$ olan bir elipstir.
:::

::: lean def:bap-bernstein-ellipse
:::

Dönüşüm birim çemberi, iki kez, $[-1, 1]$ üzerine gönderir ve $1 < \lvert z \rvert < \rho$ dairesel halkasını, $E_\rho$ içindeki bölgeden aralığın çıkarılmasıyla elde edilen kümenin üzerine gönderir. Bir $x_0$ noktası, $\rho = \lvert x_0 + \sqrt{x_0^2 - 1} \rvert$ için $E_\rho$ üzerindedir; burada kök, bu değer en az $1$ olacak biçimde seçilir. $x_0 = i/5$ için bu, @fig:bap-bernstein-ellipses içindeki resimde görüldüğü gibi $\rho = \frac{1}{5} + \sqrt{1.04} = 1.2198$ verir.

::: figure fig:bap-bernstein-ellipses {fig=c1-bap-bernstein-ellipses width=0.7}
$[-1, 1]$ aralığının (kalın) çevresinde $\rho = 1.22$, $1.5$ ve $2$ için Bernstein elipsleri $E_\rho$. Runge fonksiyonunun $\pm i/5$ kutupları (noktalar), $\rho = 1.2198$ olan elips (vurgulu) üzerinde durur.
:::

::: theorem thm:bap-analytic-decay (Analitik fonksiyonlar için azalma) {lean="none: the proof needs Chebyshev series and a contour integral on the Bernstein ellipse, which Mathlib does not have"}
$f$, $E_\rho$ ile sınırlanan açık bölgede analitik olsun ve orada $\lvert f \rvert \le M$ olsun. O zaman

1. $k \ge 1$ için $\lvert a_k \rvert \le 2M \rho^{-k}$;
2. $f_n$ kesilmiş serisi için $\lVert f - f_n \rVert_\infty \le \dfrac{2M \rho^{-n}}{\rho - 1}$;
3. $\cos(j\pi/n)$ Chebyshev noktalarındaki $p_n$ interpolasyon polinomu için $\lVert f - p_n \rVert_\infty \le \dfrac{4M \rho^{-n}}{\rho - 1}$.
:::

::: proof
1. $\Phi(z) = f\bigl( \frac{1}{2}(z + z^{-1}) \bigr)$ fonksiyonu $\rho^{-1} < \lvert z \rvert < \rho$ dairesel halkasında analitiktir, $\lvert \Phi \rvert \le M$ sağlar ve $\Phi(z) = \Phi(1/z)$ olur. Birim çember üzerinde $\Phi(e^{i\theta}) = f(\cos \theta)$, $\theta$ bakımından çifttir, dolayısıyla şu eşitlik geçerlidir:
$$ a_k = \frac{1}{\pi} \int_{-\pi}^{\pi} \Phi(e^{i\theta}) e^{-ik\theta} \, d\theta = \frac{1}{\pi i} \oint_{\lvert z \rvert = 1} \Phi(z) \, z^{-k - 1} \, dz . $$
Cauchy teoremine göre, $\lvert z \rvert = 1$ çemberi yerine $1 < s < \rho$ olan $\lvert z \rvert = s$ çemberi alınırsa integral değişmez. Bu çember üzerinde integrand en çok $M s^{-k - 1}$, uzunluk $2\pi s$ olduğundan $\lvert a_k \rvert \le 2M s^{-k}$ olur. $s \to \rho$ alın.
2. 1\. madde serinin düzgün yakınsadığını gösterir ve toplamı $f$ olur, çünkü $F$ kendi Fourier serisinin toplamıdır. $\lvert T_k \rvert \le 1$ olduğundan $\lVert f - f_n \rVert_\infty \le \sum_{k > n} 2M \rho^{-k} = 2M \rho^{-n}/(\rho - 1)$.
3. $x_j = \cos(j\pi/n)$ noktalarında, $0 \le r \le n$ olmak üzere $k = 2mn \pm r$ için $T_k(x_j) = \cos(k j\pi/n) = \cos(r j\pi/n) = T_r(x_j)$ olur. Yani $k > n$ için $T_k$ fonksiyonunun interpolasyon polinomu, $r \le n$ olan bir $T_r$ fonksiyonudur; bu örtüşmedir (aliasing). İnterpolasyon doğrusaldır ve seri düğümlerde yakınsar, dolayısıyla $p_n = f_n + \sum_{k > n} a_k T_{r(k)}$ ve $f - p_n = \sum_{k > n} a_k (T_k - T_{r(k)})$ olur. Her terim en çok $2 \lvert a_k \rvert$ olur ve 1. madde sınırı verir.
:::

Teorem, @fig:bap-coefficients içindeki vurgulu noktaları ve @fig:itp-convergence içindeki Chebyshev interpolasyonunun yakınsamasını açıklar. Runge fonksiyonu için $\rho \to 1.2198$ iken $M$ sınırsız büyür, ama bundan küçük her $\rho$ işe yarar ve $p_n$ için gözlenen hata $\rho^{-n}$ değerine yakındır: $n = 100$ için $2.26 \cdot 10^{-9}$, buna karşılık $1.2198^{-100} = 2.35 \cdot 10^{-9}$. $e^{x}$ gibi bir tam fonksiyon için her $\rho$ işe yarar, bu yüzden katsayılar her geometrik diziden daha hızlı azalır. Bir karşı örnek: $\lvert x \rvert$, her $E_\rho$ içinde kalan $0$ noktasında analitik değildir, dolayısıyla teorem uygulanmaz ve katsayılar yalnızca cebirsel olarak azalır.

::: pitfall pit:bap-complex-poles
Aralık üzerindeki pürüzsüzlük hızı belirlemez. Runge fonksiyonu ve $1/(1 + x^2)$ fonksiyonunun ikisi de gerçek sayı doğrusu üzerinde analitiktir, ama ikincisinin $\pm i$ kutupları $\rho = 1 + \sqrt{2}$ verir; yani her derece için yaklaşık $0.38$ basamak kazanılır, Runge fonksiyonunda ise $0.086$. Karmaşık düzlemdeki en yakın tekil noktayı arayın ve onu aralığa olan uzaklıkla değil, $E_\rho$ elipsleriyle ölçün.
:::

::: check chk:bap-series
1. $T_3 = 4x^3 - 3x$ eşitliğinden $x^3$ fonksiyonunun Chebyshev katsayılarını bulun.
2. $[-1, 1]$ üzerinde $f(x) = 1/(x - 2)$ için $\rho$ kaçtır ve her ek derece yaklaşık kaç basamak kazandırır?
3. $\operatorname{sign} x$ fonksiyonunun katsayılarını sınırlamak için @prop:bap-bv-decay önermesini $\nu = 0$ ile kullanın ve $\lvert x \rvert$ ile karşılaştırın.
:::
