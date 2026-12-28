---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/02-backward-stability/exercises.md
source_hash: "442891b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bks-formats-by-hand {level=1}
@sec:bks-model içindeki tabloyu kullanın.

1. Yarım duyarlık için ($p = 11$, $e_{\min} = -14$, $e_{\max} = 15$) $u$ değerini, en büyük sonlu sayıyı ve en küçük pozitif normal sayıyı hesaplayın.
2. Aynısını bfloat16 için yapın ($p = 8$, $e_{\min} = -126$, $e_{\max} = 127$).
3. İki biçimin $70\,000$ ve $2047$ için ne sakladığını bulun.
:::

::: exercise exr:bks-tenth {level=1}
1. $0.1$ sayısını ikilik tabanda yazın ve $\operatorname{fl}(0.1)$ değerini yarım duyarlıkta ve bfloat16'da kesir olarak bulun.
2. İki sayının bağıl hatalarını hesaplayın ve her biçimin $u$ değeriyle karşılaştırın.
3. Yarım duyarlıkta, toplamı yuvarladıktan sonra $\operatorname{fl}(0.1) + \operatorname{fl}(0.2) = \operatorname{fl}(0.3)$ doğru mudur? $0.3$ yakınındaki sayılar arasındaki aralıklarla açıklayın.
:::

::: exercise exr:bks-variance-decimal {level=1}
4 anlamlı basamaklı ondalık aritmetikte çalışın. Her işlem kesin sonucunu 4 basamağa yuvarlar. Veriler $101$, $102$ ve $103$ olsun, örneklem varyansı 1'dir.

1. Varyansı @eq:bks-variance içindeki tek geçişli formülle hesaplayın. $n m^2$ değerini $n \cdot \operatorname{fl}(m^2)$ olarak hesaplayın.
2. Varyansı iki geçişle ve Welford güncellemesi @eq:bks-welford ile hesaplayın.
3. @eq:bks-variance-kappa içindeki $\kappa$ değerini hesaplayın ve üç hatayı $u = \frac12 10^{-3}$ için $\kappa u$ ve $\kappa^2 u$ ile karşılaştırın.
:::

::: exercise exr:bks-gamma-numbers {level=1}
1. $nu \le \frac12$ olduğunda $\gamma_n \le 2nu$ ve $nu \le 0.0099$ olduğunda $\gamma_n \le 1.01\,nu$ olduğunu gösterin.
2. $\gamma_n < 0.1$ olacak en büyük $n$ değerini yarım duyarlıkta ve bfloat16'da bulun.
3. $n = 10^4$ uzunluğunda bir iç çarpım yarım duyarlıkta hesaplanıyor. @prop:bks-dot-order ne vaat ediyor? İkişerli gruplarla yapılan bir toplam için ne vaat ediyor?
:::

::: exercise exr:bks-gamma-sharp {level=2}
@lem:bks-gamma-rules, $1 + \delta_i$ biçimindeki $n$ çarpanın çarpımını $\gamma_n$ ile sınırlar. Bu alıştırma sınırın gerçeğe yakın olduğunu gösterir.

1. $n \ge 2$ ve $u > 0$ için $(1 + u)^n - 1 > nu$ olduğunu gösterin, yani $nu$ sınırı genel olarak yanlıştır.
2. $(1 - u)^{-n} - 1 \ge nu$ olduğunu ve $nu < 1$ için $(1 + u)^n - 1 \le (1 - u)^{-n} - 1 \le \gamma_n$ olduğunu gösterin.
3. $\gamma_n - \bigl( (1 - u)^{-n} - 1 \bigr) = O(n^2 u^2)$ olduğunu gösterin, yani sınır birinci mertebeye kadar keskindir.
:::

::: exercise exr:bks-lean-gamma-two {level=2 lean=true}
@lem:bks-gamma-rules içindeki $n = 2$ durumunu Lean'de $\mathbb{R}$ üzerinde kontrol edin. İlk önerme en büyük çarpım $(1 + u)^2$ için sınırdır. İkincisi bu sınırı $\lvert \delta_1 \rvert, \lvert \delta_2 \rvert \le u$ olan iki yuvarlamaya uygular.

```lean
import Mathlib

theorem gamma_two (u : ℝ) (h0 : 0 ≤ u) (h1 : 2 * u < 1) :
    (1 + u) ^ 2 - 1 ≤ 2 * u / (1 - 2 * u) := by
  sorry

theorem two_roundings (u d₁ d₂ : ℝ) (h0 : 0 ≤ u) (h1 : 2 * u < 1)
    (hd₁ : |d₁| ≤ u) (hd₂ : |d₂| ≤ u) :
    |(1 + d₁) * (1 + d₂) - 1| ≤ 2 * u / (1 - 2 * u) := by
  sorry
```
:::

::: lean exr:bks-lean-gamma-two
:::

::: exercise exr:bks-sum-order {level=2}
$\hat{s}$, standart model altında $x_1, \dots, x_n$ sayılarının soldan sağa toplamı olsun.

1. $\lvert \hat{s} - s \rvert \le \gamma_{n - 1} \lvert x_1 \rvert + \sum_{i = 2}^{n} \gamma_{n + 1 - i} \lvert x_i \rvert$ olduğunu gösterin.
2. Aynı işaretli sayılar için $\lvert x_i \rvert$ değerlerinin artan sırasının en küçük sınırı verdiğini çıkarın.
3. 3 basamaklı ondalık aritmetikte $1$ ile $0.004$ değerinin on kopyasını iki sırayla da toplayın. İki sonucu kesin toplamla karşılaştırın.
:::

::: exercise exr:bks-running-sum {level=2}
1. @prop:bks-running-dot ispatını, $F$ içindeki $n$ sayının soldan sağa toplamına uyarlayın. $\lvert \hat{s}_n - s \rvert \le u \sum_{i = 2}^{n} \lvert \hat{s}_i \rvert$ olduğunu gösterin.
2. Bu yürüyen sınırın, $u$'da birinci mertebeye kadar, yaklaşık $\gamma_{n - 1} \sum_i \lvert x_i \rvert$ değerinden hiçbir zaman büyük olmadığını gösterin.
3. $n$ çift olmak üzere $i = 1, \dots, n$ için $x_i = (-1)^i$ olsun. Yürüyen sınırı ve önsel sınırı karşılaştırın.
:::

::: exercise exr:bks-mixed-example {level=2}
$f(x) = (x, x + 1)$, $\mathbb{R}$'den $\mathbb{R}^2$'ye bir dönüşüm olsun ve algoritma $\hat{y} = (x, \operatorname{fl}(x + 1))$ döndürsün.

1. Algoritmanın @def:bks-mixed-stable anlamında, $\infty$-normunda karma ileri-geri kararlı olduğunu gösterin.
2. Algoritmanın geriye doğru kararlı olmadığını gösterin: çift duyarlıkta $x = 2^{-60}$ için hiçbir $\tilde{x}$ değeri $f(\tilde{x}) = \hat{y}$ vermez.
3. Algoritma ileri kararlı mıdır? @eq:bks-kappa-jacobian içindeki $\kappa_f(x)$ değerini $\infty$-normunda hesaplayın.
:::

::: exercise exr:bks-stochastic-mean {level=2}
$x$, $F$ içindeki komşu iki sayı $a < b$ arasında olsun ve $\operatorname{sr}(x)$, @sec:bks-precision içindeki gibi $(x - a)/(b - a)$ olasılıkla $b$, aksi hâlde $a$ olsun.

1. $\operatorname{E}[\operatorname{sr}(x)] = x$ olduğunu ve $\operatorname{sr}(x)$ varyansının $(x - a)(b - x) \le (b - a)^2/4$ olduğunu gösterin.
2. $\lvert \operatorname{sr}(x) - x \rvert \le 2u \lvert x \rvert$ olduğunu gösterin, yani stokastik yuvarlama $u$ yerine $2u$ ile standart modeli sağlar.
3. Bir birler toplamı yarım duyarlıkta $s = 2048$ değerine ulaşmıştır. $\operatorname{sr}(2049) = 2050$ olma olasılığını ve toplamın 2048'i ilk kez geçeceği adım sayısının beklenen değerini bulun.
:::

::: exercise exr:bks-eta-by-hand {level=2}
$A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$, $b = (3, 2)$ ve $y = (1.01, 0.99)$ olsun, çözüm $x = (1, 1)$'dir.

1. $r = b - Ay$, $\eta(y)$ değerini $\infty$-normunda ve $\omega(y)$ değerini hesaplayın.
2. @thm:bks-oettli-prager ispatındaki gibi, $\omega(y)$ değerine ulaşan ve $(A + \Delta A) y = b + \Delta b$ eşitliğini sağlayan $\Delta A$ ve $\Delta b$ değerlerini bulun.
3. İleri hatayı hesaplayın ve @eq:bks-eta-forward ile @eq:bks-omega-forward sınırlarıyla karşılaştırın.
:::

::: exercise exr:bks-triangular-two {level=2}
$T = \begin{bmatrix} t_{11} & 0 \\ t_{21} & t_{22} \end{bmatrix}$ olsun ve $Tx = b$ sistemini standart model altında ileri yerine koyma ile çözün.

1. $\lvert \Delta t_{11} \rvert \le \gamma_1 \lvert t_{11} \rvert$, $\lvert \Delta t_{21} \rvert \le \gamma_1 \lvert t_{21} \rvert$ ve $\lvert \Delta t_{22} \rvert \le \gamma_2 \lvert t_{22} \rvert$ olmak üzere $(T + \Delta T) \hat{x} = b$ olduğunu gösterin.
2. Bilgisayar $b_2 - t_{21} \hat{x}_1$ için bir FMA kullanırsa $t_{21}$'in aldığı çarpan nereye gider?
3. $\omega_{\lvert T \rvert, 0}(\hat{x}) \le \gamma_2$ olduğunu çıkarın ve @eq:bks-triangular-backward ile karşılaştırın.
:::

::: exercise exr:bks-eigen-backward {level=3}
$A$, $n \times n$ bir matris, $y \ne 0$ bir vektör ve $\lambda$ bir sayı olsun, ayrıca $r = \lambda y - Ay$ olsun. 2-normunu kullanın.

1. $\min \{ \lVert \Delta A \rVert_2 : (A + \Delta A) y = \lambda y \} = \lVert r \rVert_2 / \lVert y \rVert_2$ olduğunu gösterin ve bu değere ulaşan rankı bir olan bir $\Delta A$ bulun.
2. Sabit bir $y$ için bu geri hatayı en küçük yapan $\lambda$ değerinin Rayleigh bölümü $y^* A y / y^* y$ olduğunu gösterin.
3. 1\. maddeyi, $f = 0$ ve $\lVert E \rVert_2 = 1$ ile $(A - \lambda I) y = 0$ sistemi için @thm:bks-rigal-gaches ile ilişkilendirin.
:::

::: exercise exr:bks-blocked-dot {level=3}
$n = kb$ olsun ve $x^{\mathsf T} y$ değerini uzunluğu $b$ olan $k$ blokta hesaplayın. Her blok toplamı soldan sağa yapılır ve $k$ blok toplamı soldan sağa toplanır.

1. $\lvert \hat{s} - s \rvert \le \gamma_{b + k - 1} \lvert x \rvert^{\mathsf T} \lvert y \rvert$ olduğunu gösterin.
2. $b \approx \sqrt n$ seçiminin $b + k - 1$ değerini en küçük, yani yaklaşık $2\sqrt n$ yaptığını gösterin.
3. $n = 10^6$ için $n$, $2\sqrt n$ ve $\lceil \log_2 n \rceil + 1$ sabitlerini karşılaştırın. @fig:bks-dot-error, gerçekleşen hata için bunlardan hangisini gösteriyor?
:::

::: exercise exr:bks-kahan-determinant {level=3}
Kahan algoritması $x = ad - bc$ değerini bir FMA ile hesaplar: $w = \operatorname{fl}(bc)$, $e = \operatorname{fma}(-b, c, w)$, $f = \operatorname{fma}(a, d, -w)$ ve $\hat{x} = \operatorname{fl}(f + e)$.

1. Bir çarpımın hatası $w - bc$ değerinin $F$ içinde olduğunu varsayın; bu, alttan taşma olmadığında geçerlidir. $e = w - bc$ eşitliğinin kesin olarak sağlandığını gösterin.
2. $\lvert \hat{x} - x \rvert \le (2u + u^2) \lvert x \rvert + u^2 (1 + u) \lvert bc \rvert$ olduğunu gösterin.
3. Çift duyarlıkta $a = 1 + 2^{-30}$, $d = 1 - 2^{-30}$ ve $b = c = 1$ olsun. Saf sonucu $\operatorname{fl}(\operatorname{fl}(ad) - \operatorname{fl}(bc))$ ve Kahan algoritmasının sonucunu hesaplayın.
:::

::: exercise exr:bks-chebyshev-bound {level=3}
$\delta_1, \dots, \delta_n$ bağımsız olsun, ortalamaları 0 olsun ve $\lvert \delta_i \rvert \le u$ olsun.

1. $\operatorname{E}\bigl[ (\sum_i \delta_i)^2 \bigr] \le n u^2$ olduğunu gösterin.
2. Chebyshev eşitsizliğini kullanarak $\lvert \sum_i \delta_i \rvert \le \lambda \sqrt n \, u$ olmasının olasılığının en az $1 - 1/\lambda^2$ olduğunu gösterin.
3. $\lambda = 10$ için buradaki ve @prop:bks-probabilistic içindeki başarısızlık olasılıklarını karşılaştırın. İkincisi neden varyanstan fazlasına ihtiyaç duyar?
:::

::: exercise exr:bks-chan-variance {level=4 source=chan1983}
İlk geçiş $\hat{m} = m (1 + \varepsilon)$ ortalamasını döndürsün. İki geçişli algoritmanın şu koşulu sağlayan bir $\hat{S}$ döndürdüğünü gösterin:
$$ \frac{\lvert \hat{S} - S_n \rvert}{S_n} \le \gamma_{n + 2} + \frac{n m^2 \varepsilon^2}{S_n} (1 + \gamma_{n + 2}) . $$
Aynı işaretli veriler için $\lvert \varepsilon \rvert \le \gamma_n$ olur ve son terim, @eq:bks-variance-kappa içindeki $\kappa$ ile en çok yaklaşık $n^2 \kappa^2 u^2$ kadardır. Sonra Chan, Golub ve LeVeque'in tek geçişli formülü yaklaşık $\kappa^2 u$ ile, Welford güncellemesini yaklaşık $\kappa u$ ile nasıl sınırladığını ve bir düzeltme teriminin iki geçişli algoritmayı nasıl iyileştirdiğini okuyun.
:::

::: exercise exr:bks-strassen-error {level=4 source=higham2002}
@prop:bks-strassen önermesini ispatlayın. Strassen yönteminin bir düzeyini izleyin ve yedi çarpımın ve on sekiz toplamanın hatasını maksimum normunda sınırlayın. Sonra Higham'ın kitabında Bölüm 23'te olduğu gibi sabit için indirgeme bağıntısını çözün. Klasik yöntemin bu normda $n^2$ sabitini verdiğini gösterin ve Strassen yönteminin neden $\lvert C - \hat{C} \rvert \le c_n u \lvert A \rvert \, \lvert B \rvert$ biçiminde bir sınırı olmadığını açıklayın.
:::

::: exercise exr:bks-harmonic-compute {level=2 compute=true}
`examples/C3/fpa` paketinin `Round` ve `RoundStochastic` fonksiyonlarını kullanın.

1. $k = 1, \dots, 10^4$ için $1/k$ değerlerini yarım duyarlıkta toplayın. Her terimi ve her kısmi toplamı en yakına yuvarlayın. Toplamın değişmeyi bıraktığı ilk $k$ değerini ve son toplamı bulun.
2. Aynısını stokastik yuvarlama ile beş farklı tohum için yapın. Sonuçları $H_{10^4} \approx 9.7876$ ile karşılaştırın.
3. En yakına yuvarlanan toplamın durduğu yeri, toplama yakın yarım duyarlıklı sayılar arasındaki aralıkla açıklayın.
:::

## Konuşalım

- Bir meslektaşınız şöyle diyor: “Çözümümün artığı $10^{-15}$, yani çözüm 15 basamağa kadar doğru.” @thm:bks-rigal-gaches, @eq:bks-eta-forward ve @fig:bks-oettli-prager içindeki $\varepsilon$ ailesiyle tartışın.
- Geri hata analizi, algoritmanın hatalarının suçunu verilere yükler. Bu ne zaman haklı bir bakıştır ve verilerin suçu paylaşacak bir hatası ne zaman yoktur? @fig:bks-backward-forward ve @prop:bks-outer-product ile tartışın.
- En kötü durum sınırı $\gamma_n$, $n$ gibi büyür ama @fig:bks-dot-error içindeki hatalar $\sqrt n$ gibi büyür. Bir kütüphane en kötü durum sınırını mı, yürüyen bir sınırı mı, yoksa olasılıksal bir sınırı mı bildirmelidir?
- Küçük proje: $Ax = b$ sistemini tek duyarlıkta LU ile çözen ve sonucu, Bölüm 3'ün yapacağı gibi, çift duyarlıkta iyileştiren bir Go programı yazın. Her yineleme adımının $\eta$ ve $\omega$ değerlerini `examples/C3/fpa` fonksiyonlarıyla ölçün ve iyileştirmenin çalışmayı bıraktığı $\kappa_\infty(A)$ büyüklüğünü bulun.
