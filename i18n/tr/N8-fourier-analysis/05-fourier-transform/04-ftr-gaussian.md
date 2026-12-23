---
title: "Gauss fonksiyonu"
source: content/N8-fourier-analysis/05-fourier-transform/04-ftr-gaussian.md
source_hash: "713ce88b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$e^{-\pi x^2}$ Gauss fonksiyonunun integrali $1$'dir: @thm:gaussian-integral içinde $x = t / \sqrt{\pi}$ koyun. $\mathbb{R}^n$'de @prop:cvar-gaussian gereğince $\int e^{-\pi |x|^2} \, dx = 1$'dir ve pozitif tanımlı simetrik bir $A$ matrisi için @prop:gaussian-integral-rn gereğince $\int e^{-x \cdot Ax} \, dx = \pi^{n/2} / \sqrt{\det A}$ olur. Aşağıdaki teorem daha fazlasını söyler: Gauss fonksiyonu kendi dönüşümüdür. Yöntemlerin her biri ileride geri döndüğü için üç ispat veriyoruz.

::: theorem thm:ftr-gaussian (Gauss fonksiyonu kendi dönüşümüdür)
1. $\mathbb{R}$ üzerinde $e^{-\pi x^2}$ fonksiyonunun dönüşümü $e^{-\pi \xi^2}$'dir.
2. $\delta > 0$ olsun. $\mathbb{R}^n$ üzerinde $e^{-\pi \delta |x|^2}$ fonksiyonunun dönüşümü $\delta^{-n/2} e^{-\pi |\xi|^2 / \delta}$'dır. Özel olarak $e^{-\pi |x|^2}$ kendi dönüşümüdür.
:::

::: proof
Madde 1, integral doğrusunu kaydırarak. $\xi \in \mathbb{R}$'yi sabitleyin. Kareye tamamlayınca $-\pi x^2 - 2\pi i x \xi = -\pi (x + i\xi)^2 - \pi \xi^2$ olur, dolayısıyla şu geçerlidir:
$$ \hat f(\xi) = e^{-\pi \xi^2} \int_{-\infty}^{\infty} e^{-\pi (x + i\xi)^2} \, dx . $$
$e^{-\pi z^2}$ bir tam fonksiyondur, dolayısıyla köşeleri $-R$, $R$, $R + i\xi$ ve $-R + i\xi$ olan dikdörtgenin çevresi boyunca integrali Cauchy teoremi gereğince $0$'dır (@fig:ftr-gaussian). $t$, $0$ ile $\xi$ arasında olmak üzere $z = \pm R + it$ olan bir düşey kenar üzerinde $|e^{-\pi z^2}| = e^{-\pi (R^2 - t^2)} \le e^{-\pi (R^2 - \xi^2)}$ olur. Kenarın uzunluğu $|\xi|$'dir, dolayısıyla integrali $R \to \infty$ iken $0$'a yakınsar. Demek ki $\operatorname{Im} z = \xi$ doğrusu üzerindeki integral, gerçek sayı doğrusu üzerindeki integrale, yani $1$'e eşittir.

Madde 2. $e^{-\pi |x|^2}$ fonksiyonu $e^{-\pi x_j^2}$ fonksiyonlarının çarpımıdır, $e^{-2\pi i x \cdot \xi}$ de $e^{-2\pi i x_j \xi_j}$'lerin çarpımıdır. @thm:fub-fubini ve 1. madde gereğince dönüşüm, $e^{-\pi \xi_j^2}$'lerin çarpımı olan $e^{-\pi |\xi|^2}$'dir. $A = \sqrt{\delta} \, I$ ile @prop:ftr-rules önermesinin 3. maddesi $e^{-\pi \delta |x|^2} = e^{-\pi |\sqrt{\delta} x|^2}$ fonksiyonunun dönüşümünü verir.
:::

::: lean thm:ftr-gaussian
:::

::: figure fig:ftr-gaussian {fig=n8-ftr-gaussian width=0.6}
$\xi > 0$ için birinci ispatın dikdörtgeni. $e^{-\pi z^2}$ fonksiyonunun $\operatorname{Im} z = \xi$ doğrusu boyunca $-R + i\xi$'den $R + i\xi$'ye integrali, integralleri $0$'a yakınsayan iki düşey kenar farkıyla, $[-R, R]$ boyunca integraline eşittir.
:::

Birinci ispat, @prop:res-gaussian-fourier önermesinin ispatının bu cildin normalleştirmesiyle yazılmış hâlidir. Gerçekten de $\int e^{-x^2} e^{-i\eta x} \, dx = \sqrt{\pi} \, e^{-\eta^2/4}$ eşitliğinde $\eta = 2\sqrt{\pi} \, \xi$ alıp $x = \sqrt{\pi} \, t$ koymak 1. maddeyi verir. N5, Kısım 6.5 o önermeyi, N8'in başlangıcında kullandığı bir olgu olarak ispatladı; 1. madde bu kullanımdır.

İkinci ispat kuvvet serilerini ve $M_{2m} = \int x^{2m} e^{-\pi x^2} \, dx$ momentlerini kullanır. $x e^{-\pi x^2} = -\frac{1}{2\pi} (e^{-\pi x^2})'$ ile kısmi integrasyon $M_{2m} = \frac{2m - 1}{2\pi} M_{2m - 2}$ verir, dolayısıyla şu geçerlidir:
$$ M_{2m} = \frac{(2m)!}{m! \, (4\pi)^m} , \qquad M_0 = 1 . $$
$e^{-2\pi i x \xi}$'yi kuvvet serisine açın. Terimlerin modüllerinin toplamı ile $e^{-\pi x^2}$'nin çarpımı $e^{2\pi |x \xi| - \pi x^2}$'dir ve integrallenebilirdir, dolayısıyla terim terim integral alabiliriz (@thm:mct-dominated). Mertebesi tek sayı olan momentler $0$'dır ve şu elde edilir:
$$ \hat f(\xi) = \sum_{m \ge 0} \frac{(-1)^m (2\pi \xi)^{2m}}{(2m)!} M_{2m} = \sum_{m \ge 0} \frac{(-1)^m (4\pi^2 \xi^2)^m}{m! \, (4\pi)^m} = \sum_{m \ge 0} \frac{(-\pi \xi^2)^m}{m!} = e^{-\pi \xi^2} . $$

Üçüncü ispat gerçek sayı doğrusu üzerinde kalır. Gauss fonksiyonu $f' = -2\pi x f$ denklemini çözer ve @prop:ftr-derivative bu denklemi, $\hat f(0) = 1$ ile, $\hat f$ için aynı denkleme dönüştürür (@exr:ftr-gaussian-ode). Doğrusal denklemin çözümünün tekliği $\hat f = f$ verir.

Pozitif tanımlı simetrik bir $A$ matrisinin pozitif tanımlı simetrik bir $B$ karekökü vardır ve $x \cdot Ax = |Bx|^2$'dir. O zaman @prop:ftr-rules önermesinin 3. maddesi $e^{-\pi x \cdot Ax}$ fonksiyonunun dönüşümünü verir:
$$ \int_{\mathbb{R}^n} e^{-\pi x \cdot Ax} \, e^{-2\pi i x \cdot \xi} \, dx = \frac{1}{\sqrt{\det A}} \, e^{-\pi \xi \cdot A^{-1} \xi} . $$ {#eq:ftr-gaussian-matrix}
$\xi = 0$'da bu, $x \mapsto x / \sqrt{\pi}$ değişken değişikliğinden sonra @prop:gaussian-integral-rn önermesidir.

Bir bilgisayarda sonsuzda limit yoktur. Bilgisayar doğrunun yerine bir $[-A, A]$ aralığı ve integralin yerine bir toplam koyar.

::: algorithm alg:ftr-quadrature (Yamuk kuralıyla dönüşüm)
1. girdi: $f$, bir $\xi$ frekansı, bir $A$ yarı genişliği ve bir $M$ adım sayısı
2. $h = 2A / M$ ve $j = 0, \dots, M$ için $x_j = -A + jh$ olsun
3. $w_0 = w_M = \frac12$ ve öbür $w_j = 1$ olmak üzere $h \sum_{j=0}^{M} w_j f(x_j) e^{-2\pi i x_j \xi}$ değerini döndürün
:::

```go file=examples/N8/ftrans/ftrans.go region=quadrature
h := 2 * A / float64(M)
var s complex128
for j := 0; j <= M; j++ {
    x := -A + float64(j)*h
    w := h
    if j == 0 || j == M {
        w = h / 2
    }
    s += complex(w*f(x), 0) * cmplx.Exp(complex(0, -2*math.Pi*x*xi))
}
return s
```

$A = 40$ ve $h = 0.001$ ile $e^{-\pi x^2}$ için algoritma $\xi = 1$ noktasında $0.0432139$ döndürür; bu, on iki ondalık basamağa kadar $e^{-\pi}$'dir. Kesmenin bir bedeli yoktur, çünkü $e^{-\pi \cdot 1600}$ hesap duyarlığının çok altındadır. Yamuk kuralı burada, her zamanki $O(h^2)$ hatasının düşündürdüğünden de çok daha doğru sonuç verir, çünkü integrand pürüzsüzdür ve uçlarda küçüktür. Bölüm 7 bunu Poisson toplama formülüyle açıklar. $e^{-|x|}$ için $0$'daki köşe $O(h^2)$ hatasını geri getirir (@exr:ftr-trapezoid).

::: check chk:ftr-gaussian
1. $\mathbb{R}$ üzerinde $e^{-\pi (x - 1)^2 / 4}$ fonksiyonunun dönüşümünü @thm:ftr-gaussian teoreminin 2. maddesinden ve @prop:ftr-rules önermesinin 1. maddesinden bulun.
2. $M_2$ ve $M_4$'ü hesaplayın ve $M_{2m}$ formülüyle karşılaştırarak kontrol edin.
3. $\mathbb{R}^2$ üzerinde $e^{-\pi (x_1^2 + 4 x_2^2)}$ fonksiyonunun dönüşümünü @eq:ftr-gaussian-matrix ile bulun.
:::
