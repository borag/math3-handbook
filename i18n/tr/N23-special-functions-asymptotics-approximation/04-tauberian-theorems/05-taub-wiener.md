---
title: "Wiener'in Tauber teoremi"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/05-taub-wiener.md
source_hash: "2acfcbca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

$h$, $\mathbb{R}$ üzerinde gerçek ya da karmaşık değerli, sınırlı ve ölçülebilir bir fonksiyon ve $k \in L^1(\mathbb{R})$ olsun. $(k * h)(x) = \int k(x - y) h(y) \, dy$ evrişimi her $x$ için vardır. $x \to \infty$ iken $h(x) \to c$ ise baskın yakınsaklık gereğince $(k * h)(x) = \int k(y) h(x - y) \, dy \to c \int k = c \hat k(0)$ olur. Wiener teoremi bir çekirdekten bütün öbür çekirdeklere gider.

::: theorem thm:taub-wiener (Wiener Tauber teoremi) {lean="none: Mathlib has no Tauberian theorem of Wiener for integrable functions on the real line"}
$k \in L^1(\mathbb{R})$ ve bütün $\xi \in \mathbb{R}$ için $\hat k(\xi) \ne 0$ olsun; $h \colon \mathbb{R} \to \mathbb{C}$ sınırlı ve ölçülebilir olsun ve $c \in \mathbb{C}$ olsun.
$$ (k * h)(x) \to c \, \hat k(0) \qquad (x \to \infty) , $$
ise her $g \in L^1(\mathbb{R})$ için $x \to \infty$ iken $(g * h)(x) \to c \, \hat g(0)$ olur.
:::

::: proof
Bu, $\mathcal{K} = \{k\}$ kümesi için @cor:taub-wiener-family sonucudur. Sonucu doğrudan ispatlarız ve ispatı teoremi kullanmaz.
:::

::: corollary cor:taub-wiener-family (Bir çekirdek ailesi için Wiener teoremi) {lean="none: Mathlib has no Tauberian theorem of Wiener for integrable functions on the real line"}
$\mathcal{K} \subseteq L^1(\mathbb{R})$ kümesi, her $\xi \in \mathbb{R}$ için $\hat k(\xi) \ne 0$ olan bir $k \in \mathcal{K}$ içersin. $h \colon \mathbb{R} \to \mathbb{C}$ sınırlı ve ölçülebilir olsun ve $c \in \mathbb{C}$ olsun. Her $k \in \mathcal{K}$ için $x \to \infty$ iken $(k * h)(x) \to c \, \hat k(0)$ ise her $g \in L^1(\mathbb{R})$ için $x \to \infty$ iken $(g * h)(x) \to c \, \hat g(0)$ olur.
:::

::: proof
Planın dört satırı vardır.

- $h$'den $c$'yi çıkarırız, böylece bütün limitler 0 olur.
- $\hat g$ kompakt bir aralığın dışında 0 ise bölme lemması gereğince $g$, $k * u$ biçimindeki fonksiyonların bir toplamıdır.
- $g = k * u$ için iddia $g * h = u * (k * h)$'den çıkar.
- Genel bir $g$, $L^1(\mathbb{R})$'de $F_\lambda * g$ fonksiyonlarının limitidir ve $h$ sınırlıdır.

*Adım 1.* $h - c$ fonksiyonu sınırlıdır ve $(k * (h - c))(x) = (k * h)(x) - c \hat k(0)$'dır. Demek ki $h$'nin yerine $h - c$ koyabiliriz ve $c = 0$ olduğunu varsayarız. $|h| \le M$ olsun.

*Adım 2. $k \in \mathcal{K}$ ve $u \in L^1(\mathbb{R})$ olan $g = k * u$ için iddia.* $|k(y - z) u(z) h(x - y)|$'nin $y$ ve $z$ üzerinden integrali en çok $M \lVert k \rVert_1 \lVert u \rVert_1$'dir. Demek ki integralin sırasını değiştirebilir (@thm:fub-fubini) ve $(g * h)(x) = \int u(z) \, (k * h)(x - z) \, dz$ elde ederiz. Her $z$ için $(k * h)(x - z)$ çarpanı $x \to \infty$ iken 0'a yakınsar ve $M \lVert k \rVert_1$ ile sınırlıdır. @thm:mct-dominated gereğince integral 0'a yakınsar.

*Adım 3. Bir $[-A, A]$ dışında $\hat g = 0$ olan $g$ için iddia.* @lem:taub-division içindeki madde 2 gereğince $g$, $k_j \in \mathcal{K}$ olan $k_j * u_j$ fonksiyonlarının sonlu bir toplamıdır. Adım 2 bunların her birine uygulanır.

*Adım 4. Genel $g$.* $\varepsilon > 0$ olsun. @eq:taub-fejer-approximation gereğince $\lVert F_\lambda * g - g \rVert_1 \le \varepsilon$ olan bir $\lambda$ vardır. $F_\lambda * g$'nin dönüşümü $[-\lambda, \lambda]$ dışında 0'dır, dolayısıyla 3. adım ona uygulanır. Bütün $x$'ler için $|(g * h)(x) - ((F_\lambda * g) * h)(x)| \le M \varepsilon$ olduğundan, $x \to \infty$ iken $|(g * h)(x)|$'in üst limiti en çok $M \varepsilon$'dur. Bu, her $\varepsilon > 0$ için geçerlidir.
:::

Bu teorem **Wiener Tauber teoremi**dir (Wiener's Tauberian theorem). $\hat k$ üzerine olan koşul, tek bir noktada bile, atılamaz.

::: example ex:taub-zero (Dönüşümünün sıfırı olan bir çekirdek)
$k$, $[0, 1]$'in gösterge fonksiyonu olsun. O zaman $(k * h)(x) = \int_{x-1}^{x} h(y) \, dy$, $h$'nin son zaman birimindeki ortalamasıdır. Dönüşüm
$$ \hat k(\xi) = \int_0^1 e^{-2\pi i x \xi} \, dx = e^{-\pi i \xi} \, \frac{\sin \pi \xi}{\pi \xi} , $$
olur ve her $\xi \ne 0$ tam sayısında 0'dır. $h(x) = e^{2 \pi i x}$ olsun. Bu fonksiyon sınırlıdır ve $k * h = 0$'dır, çünkü her ortalama tam bir periyot üzerindendir. Ama $\hat g(1) \ne 0$ olan $g \in L^1(\mathbb{R})$ için $(g * h)(x) = \hat g(1) e^{2\pi i x}$'tir ve bunun limiti yoktur.

$\cos 2\pi x$ gerçek kısmı sınırlıdır ve düzgün süreklidir, dolayısıyla yavaş azalandır. Demek ki 1 uzunluğundaki aralıklar üzerindeki ortalama, böyle pürüzsüz bir fonksiyonu bile denetlemez. $\sqrt2$ uzunluğundaki aralıklar üzerindeki ortalamaları da bilirsek aile biçimi uygulanır. $[0, \sqrt2]$'nin gösterge fonksiyonunun dönüşümü yalnızca $m \ne 0$ tam sayılarıyla $\frac{m}{\sqrt2}$ noktalarında 0'dır ve bunların hiçbiri tam sayı değildir.
:::

## Bir fonksiyonun ötelemeleri

Teoremin $h$ içermeyen, denk bir biçimi vardır. Bir fonksiyonun $k(\cdot - y)$ ötelemeleri hakkındadır.

::: theorem thm:taub-closure (Ötelemeler üzerine Wiener teoremi) {lean="none: Mathlib has no theorem of Wiener on the closed span of translates in L^1"}
$k \in L^1(\mathbb{R})$ olsun. $k(\cdot - y)$, $y \in \mathbb{R}$, ötelemelerinin karmaşık katsayılı sonlu doğrusal birleşimleri ancak ve ancak bütün $\xi \in \mathbb{R}$ için $\hat k(\xi) \ne 0$ ise $L^1(\mathbb{R})$'de yoğundur.
:::

::: proof
*Bir sıfır yoğunluğu engeller.* $\hat k(\xi_0) = 0$ olsun. $k(\cdot - y)$'nin dönüşümü $e^{-2\pi i y \xi} \hat k(\xi)$'dir, dolayısıyla her $v$ doğrusal birleşiminin dönüşümü $\xi_0$'da 0'dır. $g(x) = e^{2\pi i x \xi_0} F_1(x)$ için $\hat g(\xi_0) = 1$'dir. Demek ki her $v$ için $1 = |\hat g(\xi_0) - \hat v(\xi_0)| \le \lVert g - v \rVert_1$'dir.

*Sıfır yoksa birleşimler yoğundur.* $g \in L^1(\mathbb{R})$ ve $\varepsilon > 0$ olsun. @eq:taub-fejer-approximation ve @lem:taub-division gereğince $\lVert g - k * u \rVert_1 \le \varepsilon$ olan bir $u \in L^1(\mathbb{R})$ vardır. @thm:lsp-dense gereğince $\lVert u - v \rVert_1 \le \varepsilon$ olan bir $v$ basamak fonksiyonu vardır ve o zaman $\lVert k * u - k * v \rVert_1 \le \varepsilon \lVert k \rVert_1$'dir. Demek ki bir $[a, b)$ aralığının $v$ gösterge fonksiyonu için $k * v$'ye yaklaşmak yeter. Aralığı $\frac{b - a}{n}$ uzunluğunda $n$ tane $[y_{j-1}, y_j)$ aralığına bölün. O zaman şu geçerlidir:
$$ (k * v)(x) - \sum_{j=1}^{n} \frac{b - a}{n} \, k(x - y_j) = \sum_{j=1}^{n} \int_{y_{j-1}}^{y_j} \big( k(x - y) - k(x - y_j) \big) \, dy . $$
@thm:fub-tonelli gereğince $L^1(\mathbb{R})$'deki norm en çok $(b - a) \sup \{ \lVert k(\cdot - z) - k \rVert_1 : |z| \le \frac{b - a}{n} \}$'dir. Bu, @prop:lsp-translation gereğince $n \to \infty$ iken 0'a yakınsar.
:::

N7'nin Bölüm 11'i bu teoremi ispatsız olarak ifade eder ve Tauber teoremini ondan çıkarır. Oradaki yol bir [[banach-algebra|Banach cebirinin]] maksimal ideallerinden geçer. $L^2(\mathbb{R})$'de soru çok daha kolaydır ve cevap farklıdır: 0 ölçülü bir küme oluşturuyorlarsa $\hat k$'nin sıfırları olabilir (@exr:taub-closure-l2).

## Pitt'in biçimi

Wiener teoremi $h$'nin bütün ortalamalarının limitlerini verir. $h$'nin kendisinin limiti için kısa ortalamalar kullanırız ve $h$'nin hızla düşmemesi gerekir.

::: theorem thm:taub-pitt (Pitt teoremi) {lean="none: Mathlib has no Tauberian theorem of Wiener for integrable functions on the real line"}
$h \colon \mathbb{R} \to \mathbb{R}$ sınırlı, ölçülebilir ve $+\infty$'da yavaş azalan olsun ve $c \in \mathbb{R}$ olsun. Şu koşullardan birinin sağlandığını varsayın.

1. Bütün $\xi \in \mathbb{R}$ için $\hat k(\xi) \ne 0$ olan ve $x \to \infty$ iken $(k * h)(x) \to c \, \hat k(0)$ olan bir $k \in L^1(\mathbb{R})$ vardır.
2. Öyle bir $\mathcal{K} \subseteq L^1(\mathbb{R})$ kümesi vardır ki her $k \in \mathcal{K}$ için $x \to \infty$ iken $(k * h)(x) \to c \, \hat k(0)$ olur ve her $\xi \in \mathbb{R}$ için $\hat k(\xi) \ne 0$ olan bir $k \in \mathcal{K}$ vardır.

O zaman $x \to \infty$ iken $h(x) \to c$ olur.
:::

::: proof
$\varepsilon > 0$ olsun ve $\delta$ ile $X$, @def:taub-slowly-decreasing tanımındaki gibi olsun. @thm:taub-wiener ya da @cor:taub-wiener-family gereğince, integrali 1 olan $\frac1\delta \mathbf{1}_{[-\delta, 0]}$ ve $\frac1\delta \mathbf{1}_{[0, \delta]}$ çekirdekleri için limitleri biliriz:
$$ \frac1\delta \int_x^{x + \delta} h(y) \, dy \to c , \qquad \frac1\delta \int_{x - \delta}^{x} h(y) \, dy \to c \qquad (x \to \infty) . $$
$x \ge X$ ve $x \le y \le x + \delta$ için $h(x) \le h(y) + \varepsilon$'dur. $y$ üzerinden ortalama $h(x) \le \frac1\delta \int_x^{x+\delta} h \, dy + \varepsilon$ verir, dolayısıyla $h$'nin üst limiti en çok $c + \varepsilon$'dur. $x \ge X + \delta$ ve $x - \delta \le y \le x$ için $h(x) \ge h(y) - \varepsilon$'dur. Aynı biçimde $h$'nin alt limiti en az $c - \varepsilon$'dur. $\varepsilon$ keyfî olduğundan $h(x) \to c$ olur.
:::

Bu teorem, ihtiyacımız olan biçimiyle, **Pitt teoremi**dir (Pitt's theorem). Onu somut bir problem için kullanırken üç şeyi kontrol ederiz: $h$ sınırlıdır, $h$ yavaş azalandır ve $\hat k$'nin sıfırı yoktur. Birincisini unutmak kolaydır.

::: pitfall pit:taub-bounded (Sınırlı olmayan bir fonksiyon)
$a_n = (-1)^n n$ ve $s(t) = \sum_{0 \le n \le t} a_n$ ile $h(u) = s(e^u)$ olsun. @eq:taub-abel-convolution gereğince Abel ortalamaları, @prop:taub-abel-kernel önermesinde göreceğimiz gibi dönüşümünün sıfırı olmayan bir $k$ çekirdeğiyle $k * h$'dir. $-\frac14$'e yakınsarlar. Wiener teoremi bu $h$ için geçerli olsaydı $\frac1t \int_0^t s(y) \, dy$ aritmetik ortalamaları da $-\frac14$'e yakınsardı. Ama bunlar tekrar tekrar $0$'a ve $-\frac12$'ye yaklaşır. Teorem uygulanamaz, çünkü $|h|$, $\frac12 e^u$ kadar büyük olur.
:::

::: check chk:taub-wiener
1. $h$ sınırlı ve ölçülebilir olsun ve $x \to \infty$ iken $\int_{\mathbb{R}} e^{-|x - y|} h(y) \, dy \to 6$ olsun. $\int_x^{x+1} h(y) \, dy$'nin limiti nedir?
2. $h$ sınırlı ve düzgün sürekli olsun. Ortalamalardan $h(x) \to c$'ye gitmek için “yavaş azalan” gibi bir koşul yine de gerekir mi?
3. $\mathbf{1}_{[0, 1]}$'in ötelemelerinin doğrusal birleşimlerinin yoğun olmadığını @thm:taub-closure teoreminin hangi yarısı gösterir?
:::
