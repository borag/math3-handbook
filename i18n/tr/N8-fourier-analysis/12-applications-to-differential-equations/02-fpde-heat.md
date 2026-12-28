---
title: "Bütün uzayda ısı denklemi"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/02-fpde-heat.md
source_hash: "94c4a4ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ üzerinde $t > 0$ için $u_t = \Delta u$ denklemini, $t = 0$'da $u = f$ ile çözeriz. Tablodaki çarpan, @eq:ftr-gauss-kernel içindeki Gauss fonksiyonunun $\delta = 4\pi t$ ile dönüşümüdür.

::: definition def:fpde-heat-kernel (Isı çekirdeği)
$\mathbb{R}^n$ üzerindeki şu fonksiyon ailesine **ısı çekirdeği** (heat kernel) denir:
$$ K_t(x) = \frac{1}{(4\pi t)^{n/2}} \, e^{-|x|^2/(4t)} , \qquad t > 0 , \qquad \text{burada } \hat K_t(\xi) = e^{-4\pi^2 t |\xi|^2} . $$ {#eq:fpde-heat-kernel}
:::

::: lean def:fpde-heat-kernel
:::

::: proposition prop:fpde-heat-good-kernel (Isı çekirdeği iyi bir çekirdektir) {lean="none: this library has only that the heat kernel is positive with integral `1`, not that its mass moves to `0`"}
1. Her $t > 0$ için $K_t > 0$ ve $\int_{\mathbb{R}^n} K_t = 1$'dir.
2. Her $\delta > 0$ için, $t \to 0$ iken $\int_{|x| \ge \delta} K_t(x) \, dx \to 0$ olur.
3. $s, t > 0$ için $K_s * K_t = K_{s + t}$'dir.
4. $x$ ve $t > 0$'ın bir fonksiyonu olarak $K_t$'nin her mertebeden türevleri vardır ve $\partial_t K_t = \Delta K_t$'dir.
:::

::: proof
İntegral $\hat K_t(0) = 1$'dir. 2\. maddede $x = \sqrt t \, z$ değişken değişikliği, integrallenebilir bir fonksiyonun kuyruğu olan $\int_{|z| \ge \delta/\sqrt t} K_1(z) \, dz$'yi verir. 3\. madde için, @thm:ftr-convolution gereğince iki tarafın da dönüşümü $e^{-4\pi^2 (s + t) |\xi|^2}$'dir ve iki taraf da süreklidir, dolayısıyla @cor:ftr-injective her yerde eşitlik verir. 4\. madde için $\partial_j^2 K_t = \big( \frac{x_j^2}{4t^2} - \frac{1}{2t} \big) K_t$'dir ve $j$ üzerinden toplam $\big( \frac{|x|^2}{4t^2} - \frac{n}{2t} \big) K_t = \partial_t K_t$'dir.
:::

@fig:fpde-heat içindeki resim doğru üzerindeki çekirdeği gösteriyor. Genişlik $\sqrt t$ gibi büyür.

::: figure fig:fpde-heat {fig=n8-fpde-heat width=0.8}
$t = 0.01$, $0.1$ ve $1$ anlarında $\mathbb{R}$ üzerindeki ısı çekirdeği. $0$'daki yükseklikler $2.821$, $0.892$ ve $0.282$, her alan ise $1$'dir.
:::

Sıradaki lemma @prop:lsp-mollify önermesini kompakt desteği olmayan çekirdeklere genişletir. Burada $K = K_1$ ve $\varepsilon = \sqrt t$ ile işe yarar, çünkü $K_t(x) = \varepsilon^{-n} K_1(x/\varepsilon)$'dur.

::: lemma lem:fpde-means (Pozitif bir çekirdekle ortalamalar) {lean="none: Mathlib has no Lp and uniform convergence of means with a general positive kernel"}
$\mathbb{R}^n$ üzerinde $K \ge 0$ ve $\int K = 1$ olsun ve $\varepsilon > 0$ için $K_\varepsilon(x) = \varepsilon^{-n} K(x/\varepsilon)$ olsun.

1. $1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ olsun. O zaman $\lVert K_\varepsilon * f \rVert_p \le \lVert f \rVert_p$'dir ve $\varepsilon \to 0$ iken $L^p$'de $K_\varepsilon * f \to f$ olur.
2. $f$ sınırlı ve ölçülebilir olsun. O zaman $|K_\varepsilon * f| \le \sup |f|$'dir. $f$, $x_0$'da sürekli ise $(x, \varepsilon) \to (x_0, 0)$ iken $(K_\varepsilon * f)(x) \to f(x_0)$ olur. $f$ düzgün sürekli ise $K_\varepsilon * f \to f$ yakınsaması düzgündür.
:::

::: proof
Madde 1. Sınır, Young eşitsizliğidir. $y = \varepsilon z$ ile $(K_\varepsilon * f)(x) - f(x) = \int K(z) \big( f(x - \varepsilon z) - f(x) \big) \, dz$ elde ederiz. Burada $K(z) \, dz$ bir olasılık ölçüsüdür, dolayısıyla Jensen eşitsizliği ve Tonelli teoremi gereğince $\lVert K_\varepsilon * f - f \rVert_p^p$ en çok $\int K(z) \, \lVert f(\cdot - \varepsilon z) - f \rVert_p^p \, dz$'dir. Her $z$ için norm $0$'a yakınsar (@prop:lsp-translation) ve $p$. kuvveti en çok $2^p \lVert f \rVert_p^p$'dir. Baskın yakınsaklık ispatı bitirir.

Madde 2. $|(K_\varepsilon * f)(x) - f(x_0)| \le \int K(z) \, |f(x - \varepsilon z) - f(x_0)| \, dz$'dir. İntegrali alınan fonksiyon en çok $2 \sup |f| \, K(z)$'dir ve her $z$ için, $(x, \varepsilon) \to (x_0, 0)$ iken $0$'a yakınsar. Baskın yakınsaklık her dizi boyunca uygulanır. $f$ düzgün sürekli ise $\sup_x |f(x - \varepsilon z) - f(x)|$ her $z$ için $0$'a yakınsar ve aynı akıl yürütme düzgün yakınsama iddiasını verir.
:::

## Çözüm

$f \in \mathcal{S}'(\mathbb{R}^n)$ için $K_t * f$ evrişimi, Bölüm 8'in $x \mapsto f(K_t(x - \cdot))$ fonksiyonudur. $f \in L^p$ ise $\int K_t(x - y) f(y) \, dy$ integralidir.

::: theorem thm:fpde-heat (Bütün uzayda ısı denklemi) {lean="none: Mathlib has no heat equation and no convolution of a tempered distribution with the heat kernel"}
$f \in \mathcal{S}'(\mathbb{R}^n)$ ve $t > 0$ için $u(\cdot, t) = K_t * f$ olsun.

1. $u$ fonksiyonunun $\mathbb{R}^n \times (0, \infty)$ üzerinde her mertebeden türevleri vardır, $u_t = \Delta u$'dur ve $u(\cdot, t)$'nin dönüşümü $e^{-4\pi^2 t |\xi|^2} \hat f$'dir.
2. $t \to 0$ iken $\mathcal{S}'(\mathbb{R}^n)$'de $u(\cdot, t) \to f$ olur. $f \in \mathcal{S}(\mathbb{R}^n)$ ise $\mathcal{S}(\mathbb{R}^n)$'de $u(\cdot, t) \to f$ olur.
3. $1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ ise $\lVert u(\cdot, t) \rVert_p \le \lVert f \rVert_p$'dir ve $L^p$'de $u(\cdot, t) \to f$ olur.
4. $f \in L^\infty(\mathbb{R}^n)$ ise $|u| \le \lVert f \rVert_\infty$'dur ve $f$'nin sürekli olduğu her $x_0$ noktasında, $(x, t) \to (x_0, 0)$ iken $u(x, t) \to f(x_0)$ olur. $f$ sınırlı ve düzgün sürekli ise $u(\cdot, t) \to f$ yakınsaması düzgündür.
:::

::: proof
Plan, 1. maddede bütün türevleri çekirdeğe taşımak, 2. maddeyi frekanslar tarafında ispatlamak ve 3 ve 4. maddeleri lemmadan almaktır.

Madde 1. $k(x, t; y) = K_t(x - y)$ olsun. $k$'nin $x$, $t$ ve $y$'ye göre her türevi, $x - y$ ve $\frac1t$'nin kuvvetleri cinsinden bir polinom ile $k$'nin çarpımıdır. Demek ki kompakt bir $M \subset \mathbb{R}^n \times (0, \infty)$ kümesindeki $(x, t)$ için bu türev, her $m$ için, en çok $C_m (1 + |y|)^{-m}$'dir. Taylor formülü gereğince $k$'nin $x_j$'ye ve $t$'ye göre fark bölümleri, $y$'nin fonksiyonları olarak, $\mathcal{S}(\mathbb{R}^n)$'de türevlere yakınsar. $f$ fonksiyoneli $\mathcal{S}(\mathbb{R}^n)$ üzerinde süreklidir. Demek ki $u(x, t) = f(k(x, t; \cdot))$'nin kısmi türevleri $f(\partial_{x_j} k)$ ve $f(\partial_t k)$'dir. Aynı adım bunlara da uygulanır, dolayısıyla $u$'nun her mertebeden türevleri vardır. Özel olarak $u_t - \Delta u = f(\partial_t k - \Delta_x k) = 0$'dır. Dönüşüm, @prop:tdis-rules önermesinin 3. maddesidir.

Madde 2. $\psi \in \mathcal{S}(\mathbb{R}^n)$ olsun. $\mathcal{S}(\mathbb{R}^n)$'de $\hat K_t \psi \to \psi$ olduğunu iddia ediyoruz. $0 < t \le 1$ için $|\hat K_t(\xi) - 1| \le 4\pi^2 t |\xi|^2$'dir. $\hat K_t$'nin mertebesi en az $1$ olan her türevi, $t \, \hat K_t$ ile $t$ ve $\xi$ cinsinden bir polinomun çarpımıdır. Demek ki $\hat K_t - 1$'in bütün türevleri, bir sabit çarpan farkıyla, en çok $t$ ile $1 + |\xi|$'nin bir kuvvetinin çarpımıdır ve Leibniz kuralı iddiayı verir. $f \in \mathcal{S}(\mathbb{R}^n)$ için bu, $\mathcal{S}(\mathbb{R}^n)$'de $\hat u(\cdot, t) = \hat K_t \hat f \to \hat f$ verir ve ters dönüşüm orada süreklidir (@thm:ftr-inversion teoreminin 1. maddesi). $f \in \mathcal{S}'(\mathbb{R}^n)$ için $(\hat K_t \hat f)(\psi) = \hat f(\hat K_t \psi) \to \hat f(\psi)$ verir ve @thm:tdis-isomorphism uygulanır.

3 ve 4. maddeler, $K = K_1$ ve $\varepsilon = \sqrt t$ ile @lem:fpde-means lemmasıdır. $f$'yi bir sıfır kümesi üzerinde değiştirmek $K_t * f$'yi değiştirmez, dolayısıyla $\sup |f|$ yerine $\lVert f \rVert_\infty$ konabilir.
:::

Madde 3, $p = \infty$ için bozulur. Her $u(\cdot, t)$ süreklidir ve sürekli fonksiyonların düzgün bir limiti süreklidir. Demek ki $[-1, 1]$'in gösterge fonksiyonu, kendi $u(\cdot, t)$'lerinin $L^\infty$'daki limiti değildir.

::: corollary cor:fpde-heat-smoothing (Yumuşatma) {lean="none: Mathlib has no convolution of a tempered distribution with the heat kernel"}
$t > 0$ olsun.

1. Her $f \in \mathcal{S}'(\mathbb{R}^n)$ için $K_t * f$, her mertebeden türevleri olan yavaş artan bir fonksiyondur.
2. $1 \le p \le \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ ise her $x$ için $|(K_t * f)(x)| \le (4\pi t)^{-n/(2p)} \lVert f \rVert_p$'dir.
3. $f \ge 0$ sınırlı ya da integrallenebilir ise ve “hemen her yerde $f = 0$” doğru değilse, her $x$ için $(K_t * f)(x) > 0$'dır.
:::

::: proof
Madde 1, @prop:tdis-convolution-smooth önermesidir. 2\. madde için $q$, $p$'nin eşlenik üssü olsun. $q < \infty$ ise $\int K_t^q \le (\sup K_t)^{q - 1} \int K_t = (4\pi t)^{-n(q - 1)/2}$'dir. Demek ki $q = \infty$ için de $\lVert K_t \rVert_q \le (4\pi t)^{-n/(2p)}$'dir ve Hölder eşitsizliği ispatı bitirir. 3\. maddede integrali alınan $K_t(x - y) f(y)$ fonksiyonu, ölçüsü pozitif olan bir küme üzerinde pozitiftir.
:::

::: example ex:fpde-heat-box (Sıcak bir doğru parçası)
Doğru üzerinde $f = \mathbf{1}_{[-1, 1]}$ olsun. O zaman şu geçerlidir:
$$ u(x, t) = \int_{-1}^{1} K_t(x - y) \, dy = \frac{1}{\sqrt \pi} \int_{(x - 1)/(2\sqrt t)}^{(x + 1)/(2\sqrt t)} e^{-s^2} \, ds . $$
$x = 1$ kenarında $t \to 0$ için limit, iki yanın ortalaması olan $\frac12$'dir. Merkezde $u(0, 0.1) = 0.975$ ve $u(0, 1) = 0.520$'dir. $x = 3$ ve $t = 0.01$'de sıcaklık yaklaşık $10^{-45}$'tir, ama $0$ değildir: ısının bir en büyük hızı yoktur. @fig:fpde-heat-solution içindeki resim eğrileri gösteriyor.
:::

::: figure fig:fpde-heat-solution {fig=n8-fpde-heat-solution width=0.8}
$[-1, 1]$'in gösterge fonksiyonu olarak başlayan (ince çizgi) sıcaklığın $t = 0.01$, $0.1$ ve $1$'deki hâli. $x = 0$'daki değerler $1.000$, $0.975$ ve $0.520$'dir. Bütün eğrilerin alanı $2$'dir.
:::

## Teklik

::: proposition prop:fpde-heat-uniqueness (Polinom hızıyla büyüme için teklik) {lean="none: Mathlib has no heat equation and no uniqueness for it"}
$T > 0$ ve $u$, $\mathbb{R}^n \times [0, T]$ üzerinde sürekli olsun. $u_t$ ve $u$'nun $x$'e göre mertebesi en çok $2$ olan türevleri $\mathbb{R}^n \times (0, T)$ üzerinde sürekli olsun ve orada $u_t = \Delta u$ olsun. Şunu varsayalım:
$$ |u(x, t)| \le C (1 + |x|)^N \qquad \text{şunların hepsi için: } x \in \mathbb{R}^n , \ 0 \le t \le T . $$ {#eq:fpde-growth}
O zaman $f = u(\cdot, 0)$ olmak üzere $0 < t \le T$ için $u(\cdot, t) = K_t * f$'dir.
:::

::: proof
Plan, dönüşümlere geçmek ve onları geriye doğru işleyen bir çözümle test etmektir.

$u(t)$, $\psi \mapsto \int u(x, t) \psi(x) \, dx$ ılımlı distribüsyonu olsun. @eq:fpde-growth gereğince bunlar $[0, T]$ üzerinde sınırlı bir aile oluşturur ve $t \mapsto u(t)(\psi)$ baskın yakınsaklık gereğince süreklidir.

Önce $\psi \in C_c^\infty(\mathbb{R}^n)$ olsun. $0 < t < T$ için integral altında türev alır ve kısmi integrasyon yaparız: $\frac{d}{dt} u(t)(\psi) = \int \Delta u \, \psi \, dx = u(t)(\Delta \psi)$. Demek ki $0 \le t \le T$ için $u(t)(\psi) = u(0)(\psi) + \int_0^t u(s)(\Delta \psi) \, ds$ olur. İki taraf da bir sabit ile bir $q_m(\psi)$'nin çarpımıyla sınırlıdır ve $C_c^\infty(\mathbb{R}^n)$, $\mathcal{S}(\mathbb{R}^n)$'de yoğundur (@lem:tdis-dense). Demek ki formül her $\psi \in \mathcal{S}(\mathbb{R}^n)$ için geçerlidir, türev için olan formül de öyledir. Dönüşümler için bu, $\hat u'(t) = -4\pi^2 |\xi|^2 \, \hat u(t)$ olduğunu söyler.

Şimdi $\chi \in C_c^\infty(\mathbb{R}^n)$ ve $\varphi_t = e^{4\pi^2 t |\xi|^2} \chi$ olsun. Çarpan hızlı büyür, ama $\chi$'nin desteği kompakttır, dolayısıyla $\varphi_t \in C_c^\infty(\mathbb{R}^n)$ ve $\varphi_t' = 4\pi^2 |\xi|^2 \varphi_t$'dir. @lem:fpde-product gereğince $\hat u(t)(\varphi_t)$'nin $(0, T)$ üzerindeki türevi $\hat u(t)(-4\pi^2 |\xi|^2 \varphi_t + \varphi_t') = 0$'dır. Bu fonksiyon $0$ ve $T$'de de süreklidir: aile sınırlı olduğundan, $\hat u(t)(\varphi_t - \varphi_s) + (\hat u(t) - \hat u(s))(\varphi_s)$ içindeki iki terim de $t \to s$ iken $0$'a yakınsar. Demek ki $\hat u(t)(\varphi_t) = \hat f(\chi)$'dir. Verilmiş bir $t$ için her $\theta \in C_c^\infty(\mathbb{R}^n)$, $\chi = e^{-4\pi^2 t |\xi|^2} \theta$ seçimi için $\varphi_t$'dir. Demek ki $C_c^\infty(\mathbb{R}^n)$ üzerinde ve yoğunluk gereğince $\mathcal{S}(\mathbb{R}^n)$ üzerinde $\hat u(t) = e^{-4\pi^2 t |\xi|^2} \hat f$ olur. Demek ki distribüsyon olarak $u(\cdot, t) = K_t * f$'dir. İkisi de sürekli fonksiyondur, dolayısıyla her yerde eşittirler.
:::

@eq:fpde-growth gibi bir sınır olmadan teklik bozulur. Tychonoff, $\mathbb{R} \times \mathbb{R}$ üzerinde her mertebeden türevleri olan, $u_t = u_{xx}$, $t \le 0$ için $u = 0$ ve $t > 0$ olan bazı noktalarda $u \ne 0$ olan bir $u$ fonksiyonu buldu [@tychonoff1935b]. Önerme gereğince bu fonksiyon @eq:fpde-growth biçiminde hiçbir sınırı sağlamaz. Bunu ispatsız ifade ederiz; @exr:fpde-tychonoff bir ispata götürür ve N9 ispatı tam olarak verir. Aynı makale, doğru üzerinde $0 \le t \le T$ için, herhangi bir $a$ ve $T$ ile, bir $|u(x, t)| \le C e^{a x^2}$ sınırının hâlâ teklik verdiğini gösterir.

## Program

Bilgisayarda büyük bir $[-\frac L2, \frac L2)$ aralığı ve $N$ örnek kullanırız. Ayrık dönüşüm (@def:fagr-fourier) fonksiyonun periyodunu $L$ kabul eder, dolayısıyla frekansları $\frac1L$'nin katlarıdır.

::: algorithm alg:fpde-heat (Büyük bir aralıkta ısı denklemi)
1. girdi: $x_j = -\frac L2 + \frac{jL}{N}$ olmak üzere $N$ tane $f_j = f(x_j)$ örneği ($N$, $2$'nin bir kuvveti) ve bir $t > 0$ zamanı
2. $c \leftarrow$ $f_0, \dots, f_{N - 1}$'in hızlı dönüşümü
3. $k = 0, \dots, N - 1$ için: $k \le \frac N2$ ise $\xi \leftarrow \frac kL$, değilse $\xi \leftarrow \frac{k - N}{L}$; $c_k \leftarrow e^{-4\pi^2 t \xi^2} c_k$
4. $c$'nin hızlı ters dönüşümünü döndürün
:::

```go file=examples/N8/pde/pde.go region=heat
c := Forward(f)
for k := range c {
    xi := Freq(k, len(c), length)
    c[k] *= complex(math.Exp(-4*math.Pi*math.Pi*t*xi*xi), 0)
}
u := Backward(c)
```

Program denklemi, periyodu $L$ olan ve aralık üzerinde $f$'ye eşit olan fonksiyon için çözer. $f$ aralığın dışında $0$'a yakınsa bu, yaklaşık olarak $\sum_m f(x + mL)$'dir ve hata, $f$'nin komşu kopyalarından gelen ısıdır. @exr:fpde-heat-compute onu ölçer.

::: check chk:fpde-heat
1. $f = K_1$ olsun. $K_t * f$'yi integral almadan bulun.
2. Doğru üzerinde $f(x) = x^2$ olsun. $u = x^2 + 2t$'nin ısı denklemini çözdüğünü gösterin. Bu neden $K_t * f$'dir?
3. $K_t$'nin kendisi, $t \to 0$ iken $\delta$'ya hangi anlamda yakınsar? Bu, $L^1$'de yakınsaklık mıdır?
:::
