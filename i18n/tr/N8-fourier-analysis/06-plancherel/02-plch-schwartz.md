---
title: "Schwartz uzayı üzerinde Plancherel teoremi"
source: content/N8-fourier-analysis/06-plancherel/02-plch-schwartz.md
source_hash: "aaffee01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Schwartz uzayı üzerinde her şey yakınsar ve dönüşüm, Fourier ters çevirme teoremi (@thm:ftr-inversion) gereğince $\mathcal{S}(\mathbb{R}^n)$'den kendi üzerine birebir örten bir dönüşümdür. Kısım 6.1'deki özdeşlik orada, integrallenebilir bütün $\varphi$ ve $\psi$'ler için geçerli olan @thm:ftr-multiplication teoreminin $\int \hat \varphi \, \psi = \int \varphi \, \hat \psi$ çarpma formülünden çıkar.

::: theorem thm:plch-schwartz ($\mathcal{S}(\mathbb{R}^n)$ üzerinde Plancherel teoremi)
$f, g \in \mathcal{S}(\mathbb{R}^n)$ olsun. O zaman
$$ \int_{\mathbb{R}^n} \overline{\hat f(\xi)} \, \hat g(\xi) \, d\xi = \int_{\mathbb{R}^n} \overline{f(x)} \, g(x) \, dx , $$ {#eq:plch-schwartz}
yani $\langle \hat f, \hat g \rangle = \langle f, g \rangle$ olur. Özel olarak $\lVert \hat f \rVert_2 = \lVert f \rVert_2$'dir.
:::

::: proof
$\psi = \overline{\hat f}$ olsun. @thm:ftr-schwartz-invariant gereğince $\hat f$, dolayısıyla $\psi$ de $\mathcal{S}(\mathbb{R}^n)$'dedir. Eşleniği integralin içine alınca, $\mathcal{S}(\mathbb{R}^n)$ üzerinde Fourier ters çevirme teoremi gereğince şu geçerlidir:
$$ \hat \psi(x) = \int \overline{\hat f(\xi)} \, e^{-2\pi i x \cdot \xi} \, d\xi = \overline{\int \hat f(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi} = \overline{f(x)} , $$
Hem $g$ hem $\psi$ integrallenebilirdir, dolayısıyla çarpma formülü $\int \hat g \, \psi = \int g \, \hat \psi$ verir. Bu, @eq:plch-schwartz eşitliğidir. $g = f$ için $\lVert \hat f \rVert_2^2 = \lVert f \rVert_2^2$ olur.
:::

::: lean thm:plch-schwartz
:::

Ters dönüşüm de normları korur, çünkü $\check g(x) = \hat g(-x)$'tir ve $x \mapsto -x$ yansıması integralleri korur. İspat ters çevirmeyi kullandı, @thm:ftr-inversion teoreminin ispatı da Gauss fonksiyonuna dayanır.

## İki örnek

$a > 0$ ve $\mathbb{R}^n$ üzerinde $f(x) = e^{-\pi a |x|^2}$ olsun. @thm:ftr-gaussian gereğince $\hat f(\xi) = a^{-n/2} e^{-\pi |\xi|^2 / a}$'dır. $b > 0$ için $\int_{\mathbb{R}^n} e^{-\pi b |x|^2} \, dx = b^{-n/2}$ ile şu elde edilir:
$$ \lVert f \rVert_2^2 = (2a)^{-n/2} , \qquad \lVert \hat f \rVert_2^2 = a^{-n} \Big( \frac{2}{a} \Big)^{-n/2} = (2a)^{-n/2} . $$
Büyük bir $a$, $f$'yi dar, $\hat f$'yi geniş ve alçak yapar ve iki etki birbirini dengeler. Genel olarak $\delta > 0$ için $f(\delta x)$'in dönüşümü $\delta^{-n} \hat f(\xi / \delta)$'dır ve $f \mapsto \delta^{n/2} f(\delta x)$ genleşmesi hem $f$'nin hem $\hat f$'nin normunu korur.

Doğru üzerinde $f(x) = x e^{-\pi x^2}$ olsun. @prop:ftr-derivative önermesindeki moment kuralı gereğince $\hat f$, $e^{-\pi \xi^2}$'nin türevinin $\frac{i}{2\pi}$ katıdır, dolayısıyla $\hat f(\xi) = -i \xi e^{-\pi \xi^2} = -i f(\xi)$ olur. İki norm, olması gerektiği gibi, eşittir ve $f$, dönüşümün $-i$ özdeğerli bir özvektörüdür. Kısım 6.4 böyle bütün özvektörleri bulur.

Teoremdeki sabit, uzlaşıma bağlıdır. Doğru üzerinde $F(\xi) = \int f(x) e^{-i x \xi} \, dx$ ise $F(\xi) = \hat f(\frac{\xi}{2\pi})$ olur ve $\xi = 2\pi \eta$ değişken değişikliği şunu verir:
$$ \int_{-\infty}^{\infty} |F(\xi)|^2 \, d\xi = 2\pi \int_{-\infty}^{\infty} |f(x)|^2 \, dx . $$ {#eq:plch-other-convention}

## Yoğun alt uzay

@prop:ftr-schwartz-dense gereğince $C_c^\infty(\mathbb{R}^n)$, $L^2(\mathbb{R}^n)$'de yoğundur ve $\mathcal{S}(\mathbb{R}^n)$'nin içindedir. Demek ki Schwartz uzayı $L^2(\mathbb{R}^n)$'nin yoğun bir alt uzayıdır. Onun üzerinde $f \mapsto \hat f$, aynı alt uzayın üzerine birebir örten bir doğrusal dönüşümdür ve @thm:plch-schwartz gereğince iç çarpımları korur. Bir Hilbert uzayının yoğun bir alt uzayında bu özellikleri taşıyan bir dönüşüm bütün uzaya genişler ve Kısım 6.3 bunu yapar.

Teorem, Kısım 6.3 gereğince $L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$ üzerinde de geçerlidir ve @exr:plch-gauss-proof bunu Gauss fonksiyonlarıyla doğrudan ispatlar.

::: check chk:plch-schwartz
1. @eq:plch-schwartz eşitliğini doğru üzerinde $f = g = e^{-\pi x^2}$ için kontrol edin.
2. $g \in \mathcal{S}(\mathbb{R}^n)$ için $\lVert \check g \rVert_2 = \lVert g \rVert_2$ olduğunu gösterin.
3. $f(x) = x e^{-\pi x^2}$ için $\lVert f \rVert_2^2$'yi $\int x^2 e^{-b x^2} \, dx = \frac{\sqrt{\pi}}{2 b^{3/2}}$ eşitliğinden hesaplayın.
:::
