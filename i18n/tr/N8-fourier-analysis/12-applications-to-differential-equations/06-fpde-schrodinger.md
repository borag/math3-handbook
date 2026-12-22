---
title: "Serbest Schrödinger denklemi"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/06-fpde-schrodinger.md
source_hash: "3329f589"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kuantum mekaniğinde $t$ anındaki bir parçacık karmaşık bir $u(\cdot, t)$ fonksiyonuyla betimlenir. Sabit bir çarpan farkıyla $|u(x, t)|^2$, onu $x$'te bulma olasılığının yoğunluğudur. Kuvvet yokken ve uygun birimlerde bu fonksiyon aşağıdaki denklemi sağlar; bu denkleme **serbest Schrödinger denklemi** (free Schrödinger equation) denir:
$$ i u_t + \Delta u = 0 . $$ {#eq:fpde-schrodinger}
@sec:fpde-examples kısmının tablosu gereğince çarpan $h_t(\xi) = e^{-4\pi^2 i t |\xi|^2}$'dir. Bu, ısı denkleminin $it$ sanal zamanındaki çarpanıdır. Şimdi $|h_t| = 1$'dir ve $t$ negatif olabilir.

::: theorem thm:fpde-schrodinger (Serbest Schrödinger denklemi) {lean="none: Mathlib has no Schrödinger equation for tempered distributions"}
$f \in \mathcal{S}'(\mathbb{R}^n)$ olsun.

1. $u'(t) = i \Delta u(t)$ ve $u(0) = f$ olan, her $[-T, T]$ aralığında sınırlı yalnızca bir $u(t) \in \mathcal{S}'(\mathbb{R}^n)$, $t \in \mathbb{R}$, ailesi vardır. Bu aile $u(t) = T_{h_t} f$'dir.
2. $f \in \mathcal{S}(\mathbb{R}^n)$ ise $u(t) \in \mathcal{S}(\mathbb{R}^n)$'dir ve $u$, @eq:fpde-schrodinger denkleminin $\mathbb{R}^n \times \mathbb{R}$ üzerinde her mertebeden türevleri olan bir çözümüdür.
3. $f \in H^s(\mathbb{R}^n)$ ise her $t$ için $\lVert u(t) \rVert_{H^s} = \lVert f \rVert_{H^s}$'dir. Özel olarak $f \in L^2(\mathbb{R}^n)$ için $\lVert u(t) \rVert_2 = \lVert f \rVert_2$'dir.
:::

::: proof
$h_t$'nin $\xi$'ye göre her türevi, $h_t$ ile $t$ ve $\xi$ cinsinden bir polinomun çarpımıdır. Demek ki $h_t$, $|t| \le T$ olan bütün $t$'ler için aynı sabitlerle, yavaş artan bir fonksiyondur ve $h_t \psi$'nin $\mathcal{S}(\mathbb{R}^n)$'de $t$'ye göre türevi $-4\pi^2 i |\xi|^2 h_t \psi$'dir. @thm:fpde-wave teoreminin ispatındaki gibi bu, varlığı ve 2. maddeyi verir.

Teklik için $u$ böyle bir aile, $\chi \in \mathcal{S}(\mathbb{R}^n)$ ve $\varphi_t = h_{-t} \chi$ olsun; o zaman $\varphi_t' = 4\pi^2 i |\xi|^2 \varphi_t$'dir. @lem:fpde-product gereğince $\hat u(t)(\varphi_t)$'nin türevi $\hat u(t)(-4\pi^2 i |\xi|^2 \varphi_t + \varphi_t') = 0$'dır. Demek ki $\hat u(t)(h_{-t} \chi) = \hat f(\chi)$'dir ve $\chi = h_t \psi$ almak $\hat u(t)(\psi) = \hat f(h_t \psi)$ verir.

Madde 3, @eq:tdis-sobolev içinde $|h_t \hat f| = |\hat f|$ ve aynı normla $H^0 = L^2$ olduğundan geçerlidir.
:::

$T_{h_{-t}}$ operatörü $T_{h_t}$'yi geri alır. Isı denklemi, @exr:fpde-backward alıştırmasının gösterdiği gibi, bu biçimde geri alınamaz.

## Çekirdek ve azalma

$\operatorname{Re} z > 0$ olan karmaşık bir $z$ zamanındaki ısı denklemi için şöyle olsun:
$$ g_z(x) = \frac{1}{(4\pi z)^{n/2}} \, e^{-|x|^2/(4z)} , \qquad (4\pi z)^{-n/2} = |4\pi z|^{-n/2} e^{-i n \arg(z)/2} , \quad |\arg z| < \frac\pi2 . $$

::: proposition prop:fpde-dispersion (Çekirdek ve dağılma sınırı) {lean="none: Mathlib has no Schrödinger kernel and no dispersive bound"}
$f \in L^1(\mathbb{R}^n)$ ve $t \ne 0$ olsun. @thm:fpde-schrodinger teoreminin $u(t)$ çözümü şu fonksiyondur:
$$ u(x, t) = \frac{1}{(4\pi i t)^{n/2}} \int_{\mathbb{R}^n} e^{i|x - y|^2/(4t)} \, f(y) \, dy , \qquad \frac{1}{(4\pi i t)^{n/2}} = \frac{e^{-i\pi n \operatorname{sgn}(t)/4}}{(4\pi|t|)^{n/2}} , $$ {#eq:fpde-schrodinger-kernel}
ve her $x$ için $|u(x, t)| \le (4\pi|t|)^{-n/2} \, \lVert f \rVert_1$'dir.
:::

::: proof
Plan, $g_z$'nin dönüşümünü karmaşık $z$ için bulmak ve $z = \varepsilon + it$'yi $it$'ye yakınsatmaktır.

$z > 0$ için @eq:fpde-heat-kernel gereğince $\hat g_z(\xi) = e^{-4\pi^2 z|\xi|^2}$'dir. Sabit bir $\xi$ için iki taraf da $\operatorname{Re} z > 0$'da $z$'ye göre holomorftur; sol taraf integral altında türev alınarak görülür. Demek ki orada çakışırlar (@thm:cif-identity).

$\varepsilon > 0$ ile $z = \varepsilon + it$ olsun. $g_z * f$ fonksiyonunun dönüşümü $e^{-4\pi^2 (\varepsilon + it)|\xi|^2} \hat f(\xi)$'dir. $\varepsilon \to 0$ iken bu, her $\xi$'de $h_t \hat f$'ye yakınsar ve büyüklüğü en çok $\lVert f \rVert_1$'dir. Demek ki baskın yakınsaklık gereğince $\mathcal{S}'(\mathbb{R}^n)$'de $h_t \hat f$'ye yakınsar ve $\mathcal{S}'(\mathbb{R}^n)$'de $g_z * f \to u(t)$ olur.

Şimdi $|e^{-|x|^2/(4z)}| = e^{-\varepsilon|x|^2/(4|z|^2)} \le 1$'dir, dolayısıyla $|g_z| \le (4\pi|z|)^{-n/2} \le (4\pi|t|)^{-n/2}$ olur. $\varepsilon \to 0$ iken $\arg z \to \frac\pi2 \operatorname{sgn}(t)$'dir. Baskın yakınsaklık gereğince $(g_z * f)(x)$, her $x$ için @eq:fpde-schrodinger-kernel eşitliğinin sağ tarafına yakınsar ve bu fonksiyonların hepsi en çok $(4\pi|t|)^{-n/2} \lVert f \rVert_1$'dir. Demek ki $\mathcal{S}'(\mathbb{R}^n)$'deki limit de bu fonksiyondur.
:::

Çekirdeğin mutlak değeri sabittir, dolayısıyla $L^1(\mathbb{R}^n)$'de değildir ve @thm:ftr-convolution ona uygulanmaz. $f \in L^1 \cap L^2$ için $\int |u|^2$ integrali sabittir ve $\sup |u|$, $|t|^{-n/2}$ gibi azalır. Demek ki çözüm yayılmak zorundadır. Farklı frekanslar farklı hızlarla ilerler ve buna *dağılma* denir.

## Bir dalga paketi

::: example ex:fpde-packet (Bir Gauss dalga paketi)
$n = 1$ ve $k \in \mathbb{R}$ ile $f(x) = e^{2\pi i k x} e^{-\pi x^2}$ olsun; o zaman $\hat f(\xi) = e^{-\pi(\xi - k)^2}$'dir. $h_t \hat f$'nin ters dönüşümünde $\xi = k + \eta$ ve $w = 1 + 4\pi i t$ alın:
$$ u(x, t) = e^{2\pi i k x - 4\pi^2 i k^2 t} \int e^{-\pi w \eta^2 + 2\pi i \eta (x - 4\pi k t)} \, d\eta = e^{2\pi i k x - 4\pi^2 i k^2 t} \, \frac{1}{\sqrt w} \, e^{-\pi(x - 4\pi k t)^2 / w} . $$
Burada $\sqrt w$'nin gerçek kısmı pozitiftir ve $z = \frac{w}{4\pi}$ ile $g_z$'nin dönüşümünü kullandık. $|w|^2 = 1 + 16\pi^2 t^2$ ve $\operatorname{Re} \frac1w = |w|^{-2}$ olduğundan şunu elde ederiz:
$$ |u(x, t)|^2 = \frac{1}{\sqrt{1 + 16\pi^2 t^2}} \, \exp\Big( -\frac{2\pi (x - 4\pi k t)^2}{1 + 16\pi^2 t^2} \Big) . $$
Merkez $4\pi k$ hızıyla hareket eder ve genişlik $\sqrt{1 + 16\pi^2 t^2}$ katına çıkar. $|u|^2$'nin altındaki alan her zaman $\frac{1}{\sqrt2}$'dir (@fig:fpde-schrodinger).
:::

::: figure fig:fpde-schrodinger {fig=n8-fpde-schrodinger width=0.9}
$k = 1$ olan dalga paketinin $t = 0$, $0.1$ ve $0.25$'teki $|u(x, t)|^2$ yoğunluğu. Merkezler $0$, $1.257$ ve $3.142$, yükseklikler ise $1$, $0.623$ ve $0.303$'tür. Kesikli eğri $u(x, 0)$'ın gerçek kısmıdır.
:::

::: algorithm alg:fpde-schrodinger (Büyük bir aralıkta serbest Schrödinger denklemi)
1. girdi: @alg:fpde-heat içindeki gibi $[-\frac L2, \frac L2)$ üzerinde karmaşık $f_j$ örnekleri ve bir $t$ zamanı
2. $c \leftarrow$ $f$'nin hızlı dönüşümü
3. $\xi$ frekanslı her $k$ için: $c_k \leftarrow e^{-4\pi^2 i t \xi^2} c_k$
4. $c$'nin hızlı ters dönüşümünü döndürün ve $L^2$ normunu $f$'ninkiyle karşılaştırın
:::

```go file=examples/N8/pde/pde.go region=schrodinger
c := Forward(f)
for k := range c {
    xi := Freq(k, len(c), length)
    c[k] *= cmplx.Exp(complex(0, -4*math.Pi*math.Pi*t*xi*xi))
}
u := Backward(c)
```

Testlerimizde paketin $\big( \frac LN \sum_j |u_j|^2 \big)^{1/2} = 2^{-1/4}$ normu $12$ basamağa kadar sabit kalır.

::: check chk:fpde-schrodinger
1. Doğru üzerinde $f(x) = e^{2\pi i k x}$ olsun; bu, $\mathcal{S}'(\mathbb{R})$'de bir fonksiyondur. $u(x, t)$'yi ve hızını bulun. Paketin hızıyla karşılaştırın.
2. $u$, @eq:fpde-schrodinger denklemini çözsün. $\overline{u(x, -t)}$ hangi denklemi çözer?
3. Bir $f \in \mathcal{S}(\mathbb{R}^n)$, $f \ne 0$ için çözüm, $t \to \infty$ iken $L^2$'de $0$'a yakınsayabilir mi?
:::
