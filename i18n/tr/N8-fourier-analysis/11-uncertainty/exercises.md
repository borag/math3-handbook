---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/11-uncertainty/exercises.md
source_hash: "d87bb349"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:uncp-moved {level=1}
$f(x) = e^{10\pi i x} e^{-\pi (x - 3)^2}$ olsun. $f$ ve $\hat f$'nin ortalamalarını ve yayılımlarını bulun. @eq:uncp-heisenberg ve @eq:uncp-heisenberg-spread eşitsizliklerinin her birinin iki tarafını karşılaştırın.
:::

::: exercise exr:uncp-box {level=1}
$\mathbf{1}_{[-1, 1]}$'in dönüşümünü hesaplayın. Bir tam fonksiyona genişlediğini gösterin ve üstel tipini ve sıfırlarını bulun.
:::

::: exercise exr:uncp-evens {level=1}
$\mathbb{Z}/8\mathbb{Z}$'de $\{0, 2, 4, 6\}$'nın ve $\{0, 1\}$'in gösterge fonksiyonlarının ve dönüşümlerinin desteklerini bulun. Çarpımları $8$ ile karşılaştırın.
:::

::: exercise exr:uncp-triangle {level=2}
$f(x) = \max(0, 1 - |x|)$ olsun. $\Delta(f) \Delta(\hat f) = \sqrt{\frac65} \cdot \frac{1}{4\pi}$ olduğunu gösterin.
:::

::: exercise exr:uncp-hermite-spread {level=2}
$\Delta(h_n) \, \Delta(\hat h_n) = \frac{2n + 1}{4\pi}$ olduğunu gösterin. $x h_n$ ve $h_n'$'yü $C h_n$ ve $D h_n$ ile yazın.
:::

::: exercise exr:uncp-type {level=2}
1. $F$ ve $G$'nin üstel tipleri $\sigma$ ve $\tau$ olsun. $FG$'nin tipinin $\sigma + \tau$ ve $F'$'nün tipinin $\sigma$ olduğunu gösterin.
2. $n \ge 1$ olsun. $\big( \frac{\sin \pi x}{\pi x} \big)^n$'nin dönüşümünün $[-M, M]$ dışında $0$ olduğu en küçük $M$'yi bulun.
:::

::: exercise exr:uncp-dimension {level=2}
$f \in \mathcal{S}(\mathbb{R}^n)$ olsun. $n \lVert f \rVert_2^2 \le 4\pi \, \lVert |x| f \rVert_2 \, \lVert |\xi| \hat f \rVert_2$ olduğunu ve $e^{-\pi |x|^2}$'nin eşitliği verdiğini gösterin.
:::

::: exercise exr:uncp-recovery {level=2}
$\mathbb{Z}/12\mathbb{Z}$ üzerindeki bir $f$ sinyalinin sıfırdan farklı en çok $2$ değeri vardır.

1. $\hat f$'nin herhangi iki değeri yitirilirse $f$'nin $\hat f$ ile belirlendiğini gösterin.
2. Dönüşümleri yalnızca $k = 0, 4, 8$'de farklı olan böyle iki sinyal bulun.
:::

::: exercise exr:uncp-window {level=2}
$c > 0$ ile $f(t) = e^{i\pi c t^2}$ ve $g(t) = (2a)^{1/4} e^{-\pi a t^2}$ olsun. $|V_g f|^2$'yi bulun. $\xi = cx$ doğrusunun çevresindeki bant hangi $a$ için en dardır?
:::

::: exercise exr:uncp-heisenberg-hermite {level=3}
Bu, @thm:uncp-heisenberg teoreminin daha güçlü bir biçimini ispatlar. $m \ge 0$ ve $f \in \mathcal{S}(\mathbb{R})$, $h_0, \dots, h_{m-1}$'e dik olsun. $\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 \ge \frac{2m + 1}{2\pi} \lVert f \rVert^2$ olduğunu gösterin. Eşitlik ne zaman sağlanır?
:::

::: exercise exr:uncp-donoho-equality {level=3}
@prop:uncp-subgroups önermesinin karşıtını gösterin: @thm:uncp-donoho-stark içinde eşitlik sağlanırsa $f$, önermedeki fonksiyonlardan birinin bir katıdır.
:::

::: exercise exr:uncp-benedicks {level=3}
Benedicks @prop:uncp-compact-support önermesini güçlendirdi [@benedicks1985]. $f \in L^1(\mathbb{R})$ olsun ve $\{f \ne 0\}$ ile $\{\hat f \ne 0\}$'ın ölçüleri sonlu olsun. Hemen her yerde $f = 0$ olduğunu gösterin.

1. $\{f \ne 0\}$'ın ölçüsünün $1$'den küçük olduğu duruma indirgeyin.
2. Hemen her $\xi$ için, $x \mapsto \sum_{k} f(x + k) e^{-2\pi i (x + k) \xi}$'nin, ölçüsü pozitif olan bir küme üzerinde $0$ olan bir trigonometrik polinom olduğunu gösterin.
:::

::: exercise exr:uncp-bernstein {level=3}
@thm:uncp-paley-wiener teoreminin bir biçimini karmaşık analiz kullanmadan ispatlayın. $f \in L^2(\mathbb{R})$ ve $M > 0$ olsun. $[-M, M]$ dışında hemen her yerde $\hat f = 0$ olmasının, ancak ve ancak her $k \ge 1$ için $\xi^k \hat f \in L^2(\mathbb{R})$ ve $\lVert \xi^k \hat f \rVert \le M^k \lVert f \rVert$ ise geçerli olduğunu gösterin. Bu koşul $f$'nin türevleri hakkında ne söyler?
:::

::: exercise exr:uncp-half-plane {level=3}
$F$'nin üstel tipi $\tau$ olsun ve $x \in \mathbb{R}$ için $|F(x)| \le 1$ olsun. Bütün gerçek $x, y$'ler için $|F(x + iy)| \le e^{\tau |y|}$ olduğunu gösterin.
:::

::: exercise exr:uncp-hardy-polynomial {level=4 source=hardy1933}
Hardy'nin makalesi polinom çarpanlara izin verir. $m \ge 0$ bir tam sayı olsun ve $|f(x)| \le K (1 + |x|)^m e^{-\pi x^2}$ ve $|\hat f(\xi)| \le K (1 + |\xi|)^m e^{-\pi \xi^2}$ olsun. $f$'nin hemen her yerde, derecesi en çok $m$ olan bir polinom ile $e^{-\pi x^2}$'nin çarpımı olduğunu gösterin.
:::

::: exercise exr:uncp-half-line {level=4 source=paleywiener1934}
Paley ve Wiener'in kitabı bir yarı doğruyu ele alır. $f \in L^2(\mathbb{R})$ olsun. $(-\infty, 0)$ üzerinde hemen her yerde $\hat f = 0$ olmasının, ancak ve ancak üst yarı düzlemde $\sup_{y > 0} \int |F(x + iy)|^2 \, dx < \infty$ olan ve $y \to 0$ iken $L^2(\mathbb{R})$'de $F(\cdot + iy) \to f$ olan holomorf bir $F$ varsa geçerli olduğunu gösterin.
:::

::: exercise exr:uncp-compute {level=2 compute=true}
$\Delta(f) \Delta(\hat f)$'yi @alg:uncp-spreads ile Gauss fonksiyonu, $e^{-|x|}$, @exr:uncp-triangle alıştırmasının üçgeni ve $h_1$ için hesaplayın. Her birini $\frac{1}{4\pi} = 0.0795775$ ile karşılaştırın.
:::

::: exercise exr:uncp-lean {level=2 lean=true}
$\operatorname{Re} b > 0$ için $e^{-\pi b x^2}$'nin dönüşümünün $b^{-1/2} e^{-\pi \xi^2 / b}$ olduğunu Lean'de ifade edin. Bunu Mathlib'den ispatlayın.
:::

## Konuşalım

- Bir arkadaşınıza, bir davulun neden belirgin bir perdesi olmadığını, bir flütün ise neden olduğunu açıklayın. @eq:uncp-tone formülünü kullanın.
- Grubunuzla tartışın: bu bölümün hangi ilkesi ortalamalardan, hangisi sonsuzdan, hangisi desteklerden söz eder?
- Kısım 11.3'ün ana fikrini kendi sözlerinizle anlatın: en küçük bir özdeğer neden bir çarpım için bir eşitsizlik verir?
- Proje: bir ezgi kaydedin, spektrogramını kısa bir pencereyle ve uzun bir pencereyle hesaplayın ve her resmin neyi daha iyi gösterdiğini işaretleyin.
