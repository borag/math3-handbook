---
title: "Abel ortalamaları ve Poisson çekirdeği"
source: content/N8-fourier-analysis/02-convergence-summability/06-fejr-abel.md
source_hash: "49f83675"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir seriyi toplamanın ikinci bir yolu, terimlerini $r < 1$'in kuvvetleriyle küçültür ve $r \to 1$ limitini alır. Abel teoremi (@thm:abel) gereğince bu yol, yakınsak serilerin toplamlarını korur.

::: definition def:fejr-abel-mean (Abel ortalaması)
$\sum_{n \ge 0} a_n$, $0 \le r < 1$ için $\sum_n a_n r^n$ yakınsak olan bir karmaşık sayı serisi olsun. $A(r) = \sum_{n \ge 0} a_n r^n$ sayısına serinin $r$'deki **Abel ortalaması** (Abel mean) denir; $r \to 1-$ iken $A(r) \to s$ ise seri $s$'ye Abel toplanabilirdir. Çember üzerinde integrallenebilir bir $f$ için Fourier serisinin Abel ortalamaları şunlardır:
$$ A_r f(\theta) = \sum_{n \in \mathbb{Z}} r^{|n|} \hat f(n) e^{in\theta} . $$ {#eq:fejr-abel-mean}
:::

::: lean def:fejr-abel-mean
:::

Burada Fourier serisi, $a_0 = \hat f(0)$ ve $a_n = \hat f(n) e^{in\theta} + \hat f(-n) e^{-in\theta}$ ile $\sum_{n \ge 0} a_n$ olarak okunur; kısmi toplamları $S_N f(\theta)$'lardır. $|\hat f(n)| \le \lVert f \rVert_1$ olduğundan @eq:fejr-abel-mean, $r < 1$ için mutlak yakınsar.

Grandi serisi $1 - 1 + 1 - \dots$ için Abel ortalaması $\sum (-1)^n r^n = \frac{1}{1 + r}$'dir ve Cesàro toplamı olan $\frac12$'ye yakınsar.

## Poisson çekirdeği iyi bir çekirdektir

::: proposition prop:fejr-poisson-good (Abel ortalamaları Poisson integralleridir) {lean="none: Mathlib has no Abel means of Fourier series and no Poisson kernel on the circle"}
$f$ çember üzerinde integrallenebilir ve $0 \le r < 1$ olsun.

1. $A_r f = P_r * f$'dir; burada $P_r(t) = \sum_{n} r^{|n|} e^{int} = \dfrac{1 - r^2}{1 - 2r \cos t + r^2}$, @def:harm-poisson-kernel tanımındaki Poisson çekirdeğidir.
2. $(P_r)_{0 \le r < 1}$ ailesi, $r \to 1$ iken bir iyi çekirdekler ailesidir. Daha kesin olarak, $P_r > 0$'dır, $P_r$'nin ortalaması $1$'dir ve $0 < \delta \le |t| \le \pi$ ile $0 < r < 1$ için şu geçerlidir:
$$ P_r(t) \le \frac{1 - r^2}{2r (1 - \cos \delta)} . $$ {#eq:fejr-poisson-bound}
:::

::: proof
Madde 1. $\sum_n r^{|n|} e^{in(\theta - s)}$ serisi Weierstrass testi gereğince $s$'ye göre düzgün yakınsar, dolayısıyla şu elde edilir:
$$ A_r f(\theta) = \sum_n r^{|n|} \frac{1}{2\pi} \int_{-\pi}^{\pi} f(s) e^{in(\theta - s)} \, ds = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(s) P_r(\theta - s) \, ds . $$
Kapalı biçim @eq:harm-kernel eşitliğidir.

Madde 2. Pozitiflik ve ortalama, @prop:harm-kernel-properties önermesinin 1. ve 2. maddeleridir. $\delta \le |t| \le \pi$ olduğunda $(1 - r)^2 + 2r (1 - \cos t)$ paydası en az $2r (1 - \cos \delta)$'dır. Demek ki $r \to 1$ iken $\int_{\delta \le |t| \le \pi} P_r \le \frac{2\pi (1 - r^2)}{2r(1 - \cos \delta)} \to 0$ olur.
:::

::: corollary cor:fejr-dirichlet-problem (Abel ortalamaları ve Dirichlet problemi) {lean="none: Mathlib has no Poisson integral for the disc and no Dirichlet problem"}
1. $f$ çember üzerinde sürekliyse, $r \to 1$ iken $A_r f \to f$ yakınsaması düzgündür. $r < 1$ için $u(re^{i\theta}) = A_r f(\theta)$ ve $u(e^{i\theta}) = f(\theta)$ olan $u$ fonksiyonu açık birim diskte harmoniktir ve kapalı diskte süreklidir.
2. $1 \le p < \infty$ ile $f \in L^p(\mathbb{T})$ ise $\lVert A_r f - f \rVert_p \to 0$ olur.
3. $f$ sınırlıysa ve $\theta$'da tek yönlü limitleri varsa $A_r f(\theta) \to \frac12 \big( f(\theta+) + f(\theta-) \big)$ olur.
:::

::: proof
$P_r$ çift fonksiyon olduğundan limitler, @thm:fejr-good-kernel teoreminin 2., 3. ve 4. maddeleridir. Harmoniklik için $z = re^{i\theta}$ yazın. O zaman $u(z) = \sum_{n \ge 0} \hat f(n) z^n + \sum_{n \ge 1} \hat f(-n) \bar z^n$ olur. İki kuvvet serisinin de katsayıları sınırlıdır, dolayısıyla açık diskte yakınsarlar; birincisi holomorftur, ikincisi holomorf bir fonksiyonun eşleniğidir. Demek ki $u$ harmoniktir. Bir $e^{i\varphi}$ sınır noktasındaki süreklilik için şu geçerlidir:
$$ |u(re^{i\theta}) - f(\varphi)| \le \sup_{\theta'} |A_r f(\theta') - f(\theta')| + |f(\theta) - f(\varphi)| , $$
ve $r$, $1$'e ve $\theta$, $\varphi$'ye yakın olduğunda iki terim de küçüktür.
:::

Demek ki sürekli bir $f$'nin Abel ortalamaları, @thm:harm-dirichlet-disc içindeki Dirichlet probleminin $P[f]$ çözümüdür. N5, Bölüm 8 onu @eq:harm-poisson-series serisi olarak yazdı ve Poisson çekirdeğinin Fourier serilerini toplayacağına söz verdi; madde 1 bu sözü tutar. @fig:fejr-poisson içindeki resim çekirdekleri ve kare dalganın Abel ortalamalarını gösteriyor.

::: example ex:fejr-square-abel (Kare dalganın Abel ortalamaları)
@eq:fejr-square-sum gereğince, $z = re^{i\theta}$ ile şu elde edilir:
$$ A_r w(\theta) = \frac{4}{\pi} \sum_{k \text{ tek}} \frac{r^k \sin k\theta}{k} = \frac{4}{\pi} \operatorname{Im} \sum_{k \text{ tek}} \frac{z^k}{k} = \frac{2}{\pi} \operatorname{Im} \log \frac{1 + z}{1 - z} , $$
burada $|z| < 1$ için, esas logaritmayla, $\sum_{k \text{ tek}} z^k / k = \frac12 \log \frac{1 + z}{1 - z}$ eşitliği kullanılır. N5'teki gibi $\frac{1 + z}{1 - z} = \frac{1 - r^2 + 2ir \sin \theta}{|1 - z|^2}$'dir ve bunun gerçek kısmı pozitiftir. Demek ki şu elde edilir:
$$ A_r w(\theta) = \frac{2}{\pi} \arctan \frac{2r \sin \theta}{1 - r^2} . $$ {#eq:fejr-square-abel}
$0 < \theta < \pi$ için değer kesin olarak $0$ ile $1$ arasındadır, dolayısıyla Abel ortalamaları hiçbir zaman aşma yapmaz; $r \to 1$ iken de değer $1$'e yakınsar. $\theta = 0$ ve $\theta = \pi$'de değer $0$'dır.
:::

::: figure fig:fejr-poisson {fig=n8-fejr-poisson width=0.95}
(a) $r = 0.8$ ve $r = 0.95$ için $P_r$ Poisson çekirdekleri; tepeleri $P_r(0) = \frac{1 + r}{1 - r} = 9$ ve $39$'dur. (b) $r$'nin aynı iki değeri için, @eq:fejr-square-abel ile verilen kare dalganın $A_r w$ Abel ortalamaları. $-1$ ile $1$ arasında kalırlar.
:::

## Cesàro ve Abel

::: proposition prop:fejr-cesaro-abel (Cesàro toplanabilir seriler Abel toplanabilirdir) {lean="none: Mathlib has no Cesàro or Abel summability of series"}
$\sum a_n$, $s$'ye Cesàro toplanabilirse $s$'ye Abel toplanabilirdir.
:::

::: proof
Cesàro ortalamaları yakınsar, dolayısıyla bir $C$ için $|\sigma_n| \le C$'dir. O zaman $s_n = (n + 1) \sigma_n - n \sigma_{n-1}$ eşitliği $|s_n| \le (2n + 1) C$ ve $|a_n| \le 4(n + 1) C$ verir, dolayısıyla aşağıdaki seriler $0 \le r < 1$ için mutlak yakınsar. $\frac{1}{1 - r} = \sum r^n$ ile bir Cauchy çarpımı kısmi toplamları oluşturur:
$$ \sum_n a_n r^n = (1 - r) \sum_n s_n r^n = (1 - r)^2 \sum_n (n + 1) \sigma_n r^n . $$
$(1 - r)^2 \sum_n (n + 1) r^n = 1$ olduğundan şu elde edilir:
$$ \sum_n a_n r^n - s = (1 - r)^2 \sum_n (n + 1) (\sigma_n - s) r^n . $$
$\varepsilon > 0$ olsun ve $n > K$ için $|\sigma_n - s| < \varepsilon$ olacak biçimde $K$ seçin. $n > K$ olan terimlerin katkısı en çok $\varepsilon (1 - r)^2 \sum (n + 1) r^n = \varepsilon$'dur. $n \le K$ olan terimler, $r$'nin bir polinomu ile $(1 - r)^2$'nin çarpımıdır ve bu, $r \to 1$ iken $0$'a yakınsar.
:::

Karşıtı doğru değildir (@exr:fejr-abel-not-cesaro). Toplanabilir bir serinin yakınsamasını sağlayan koşullara, Tauber'in 1897 tarihli teoreminin [@tauber1897] ardından, Tauber türü koşullar denir (@exr:fejr-tauber). İki ortalamayı da @alg:fejr-means algoritması hesaplar.

::: algorithm alg:fejr-means (Cesàro ve Abel ortalamaları)
1. verilen: $a_0, \dots, a_{M-1}$ terimleri ve bir $r \in [0, 1)$ sayısı
2. $s = 0$ ve $t = 0$ alın
3. $n = 0, \dots, M - 1$ için: $s$'ye $a_n$ ekleyin, $t$'ye $s$ ekleyin ve $\sigma_n = t / (n + 1)$ alın
4. $v = 0$ alın; $n = M - 1$'den $0$'a kadar inerek $v = vr + a_n$ alın
5. $\sigma_0, \dots, \sigma_{M-1}$ değerlerini ve kesilmiş $v$ Abel ortalamasını döndürün
:::

```go file=examples/N8/kernels/kernels.go region=means
sigma := make([]float64, len(a))
s, sum := 0.0, 0.0 // s is s_N, sum is s_0 + ... + s_N
for n, an := range a {
    s += an
    sum += s
    sigma[n] = sum / float64(n+1)
}
return sigma
```

Grandi serisi için testler $\sigma_2 = \frac23$ değerini ve $\sigma_{100\,000}$'in $\frac12$'ye uzaklığının $10^{-5}$'ten küçük olduğunu bulur. $\sum (-1)^n n$ için $r = 0.999$'daki Abel ortalamasının $-\frac14$'e uzaklığı $10^{-6}$'dan küçüktür; $\sigma_{9999}$ ve $\sigma_{10\,000}$ ise sırasıyla $-\frac12$ ve $0$ yakınındadır.

::: check chk:fejr-abel
1. $f(\theta) = \cos 2\theta$'nın Abel ortalamasını hesaplayın ve N5'teki $x^2 - y^2$ harmonik fonksiyonuyla karşılaştırın.
2. $r = 0.8$ için $P_r(\pi)$'yi hesaplayın ve $\delta = \pi$ ile @eq:fejr-poisson-bound sınırıyla karşılaştırarak kontrol edin.
3. Grandi serisinin Abel ortalaması $\frac{1}{1 + r}$'dir. $1 + 0 - 1 + 1 + 0 - 1 + \dots$ serisinin Abel ortalamasını ve bunun limitini bulun.
:::
