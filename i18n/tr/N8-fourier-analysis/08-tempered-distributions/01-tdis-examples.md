---
title: "Fonksiyon olmayan dönüşümler"
source: content/N8-fourier-analysis/08-tempered-distributions/01-tdis-examples.md
source_hash: "7a4fb8cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}$ üzerindeki $1$ sabit fonksiyonunun integral olarak bir dönüşümü yoktur. Kesilmiş integraller olan
$$ \int_{-R}^{R} e^{-2\pi i x \xi} \, dx = \frac{\sin 2\pi R \xi}{\pi \xi} $$
değerlerinin $R \to \infty$ iken hiçbir $\xi$ için limiti yoktur. $\xi \ne 0$ için salınırlar, $\xi = 0$ için ise $2R$'dirler. $1$'in dönüşümünü başka bir yolla ararız.

## 1 sabiti

Sabiti bir Gauss fonksiyonuyla söndürün. @thm:ftr-gaussian gereğince $e^{-\pi \delta x^2}$ fonksiyonunun dönüşümü $G_\delta(\xi) = \delta^{-1/2} e^{-\pi \xi^2 / \delta}$'dır. $\delta \to 0$ iken fonksiyon $1$'e yakınsar; buna karşılık $\xi \ne 0$ için $G_\delta(\xi) \to 0$ ve $G_\delta(0) \to \infty$ olur. Demek ki dönüşümlerin, işe yarar bir fonksiyon olan bir limiti yoktur. Değişmeyen, belirli bir fonksiyonla çarpımlarının integrallerinin ise bir limiti vardır. $\varphi \in \mathcal{S}(\mathbb{R})$ olsun. $\xi = \sqrt\delta \, t$ değişken değişikliği ve baskın yakınsaklık (@thm:mct-dominated) şunu verir:
$$ \int G_\delta(\xi) \, \varphi(\xi) \, d\xi = \int e^{-\pi t^2} \varphi(\sqrt\delta \, t) \, dt \to \varphi(0) . $$ {#eq:tdis-gauss-limit}
$\varphi(\xi) = e^{-\pi \xi^2}$ için integral $(1 + \delta)^{-1/2}$'dir. $\delta = 1, \frac14, \frac1{16}$ için değeri $0.7071$, $0.8944$ ve $0.9701$, limiti ise $\varphi(0) = 1$'dir.

Demek ki $1$'in dönüşümü, $\varphi$'yi $\varphi(0)$'a gönderen kural olmalıdır. Bu kural bir fonksiyon değildir, ama bir doğrusal fonksiyoneldir: bir $\varphi$ fonksiyonu alır ve bir sayı verir. N7 ona $0$'daki $\delta$ Dirac deltası der.

Aynı kurala giden ikinci bir yol vardır. Çarpma formülü (@thm:ftr-multiplication), integrallenebilir $f$ ve $\varphi$ için $\int \hat f \, \varphi = \int f \, \hat \varphi$ olduğunu söyler. Sağ taraf $f = 1$ ve $\varphi \in \mathcal{S}(\mathbb{R})$ için de anlamlıdır. Ters çevirme (@thm:ftr-inversion) gereğince değeri şudur:
$$ \int 1 \cdot \hat \varphi(x) \, dx = \varphi(0) . $$ {#eq:tdis-one}
Formül, “$\int \hat 1 \, \varphi$”nin taşıması gereken değeri, seçilecek hiçbir limit olmadan verir.

## Bir dalga ve bir sinüs

$a \in \mathbb{R}$ ve $f(x) = e^{2\pi i a x}$ olsun. Ters çevirme yine $\int e^{2\pi i a x} \, \hat \varphi(x) \, dx = \varphi(a)$ verir. Demek ki frekansı $a$ olan saf dalganın dönüşümü $a$'daki delta olmalıdır. Dalganın tamamı tek bir frekansta durur.

$f(x) = \frac{\sin x}{x}$ olsun. Bu fonksiyon integrallenebilir değildir, ama $L^2(\mathbb{R})$'dedir, dolayısıyla Bölüm 6 ona bir dönüşüm verir. $s(x) = \frac{\sin \pi x}{\pi x}$ olsun; Kısım 6.3 gereğince $\mathcal{F} s = \mathbf{1}_{[-1/2, 1/2]}$'dir. $f(x) = s(x/\pi)$ olduğundan ölçekleme şunu verir:
$$ \mathcal{F} f(\xi) = \pi \, \mathcal{F} s(\pi \xi) = \pi \, \mathbf{1}_{[-1/(2\pi), \, 1/(2\pi)]}(\xi) . $$
Bu dönüşüm de aynı formülü sağlar. Plancherel teoremi (@thm:plch-plancherel) bütün $f \in L^2(\mathbb{R})$ ve $\varphi \in \mathcal{S}(\mathbb{R})$ için $\int (\mathcal{F} f) \varphi = \int f \hat \varphi$ verir. Bunu Kısım 8.4'te ispatlarız. Demek ki bu tek formül $L^1$'i, $L^2$'yi ve oralarda dönüşümü olmayan örnekleri kapsar.

## Plan

Örnekler üç adımı akla getirir.

1. $f$ fonksiyonunun yerine, $\mathcal{S}(\mathbb{R}^n)$ üzerindeki $\varphi \mapsto \int f \varphi$ fonksiyonelini koyun. Polinom hızıyla büyüyen her fonksiyon böyle bir fonksiyonel verir, deltalar da verir.
2. Bir $T$ fonksiyonelinin dönüşümünü $\hat T(\varphi) = T(\hat \varphi)$ ile tanımlayın. $\hat \varphi$ yine $\mathcal{S}(\mathbb{R}^n)$'de olduğundan bu anlamlıdır.
3. Bölüm 5 ve 6'nın teoremlerini test fonksiyonlarından fonksiyonellere aktarın.

Schwartz uzayının nedeni 2. adımdır. Kompakt destekli bir test fonksiyonunun dönüşümünün desteği, fonksiyon $0$ değilse, hiçbir zaman kompakt değildir. Demek ki $C_c^\infty(\mathbb{R}^n)$ üzerindeki fonksiyoneller, yani N7'nin distribüsyonları (@def:lcvx-distribution), 2. adım için gereğinden çoktur. $\mathcal{S}(\mathbb{R}^n)$'ye genişleyenleri almamız gerekir.

::: check chk:tdis-examples
1. $\int \hat f \, \varphi = \int f \, \hat \varphi$ formülü $f = 1$ ve $\varphi(x) = e^{-\pi (x - 1)^2}$ için hangi sayıyı verir?
2. $f(x) = \cos 2\pi x$'in dönüşümü hangi fonksiyonel olmalıdır?
3. $\int e^x \, \hat \varphi(x) \, dx$ neden her $\varphi \in \mathcal{S}(\mathbb{R})$ için tanımlı değildir?
:::
