---
title: "Heisenberg eşitsizliği"
source: content/N8-fourier-analysis/11-uncertainty/02-uncp-heisenberg.md
source_hash: "d22aa868"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \in L^2(\mathbb{R})$, $f \ne 0$ için $\frac{|f|^2}{\lVert f \rVert^2}$ fonksiyonu bir olasılık yoğunluğudur. Ortalaması $f$'nin nerede olduğunu, standart sapması ise $f$'nin oradan ne kadar uzağa yayıldığını söyler.

::: definition def:uncp-spread (Ortalama ve yayılım)
$f \in L^2(\mathbb{R})$, $f \ne 0$ ve $xf \in L^2(\mathbb{R})$ olsun. $f$'nin ortalaması ve yayılımı şunlardır:
$$ \mu(f) = \frac{1}{\lVert f \rVert^2} \int_{\mathbb{R}} x \, |f(x)|^2 \, dx , \qquad \Delta(f) = \frac{\lVert (x - \mu(f)) f \rVert}{\lVert f \rVert} . $$ {#eq:uncp-spread}
$xf \notin L^2(\mathbb{R})$ ise $\Delta(f) = \infty$ alırız.
:::

::: lean def:uncp-spread
:::

Birinci integral Cauchy-Schwarz eşitsizliği gereğince yakınsar. $f$'nin bir ötelemesi $\mu(f)$'yi değiştirir, ama $\Delta(f)$'yi değiştirmez; bir $e^{2\pi i \eta x}$ çarpanı ise ikisini de değiştirmez.

## Schwartz fonksiyonları için eşitsizlik

$f \in \mathcal{S}(\mathbb{R})$ olsun. $|f|^2 = \overline f f$'nin türevi $2 \operatorname{Re}(\overline f f')$'dür. Kısmi integrasyon şunu verir:
$$ \lVert f \rVert^2 = \int_{\mathbb{R}} |f(x)|^2 \, dx = -2 \operatorname{Re} \int_{\mathbb{R}} x \, \overline{f(x)} \, f'(x) \, dx \le 2 \, \lVert xf \rVert \, \lVert f' \rVert . $$ {#eq:uncp-parts}
$f'$'nün dönüşümü $2\pi i \xi \hat f$'dir (@prop:ftr-derivative), dolayısıyla Plancherel teoremi gereğince $\lVert f' \rVert = 2\pi \lVert \xi \hat f \rVert$ olur. Demek ki $\lVert f \rVert^2 \le 4\pi \lVert xf \rVert \lVert \xi \hat f \rVert$'dir. Bunu $L^2(\mathbb{R})$'ye genişletmek için, yalnızca $\xi \hat f \in L^2(\mathbb{R})$ varsayımı altında $f$'nin bir türevine ihtiyacımız vardır.

::: lemma lem:uncp-derivative (L²'de türev) {lean="none: Mathlib has no weak derivative in L2 by the transform"}
$f \in L^2(\mathbb{R})$ ve $\xi \hat f \in L^2(\mathbb{R})$ olsun. $g \in L^2(\mathbb{R})$, $\hat g = 2\pi i \xi \hat f$ olan fonksiyon olsun. $f$, bir sıfır kümesi üzerinde değiştirildikten sonra süreklidir ve her $a < b$ için $f(b) - f(a) = \int_a^b g(x) \, dx$ olur.
:::

::: proof
$\frac{1}{1 + |\xi|}$ ve $(1 + |\xi|) |\hat f|$ için Cauchy-Schwarz eşitsizliği gereğince $\hat f$ integrallenebilirdir. Demek ki, @thm:plch-plancherel teoreminin iki maddesi gereğince $f$, hemen her yerde $\hat f$'nin integralle verilen ters dönüşümüdür ve bu ters dönüşüm süreklidir. $f$'yi bu fonksiyon olarak alırız. $e^{2\pi i b \xi} - e^{2\pi i a \xi} = 2\pi i \xi \int_a^b e^{2\pi i x \xi} \, dx$ ve son integral $\mathbf{1}_{[a, b]}$'nin dönüşümünün eşleniği olduğundan şu geçerlidir:
$$ f(b) - f(a) = \int_{\mathbb{R}} \overline{\widehat{\mathbf{1}_{[a, b]}}(\xi)} \; 2\pi i \xi \hat f(\xi) \, d\xi = \langle \widehat{\mathbf{1}_{[a, b]}}, \hat g \rangle = \langle \mathbf{1}_{[a, b]}, g \rangle = \int_a^b g(x) \, dx , $$
burada @thm:plch-plancherel teoreminin 1. maddesini kullandık.
:::

Demek ki $f$, her sınırlı aralık üzerinde $g$'nin integralidir ve gerçek ve sanal kısımları mutlak süreklidir (@thm:ldiff-ftc).

::: theorem thm:uncp-heisenberg (Heisenberg eşitsizliği) {lean="none: Mathlib has no Heisenberg uncertainty inequality"}
$f \in L^2(\mathbb{R})$ ve $f \ne 0$ olsun. O zaman şu geçerlidir:
$$ \lVert f \rVert^2 \le 4\pi \, \lVert xf \rVert \, \lVert \xi \hat f \rVert , $$ {#eq:uncp-heisenberg}
burada sağdaki bir çarpan, fonksiyonu $L^2(\mathbb{R})$'de değilse $\infty$'dur. Ayrıca şu geçerlidir:
$$ \Delta(f) \, \Delta(\hat f) \ge \frac{1}{4\pi} . $$ {#eq:uncp-heisenberg-spread}
:::

::: proof
$[-R, R]$ üzerinde kısmi integrasyon yapar, sınır terimlerinin $0$'a yakınsadığını gösterir, sonra ikinci biçimi elde etmek için öteler ve modüle ederiz.

@eq:uncp-heisenberg içindeki çarpanların hiçbiri $0$ değildir, çünkü hemen her yerde $xf = 0$ yalnızca $f = 0$ için olur ve @thm:plch-plancherel gereğince $\hat f \ne 0$'dır. Demek ki çarpanlardan biri $\infty$ ise eşitsizlik geçerlidir. İkisi de sonlu olsun ve $f$ ile $g$'yi @lem:uncp-derivative lemmasındaki gibi alın. $[-R, R]$ üzerinde mutlak sürekli fonksiyonların bir çarpımı mutlak süreklidir. Demek ki $x|f|^2$, $|f|^2 + 2x \operatorname{Re}(\overline f g)$ türevinin integralidir (@thm:ldiff-ftc) ve şu geçerlidir:
$$ R \big( |f(R)|^2 + |f(-R)|^2 \big) = \int_{-R}^{R} |f|^2 \, dx + 2 \operatorname{Re} \int_{-R}^R x \, \overline{f} \, g \, dx . $$ {#eq:uncp-boundary}
$f$, $xf$ ve $g$, $L^2(\mathbb{R})$'de olduğundan $|f|^2$ ve $x \overline f g$ fonksiyonları integrallenebilirdir. Demek ki sağ tarafın $R \to \infty$ iken bir $L$ limiti vardır ve sol taraf nedeniyle $L \ge 0$'dır. $L > 0$ ise bütün büyük $R$'ler için $|f(R)|^2 + |f(-R)|^2 \ge \frac{L}{2R}$ olur. Bu, $|f|^2$'nin integrallenebilirliğiyle çelişir. Demek ki $L = 0$'dır ve şunu elde ederiz:
$$ \lVert f \rVert^2 = -2 \operatorname{Re} \langle xf, g \rangle \le 2 \, \lVert xf \rVert \, \lVert g \rVert = 4\pi \, \lVert xf \rVert \, \lVert \xi \hat f \rVert . $$ {#eq:uncp-cs}

İkinci biçim için iki yayılımın da sonlu olduğunu varsayabiliriz. $h = \mu(f)$, $\eta = \mu(\hat f)$ ve $k(x) = e^{-2\pi i \eta x} f(x + h)$ olsun. Süreklilikle $L^2(\mathbb{R})$'ye genişletilen @prop:ftr-rules gereğince $|\hat k(\xi)| = |\hat f(\xi + \eta)|$'dır. Demek ki $\lVert k \rVert = \lVert f \rVert$, $\lVert xk \rVert = \Delta(f) \lVert f \rVert$ ve $\lVert \xi \hat k \rVert = \Delta(\hat f) \lVert f \rVert$ olur. Şimdi @eq:uncp-heisenberg eşitsizliğini $k$'ye uygulayın.
:::

@eq:uncp-heisenberg-spread eşitsizliğine **Heisenberg belirsizlik ilkesi** (Heisenberg uncertainty principle) denir. Kuantum mekaniğinde $|f|^2$ bir parçacığın konumunun yoğunluğudur, $|\hat f|^2$ ise $h$ Planck sabiti olmak üzere parçacığın $p = h\xi$ momentumunun yoğunluğunu verir. Orada bu ilke, konumun ve momentumun standart sapmalarının çarpımının en az $\frac{h}{4\pi}$ olduğunu söyler.

::: proposition prop:uncp-equality (Eşitlik durumu) {lean="none: Mathlib has no Heisenberg inequality and no case of equality"}
$f \in L^2(\mathbb{R})$ ve $f \ne 0$ olsun.

1. @eq:uncp-heisenberg içinde eşitlik ancak ve ancak $a > 0$ ve $c \ne 0$ olmak üzere hemen her yerde $f(x) = c \, e^{-\pi a x^2}$ ise sağlanır.
2. @eq:uncp-heisenberg-spread içinde eşitlik ancak ve ancak $a > 0$, $h, \eta \in \mathbb{R}$ ve $c \ne 0$ olmak üzere hemen her yerde $f(x) = c \, e^{2\pi i \eta x} e^{-\pi a (x - h)^2}$ ise sağlanır.
:::

::: proof
@eq:uncp-heisenberg içinde eşitlik sağlansın. İki çarpan da sonludur ve @eq:uncp-cs bir eşitliktir. Demek ki Cauchy-Schwarz eşitsizliği, iç çarpımı negatif olan bir eşitliktir ve bir $\lambda > 0$ sabiti için $g = -\lambda x f$'dir. O zaman $g$ süreklidir. @lem:uncp-derivative gereğince $f$ türevlenebilirdir ve $f' = -\lambda x f$'dir, dolayısıyla $(f e^{\lambda x^2 / 2})' = 0$ olur. Demek ki $f = c \, e^{-\lambda x^2/2}$ ve $a = \frac{\lambda}{2\pi}$'dir.

Tersine, $f(x) = e^{-\pi a x^2}$ olsun. O zaman $|f|^2 = e^{-2\pi a x^2}$, varyansı $\frac{1}{4\pi a}$ olan normal yoğunluğun bir katıdır, dolayısıyla $\lVert xf \rVert^2 = \frac{1}{4\pi a} \lVert f \rVert^2$ olur. Dönüşüm $e^{-\pi \xi^2 / a}$'nın bir katıdır, dolayısıyla $\lVert \xi \hat f \rVert^2 = \frac{a}{4\pi} \lVert f \rVert^2$ olur. Köklerin çarpımı $\frac{1}{4\pi} \lVert f \rVert^2$'dir.

Madde 2, @thm:uncp-heisenberg teoreminin ispatındaki $k$ fonksiyonu için 1. maddeden çıkar. Karşıt için, taşınmış Gauss fonksiyonunun ortalamalarının $h$ ve $\eta$ olduğuna, dolayısıyla $k$'sinin $e^{-\pi a x^2}$'nin bir katı olduğuna dikkat edin.
:::

Demek ki taşınmış bir Gauss fonksiyonu ikinci biçimde eşitliği sağlar, ama birinci biçimde sağlamaz.

## Örnekler ve hesap

::: example ex:uncp-exponential (İki yanlı üstel fonksiyon)
$f(x) = e^{-|x|}$ olsun. O zaman $\lVert f \rVert^2 = 1$ ve $\lVert xf \rVert^2 = 2 \int_0^\infty x^2 e^{-2x} \, dx = \frac12$'dir. @ex:ftr-four gereğince $\xi \hat f(\xi) = \frac{2\xi}{1 + 4\pi^2\xi^2}$, $L^2(\mathbb{R})$'dedir. Demek ki @lem:uncp-derivative, $g(x) = -\operatorname{sgn}(x) e^{-|x|}$ ile uygulanır ve $2\pi \lVert \xi \hat f \rVert = \lVert g \rVert = 1$ olur. İki ortalama da $0$'dır ve şu geçerlidir:
$$ \Delta(f) \, \Delta(\hat f) = \frac{1}{\sqrt2} \cdot \frac{1}{2\pi} = \frac{\sqrt2}{4\pi} = 0.1125395 . $$
Bu, $\frac{1}{4\pi} = 0.0795775$ sınırının $\sqrt2$ katıdır. @fig:uncp-heisenberg içindeki resim yayılımları, $x$ ve $\xi$ düzleminde kutular olarak gösteriyor.
:::

::: figure fig:uncp-heisenberg {fig=n8-uncp-heisenberg width=0.9}
$[-\Delta(f), \Delta(f)] \times [-\Delta(\hat f), \Delta(\hat f)]$ kutuları. Solda: $e^{-\pi x^2}$ (dolu) ve $e^{-\pi x^2/4}$ (kesikli çizgi) için; ikisinin de alanı en küçük değer olan $\frac1\pi = 0.3183$'tür. Sağda: $e^{-|x|}$ için, alanı $\frac{\sqrt2}{\pi} = 0.4502$ olan kutu ve en küçük alanlı kutuların köşelerinin üzerinde bulunduğu eğri.
:::

$\mathbf{1}_{[-1/2, 1/2]}$ kutusu için $\Delta(f) = \frac{1}{\sqrt{12}}$'dir. Ama $|\xi \hat f(\xi)| = \frac{|\sin \pi \xi|}{\pi}$'nin karesi integrallenebilir değildir, dolayısıyla $\Delta(\hat f) = \infty$ olur. Bir sıçramanın bedeli, frekansların sonsuz bir yayılımıdır.

$f$'nin bir köşesi olduğunda $\lVert \xi \hat f \rVert$'nin integrali yavaş yakınsar. Algoritma bunun yerine $\lVert f' \rVert = 2\pi \lVert \xi \hat f \rVert$ eşitliğini ve fark bölümlerini kullanır.

::: algorithm alg:uncp-spreads (Sayısal integralle iki yayılım)
1. girdi: iki ortalaması da $0$ olan ve $[-R, R]$ dışında küçük olan $f$ ve bir $N$ sayısı
2. $j = 0, \dots, N$ için $h = \frac{2R}{N}$, $x_j = -R + jh$ ve $y_j = f(x_j)$ alın
3. $n_0 = h \sum_j |y_j|^2$ ve $n_1 = h \sum_j x_j^2 |y_j|^2$ alın
4. $n_2 = \frac1h \sum_{j < N} |y_{j+1} - y_j|^2$ alın
5. $\sqrt{n_1 / n_0}$ ve $\frac{1}{2\pi} \sqrt{n_2 / n_0}$ döndürün
:::

```go file=examples/N8/uncertainty/uncertainty.go region=spreads
h := 2 * r / float64(n)
var n0, n1, n2 float64
for j := 0; j <= n; j++ {
    x := -r + float64(j)*h
    y := f(x)
    n0 += h * y * y
    n1 += h * x * x * y * y
    if j < n {
        d := f(x+h) - y
        n2 += d * d / h
    }
}
return math.Sqrt(n1 / n0), math.Sqrt(n2/n0) / (2 * math.Pi)
```

$R = 20$ ve $N = 100\,000$ ile çarpımlar Gauss fonksiyonu için $0.0795775$, $e^{-|x|}$ için $0.1125395$'tir. Kutu için ikinci çıktı sınırsız büyür: $h = 10^{-2}$ için $2.2508$, $h = 10^{-4}$ için $22.508$'dir.

::: check chk:uncp-heisenberg
1. $f(x)$ yerine $f(2x)$ konunca $\Delta(f)$ ve $\Delta(\hat f)$ nasıl değişir?
2. $f(x) = e^{-\pi x^2}$ için $\Delta(f)$ ve $\Delta(\hat f)$'yi bulun.
3. $\lVert xf \rVert \le \frac{1}{10} \lVert f \rVert$ ve $\lVert \xi \hat f \rVert \le \frac12 \lVert f \rVert$ olan bir $f \ne 0$ neden yoktur?
:::
