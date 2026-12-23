---
title: "Hermite fonksiyonları"
source: content/N8-fourier-analysis/06-plancherel/04-plch-hermite.md
source_hash: "39a72c4f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 6.2, $e^{-\pi x^2}$ ve $x e^{-\pi x^2}$'nin, dönüşümün $1$ ve $-i$ özdeğerli özvektörleri olduğunu buldu. Bu kısım, özvektörlerden oluşan bir tam ortonormal sistem bulur. O zaman $\mathcal{F}$, $L^2(\mathbb{R})$ üzerinde, köşegeninde $1, -i, -1, i$ değerleri yinelenen bir köşegen matris gibi etki eder.

## Hermite polinomları

Hermite polinomlarını Rodrigues formülü verir:
$$ H_n(y) = (-1)^n e^{y^2} \frac{d^n}{dy^n} e^{-y^2} , \qquad n \ge 0 . $$ {#eq:plch-rodrigues}
$(-1)^n \frac{d^n}{dy^n} e^{-y^2} = H_n(y) e^{-y^2}$ eşitliğinin bir kez daha türevini alın ve $-e^{y^2}$ ile çarpın. Bu şunu verir:
$$ H_{n+1}(y) = 2y H_n(y) - H_n'(y) . $$ {#eq:plch-hermite-step}
Tümevarımla $H_n$, baş katsayısı $2^n$ olan $n$-inci dereceden bir gerçek polinomdur ve $H_n(-y) = (-1)^n H_n(y)$'dir. İlk beşi şunlardır:
$$ H_0 = 1 , \quad H_1 = 2y , \quad H_2 = 4y^2 - 2 , \quad H_3 = 8y^3 - 12y , \quad H_4 = 16y^4 - 48y^2 + 12 . $$

Ayrıca $n \ge 1$ için $H_n' = 2n H_{n-1}$ eşitliği gerekir. Bu, $n = 1$ için geçerlidir. Bir $n \ge 1$ için geçerli olduğunu varsayın. @eq:plch-hermite-step eşitliğinin türevi alınıp $n - 1$ için @eq:plch-hermite-step kullanılınca şu elde edilir:
$$ H_{n+1}' = 2H_n + 2y H_n' - H_n'' = 2H_n + 2n \big( 2y H_{n-1} - H_{n-1}' \big) = 2(n+1) H_n . $$
Demek ki eşitlik her $n \ge 1$ için geçerlidir ve @eq:plch-hermite-step şu üç terimli indirgeme bağıntısına dönüşür:
$$ H_{n+1}(y) = 2y H_n(y) - 2n H_{n-1}(y) . $$ {#eq:plch-hermite-recurrence}

::: definition def:plch-hermite (Hermite fonksiyonları)
$n \ge 0$ için $n$-inci **Hermite fonksiyonu** (Hermite function) şudur:
$$ h_n(x) = H_n(\sqrt{2\pi} \, x) \, e^{-\pi x^2} . $$
:::

::: lean def:plch-hermite
:::

Her $h_n$ bir polinom ile bir Gauss fonksiyonunun çarpımıdır, dolayısıyla $\mathcal{S}(\mathbb{R})$'dedir. $y = \sqrt{2\pi} \, x$ ile $\pi x^2 = \frac{y^2}{2}$ olur, dolayısıyla $h_n(x) = H_n(y) e^{-y^2/2}$ ve $h_0(x) = e^{-\pi x^2}$'dir.

## Ortogonallik ve dönüşüm

$m \le n$ olsun. $y = \sqrt{2\pi} \, x$ koyun, $H_n$ için @eq:plch-rodrigues formülünü yerleştirin ve $n$ kez kısmi integrasyon yapın. Sınır terimleri polinomlar ile $e^{-y^2}$'nin çarpımlarıdır ve $\pm\infty$'da $0$'a yakınsar. Demek ki şu geçerlidir:
$$ \langle h_m, h_n \rangle = \frac{1}{\sqrt{2\pi}} \int H_m(y) H_n(y) e^{-y^2} \, dy = \frac{1}{\sqrt{2\pi}} \int \Big( \frac{d^n}{dy^n} H_m(y) \Big) e^{-y^2} \, dy . $$
$m < n$ için $H_m$'nin $n$-inci türevi $0$'dır. $m = n$ için bu türev $2^n n!$ sabitidir ve $\int e^{-y^2} dy = \sqrt{\pi}$'dir. Demek ki $h_n$'ler ortogonaldir ve şu geçerlidir:
$$ \lVert h_n \rVert_2^2 = 2^{n - 1/2} \, n! , \qquad e_n = \frac{h_n}{\lVert h_n \rVert_2} . $$ {#eq:plch-hermite-norm}
@fig:plch-hermite içindeki resim $e_0$'dan $e_4$'e kadar olanları gösteriyor.

Özvektör özelliği, indisi yükselten bir operatörden gelir. $g \in \mathcal{S}(\mathbb{R})$ için $C g(x) = x g(x) - \frac{1}{2\pi} g'(x)$ olsun. @prop:ftr-derivative önermesindeki türev ve moment kuralları gereğince $g'$'nün dönüşümü $2\pi i \xi \hat g$, $x g$'nin dönüşümü $\frac{i}{2\pi} \hat g'$'dür. Demek ki şu geçerlidir:
$$ \widehat{C g}(\xi) = \frac{i}{2\pi} \hat g'(\xi) - i \xi \hat g(\xi) = -i \, C \hat g(\xi) . $$ {#eq:plch-ladder}

::: proposition prop:plch-hermite-transform (Hermite fonksiyonlarının dönüşümleri) {lean="none: Mathlib has no Hermite functions"}
Her $n \ge 0$ için $\hat h_n = (-i)^n h_n$ olur.
:::

::: proof
$y = \sqrt{2\pi} \, x$ ile $\frac{1}{2\pi} \frac{d}{dx} = \frac{1}{\sqrt{2\pi}} \frac{d}{dy}$ olur, dolayısıyla $C = \frac{1}{\sqrt{2\pi}} (y - \frac{d}{dy})$'dir. @eq:plch-hermite-step gereğince şu geçerlidir:
$$ C h_n = \frac{1}{\sqrt{2\pi}} \big( 2y H_n(y) - H_n'(y) \big) e^{-y^2/2} = \frac{1}{\sqrt{2\pi}} \, h_{n+1} . $$
$n$ üzerinden tümevarım yaparız. $n = 0$ için $\hat h_0 = h_0$, Gauss fonksiyonunun dönüşümüdür. $\hat h_n = (-i)^n h_n$ ise @eq:plch-ladder gereğince şu geçerlidir:
$$ \hat h_{n+1} = \sqrt{2\pi} \, \widehat{C h_n} = -i \sqrt{2\pi} \, C \hat h_n = (-i)^{n+1} \sqrt{2\pi} \, C h_n = (-i)^{n+1} h_{n+1} . $$
:::

::: figure fig:plch-hermite {fig=n8-plch-hermite width=0.95}
$[-3, 3]$ üzerinde normalleştirilmiş $e_0, \dots, e_4$ Hermite fonksiyonları. $e_n$ fonksiyonunun $n$ sıfırı vardır ve paritesi $n$'ninkidir. Çift olanlar $0$'da $1.1892$, $-0.8409$ ve $0.7282$ değerlerini alır.
:::

::: theorem thm:plch-hermite-basis (Hermite tabanı) {lean="none: Mathlib has no Hermite functions and no Hermite basis of L2 of the line"}
$e_0, e_1, e_2, \dots$ fonksiyonları $L^2(\mathbb{R})$'nin bir [[complete-orthonormal-system|tam ortonormal sistemini]] oluşturur.
:::

::: proof
@eq:plch-hermite-norm gereğince ortonormaldirler. $f \in L^2(\mathbb{R})$ ve bütün $n$'ler için $\langle h_n, f \rangle = 0$ olsun. $H_n$'nin derecesi $n$ ve baş katsayısı $2^n$ olduğundan her $x^k$ kuvveti $H_0(\sqrt{2\pi} x), \dots, H_k(\sqrt{2\pi} x)$'in bir doğrusal bileşimidir. Demek ki, $\varphi(x) = f(x) e^{-\pi x^2}$ olmak üzere, her $k \ge 0$ için $\int x^k \varphi(x) \, dx = 0$ olur.

$\xi$'yi sabitleyin. $e^{-2\pi i x \xi} = \sum_k \frac{(-2\pi i x \xi)^k}{k!}$ serisinin kısmi toplamları $e^{2\pi |x \xi|}$ ile sınırlıdır. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \int |f(x)| e^{-\pi x^2 + 2\pi |x \xi|} \, dx \le \lVert f \rVert_2 \Big( \int e^{-2\pi x^2 + 4\pi |x \xi|} \, dx \Big)^{1/2} < \infty . $$
Demek ki baskın yakınsaklık, serinin terim terim integralini almamıza izin verir ve $\hat \varphi(\xi) = \sum_k \frac{(-2\pi i \xi)^k}{k!} \int x^k \varphi(x) \, dx = 0$ olur. $\varphi$ fonksiyonu integrallenebilirdir, dolayısıyla @cor:ftr-injective gereğince hemen her yerde $\varphi = 0$'dır. Demek ki hemen her yerde $f = 0$'dır ve sistem @def:hilb-complete-system gereğince tamdır.
:::

::: corollary cor:plch-eigenvalues (Dönüşüm köşegendir) {lean="none: Mathlib has no Hermite basis and no spectral decomposition of the transform"}
$f \in L^2(\mathbb{R})$ için şu geçerlidir:
$$ \mathcal{F} f = \sum_{n=0}^{\infty} (-i)^n \langle e_n, f \rangle \, e_n . $$
$\mathcal{F}$'nin özdeğerleri $1, -i, -1, i$'dir (@fig:plch-eigenvalues). $(-i)^k$'nin özuzayı, $n \equiv k \pmod 4$ olan $e_n$'lerin kapalı germesidir ve $L^2(\mathbb{R})$ bu dört özuzayın ortogonal toplamıdır. Ayrıca $\mathcal{F}^4 = I$ ve $\mathcal{F}^2 f(x) = f(-x)$ olur.
:::

::: proof
@thm:hilb-parseval gereğince $f = \sum \langle e_n, f \rangle e_n$'dir. Sürekli doğrusal $\mathcal{F}$ dönüşümünü ve @prop:plch-hermite-transform önermesini uygulayın. O zaman $\langle e_n, \mathcal{F} f \rangle = (-i)^n \langle e_n, f \rangle$ olur. $f \ne 0$ ve $\mathcal{F} f = \lambda f$ ise $\langle e_n, f \rangle \ne 0$ olan bir $n$ seçin; katsayıları karşılaştırmak $\lambda = (-i)^n$ verir. Dört değerin her biri alınır: $e_0, e_1, e_2, e_3$ bunları verir. $\mathcal{F} f = (-i)^k f$ eşitliği ancak ve ancak $n \not\equiv k \pmod 4$ olan bütün $n$'ler için $\langle e_n, f \rangle = 0$ ise sağlanır. $(-i)^{4n} = 1$ olduğundan $\mathcal{F}^4 f = f$'dir. Son olarak $(-i)^{2n} = (-1)^n$ ve $e_n(-x) = (-1)^n e_n(x)$'tir, dolayısıyla $\mathcal{F}^2 f = \sum \langle e_n, f \rangle e_n(-x) = f(-x)$ olur.
:::

::: figure fig:plch-eigenvalues {fig=n8-plch-eigenvalues width=0.6}
Birim çember üzerinde $\mathcal{F}$'nin dört özdeğeri $1, -i, -1, i$ ve her birinin yanında özuzayındaki Hermite fonksiyonları. Dönüşüm her $e_n$'yi $-\frac{n\pi}{2}$ açısıyla döndürür.
:::

@exr:plch-oscillator gereğince $h_n$'ler, $\mathcal{F}$ ile değişmeli olan $-\frac{d^2}{dx^2} + 4\pi^2 x^2$ harmonik osilatörünün de özfonksiyonlarıdır.

## Hermite fonksiyonlarının hesaplanması

Büyük $n$ ve $|y|$ için kayan noktalı hesapta $H_n(y)$ polinomu üstten taşar, $e^{-y^2/2}$ ise alttan taşar, dolayısıyla $e_n$'nin büyüklüğünün makul olduğu yerlerde bile çarpımları oluşturulamaz. Bunun yerine @eq:plch-hermite-recurrence bağıntısını $(2^{n+1} (n+1)!)^{1/2}$'ye bölün. $u_n = H_n(y) e^{-y^2/2} / (2^n n!)^{1/2}$ ile bağıntı şuna dönüşür:
$$ u_{n+1} = \sqrt{\tfrac{2}{n+1}} \, y \, u_n - \sqrt{\tfrac{n}{n+1}} \, u_{n-1} , \qquad e_n(x) = 2^{1/4} \, u_n(\sqrt{2\pi} \, x) , $$
burada $e_n$ formülü @eq:plch-hermite-norm eşitliğinden gelir. $u_n$ sayılarının büyüklüğü makul kalır.

::: algorithm alg:plch-hermite (Normalleştirilmiş indirgeme bağıntısıyla Hermite fonksiyonları)
1. girdi: fonksiyonların sayısı $n \ge 1$ ve bir $x$ noktası
2. $y = \sqrt{2\pi} \, x$, $u_{-1} = 0$ ve $u_0 = e^{-y^2/2}$ olsun
3. $k = 0, \dots, n-2$ için $u_{k+1} = \sqrt{2/(k+1)} \, y \, u_k - \sqrt{k/(k+1)} \, u_{k-1}$ olsun
4. $k = 0, \dots, n-1$ için $e_k(x) = 2^{1/4} u_k$ değerlerini döndürün
:::

```go file=examples/N8/plancherel/plancherel.go region=hermite
y := math.Sqrt(2*math.Pi) * x
prev, cur := 0.0, math.Exp(-y*y/2)
for k := 0; k < n; k++ {
    e[k] = math.Pow(2, 0.25) * cur
    next := math.Sqrt(2/float64(k+1))*y*cur - math.Sqrt(float64(k)/float64(k+1))*prev
    prev, cur = cur, next
}
```

Hesaplama alıştırması bu algoritmayla ilk $20$ fonksiyon için ortonormalliği ve @prop:plch-hermite-transform önermesini kontrol eder.

::: check chk:plch-hermite
1. $H_2$'yi $H_1$'den @eq:plch-hermite-step ile, $H_3$'ü @eq:plch-hermite-recurrence ile hesaplayın.
2. $\lVert h_2 \rVert_2^2$ nedir?
3. $f = e_1 + e_3$ olsun. $\mathcal{F} f$'yi hesaplayın ve $f$'nin bir özvektör olup olmadığına karar verin.
:::
