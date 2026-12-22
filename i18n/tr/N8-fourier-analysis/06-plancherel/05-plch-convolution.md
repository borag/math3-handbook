---
title: "Çarpımlar, evrişim ve otokorelasyon"
source: content/N8-fourier-analysis/06-plancherel/05-plch-convolution.md
source_hash: "47016d1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İntegrallenebilir fonksiyonlar için dönüşüm evrişimi çarpıma dönüştürür. $L^2$ üzerinde roller yer değiştirir: $L^2$'nin iki fonksiyonunun çarpımı integrallenebilirdir ve dönüşümü, iki dönüşümün evrişimidir.

@prop:ftr-rules önermesinin öteleme, modülasyon ve eşlenik alma kuralları $L^2(\mathbb{R}^n)$ üzerinde de geçerlidir. $f \in L^2$ ve $h, \eta \in \mathbb{R}^n$ için hemen her yerde şu geçerlidir:
$$ \mathcal{F}\big(f(\cdot - h)\big)(\xi) = e^{-2\pi i h \cdot \xi} \mathcal{F} f(\xi) , \quad \mathcal{F}\big(e^{2\pi i x \cdot \eta} f\big)(\xi) = \mathcal{F} f(\xi - \eta) , \quad \mathcal{F} \overline{f}(\xi) = \overline{\mathcal{F} f(-\xi)} , $$ {#eq:plch-rules}
Gerçekten de @thm:plch-plancherel teoreminin 2. maddesi gereğince bunlar, yoğun $\mathcal{S}(\mathbb{R}^n)$ kümesini içeren $L^1 \cap L^2$ üzerinde geçerlidir. 1\. madde gereğince her taraf $f$'nin, değerleri $L^2$'de olan sürekli bir fonksiyonudur. Demek ki her kural $L^2$'ye genişler.

::: proposition prop:plch-product (Bir çarpımın dönüşümü) {lean="none: Mathlib has no transform of a product of two L2 functions as a convolution"}
$f, g \in L^2(\mathbb{R}^n)$ olsun. O zaman $f g \in L^1(\mathbb{R}^n)$'dir,
$$ (\mathcal{F} f * \mathcal{F} g)(\xi) = \int \mathcal{F} f(\zeta) \, \mathcal{F} g(\xi - \zeta) \, d\zeta $$
integrali her $\xi$ için mutlak yakınsar ve her $\xi$ için $\widehat{f g}(\xi) = (\mathcal{F} f * \mathcal{F} g)(\xi)$ olur.
:::

::: proof
İki integrallenebilirlik iddiası da Cauchy-Schwarz eşitsizliğinden çıkar. $\xi$'yi sabitleyin ve $u = \overline{f}$, $v(x) = g(x) e^{-2\pi i x \cdot \xi}$ olsun. O zaman $\widehat{f g}(\xi) = \int \overline{u} \, v = \langle u, v \rangle$ olur ve bu, @thm:plch-plancherel gereğince $\langle \mathcal{F} u, \mathcal{F} v \rangle$'ye eşittir. @eq:plch-rules gereğince $\mathcal{F} u(\eta) = \overline{\mathcal{F} f(-\eta)}$ ve $\mathcal{F} v(\eta) = \mathcal{F} g(\eta + \xi)$'dir. Demek ki
$$ \widehat{f g}(\xi) = \int \mathcal{F} f(-\eta) \, \mathcal{F} g(\eta + \xi) \, d\eta , $$
olur ve $\zeta = -\eta$ değişken değişikliği evrişimi verir.
:::

## Otokorelasyon

$f \in L^2(\mathbb{R}^n)$ için $f$'nin otokorelasyonu şudur:
$$ A_f(x) = \int \overline{f(y)} \, f(y + x) \, dy = \langle f, f(\cdot + x) \rangle . $$ {#eq:plch-autocorrelation}
Bu, $f$'nin kendi ötelemesine ne kadar benzediğini ölçer. Cauchy-Schwarz eşitsizliği gereğince her $x$ için tanımlıdır ve $|A_f(x)| \le A_f(0) = \lVert f \rVert_2^2$ olur. $L^2$'de ötelemenin sürekliliği (@prop:lsp-translation) gereğince süreklidir.

::: proposition prop:plch-autocorrelation (Otokorelasyon ve $|\hat f|^2$) {lean="none: Mathlib has no autocorrelation of a function"}
$f \in L^2(\mathbb{R}^n)$ olsun. O zaman $|\mathcal{F} f|^2 \in L^1(\mathbb{R}^n)$ olur ve her $x$ için şu geçerlidir:
$$ A_f(x) = \int |\mathcal{F} f(\xi)|^2 \, e^{2\pi i x \cdot \xi} \, d\xi . $$ {#eq:plch-autocorrelation-transform}
Ayrıca $A_f \in L^1(\mathbb{R}^n)$ ise hemen her yerde $\hat A_f = |\mathcal{F} f|^2$ olur.
:::

::: proof
Birinci iddia @thm:plch-plancherel teoreminin 1. maddesidir. $h = -x$ ile @eq:plch-rules gereğince $f(\cdot + x)$'in dönüşümü $e^{2\pi i x \cdot \xi} \mathcal{F} f$'dir. Demek ki Plancherel teoremi $A_f(x) = \langle \mathcal{F} f, e^{2\pi i x \cdot \xi} \mathcal{F} f \rangle$ verir; bu, @eq:plch-autocorrelation-transform eşitliğidir. $\Phi = |\mathcal{F} f|^2$ olsun. O zaman @eq:plch-autocorrelation-transform, $\hat \Phi(x) = A_f(-x)$ olduğunu söyler. $A_f$ integrallenebilirse, Fourier ters çevirme teoreminin (@thm:ftr-inversion) 2. maddesi hemen her yerde $\Phi(\xi) = \int A_f(-x) e^{2\pi i x \cdot \xi} \, dx = \hat A_f(\xi)$ verir.
:::

$x = 0$'da @eq:plch-autocorrelation-transform yine $\lVert f \rVert_2^2 = \lVert \mathcal{F} f \rVert_2^2$'dir. $|\mathcal{F} f(\xi)|^2$ büyüklüğü, $f$'nin $\xi$ frekansındaki enerjisidir. Önerme, otokorelasyonun enerji spektrumunun ters dönüşümü olduğunu söyler.

$x \ge 0$ için $f(x) = e^{-x}$ ve $x < 0$ için $f(x) = 0$ olsun. O zaman $\hat f(\xi) = \frac{1}{1 + 2\pi i \xi}$, dolayısıyla $|\hat f(\xi)|^2 = \frac{1}{1 + 4\pi^2 \xi^2}$ olur. $x \ge 0$ için $A_f(x) = \int_0^\infty e^{-y} e^{-y - x} \, dy = \frac12 e^{-x}$'tir ve $f$ gerçek olduğundan $A_f$ çift fonksiyondur. Demek ki $A_f(x) = \frac12 e^{-|x|}$'tir (@fig:plch-autocorrelation) ve dönüşümü, Kısım 6.1 gereğince, gerçekten $\frac{1}{1 + 4\pi^2 \xi^2}$'dir.

::: figure fig:plch-autocorrelation {fig=n8-plch-autocorrelation width=0.95}
Solda: $x \ge 0$ için $f(x) = e^{-x}$. Ortada: $f$'nin $A_f(x) = \frac12 e^{-|x|}$ otokorelasyonu; $A_f(0) = \lVert f \rVert_2^2 = \frac12$'dir. Sağda: toplam alanı $\frac12$ olan $|\hat f(\xi)|^2 = \frac{1}{1 + 4\pi^2 \xi^2}$.
:::

## $(\sin x / x)^4$'ün integrali

$\chi$ kutusu gerçek değerli bir çift fonksiyondur, dolayısıyla $A_\chi(x) = \int \chi(y) \chi(y + x) \, dy$, $[-\frac12, \frac12] \cap [-\frac12 - x, \frac12 - x]$ kümesinin uzunluğudur. Bu, integrallenebilir olan $\Lambda(x) = \max(1 - |x|, 0)$ üçgenidir. @prop:plch-autocorrelation gereğince $\hat \Lambda(\xi) = \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$'dir; @sec:ftr-table bunu evrişim teoremiyle (@thm:ftr-convolution) buldu. $\Lambda$ için Plancherel teoremi ve $x = \pi \xi$ değişken değişikliği şunu verir:
$$ \int_{-\infty}^{\infty} \Big( \frac{\sin x}{x} \Big)^4 dx = \pi \int_{-\infty}^{\infty} \hat \Lambda(\xi)^2 \, d\xi = \pi \lVert \Lambda \rVert_2^2 = 2\pi \int_0^1 (1 - x)^2 \, dx = \frac{2\pi}{3} . $$ {#eq:plch-sinc-fourth}

Aşağıdaki algoritma böyle özdeşlikleri yamuk kuralıyla kontrol eder.

::: algorithm alg:plch-check (Bir fonksiyonun ve dönüşümünün normları)
1. girdi: $[-A, A]$ dışında küçük olan bir $f$ fonksiyonu, bir $[-B, B]$ frekans penceresi ve $M$ ve $K$ adım sayıları
2. $\int_{-A}^{A} |f|^2$ için $M$ adımlı yamuk kuralını, yani $N$'yi hesaplayın
3. $j = 0, \dots, K$ için $\xi_j = -B + 2Bj/K$ noktalarında, $\int_{-A}^{A} f(x) e^{-2\pi i x \xi_j} \, dx$ için $M$ adımlı yamuk kuralını, yani $T_j$'yi hesaplayın
4. $|T_j|^2$ değerlerinden $\int_{-B}^{B} |\hat f|^2$ için yamuk kuralını, yani $\hat N$'yi hesaplayın
5. $\sqrt{N}$ ve $\sqrt{\hat N}$ değerlerini döndürün
:::

Kod, $N$ aynı biçimde hesaplandıktan sonraki 3-5. adımları gösteriyor.

```go file=examples/N8/plancherel/plancherel.go region=check
g := 2 * b / float64(k)
for j := 0; j <= k; j++ {
    w := g
    if j == 0 || j == k {
        w = g / 2
    }
    v := cmplx.Abs(Transform(f, -b+float64(j)*g, a, m))
    nhat += w * v * v
}
nf, nhat = math.Sqrt(nf), math.Sqrt(nhat)
```

$A = 1$, $M = 4000$, $B = 50$ ve $K = 10\,000$ ile $\Lambda$ için $\pi \hat N$, $2.094395$'tir; $\frac{2\pi}{3} = 2.0943951$'dir. $A = 30$, $M = 30\,000$, $B = 10$ ve $K = 2000$ ile $e^{-|x|}$ için $\hat N / 4$, $0.25000$'dır; bu, $\int \frac{d\xi}{(1 + 4\pi^2 \xi^2)^2}$'nin Kısım 6.1'deki değeridir.

::: check chk:plch-convolution
1. $f, g \in L^2(\mathbb{R}^n)$ için $f g$ neden integrallenebilirdir?
2. $\mathbf{1}_{[0, 2]}$'nin otokorelasyonunu hesaplayın.
3. $f \in L^2$ için $A_f(-x) = \overline{A_f(x)}$ olduğunu gösterin.
:::
