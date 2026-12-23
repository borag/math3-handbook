---
title: "Ters çevirme formülü"
source: content/N8-fourier-analysis/05-fourier-transform/06-ftr-inversion.md
source_hash: "f52fd5f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:ftr-riemann-sum Riemann toplamı, $f$'nin $\hat f$'den, ters işaretli aynı integralle geri elde edildiğini akla getirdi. Bu integrale bir ad veririz, şapkayı bir çarpandan öbürüne taşıyan bir formül ispatlarız, sonra da ters çevirmeyi ispatlarız.

::: definition def:ftr-inverse (Ters dönüşüm)
$g \in L^1(\mathbb{R}^n)$ olsun. Ters dönüşümü şu fonksiyondur:
$$ \check g(x) = \int_{\mathbb{R}^n} g(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi , \qquad x \in \mathbb{R}^n . $$
:::

::: lean def:ftr-inverse
:::

Demek ki $\check g(x) = \hat g(-x)$'tir ve $\hat g$ için ispatlanan her şey $\check g$ için de geçerlidir.

::: theorem thm:ftr-multiplication (Çarpma formülü)
$f, g \in L^1(\mathbb{R}^n)$ olsun. O zaman şu geçerlidir:
$$ \int_{\mathbb{R}^n} \hat f(y) \, g(y) \, dy = \int_{\mathbb{R}^n} f(x) \, \hat g(x) \, dx . $$ {#eq:ftr-multiplication}
:::

::: proof
$\hat f$ ve $\hat g$ sınırlı olduğundan iki integral de yakınsar. $f(x) g(y) e^{-2\pi i x \cdot y}$ fonksiyonu $\mathbb{R}^n \times \mathbb{R}^n$ üzerinde integrallenebilirdir ve modülünün integrali $\lVert f \rVert_1 \lVert g \rVert_1$'e eşittir. @thm:fub-fubini gereğince, önce $x$'e göre integral almak sol tarafı, önce $y$'ye göre integral almak sağ tarafı verir.
:::

::: lean thm:ftr-multiplication
:::

Bu özdeşliğe **çarpma formülü** (multiplication formula) denir. Bölüm 6 onu $\mathcal{S}(\mathbb{R}^n)$ üzerinde Plancherel teoremini ispatlamak için kullanır. Bölüm 8 onu, bir $T$ ılımlı distribüsyonunun dönüşümünü $\hat T(\varphi) = T(\hat \varphi)$ ile tanımlamak için kullanır.

Ters çevirme, evrişimin eksik olan biriminin (Kısım 5.3) yerine geçecek bir şey gerektirir. Çember üzerinde Bölüm 2 iyi çekirdekleri, yani ortalaması $1$ olan ve kütlesi $0$'da toplanan pozitif fonksiyonları kullandı (@def:fejr-good-kernel). $\mathbb{R}^n$ üzerinde bu işi Gauss fonksiyonları görür. $\delta > 0$ için şöyle tanımlayalım:
$$ G_\delta(x) = \delta^{-n/2} e^{-\pi |x|^2 / \delta} , \qquad \hat G_\delta(\xi) = e^{-\pi \delta |\xi|^2} , $$ {#eq:ftr-gauss-kernel}
burada dönüşüm, $\delta$ yerine $\frac{1}{\delta}$ ile @thm:ftr-gaussian teoreminin 2. maddesinden gelir. O zaman $G_\delta > 0$ ve $\int G_\delta = \hat G_\delta(0) = 1$'dir. $x = \sqrt{\delta} \, y$ değişken değişikliği $\int_{|x| > \eta} G_\delta = \int_{|y| > \eta / \sqrt{\delta}} e^{-\pi |y|^2} \, dy$ verir; bu, her $\eta > 0$ için $\delta \to 0$ iken $0$'a yakınsar.

Bunlar, çember yerine $\mathbb{R}^n$ ve $n \to \infty$ yerine $\delta \to 0$ ile, @def:fejr-good-kernel tanımının 1-3. özellikleridir. @thm:fejr-good-kernel teoreminin 2 ve 3. maddelerinin ispatı hiç değişmeden geçerlidir. $\int G_\delta(y) (f(x - y) - f(x)) \, dy$ integralini $|y| = \eta$'da ikiye bölün. $f$ sınırlı ve düzgün sürekliyse düzgün olarak $G_\delta * f \to f$ olur. $f \in L^1(\mathbb{R}^n)$ ise ötelemenin sürekliliği (@prop:lsp-translation) gereğince $\lVert G_\delta * f - f \rVert_1 \to 0$ olur.

::: theorem thm:ftr-inversion (Fourier ters çevirme teoremi)
1. $f \in \mathcal{S}(\mathbb{R}^n)$ olsun. O zaman her $x$ için $f(x) = \int_{\mathbb{R}^n} \hat f(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi$ olur. Fourier dönüşümü, $\mathcal{S}(\mathbb{R}^n)$'den kendi üzerine birebir örten bir dönüşümdür, tersi $g \mapsto \check g$'dir ve iki dönüşüm de süreklidir.
2. $f \in L^1(\mathbb{R}^n)$ ve $\hat f \in L^1(\mathbb{R}^n)$ olsun. O zaman hemen her $x$ için ve $f$'nin sürekli olduğu her $x$ noktasında $f(x) = \int_{\mathbb{R}^n} \hat f(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi$ olur.
:::

::: lean thm:ftr-inversion
:::

$f = (\hat f)^\vee$ formülüne **Fourier ters çevirme formülü** (Fourier inversion formula) denir. Formül, $f$'nin $e^{2\pi i x \cdot \xi}$ dalgalarının $\hat f(\xi)$ genlikleriyle üst üste gelmesi olduğunu söyler.

::: proof
Planın üç adımı vardır.

1. Çarpma formülü $G_\delta * f$'yi, $\hat f$ ile bir Gauss çarpanının çarpımının integrali olarak yazar.
2. $\delta \to 0$ iken bu integral, baskın yakınsaklık gereğince $\check{\hat f}$'ye yakınsar.
3. Çekirdek özelliği, düzgün olarak ya da $L^1$'de $G_\delta * f \to f$ verir.

Adım 1. $x$'i sabitleyin ve $g(\xi) = e^{2\pi i x \cdot \xi} e^{-\pi \delta |\xi|^2}$ olsun. @thm:ftr-gaussian teoreminin 2. maddesi ve @prop:ftr-rules önermesinin 2. maddesi gereğince $\hat g(y) = G_\delta(y - x)$ olur. $G_\delta$ çift fonksiyon olduğundan @thm:ftr-multiplication şunu verir:
$$ \int_{\mathbb{R}^n} \hat f(\xi) \, e^{-\pi \delta |\xi|^2} e^{2\pi i x \cdot \xi} \, d\xi = \int_{\mathbb{R}^n} f(y) \, G_\delta(x - y) \, dy = (G_\delta * f)(x) . $$ {#eq:ftr-gauss-means}

Adım 2. İki maddede de $\hat f \in L^1$'dir; 1. maddede bunu @thm:ftr-schwartz-invariant sağlar. Soldaki integrand $|\hat f|$ ile sınırlıdır ve $\hat f(\xi) e^{2\pi i x \cdot \xi}$'ye yakınsar. @thm:mct-dominated gereğince sol taraf, $\delta \to 0$ iken her $x$ için $\check{\hat f}(x)$'e yakınsar.

Adım 3. 1\. maddede $f$ sınırlı ve düzgün süreklidir, dolayısıyla her $x$ için $G_\delta * f(x) \to f(x)$ olur. Bu, $f = \check{\hat f}$ verir. $\check g(x) = \hat g(-x)$ olduğundan $g \mapsto \check g$ dönüşümü $\mathcal{S}(\mathbb{R}^n)$'yi sürekli olarak kendi içine götürür. Formül $f(-x)$'e uygulanınca $(\check f)^\wedge = f$ verir. Demek ki iki dönüşüm birbirinin tersidir.

2\. maddede $L^1$'de $G_\delta * f \to f$ olur. @thm:lsp-riesz-fischer gereğince bir $\delta_k \to 0$ dizisi, hemen her yerde $G_{\delta_k} * f \to f$ verir. Demek ki hemen her yerde $f = \check{\hat f}$'dir. $\check{\hat f}$ fonksiyonu @thm:ftr-riemann-lebesgue gereğince süreklidir. $f$, $x$'te sürekliyse, $x$'in her komşuluğunda iki fonksiyonun eşit olduğu noktalar vardır, dolayısıyla $f(x) = \check{\hat f}(x)$ olur.
:::

1\. madde ayrıca $\mathcal{S}(\mathbb{R}^n)$ üzerinde $\hat{\hat f}(x) = f(-x)$ verir, dolayısıyla dört dönüşüm art arda birim dönüşümü verir. Bölüm 6, bunun izin verdiği $1$, $-i$, $-1$ ve $i$ özdeğerlerini bulur. 2\. maddenin $\hat f \in L^1$ varsayımı, bir aralığın gösterge fonksiyonu için sağlanmaz. Kısım 5.7 o dönüşümü has olmayan bir integral olarak ters çevirir.

::: corollary cor:ftr-injective (Teklik) {lean="none: Mathlib has Fourier inversion for continuous functions with integrable transform but no uniqueness for all of L1"}
$f, g \in L^1(\mathbb{R}^n)$ ve $\hat f = \hat g$ olsun. O zaman hemen her yerde $f = g$ olur.
:::

::: proof
$f - g$'nin dönüşümü $0$'dır ve bu integrallenebilirdir. @thm:ftr-inversion teoreminin 2. maddesi gereğince $f - g$ hemen her yerde $0$'dır.
:::

Ters çevirme integrali, doğru yerine $[-R, R]$ üzerinde hesaplanabilir.

::: algorithm alg:ftr-inverse (Yamuk kuralıyla ters dönüşüm)
1. girdi: $g$, bir $x$ noktası, bir $R$ yarı genişliği ve bir $M$ adım sayısı
2. $h = 2R / M$ ve $j = 0, \dots, M$ için $\xi_j = -R + jh$ olsun
3. $w_0 = w_M = \frac12$ ve öbür $w_j = 1$ olmak üzere $h \sum_{j=0}^{M} w_j g(\xi_j) e^{2\pi i x \xi_j}$ değerini döndürün
:::

```go file=examples/N8/ftrans/ftrans.go region=inverse
h := 2 * R / float64(M)
var s complex128
for j := 0; j <= M; j++ {
    xi := -R + float64(j)*h
    w := h
    if j == 0 || j == M {
        w = h / 2
    }
    s += complex(w*g(xi), 0) * cmplx.Exp(complex(0, 2*math.Pi*x*xi))
}
return s
```

$g(\xi) = \frac{2}{1 + 4\pi^2 \xi^2}$ için $[-R, R]$ üzerindeki integralin $x = 0$'daki değeri $\frac{2}{\pi} \arctan(2\pi R)$'dir. @alg:ftr-inverse, $R = 1$ için $0.8995$ ve $R = 4$ için $0.9747$ döndürür. Limit $e^{0} = 1$'dir ve ona $1 - \frac{1}{\pi^2 R}$ gibi yaklaşılır. @fig:ftr-inversion içindeki resim, kesilmiş integralleri $x$'in fonksiyonları olarak gösteriyor. Bunlar pürüzsüzdür ve $e^{-|x|}$'in köşesini yuvarlatırlar.

::: figure fig:ftr-inversion {fig=n8-ftr-inversion width=0.85}
$[-2, 2]$ üzerinde, $R = 1$ (noktalı) ve $R = 4$ (kesikli) için $\int_{-R}^{R} \frac{2}{1 + 4\pi^2 \xi^2} \, e^{2\pi i x \xi} \, d\xi$ integralleri ve bunların limiti $e^{-|x|}$ (düz çizgi). $x = 0$'da değerleri $0.8995$ ve $0.9747$'dir. $0$'dan uzakta eğriler, küçük dalgalanmalarla, $e^{-|x|}$'e yakındır.
:::

::: check chk:ftr-inversion
1. @thm:ftr-multiplication teoremini $f = g = e^{-\pi x^2}$ ile kullanarak onu bir durumda kontrol edin.
2. $g(\xi) = e^{-\pi \xi^2} e^{2\pi i \xi}$ için $\check g$'yi hesaplayın.
3. $f \in L^1(\mathbb{R})$ ve $\hat f(\xi) = e^{-2\pi |\xi|}$ olsun. $f$ nedir ve neden bundan başka fonksiyon yoktur?
:::
