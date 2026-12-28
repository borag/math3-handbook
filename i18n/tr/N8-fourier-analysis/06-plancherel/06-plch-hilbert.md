---
title: "Hilbert dönüşümü"
source: content/N8-fourier-analysis/06-plancherel/06-plch-hilbert.md
source_hash: "0dc55212"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çember üzerinde $f$'nin eşlenik fonksiyonu, $\hat f(n)$ katsayısını $-i \operatorname{sgn}(n)$ ile çarpar, dolayısıyla $\cos n\theta$'nın eşleniği $\sin n\theta$'dır. Plancherel teoremi aynı işlemi doğru üzerinde verir.

::: definition def:plch-hilbert (Hilbert dönüşümü)
$f \in L^2(\mathbb{R})$ için $f$'nin **Hilbert dönüşümü** (Hilbert transform) şudur:
$$ H f = \mathcal{F}^{-1} \big( m \, \mathcal{F} f \big) , \qquad m(\xi) = -i \operatorname{sgn}(\xi) . $$
:::

::: lean def:plch-hilbert
:::

::: theorem thm:plch-hilbert-unitary ($L^2$ üzerinde Hilbert dönüşümü) {lean="none: Mathlib has no Hilbert transform"}
Hilbert dönüşümü $L^2(\mathbb{R})$'nin bir üniter operatörüdür; $H^2 = -I$ ve $\langle H f, g \rangle = -\langle f, H g \rangle$ olur. $f$ gerçekse $H f$ de gerçektir.
:::

::: proof
$m$ ile çarpma $L^2(\mathbb{R})$ üzerinde doğrusaldır ve hemen her yerde $|m| = 1$ olduğundan normları korur. Hemen her yerde $m^2 = -1$ olduğundan, işaret farkıyla kendi tersidir, dolayısıyla örtendir. Demek ki $H$, üç üniter operatörün bileşkesidir ve $H^2 = \mathcal{F}^{-1} m^2 \mathcal{F} = -I$ olur. Plancherel teoremi ve $\overline{m} = -m$ gereğince şu geçerlidir:
$$ \langle H f, g \rangle = \int \overline{m \, \mathcal{F} f} \, \mathcal{F} g = -\int \overline{\mathcal{F} f} \, m \, \mathcal{F} g = -\langle f, H g \rangle . $$
$f$ gerçek ve $u = H f$ olsun. @eq:plch-rules içindeki eşlenik alma kuralı gereğince $\mathcal{F} f(-\xi) = \overline{\mathcal{F} f(\xi)}$'dir ve $m(-\xi) = \overline{m(\xi)}$'dir. Demek ki $\mathcal{F} \overline{u}(\xi) = \overline{m(-\xi) \mathcal{F} f(-\xi)} = m(\xi) \mathcal{F} f(\xi) = \mathcal{F} u(\xi)$, dolayısıyla $\overline{u} = u$ olur.
:::

Örneğin $P(x) = \frac{1}{\pi (1 + x^2)}$ olsun. @ex:ftr-four örneğinin 4. maddesi gereğince $\hat P(\xi) = e^{-2\pi |\xi|}$'dir. $m \hat P$ fonksiyonu integrallenebilirdir ve şu geçerlidir:
$$ H P(x) = -i \int_0^\infty e^{-2\pi \xi (1 - i x)} \, d\xi + i \int_0^\infty e^{-2\pi \xi (1 + i x)} \, d\xi = \frac{-i}{2\pi} \Big( \frac{1}{1 - ix} - \frac{1}{1 + ix} \Big) = \frac{x}{\pi (1 + x^2)} . $$
Burada $P + i H P = \frac{i}{\pi (x + i)}$'dir ve bu, üst yarı düzlemde holomorftur.

## Esas değer

$\frac{1}{\pi y}$ çekirdeğinin kesilmiş hâlleri $H f$ için $x$ değişkeninde bir formül verir.

::: proposition prop:plch-principal-value (Bir esas değer olarak Hilbert dönüşümü) {lean="none: Mathlib has no Hilbert transform and no principal value integrals"}
$f \in L^1(\mathbb{R}) \cap L^2(\mathbb{R})$ ve $0 < \varepsilon < 1$ için $H_\varepsilon f$ şöyle tanımlansın:
$$ H_\varepsilon f(x) = \frac{1}{\pi} \int_{\varepsilon < |y| < 1/\varepsilon} \frac{f(x - y)}{y} \, dy . $$
O zaman $\varepsilon \to 0$ iken $\lVert H_\varepsilon f - H f \rVert_2 \to 0$ olur. $f$ ayrıca sürekli türevlenebilir ve kompakt destekliyse $\lim_{\varepsilon \to 0} H_\varepsilon f(x)$ limiti her $x$ için vardır ve hemen her $x$ için $H f(x)$'e eşittir.
:::

::: proof
$\varepsilon < |y| < \frac{1}{\varepsilon}$ için $k(y) = \frac{1}{\pi y}$, öbür durumlarda $k(y) = 0$ olsun. O zaman $k \in L^1$'dir ve $H_\varepsilon f = k * f$, Young eşitsizliği (@prop:lsp-young-convolution) gereğince $L^1 \cap L^2$'dedir. Evrişim teoremi (@thm:ftr-convolution) gereğince dönüşümü $\hat k \hat f$'dir, dolayısıyla @thm:plch-plancherel teoreminin 2. maddesi gereğince $\mathcal{F}(H_\varepsilon f) = \hat k \, \mathcal{F} f$ olur. $k$ tek fonksiyon olduğundan şu geçerlidir:
$$ \hat k(\xi) = -\frac{2i}{\pi} \int_\varepsilon^{1/\varepsilon} \frac{\sin 2\pi y \xi}{y} \, dy = -\frac{2i}{\pi} \operatorname{sgn}(\xi) \int_{2\pi |\xi| \varepsilon}^{2\pi |\xi| / \varepsilon} \frac{\sin t}{t} \, dt . $$
$1 \le a < b$ için kısmi integrasyon $\big| \int_a^b \frac{\sin t}{t} dt \big| \le \frac1a + \frac1b + \big( \frac1a - \frac1b \big) \le 2$ verir. $[0, 1]$ üzerinde integrand en çok $1$'dir. Demek ki $(0, \infty)$ içindeki herhangi bir aralık üzerindeki integralin mutlak değeri en çok $3$'tür ve $|\hat k| \le \frac{6}{\pi} < 2$ olur. $\xi \ne 0$ için Dirichlet integrali (@prop:res-dirichlet-integral) gereğince $\hat k(\xi) \to m(\xi)$ olur. Plancherel teoremi gereğince
$$ \lVert H_\varepsilon f - H f \rVert_2^2 = \int |\hat k(\xi) - m(\xi)|^2 \, |\mathcal{F} f(\xi)|^2 \, d\xi , $$
olur ve bu, $9 |\mathcal{F} f|^2$ sınırıyla, baskın yakınsaklık gereğince $0$'a yakınsar.

Şimdi $f$ sürekli türevlenebilir ve kompakt destekli olsun. $\frac{1}{y}$ tek fonksiyon olduğundan şu geçerlidir:
$$ \pi H_\varepsilon f(x) = \int_{\varepsilon < |y| < 1} \frac{f(x - y) - f(x)}{y} \, dy + \int_{1 \le |y| < 1/\varepsilon} \frac{f(x - y)}{y} \, dy . $$
Birinci integrand $\sup |f'|$ ile sınırlıdır, ikinci integral ise $\frac{1}{\varepsilon}$ yeterince büyük olunca sabittir. Demek ki $H_\varepsilon f(x)$ her $x$ için yakınsar. @prop:lsp-modes ve @prop:lsp-riesz-subsequence gereğince bir alt dizi hemen her yerde $H f$'ye yakınsar, dolayısıyla iki limit hemen her yerde eşittir.
:::

Demek ki $H f$, $f$'nin $\frac{1}{\pi x}$ ile evrişimidir; bu evrişim, @def:res-principal-value tanımındaki gibi, $0$'da ve sonsuzda [[cauchy-principal-value|esas değer]] olarak alınır. $\mathbf{1}_{[-1, 1]}$ kutusu ve $x \ne \pm 1$ için $x - 1 \le y \le x + 1$ ve $\varepsilon < |y| < \frac{1}{\varepsilon}$ olan $y$'lerin kümesi bir ya da iki aralıktır ve $\frac1y$'nin bunlar üzerindeki integralleri şunu verir:
$$ H \mathbf{1}_{[-1, 1]}(x) = \frac{1}{\pi} \ln \Big| \frac{x + 1}{x - 1} \Big| . $$ {#eq:plch-hilbert-box}
@prop:plch-principal-value önermesinin ilk iddiası gereğince bu, hemen her yerde geçerlidir. @fig:plch-hilbert içindeki resim sıçramalardaki logaritmik tepeleri gösteriyor.

::: figure fig:plch-hilbert {fig=n8-plch-hilbert width=0.85}
$\mathbf{1}_{[-1, 1]}$ kutusu (kesikli çizgi) ve $\frac{1}{\pi} \ln \big| \frac{x + 1}{x - 1} \big|$ Hilbert dönüşümü. Dönüşüm tek fonksiyondur ve $\pm 1$'de logaritmik tepeleri vardır. $2$'de ve $\frac12$'de $\frac{\ln 3}{\pi} = 0.3497$ değerini alır ve $\frac{2}{\pi x}$ gibi azalır. Karesinin integrali, kutununki gibi, $2$'dir.
:::

Örnek, $L^2$ dışında neyin geçerli olmadığını gösterir. Kutu sınırlı ve integrallenebilirdir, ama Hilbert dönüşümü $\pm 1$ yakınında sınırsızdır ve sonsuzda $\frac{2}{\pi |x|}$ gibi davrandığından integrallenebilir de değildir. $1 < p < \infty$ için böyle bir aksama yoktur. M. Riesz 1928'de, $\lVert H f \rVert_p \le C_p \lVert f \rVert_p$ eşitsizliğini bütün $f \in L^2 \cap L^p$ için sağlayan bir $C_p$ sabitinin bulunduğunu, dolayısıyla $H$'nin $L^p$'nin sınırlı bir operatörüne genişlediğini ispatladı. Aynısı çember üzerindeki eşlenik fonksiyon için de geçerlidir [@riesz1928]. Bunu ispatsız ifade ediyoruz.

## Hilbert dönüşümünün hesaplanması

Bir periyodun $N$ örneği üzerinde $\mathcal{F}$'nin rolünü ayrık Fourier dönüşümü oynar ve çarpan, $|k| < \frac{N}{2}$ frekansları için $-i \operatorname{sgn}(k)$ olur.

::: algorithm alg:plch-hilbert (Ayrık dönüşümle Hilbert dönüşümü)
1. girdi: $j = 0, \dots, N - 1$ için $x_j = -\frac{L}{2} + \frac{jL}{N}$ noktalarındaki $f_j = f(x_j)$ örnekleri; $N$, $2$'nin bir kuvvetidir
2. $c_k = \sum_j f_j e^{-2\pi i jk/N}$ ayrık dönüşümünü hızlı Fourier dönüşümüyle hesaplayın
3. $c_0 = c_{N/2} = 0$ koyun; $c_k$'yi $0 < k < \frac{N}{2}$ için $-i$ ile, $\frac{N}{2} < k < N$ için $i$ ile çarpın
4. $\frac{1}{N} \sum_k c_k e^{2\pi i jk/N}$ sayılarının gerçek kısımlarını döndürün
:::

```go file=examples/N8/plancherel/plancherel.go region=hilbert
c := make([]complex128, n)
for j := range f {
    c[j] = complex(f[j], 0)
}
FFT(c, false)
c[0], c[n/2] = 0, 0
for k := 1; k < n/2; k++ {
    c[k] *= -1i
    c[n-k] *= 1i
}
FFT(c, true)
for j := range out {
    out[j] = real(c[j]) / float64(n)
}
```

Test için $f = \big( \frac{x}{1 + x^2} \big)' = \frac{1 - x^2}{(1 + x^2)^2}$ alın. $H$ operatörü $\frac{d}{dx}$ ile değişmelidir, çünkü ikisi de çarpanlarla etki eder, ve $H \frac{x}{1 + x^2} = \pi H^2 P = -\pi P$'dir. Demek ki $H f = \big( \frac{-1}{1 + x^2} \big)' = \frac{2x}{(1 + x^2)^2}$ olur. $L = 400$ ve $N = 16\,384$ ile algoritma $H f$'yi en büyük hatası $6.5 \cdot 10^{-6}$ olacak biçimde döndürür. $\cos 3\theta$'nın bir periyottaki örnekleri için en çok $5 \cdot 10^{-15}$ hatayla $\sin 3\theta$ döndürür.

::: check chk:plch-hilbert
1. $H$, $H f$'ye uygulanınca ne verir ve $\lVert H f \rVert_2$ nedir?
2. $f \in L^2(\mathbb{R})$ çift fonksiyon olsun. $H f$ neden tek fonksiyondur?
3. Kutu neden $H$'nin $L^\infty(\mathbb{R})$'yi kendi içine götürmediğini gösterir?
:::
