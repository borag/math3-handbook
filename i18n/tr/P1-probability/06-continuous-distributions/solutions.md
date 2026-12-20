---
title: Çözümler
source: content/P1-probability/06-continuous-distributions/solutions.md
source_hash: "9253248b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cl-uniform
1. $\lvert E \rvert > 0.4$ olayı, uzunluğu 0.1 olan iki aralığın birleşimidir. @prop:cl-uniform-facts gereğince olasılığı $0.2$'dir. Standart sapma $1/\sqrt{12} \approx 0.289$ senttir.
2. Bekleme süresi $W$, $\operatorname{Unif}(0, 15)$ dağılımına sahiptir. Böylece $\mathbb{P}(W > 10) = \frac{5}{15} = \frac13$ olur ve ortalama bekleme 7.5 dakikadır.
3. $\mathbb{E}[X^3] = \int_0^2 \frac{x^3}{2} \, dx = 2$. $x \mapsto 1 - x/2$ dönüşümü afin ve azalandır, $(0, 2)$ aralığını $(0, 1)$ üzerine gönderir. @thm:density-transform gereğince $1 - X/2$, $(0, 1)$ üzerinde $2 \cdot \frac12 = 1$ yoğunluğuna sahiptir, yani $\operatorname{Unif}(0, 1)$ dağılımındadır.
:::

::: answer chk:cl-exponential
1. $\mathbb{P}(X > 1) = e^{-2} \approx 0.135$, $\mathbb{P}(1 < X \le 2) = e^{-2} - e^{-4} \approx 0.117$ ve ortanca $\ln 2 / 2 \approx 0.347$'dir.
2. Hız yılda $\frac14$'tür. @thm:exponential-memoryless gereğince olasılık $\mathbb{P}(X > 2) = e^{-1/2} \approx 0.607$'dir. 3 yıllık çalışmanın önemi yoktur.
3. Hızlar günde $0.1$, $0.05$ ve $0.05$'tir. @prop:cl-exponential-minimum gereğince ilk bozulma $\operatorname{Exp}(0.2)$ dağılımındadır ve ortalaması 5 gündür.
:::

::: answer chk:cl-normal
1. Burada $\sigma = 2$. Böylece $\mathbb{P}(X \le 13) = \Phi(1.5) \approx 0.9332$, $\mathbb{P}(8 < X \le 12) = 2\Phi(1) - 1 \approx 0.6826$ ve $\mathbb{P}(X > 6) = 1 - \Phi(-2) = \Phi(2) \approx 0.9772$ olur.
2. @thm:normal-affine gereğince $3 - 2Z \sim \mathcal{N}(3, 4)$. $2\Phi(c) - 1 = 0.95$ denklemi $\Phi(c) = 0.975$ verir, yani $c \approx 1.96$.
3. $n = 16$'dan $n = 128$'e giderken panel sayısı üç kez iki katına çıkar. Hata yaklaşık bir sabit çarpı $h^4$ olduğundan her ikiye katlama hatayı yaklaşık $2^4 = 16$'ya böler. Böylece hata yaklaşık $5.5 \cdot 10^{-7} / 4096 \approx 1.3 \cdot 10^{-10}$ olur.
:::

::: answer chk:cl-gamma-beta
1. $\mathbb{E}[X] = \frac42 = 2$ ve $\operatorname{Var}(X) = \frac44 = 1$. @thm:gamma-mean-variance ile $s = -1$ alınırsa $\mathbb{E}[1/X] = \frac{\Gamma(3)}{\Gamma(4)} \cdot 2 = \frac{2 \cdot 2}{6} = \frac23$ bulunur.
2. @prop:cl-beta-function gereğince $\mathrm{B}(2, 3) = \frac{1! \, 2!}{4!} = \frac{1}{12}$. Böylece yoğunluk $(0, 1)$ üzerinde $12 x (1 - x)^2$'dir. Ortalama $\frac25$'tir. $12(1 - x)(1 - 3x)$ türevi $x = \frac13$'te sıfırlanır, bu yüzden en büyük değer $f(\frac13) = 12 \cdot \frac13 \cdot \frac49 = \frac{16}{9} \approx 1.78$'dir.
3. Maksimum $M$'nin dağılım fonksiyonu $[0, 1]$ üzerinde $x^{10}$'dur, yani $M \sim \operatorname{Beta}(10, 1)$. O zaman $\mathbb{P}(M < 0.8) = 0.8^{10} \approx 0.107$.
:::

::: answer chk:cl-normal-functions
1. $\mathbb{E}[V] = 4$ ve $\operatorname{Var}(V) = 8$. $\chi^2(4)$ dağılımı, yoğunluğu $\frac14 x e^{-x/2}$ olan $\operatorname{Gamma}(2, \frac12)$'dir. Kısmi integrasyon $\mathbb{P}(V > 4) = e^{-2}(1 + 2) = 3e^{-2} \approx 0.406$ verir.
2. @prop:cl-cauchy-tangent gereğince $F(x) = \frac14$ koşulu $\arctan\big( (x - 1)/2 \big) = -\frac\pi4$ demektir, yani $x = -1$. Aynı yolla üst çeyrek $3$'tür. Böylece $\mathbb{P}(X > 3) = \frac14$.
3. $Y = e^X$ ve $X \sim \mathcal{N}(0, 1)$. Böylece $\mathbb{P}(Y \le 1) = \mathbb{P}(X \le 0) = \frac12$ ve $\mathbb{P}(Y > e^2) = \mathbb{P}(X > 2) = 1 - \Phi(2) \approx 0.0228$.
:::

::: answer chk:cl-sampling
1. @prop:cl-uniform-facts gereğince $-1 + 4U$, $\operatorname{Unif}(-1, 3)$ dağılımındadır. $-2 \ln(1 - U)$ formülü $\operatorname{Exp}(\frac12)$ verir, $-2 \ln U$ de aynısını verir.
2. Dağılım fonksiyonu $[0, 1]$ üzerinde $F(x) = x^2$'dir, yani $F^{-1}(u) = \sqrt u$. $U = 0.25$ için örnek $0.5$'tir.
3. 9 varyansı $\sigma = 3$ verir. Bu yüzden $10 + 3 Z$ alın; burada $Z$, `Normal` fonksiyonunun sonucudur. @thm:normal-affine gereğince bu, $\mathcal{N}(10, 9)$ dağılımındadır.
:::

## Alıştırmalar

::: solution exr:cl-normal-table
1. $\mathbb{P}(X > 130) = 1 - \Phi(2) \approx 0.0228$.
2. $\mathbb{P}(85 < X \le 115) = 2\Phi(1) - 1 \approx 0.6826$.
3. $\mathbb{P}(X \le 92.5) = \Phi(-0.5) = 1 - 0.6915 = 0.3085$.
4. $\Phi(1.645) = 0.95$ olduğundan puan $100 + 15 \cdot 1.645 \approx 124.7$'dir.
:::

::: solution exr:cl-exponential-waits
1. $\lambda = \frac15 = 0.2$ (dakikada).
2. $\mathbb{P}(W > 10) = e^{-2} \approx 0.135$ ve $\mathbb{P}(W \le 1) = 1 - e^{-0.2} \approx 0.181$.
3. @thm:exponential-memoryless gereğince olasılık $\mathbb{P}(W \ge 5) = e^{-1} \approx 0.368$'dir. 8 dakikalık bekleme bunu değiştirmez.
:::

::: solution exr:cl-uniform-basics
1. $2 \le x \le 8$ için $f(x) = \frac16$, başka yerde $f(x) = 0$. $x < 2$ için $F(x) = 0$, $2 \le x \le 8$ için $F(x) = (x - 2)/6$, $x > 8$ için $F(x) = 1$.
2. $\mathbb{P}(3 < X \le 5) = \frac26 = \frac13$. Ortalama 5, varyans $\frac{36}{12} = 3$'tür.
3. $\mathbb{P}(X > 5 \mid X > 3) = \frac{3/6}{5/6} = \frac35$, oysa $\mathbb{P}(X > 4) = \frac46 = \frac23$. Bunlar farklıdır. Zaman geçtikçe 8'deki uç yaklaşır, bu yüzden düzgün dağılımın belleği vardır.
:::

::: solution exr:cl-gamma-beta-values
1. $\Gamma(5) = 4! = 24$ ve $\Gamma(\frac52) = \frac32 \cdot \frac12 \cdot \Gamma(\frac12) = \frac{3\sqrt\pi}{4} \approx 1.329$.
2. $\mathrm{B}(3, 3) = \frac{2! \, 2!}{5!} = \frac{4}{120} = \frac{1}{30}$. Ayrıca $\Gamma(3)\Gamma(3)/\Gamma(6) = 4/120$.
3. Gama dağılımında ortalama $3 / \frac12 = 6$, varyans $3 / \frac14 = 12$'dir. Beta dağılımında ortalama $\frac12$, varyans $\frac{9}{36 \cdot 7} = \frac{1}{28}$'dir.
:::

::: solution exr:cl-normal-moments
1. Bir $C_k$ sabiti için $\lvert t \rvert^k \varphi(t) \le C_k e^{-t^2/4}$ olduğundan bütün momentler vardır. $t^{n+2} \varphi(t) = t^{n+1} \cdot \big( -\varphi'(t) \big)$ yazın ve $[-b, b]$ üzerinde kısmi integrasyon uygulayın. $\mp b^{n+1} \varphi(b)$ sınır terimleri $b \to \infty$ iken 0'a yakınsar ve kalan integral $(n + 1) \int_{-b}^{b} t^n \varphi(t) \, dt$'dir. Böylece $\mathbb{E}[Z^{n+2}] = (n + 1) \, \mathbb{E}[Z^n]$.
2. $\mathbb{E}[Z^3] = 2 \, \mathbb{E}[Z] = 0$ ve $\mathbb{E}[Z^4] = 3 \, \mathbb{E}[Z^2] = 3$. Tümevarımla $\mathbb{E}[Z^{2m}] = (2m - 1)(2m - 3) \cdots 3 \cdot 1 = \frac{(2m)!}{2^m \, m!}$.
3. $\mathbb{E}[\lvert Z \rvert] = 2 \int_0^\infty t \varphi(t) \, dt = 2 \big[ -\varphi(t) \big]_0^\infty = 2\varphi(0) = \sqrt{2/\pi} \approx 0.798$.
:::

::: solution exr:cl-exponential-min-max
1. @prop:cl-exponential-minimum gereğince $\min(X, Y) \sim \operatorname{Exp}(2\lambda)$.
2. $M \le t$ ancak ve ancak $X \le t$ ve $Y \le t$ ise gerçekleşir. Bağımsızlıktan dolayı $t \ge 0$ için $F_M(t) = (1 - e^{-\lambda t})^2$, $t < 0$ için $F_M(t) = 0$.
3. $\mathbb{E}[M] = \int_0^\infty \big( 1 - (1 - e^{-\lambda t})^2 \big) \, dt = \int_0^\infty (2 e^{-\lambda t} - e^{-2\lambda t}) \, dt = \frac2\lambda - \frac{1}{2\lambda} = \frac{3}{2\lambda}$.
4. $\lambda = \frac{1}{1000}$ ile ortalama 1500 saattir. İkisinin de 1000 saat sonra çalışıyor olma olasılığı $e^{-1} \cdot e^{-1} = e^{-2} \approx 0.135$'tir.
:::

::: solution exr:cl-geometric-rounding
1. $n \ge 0$ tam sayısı için $\lceil T \rceil > n$ ancak ve ancak $T > n$ ise gerçekleşir. Böylece $q = e^{-\lambda}$ ile $\mathbb{P}(N > n) = e^{-\lambda n} = q^n$. Ayrıca $\mathbb{P}(T = 0) = 0$ olduğundan $N \ge 1$ olasılık 1 ile geçerlidir. O zaman $n \ge 1$ için $\mathbb{P}(N = n) = q^{n-1} - q^n = q^{n-1}(1 - q)$, bu da $\operatorname{Geom}(1 - e^{-\lambda})$'dır.
2. $\mathbb{E}[N] = \frac{1}{1 - e^{-\lambda}}$. O zaman
$$ \mathbb{E}[N] - \mathbb{E}[T] = \frac{\lambda - 1 + e^{-\lambda}}{\lambda (1 - e^{-\lambda})} = \frac{\lambda^2/2 - \lambda^3/6 + \cdots}{\lambda^2 - \lambda^3/2 + \cdots} \to \frac12 . $$
Birim ortalamaya göre küçükse yukarı yuvarlamak ortalamada yaklaşık yarım birim ekler.
3. $\lambda = 0.1$, dolayısıyla $\mathbb{P}(N = 1) = 1 - e^{-0.1} \approx 0.0952$.
:::

::: solution exr:cl-lognormal
1. $\exp$ kesin artandır, bu yüzden $\mathbb{P}(Y \le e^\mu) = \mathbb{P}(X \le \mu) = \frac12$. $Y$'nin dağılım fonksiyonu $(0, \infty)$ üzerinde sürekli ve kesin artandır, bu yüzden tek ortanca $e^\mu$'dür.
2. @thm:lotus gereğince $\mathbb{E}[e^{sX}] = \int e^{sx} \frac{1}{\sigma\sqrt{2\pi}} e^{-(x - \mu)^2/(2\sigma^2)} \, dx$. Üs şudur:
$$ sx - \frac{(x - \mu)^2}{2\sigma^2} = -\frac{(x - \mu - s\sigma^2)^2}{2\sigma^2} + s\mu + \frac{s^2 \sigma^2}{2} . $$
İntegralin altında kalan, $\mathcal{N}(\mu + s\sigma^2, \sigma^2)$ dağılımının yoğunluğudur ve @thm:normal-density-integrates gereğince integrali 1'dir.
3. $s = 1$ ve $s = 2$ ile: $\mathbb{E}[Y] = e^{\mu + \sigma^2/2}$ ve $\mathbb{E}[Y^2] = e^{2\mu + 2\sigma^2}$. Böylece $\operatorname{Var}(Y) = e^{2\mu + \sigma^2} (e^{\sigma^2} - 1)$.
4. Ortanca 1, ortalama $e^{0.02} \approx 1.020$'dir. Sonuçların yarısında para kaybedilir ama ortalama kazanç $\%2$'dir.
:::

::: solution exr:cl-normalcdf-compute
1. Paketin `TestErrorTable` testi, `go test -v` ile @sec:cl-normal kısmındaki tabloyu yazdırır. Ayrıca $n = 8$'den itibaren $n$'nin her ikiye katlanmasının hatayı 12 ile 20 arasında bir çarpanla böldüğünü kontrol eder.
2. Hatanın $10^{-10}$'un altında kaldığı en küçük çift $n$, 138'dir. Sınır ancak $n = 358$'den itibaren $10^{-10}$'un altındadır. $(358/138)^4 \approx 45$ oranı, sınırın hatayı ne kadar fazla tahmin ettiğini gösterir; $n = 64$ için $9.6 \cdot 10^{-8}$ ile $2.1 \cdot 10^{-9}$ karşılaştırması da bunu gösterir.
3. $x = 5$ için `1 - Phi(5, 64)` değeri $2.86685 \cdot 10^{-7}$, `PhiErf(-5)` değeri $2.86652 \cdot 10^{-7}$ verir. Simpson kuralının küçük hatası kuyruğa göre büyüktür. $x = 10$ için `1 - Phi(10, 64)` değeri $2.2 \cdot 10^{-16}$ verir, gerçek değer ise $7.62 \cdot 10^{-24}$'tür. 1'in yakınında bir `float64` yaklaşık $10^{-16}$ aralığına sahiptir, bu yüzden fark kuyruğun bütün basamaklarını kaybeder.
:::

::: solution exr:cl-lean-normal-integrates
`ProbabilityTheory.integral_gaussianPDFReal_eq_one` teoremi Mathlib'de şu ifadeye sahiptir:

```lean
lemma integral_gaussianPDFReal_eq_one (μ : ℝ) {v : ℝ≥0} (hv : v ≠ 0) :
    ∫ x, gaussianPDFReal μ v x = 1
```

Böylece ispat tek satırdır:

```lean
open MeasureTheory ProbabilityTheory NNReal

example (μ : ℝ) (v : ℝ≥0) (hv : v ≠ 0) :
    ∫ x, gaussianPDFReal μ v x = 1 := by
  exact integral_gaussianPDFReal_eq_one μ hv
```

`hv` varsayımı 0 varyansı dışarıda bırakır. Lean'de $0^{-1} = 0$ olduğundan $v = 0$ için fonksiyon her yerde 0'dır ve integrali 0'dır. Kitap bu durumu @def:normal-law içinde $\sigma > 0$ ile dışarıda bırakır.
:::

::: hint exr:cl-memoryless-characterization
1. Koşullu olasılığı bir oran olarak yazın ve $\{T > s + t\} \subseteq \{T > s\}$ bağıntısını kullanın. $s = t = 0$ ile $G(0) = G(0)^2$ ve $G(0) > 0$.
2. Tümevarımla $G(mt) = G(t)^m$. $t = 1/n$ ve $m = n$ ile $G(1/n)$, $q$'nun pozitif $n$'inci köküdür.
3. $r < t < r'$ rasyonelleri için $q^{r'} \le G(t) \le q^r$. $r$ ve $r'$, $t$'ye yakınsasın.
4. Varsayımdan $q > 0$. $q = 1$ ise her yerde $G = 1$ olur, ama @thm:cdf-properties gereğince $t \to \infty$ iken $G(t) \to 0$. O zaman $1 - G$, $\operatorname{Exp}(\lambda)$'nın dağılım fonksiyonudur ve @thm:cdf-determines-distribution dağılımı verir.
:::

::: hint exr:cl-normal-square
1. $\{Z^2 \le y\} = \{-\sqrt y \le Z \le \sqrt y\}$ ve $\Phi(-\sqrt y) = 1 - \Phi(\sqrt y)$.
2. Zincir kuralı $2 \varphi(\sqrt y) \cdot \frac{1}{2\sqrt y}$ verir. $k = 1$ için @def:cl-chi-squared ile ve $\Gamma(\frac12) = \sqrt\pi$ ile karşılaştırın.
3. $\mathbb{P}(R \le r) = 1 - e^{-r^2/2}$, dolayısıyla $r > 0$ için $f_R(r) = r e^{-r^2/2}$. Ortalama $\int_0^\infty r^2 e^{-r^2/2} \, dr = \frac12 \sqrt{2\pi} \, \mathbb{E}[Z^2] = \sqrt{\pi/2} \approx 1.25$'tir.
:::

::: hint exr:cl-mills-ratio
1. Çarpım kuralını ve $\varphi'(t) = -t\varphi(t)$ eşitliğini kullanın.
2. $(1 - 3t^{-4})\varphi(t) < \varphi(t) < (1 + t^{-2})\varphi(t)$ eşitsizliğindeki üç fonksiyonu $[x, \infty)$ üzerinde integre edin. Sonsuzdaki sınır terimleri 0'a yakınsar.
3. $x = 2$ için: $0.0203 < 0.0228 < 0.0270$. $x = 3$ için: $0.00131 < 0.00135 < 0.00148$. $x = 4$ için: $3.14 \cdot 10^{-5} < 3.17 \cdot 10^{-5} < 3.35 \cdot 10^{-5}$.
4. Sınırları $x/\varphi(x)$ ile çarpın: oran $1 - x^{-2}$ ile 1 arasındadır.
:::

::: hint exr:cl-beta-order-statistics
1. $U_{(k)} \le x$ ancak ve ancak $U_i$'lerden en az $k$ tanesi en çok $x$ ise gerçekleşir. Bu tür $U_i$'lerin sayısı $\operatorname{Bin}(n, x)$ dağılımındadır.
2. $j \binom{n}{j} = n \binom{n-1}{j-1}$ ve $(n - j) \binom{n}{j} = n \binom{n-1}{j}$ eşitliklerini kullanın. Sonra @prop:cl-beta-function gereğince $n \binom{n-1}{k-1} = 1/\mathrm{B}(k, n + 1 - k)$.
3. @prop:cl-beta-moments gereğince $\mathbb{E}[U_{(k)}] = \frac{k}{n + 1}$. $n$ nokta $[0, 1]$ aralığını $n + 1$ parçaya böler ve simetriden dolayı bu parçaların ortalama uzunluğu aynıdır. $k$'inci nokta ilk $k$ parçanın sonunda yer alır.
:::

::: hint exr:cl-maxwell
1. $y = z = 0$ ile $H(s) = h(\sqrt s) + 2h(0)$, bu yüzden $H$, $s > 0$ için türevlenebilirdir. $x$'e göre türev $h'(x) = 2x H'(x^2 + y^2 + z^2)$ verir. $x$ ve $x'$ gibi iki değer için $y$ ve $z$'yi, iki kareler toplamı eşit olacak biçimde seçin.
2. $h'(x) = -2ax$ eşitliği $h(x) = h(0) - ax^2$ verir. $g$ yoğunluğunun integrali 1 olmalıdır, dolayısıyla $a > 0$ ve $\sigma^2 = 1/(2a)$.
3. $S^2/\sigma^2 \sim \chi^2(3)$. $g(w) = \sigma\sqrt w$ ile @thm:density-transform teoremini uygulayın. Yoğunluk $s > 0$ için $f_S(s) = \sqrt{2/\pi} \, s^2 e^{-s^2/(2\sigma^2)} / \sigma^3$'tür ve $\mathbb{E}[S] = 2\sigma\sqrt{2/\pi} \approx 1.60\,\sigma$.
4. Bu madde açık uçludur. Bir yaklaşım, moleküller arasındaki çarpışmaları inceler ve hızların hangi dağılımının çarpışmalarla değişmediğini sorar.
:::
