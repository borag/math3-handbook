---
title: Gauss integralleri ve küre
source: content/N6-measure/11-change-of-variables-rn/05-cvar-gaussian.md
source_hash: "93704a17"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2'de $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$ integralini kutupsal koordinatlarla bulduk (@prop:gaussian-integral-polar). Ayrıca $\mathbb{R}^n$ içindeki Gauss integralini bulduk (@prop:gaussian-integral-rn) ve birim yuvarın $\omega_n$ hacmini bir özyinelemeyle hesapladık (@thm:volume-ball). Kürenin alanı ince kabuklardan gelmişti (@rem:cov-sphere-area). Burada integraller Lebesgue integralleridir, alan @def:cvar-surface-measure içindeki $\sigma$ ölçüsüdür ve Gauss integrali $\sigma(S^{n-1})$ değerini doğrudan verir.

::: proposition prop:cvar-gaussian (Gauss integrali)
Her $n \ge 1$ için $\int_{\mathbb{R}^n} e^{-|x|^2} \, dm(x) = \pi^{n/2}$.
:::

::: proof
Bölüm 7, $\int_{\mathbb{R}} e^{-t^2} \, dm(t) = \sqrt{\pi}$ değerini Tonelli teoremi ile buldu (@ex:fub-gaussian). $e^{-|x|^2} = e^{-x_1^2} \cdots e^{-x_n^2}$ olduğundan Tonelli teoremi, böyle $n$ integralin çarpımını verir. Bu çarpım $\pi^{n/2}$ olur.
:::

::: proposition prop:cvar-sphere-area (Kürenin alanı)
Her $n \ge 1$ için şu eşitlikler geçerlidir:
$$ \sigma(S^{n-1}) = n \omega_n = \frac{2 \pi^{n/2}}{\Gamma(n/2)} , \qquad \omega_n = \frac{\pi^{n/2}}{\Gamma(n/2 + 1)} . $$ {#eq:cvar-sphere-area}
:::

::: proof
İlk eşitlik @sec:cvar-polar kısmındadır. $e^{-|x|^2}$ fonksiyonu radyal olduğundan @eq:cvar-radial ve @prop:cvar-gaussian, $\pi^{n/2} = n \omega_n \int_0^\infty e^{-r^2} r^{n-1} \, dr$ eşitliğini verir. $0 < c < b$ olmak üzere her $[c, b]$ aralığında $t = r^2$ alın. @thm:lint-improper ve monoton yakınsaklık teoremi gereğince integral, N1'deki gama fonksiyonu (@def:gamma-function) ile $\frac12 \int_0^\infty t^{n/2 - 1} e^{-t} \, dt = \frac12 \Gamma(\frac{n}{2})$ olur. Böylece $n \omega_n = 2\pi^{n/2} / \Gamma(\frac n2)$ bulunur. Son olarak @exr:tech-gamma-recursion gereğince $\Gamma(\frac n2 + 1) = \frac n2 \Gamma(\frac n2)$ olur.
:::

Böylece $\sigma(S^1) = 2\pi$, $\sigma(S^2) = 4\pi$ ve $\sigma(S^3) = 2\pi^2$ bulunur. @eq:cov-ball-recursion gereğince $(n + 2) \omega_{n+2} / (n \omega_n) = 2\pi / n$ olur. Dolayısıyla alan, $n$'den $n + 2$'ye geçerken ancak ve ancak $n \le 6$ ise artar. En büyük alan $n = 7$ için elde edilir, çünkü $7 \omega_7 = \frac{16\pi^3}{15} \approx 33.07$ ve $8 \omega_8 = \frac{\pi^4}{3} \approx 32.47$ olur. Hacim ise N2'de bulduğumuz gibi $n = 5$ için en büyüktür. @fig:cvar-ball-volume her ikisini de gösteriyor.

::: figure fig:cvar-ball-volume {fig=n6-cvar-ball-volume width=0.9}
$n = 1, \dots, 20$ için birim yuvarın $\omega_n$ hacmi (alt satır) ve birim kürenin $\sigma(S^{n-1}) = n \omega_n$ alanı (üst satır). Hacim $n = 5$ için en büyüktür, yaklaşık $5.26$. Alan $n = 7$ için en büyüktür, yaklaşık $33.07$. İkisi de $0$'a yakınsar.
:::

@alg:cvar-ball-volume, $\omega_n$ değerini N2'deki @eq:cov-ball-recursion özyinelemesiyle hesaplar ve örnekleme ile kontrol eder. Hatası, $N$ nokta için $1 / \sqrt{N}$ gibi azalır.

::: algorithm alg:cvar-ball-volume (Birim yuvarın hacmi ve kürenin alanı)
1. girdi: $n \ge 0$
2. $\omega_0 = 1$ ve $\omega_1 = 2$ ile başlayın ve $k = 2, \dots, n$ için $\omega_k = 2\pi \omega_{k-2} / k$ özyinelemesini uygulayın
3. $\omega_n$ değerini ve $n \omega_n$ alanını döndürün
4. kontrol için $[-1, 1]^n$ içinden düzgün dağılımlı $N$ nokta alın, $|x| < 1$ olan noktaları sayın, sayıları $c$ olsun ve $2^n c / N$ değerini $\omega_n$ ile karşılaştırın
:::

```go file=examples/N6/jacobian/jacobian.go region=ball
w := [2]float64{1, 2} // omega_0 and omega_1
for k := 2; k <= n; k++ {
    w[k%2] = 2 * math.Pi * w[k%2] / float64(k)
}
```

N2'de, yüksek boyutta bir yuvarın hacminin neredeyse tamamının yüzeyine yakın olduğunu bulduk. Bir Gauss vektörü de benzer bir etki gösterir. $X$ vektörünün $\mathbb{R}^n$ üzerindeki yoğunluğu $(2\pi)^{-n/2} e^{-|x|^2/2}$ olsun. @eq:cvar-radial ve @eq:cvar-sphere-area gereğince $0 \le a < b$ için şu eşitlik geçerlidir:
$$ \mathbb{P}(a < |X| < b) = \int_a^b q_n(r) \, dr , \qquad q_n(r) = \frac{r^{n-1} e^{-r^2/2}}{2^{n/2 - 1} \, \Gamma(n/2)} . $$
$q_n$ yoğunluğu $r = \sqrt{n - 1}$ noktasında en büyüktür ve $|X|^2$ değerinin ortalaması $n$'dir. Yani $X$ vektörünün yoğunluğu $0$'da en büyük olsa da $|X|$ neredeyse her zaman $\sqrt n$ civarındadır. $n = 10$, $50$ ve $100$ için $\big| |X| - \sqrt n \big| < 1$ olasılığı yaklaşık $0.84$'tür, $\big| |X| - \sqrt n \big| < 2$ olasılığı ise $0.995$'ten büyüktür. @fig:cvar-shell, $q_n$ yoğunluğunu gösteriyor.

::: figure fig:cvar-shell {fig=n6-cvar-shell width=0.9}
$\mathbb{R}^n$ içindeki standart bir Gauss vektörü $X$'in $|X|$ uzunluğunun $q_n$ yoğunluğu; $n = 2$, $10$, $50$ ve $100$ için. Tepeler $r = \sqrt{n - 1}$ noktalarındadır, yani $1$, $3$, $7$ ve yaklaşık $9.95$ değerlerindedir ve yaklaşık aynı yüksekliktedir. Eğriler sağa kayar ama genişlemez.
:::

::: check chk:cvar-gaussian
1. @eq:cvar-sphere-area eşitliğinden $\sigma(S^3)$ değerini bulun.
2. $\int_{\mathbb{R}^3} e^{-|x|^2} \, dm(x)$ değerini bulun.
3. $q_3$ en büyük değerini nerede alır?
:::
