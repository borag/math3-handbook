---
title: "Fourier dönüşümü"
source: content/N8-fourier-analysis/08-tempered-distributions/04-tdis-fourier.md
source_hash: "100b56af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dönüşüm de test fonksiyonuna taşınan bir işlemdir. @thm:ftr-schwartz-invariant gereğince $\varphi \mapsto \hat \varphi$ dönüşümü $\mathcal{S}(\mathbb{R}^n)$'yi kendi içine götürür ve süreklidir. Yani her $N$ için, şu eşitsizliği sağlayan $C$ ve $M$ vardır:
$$ q_N(\hat \varphi) \le C \, q_M(\varphi) \qquad \text{şu fonksiyonların her biri için: } \varphi \in \mathcal{S}(\mathbb{R}^n) . $$ {#eq:tdis-hat-bound}

::: definition def:tdis-fourier (Ilımlı distribüsyonlar üzerinde Fourier dönüşümü)
$T \in \mathcal{S}'(\mathbb{R}^n)$ olsun. Bir $T$ **ılımlı distribüsyonun Fourier dönüşümü** (Fourier transform of a tempered distribution), şu eşitliği sağlayan $\hat T$ ılımlı distribüsyonudur:
$$ \hat T(\varphi) = T(\hat \varphi) \qquad \text{şu fonksiyonların her biri için: } \varphi \in \mathcal{S}(\mathbb{R}^n) . $$ {#eq:tdis-fourier}
:::

::: lean def:tdis-fourier
:::

@eq:tdis-hat-bound gereğince $|\hat T(\varphi)| \le C' q_N(\hat \varphi) \le C C' q_M(\varphi)$'dir, dolayısıyla $\hat T$ ılımlıdır. Yeni tanım eski dönüşümleri değiştirmemelidir.

::: proposition prop:tdis-agreement ($L^1$ ve $L^2$ üzerindeki dönüşümlerle uyuşma) {lean="none: this library has the agreement on `L²`, but not on `L¹`"}
1. $f \in L^1(\mathbb{R}^n)$ olsun. $f$ ılımlı distribüsyonunun dönüşümü $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$ fonksiyonudur.
2. $f \in L^2(\mathbb{R}^n)$ olsun. $f$ ılımlı distribüsyonunun dönüşümü, @def:plch-transform-l2 tanımındaki $\mathcal{F} f$ fonksiyonudur.
:::

::: proof
1\. madde çarpma formülüdür (@thm:ftr-multiplication): $T_f(\hat \varphi) = \int f \hat \varphi = \int \hat f \varphi$. 2\. madde için $L^2$'de $f_k \to f$ olan $f_k \in \mathcal{S}(\mathbb{R}^n)$ fonksiyonları alın (@prop:ftr-schwartz-dense). O zaman 1. madde gereğince $\int f_k \hat \varphi = \int \hat f_k \varphi$ olur. Plancherel teoremi gereğince $L^2$'de $\hat f_k \to \mathcal{F} f$ olur. Cauchy-Schwarz eşitsizliği gereğince iki taraf da yakınsar ve $\int f \hat \varphi = \int (\mathcal{F} f) \varphi$ olur.
:::

@prop:tdis-examples önermesinin 1. maddesi gereğince distribüsyon, fonksiyonu hemen her yerde belirler. Demek ki üç dönüşüm, ikisinin tanımlı olduğu her yerde uyuşur ve hepsi için $\hat f$ yazarız. Bölüm 6, $p > 2$ olan $f \in L^p(\mathbb{R}^n)$ durumunu bu bölüme bıraktı. Böyle bir $f$ bir ılımlı distribüsyondur, dolayısıyla $\hat f$ vardır. $L^\infty$'daki $f = 1$'in gösterdiği gibi, $\hat f$ bir fonksiyon olmak zorunda değildir.

## Kurallar

::: proposition prop:tdis-rules (Kurallar) {lean="none: this library has only the rule for one derivative, not the rules for translations and convolutions"}
$T \in \mathcal{S}'(\mathbb{R}^n)$, $\beta$ bir çoklu indis, $h, \eta \in \mathbb{R}^n$ ve $\varphi \in \mathcal{S}(\mathbb{R}^n)$ olsun. O zaman şunlar geçerlidir:

1. $\widehat{\partial^\beta T} = (2\pi i \xi)^\beta \, \hat T$ ve $\widehat{x^\beta T} = \big( \frac{i}{2\pi} \big)^{|\beta|} \partial^\beta \hat T$;
2. $T(\cdot - h)$'nin dönüşümü $e^{-2\pi i h \cdot \xi} \, \hat T$, $e^{2\pi i x \cdot \eta} \, T$'nin dönüşümü $\hat T(\cdot - \eta)$'dır;
3. $\widehat{T * \varphi} = \hat \varphi \, \hat T$.
:::

::: proof
Madde 1. @prop:ftr-derivative gereğince $\partial_j \hat \varphi$, $-2\pi i x_j \varphi$'nin dönüşümüdür. Demek ki şu geçerlidir:
$$ \widehat{\partial_j T}(\varphi) = -T(\partial_j \hat \varphi) = T\big( \widehat{2\pi i x_j \varphi} \big) = \hat T(2\pi i \xi_j \, \varphi) = (2\pi i \xi_j \hat T)(\varphi) . $$
Ayrıca $2\pi i \xi_j \hat \varphi$, $\partial_j \varphi$'nin dönüşümüdür, dolayısıyla $\widehat{x_j T}(\varphi) = T(\xi_j \hat \varphi) = \frac{1}{2\pi i} \hat T(\partial_j \varphi) = -\frac{1}{2\pi i} (\partial_j \hat T)(\varphi)$ olur ve $-\frac{1}{2\pi i} = \frac{i}{2\pi}$'dir. $\beta$'nın her çarpanı için bunu yineleyin. 2\. madde aynı yolla, @prop:ftr-rules önermesindeki, $\varphi$ için olan kurallardan çıkar.

Madde 3. $\psi \in \mathcal{S}(\mathbb{R}^n)$ olsun. @prop:plch-product gereğince $\hat \varphi \psi$'nin dönüşümü $\hat{\hat \varphi} * \hat \psi$'dir ve ters çevirme gereğince $\hat{\hat \varphi} = \tilde \varphi$'dir. Demek ki @prop:tdis-convolution-smooth önermesinin 2. maddesi $\widehat{T * \varphi}(\psi) = T(\tilde \varphi * \hat \psi) = T(\widehat{\hat \varphi \psi}) = \hat T(\hat \varphi \psi) = (\hat \varphi \hat T)(\psi)$ verir.
:::

## Deltalar, dalgalar ve polinomlar

::: proposition prop:tdis-delta-transform (Deltalar, dalgalar ve polinomlar) {lean="none: this library has only the transform of the delta at `0`, not those of waves and polynomials"}
$a \in \mathbb{R}^n$ olsun ve $\beta$ bir çoklu indis olsun.

1. $\hat \delta_a = e^{-2\pi i a \cdot \xi}$. Özel olarak $\hat \delta = 1$ ve $\widehat{\partial^\beta \delta} = (2\pi i \xi)^\beta$'dır.
2. $e^{2\pi i a \cdot x}$'in dönüşümü $\delta_a$'dır. Özel olarak $\hat 1 = \delta$'dır.
3. $x^\beta$'nın dönüşümü $\big( \frac{i}{2\pi} \big)^{|\beta|} \, \partial^\beta \delta$'dır. $\mathbb{R}$ üzerinde $\hat x = \frac{i}{2\pi} \delta'$ ve $\widehat{x^2} = -\frac{1}{4\pi^2} \, \delta''$'dür.
:::

::: proof
1\. madde için $\hat \delta_a(\varphi) = \hat \varphi(a) = \int e^{-2\pi i a \cdot x} \varphi(x) \, dx$'tir. 2\. madde için ters çevirme $\int e^{2\pi i a \cdot x} \hat \varphi(x) \, dx = \varphi(a)$ verir. Gerisi, $\delta$'ya ve $1$'e uygulanan @prop:tdis-rules önermesinden çıkar.
:::

3\. maddedeki işareti, $\hat \varphi = \varphi$ ve $\varphi''(0) = -2\pi$ olan $\varphi(x) = e^{-\pi x^2}$ Gauss fonksiyonu üzerinde kontrol ederiz. Sol taraf $\int x^2 e^{-\pi x^2} \, dx = \frac{1}{2\pi} = 0.159155$ verir. Sağ taraf $-\frac{1}{4\pi^2} \varphi''(0) = \frac{1}{2\pi}$ verir.

İki taraf da birer sayı olduğundan, bir program böyle kontroller yapabilir.

::: algorithm alg:tdis-pairing (Bir test fonksiyonuyla eşleşme)
1. girdi: bir $g$ fonksiyonu ya da hiçbir şey, $c_i$ katsayılarıyla $a_i$ noktaları, bir $\varphi$ test fonksiyonu, bir $A$ yarı genişliği ve bir $M$ adım sayısı
2. $s = \sum_i c_i \, \varphi(a_i)$ olsun
3. bir $g$ fonksiyonu varsa, $\int_{-A}^{A} g \varphi \, dx$ için $M$ adımlı yamuk kuralını $s$'ye ekleyin
4. $g + \sum_i c_i \delta_{a_i}$'nin $\varphi$'deki değeri olan $s$'yi döndürün
:::

```go file=examples/N8/tempered/tempered.go region=pairing
for _, d := range deltas {
    s += d.C * phi(d.At)
}
if g == nil {
    return s
}
h := 2 * a / float64(m)
for j := 0; j <= m; j++ {
    w := h
    if j == 0 || j == m {
        w = h / 2
    }
    x := -a + float64(j)*h
    s += complex(w, 0) * g(x) * phi(x)
}
return s
```

$T = 1 + 2 \cos 2\pi x = 1 + e^{2\pi i x} + e^{-2\pi i x}$ olsun. 2\. madde gereğince $\hat T = \delta_0 + \delta_1 + \delta_{-1}$'dir. $\varphi(x) = e^{-\pi(x - 1/2)^2}$ için $\hat T(\varphi) = 2 e^{-\pi/4} + e^{-9\pi/4} = 0.912728$ olur. $A = 6$ ve $M = 240$ ile algoritma, $\hat \varphi(x) = e^{-\pi i x} e^{-\pi x^2}$ olmak üzere $T(\hat \varphi)$'yi verir ve iki değer arasındaki fark en çok $10^{-14}$'tür.

## İşaret fonksiyonu ve esas değer

::: proposition prop:tdis-principal-value (İşaret ve esas değer) {lean="none: Mathlib has no principal value distribution"}
$\mathbb{R}$ üzerinde şunlar geçerlidir:
$$ \widehat{\operatorname{sgn}} = \frac{1}{\pi i} \operatorname{pv} \frac{1}{\xi} , \qquad \widehat{\operatorname{pv} \tfrac1x} = -\pi i \operatorname{sgn}(\xi) . $$ {#eq:tdis-sign}
:::

::: proof
$\varepsilon > 0$ için $f_\varepsilon(x) = e^{-\varepsilon |x|} \operatorname{sgn}(x)$ olsun. O zaman baskın yakınsaklık gereğince $\varepsilon \to 0$ iken $\mathcal{S}'(\mathbb{R})$'de $f_\varepsilon \to \operatorname{sgn}$ olur. Demek ki $\hat f_\varepsilon(\varphi) = f_\varepsilon(\hat \varphi) \to \operatorname{sgn}(\hat \varphi) = \widehat{\operatorname{sgn}}(\varphi)$ olur. $f_\varepsilon \in L^1$ olduğundan şu geçerlidir:
$$ \hat f_\varepsilon(\xi) = \int_0^\infty e^{-\varepsilon x} \big( e^{-2\pi i x \xi} - e^{2\pi i x \xi} \big) \, dx = \frac{1}{\varepsilon + 2\pi i \xi} - \frac{1}{\varepsilon - 2\pi i \xi} = \frac{-4\pi i \xi}{\varepsilon^2 + 4\pi^2 \xi^2} , $$
ve bu, tek fonksiyondur. Buradan şu çıkar:
$$ \hat f_\varepsilon(\varphi) = -4\pi i \int_0^\infty \frac{\xi^2}{\varepsilon^2 + 4\pi^2 \xi^2} \cdot \frac{\varphi(\xi) - \varphi(-\xi)}{\xi} \, d\xi . $$
Birinci çarpan en çok $\frac{1}{4\pi^2}$'dir ve ona yakınsar; ikincisi @prop:tdis-examples önermesinin ispatı gereğince integrallenebilirdir. Demek ki limit $-\frac{i}{\pi} \int_0^\infty \frac{\varphi(\xi) - \varphi(-\xi)}{\xi} \, d\xi$'dir ve $-\frac{i}{\pi} = \frac{1}{\pi i}$'dir.

İkinci formül için $\hat{\hat \varphi}(x) = \varphi(-x)$'tir, dolayısıyla birincisi $\hat \varphi$'de $\frac{1}{\pi i} \operatorname{pv} \frac{1}{\xi} (\hat \varphi) = \operatorname{sgn}(\hat{\hat \varphi}) = -\operatorname{sgn}(\varphi)$ verir. $\pi i$ ile çarpın.
:::

$\hat \varphi(\xi) = -i \xi e^{-\pi \xi^2}$ olan $\varphi(x) = x e^{-\pi x^2}$'yi alın. O zaman $\operatorname{sgn}(\hat \varphi) = -i \int |\xi| e^{-\pi \xi^2} \, d\xi = -\frac{i}{\pi}$ olur. Sağ taraf da $\frac{1}{\pi i} \int e^{-\pi x^2} \, dx = -\frac{i}{\pi}$'dir. Formül $\operatorname{sgn}' = 2\delta$ ile de uyuşur: @prop:tdis-rules ve @eq:tdis-products gereğince $\operatorname{sgn}'$'nün dönüşümü $2\pi i \xi \cdot \frac{1}{\pi i} \operatorname{pv} \frac1\xi = 2$'dir.

@fig:tdis-sign içindeki resim işaret fonksiyonunu ve dönüşümünü gösteriyor.

::: figure fig:tdis-sign {fig=n8-tdis-sign width=0.95}
Solda: işaret fonksiyonu (düz çizgi) ve söndürülmüş $e^{-|x|/2} \operatorname{sgn}(x)$ fonksiyonu (kesikli çizgi). Sağda: dönüşümlerin $-i$'ye bölünmüş hâlleri. Düz çizgi $\frac{1}{\pi \xi}$'dir; kesikli çizgi, $\varepsilon = \frac12$ için $\frac{4\pi \xi}{\varepsilon^2 + 4\pi^2 \xi^2}$'dir; bu eğrinin fonksiyonu tek fonksiyondur ve $0$'ın yakınında sınırlı kalır.
:::

Bu, Bölüm 6'nın çarpanını açıklar. $\varphi \in \mathcal{S}(\mathbb{R})$ için @prop:plch-principal-value önermesindeki $H_\varepsilon \varphi$ fonksiyonları $L^2$'de $H \varphi$'ye yakınsar. Her noktada ise $\frac1\pi \operatorname{pv} \frac1x * \varphi$'ye yakınsarlar. Demek ki $H \varphi$ hemen her yerde bu evrişimdir. @prop:tdis-rules önermesinin 3. maddesi, @def:plch-hilbert tanımındaki gibi, dönüşümünün $\frac1\pi (-\pi i) \operatorname{sgn}(\xi) \, \hat \varphi = -i \operatorname{sgn}(\xi) \, \hat \varphi$ olduğunu verir.

::: check chk:tdis-fourier
1. $\mathbb{R}$ üzerinde $\delta_1 - \delta_{-1}$'in dönüşümünü bulun.
2. $\mathbb{R}$ üzerinde $x e^{2\pi i x}$'in dönüşümünü bulun.
3. $x > 0$ için $f(x) = 1$ ve $x \le 0$ için $f(x) = 0$ olsun. $f$'yi $1$ ve $\operatorname{sgn}$ ile yazın ve $\hat f$'yi bulun.
:::
