---
title: "Schwartz uzayı"
source: content/N8-fourier-analysis/05-fourier-transform/05-ftr-schwartz.md
source_hash: "21c96387"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:ftr-decay gereğince $f$'nin türevleri $\hat f$'nin azalmasını, $f$'nin azalması da $\hat f$'nin türevlerini verir. Her mertebede iki özelliği de taşıyan bir fonksiyon sınıfını dönüşümün koruması beklenir. Bu sınıf Schwartz uzayıdır. Kısım 5.3'ün çoklu indis gösterimini kullanırız.

::: definition def:ftr-schwartz (Schwartz uzayı)
Her mertebeden türevi olan ve bütün $\alpha$ ve $\beta$ çoklu indisleri için
$$ \lVert f \rVert_{\alpha, \beta} = \sup_{x \in \mathbb{R}^n} \big| x^\alpha \, \partial^\beta f(x) \big| < \infty $$ {#eq:ftr-seminorm}
koşulunu sağlayan $f : \mathbb{R}^n \to \mathbb{C}$ fonksiyonlarının $\mathcal{S}(\mathbb{R}^n)$ kümesine **Schwartz uzayı** (Schwartz space) denir. Elemanlarına **hızlı azalan fonksiyonlar** (rapidly decreasing functions) denir. Bir $f_k$ dizisi, bütün $\alpha$ ve $\beta$'lar için $\lVert f_k - f \rVert_{\alpha, \beta} \to 0$ ise $\mathcal{S}(\mathbb{R}^n)$'de $f$'ye yakınsar.
:::

::: lean def:ftr-schwartz
:::

$\lVert \cdot \rVert_{\alpha, \beta}$ büyüklükleri Schwartz yarı normlarıdır. Her biri bir yarı normdur ve birlikte fonksiyonları ayırırlar. N7, Bölüm 12 böyle bir yarı norm ailesi olan uzayları genel olarak inceler (@def:lcvx-locally-convex). Burada yalnızca onların tanımladığı dizi yakınsaklığı gerekir. $\mathcal{S}(\mathbb{R}^n)$'den kendi içine doğrusal bir $T$ dönüşümü, $\lVert Tf \rVert_{\alpha, \beta}$'ların her biri $f$'nin yarı normlarının sonlu bir toplamının bir sabit katıyla üstten sınırlıysa süreklidir. O zaman $f_k \to f$, $T f_k \to T f$ olmasını gerektirir.

Koşul, $\partial^\beta f(x)$'in $|x|$'in her kuvvetinden hızlı azaldığını söyler. $(1 + |x|^2)^N$, $x^{2\alpha}$ tek terimlilerinin sonlu bir toplamı ve $|x^\alpha| \le (1 + |x|^2)^{|\alpha|}$ olduğundan bu koşul şuna denktir:
$$ \sup_{x} \, (1 + |x|^2)^N |\partial^\beta f(x)| < \infty \quad \text{şu değerlerin her biri için: } N \text{ ve } \beta . $$ {#eq:ftr-schwartz-weight}
$N = n$ ile bu, $|\partial^\beta f(x)| \le C (1 + |x|^2)^{-n}$ olduğunu gösterir; sağ taraf kutupsal koordinatlarla (@thm:cvar-polar) integrallenebilirdir. Demek ki her $\partial^\beta f$, $L^1(\mathbb{R}^n)$'dedir ve her $x^\alpha \partial^\beta f$ de öyledir.

::: example ex:ftr-schwartz-members (Uzayda olanlar ve olmayanlar)
1. $e^{-\pi |x|^2}$ Gauss fonksiyonu $\mathcal{S}(\mathbb{R}^n)$'dedir. Her türevi bir polinom ile $e^{-\pi |x|^2}$'nin çarpımıdır ve $|x|^N e^{-\pi |x|^2}$ her $N$ için sınırlıdır.
2. Her mertebeden türevi ve kompakt desteği olan her fonksiyon $\mathcal{S}(\mathbb{R}^n)$'dedir, çünkü her $x^\alpha \partial^\beta f$ sürekli ve kompakt desteklidir. Bu uzayı $C_c^\infty(\mathbb{R}^n)$ ile gösteririz. Bir örnek, $|x| \ge 1$ için $0$ alınan, @def:lsp-mollifier tanımındaki $e^{-1/(1 - |x|^2)}$ yumuşatıcısıdır.
3. $\frac{1}{1 + x^2}$ fonksiyonu pürüzsüzdür, ama $\frac{x^3}{1 + x^2}$ sınırlı değildir, dolayısıyla hızlı azalan bir fonksiyon değildir. $e^{-|x|}$ fonksiyonu hızla azalır, ama bir köşesi vardır.
:::

Bu uzay bir vektör uzayıdır. Onu $\partial^\beta$ türevleri, polinomlarla çarpma, ötelemeler ve modülasyonlar ve çarpımlar korur. Leibniz kuralı gereğince $fg$'nin her yarı normu, $f$ ve $g$'nin yarı normlarının çarpımlarının sonlu bir toplamıyla üstten sınırlıdır. Bu işlemler süreklidir.

::: theorem thm:ftr-schwartz-invariant (Dönüşüm Schwartz uzayını korur)
$f \in \mathcal{S}(\mathbb{R}^n)$ olsun. O zaman $\hat f \in \mathcal{S}(\mathbb{R}^n)$ olur ve bütün $\alpha$ ve $\beta$ çoklu indisleri için şu geçerlidir:
$$ \xi^\alpha \, \partial^\beta \hat f(\xi) = \frac{(-2\pi i)^{|\beta|}}{(2\pi i)^{|\alpha|}} \, \widehat{g}(\xi) , \qquad g = \partial^\alpha \big( x^\beta f \big) . $$ {#eq:ftr-schwartz-rule}
$\mathcal{S}(\mathbb{R}^n)$'den kendi içine $f \mapsto \hat f$ dönüşümü doğrusal ve süreklidir.
:::

::: proof
$x^\beta f$ fonksiyonları her $\beta$ için $L^1$'dedir. $|\beta|$ kez uygulanan @prop:ftr-derivative önermesinin 2. maddesi gereğince $\hat f$'nin her mertebeden sürekli türevleri vardır ve $\partial^\beta \hat f$, $(-2\pi i x)^\beta f$ fonksiyonunun dönüşümüdür. Bu fonksiyon $\mathcal{S}(\mathbb{R}^n)$'dedir, dolayısıyla bütün türevleri integrallenebilirdir. $\partial^\alpha$ ile @eq:ftr-decay gereğince $(2\pi i \xi)^\alpha \partial^\beta \hat f$, $\partial^\alpha ((-2\pi i x)^\beta f)$ fonksiyonunun dönüşümüdür. Bu, @eq:ftr-schwartz-rule eşitliğidir.

@thm:ftr-riemann-lebesgue gereğince şu geçerlidir:
$$ \lVert \hat f \rVert_{\alpha, \beta} \le (2\pi)^{|\beta| - |\alpha|} \, \lVert \partial^\alpha (x^\beta f) \rVert_1 \le C \sup_x \, (1 + |x|^2)^n \, |\partial^\alpha (x^\beta f)(x)| , $$
burada $C = (2\pi)^{|\beta| - |\alpha|} \int (1 + |x|^2)^{-n} \, dx$'tir. Leibniz kuralı $\partial^\alpha (x^\beta f)$'yi $c \, x^{\beta'} \partial^{\alpha'} f$ terimlerinin sonlu bir toplamı olarak yazar. $(1 + |x|^2)^n$ açılınca sağ taraf, $f$'nin yarı normlarının sonlu bir toplamından büyük değildir. Demek ki $\hat f$'nin her yarı normu sonludur ve dönüşüm süreklidir.
:::

::: lean thm:ftr-schwartz-invariant
:::

@fig:ftr-schwartz içindeki resim, hızlı azalan üç fonksiyonu dönüşümleriyle birlikte gösteriyor. Gauss fonksiyonu kendi dönüşümüdür. @prop:ftr-rules önermesinin 3 ve 4. maddeleri gereğince $x e^{-\pi x^2}$'nin dönüşümü tek fonksiyondur ve değerleri tamamen sanaldır; onu @exr:ftr-derivative-gaussian hesaplar. Yumuşatıcının desteği kompakttır, ama dönüşümününki değildir. Sıfırdan farklı bir fonksiyon ile dönüşümünün ikisi birden kompakt destekli olamaz, çünkü kompakt destekli bir fonksiyonun dönüşümü, $\xi$'nin bir tam fonksiyonuna genişler. Bölüm 11 bunu Paley-Wiener teoremi olarak ispatlar.

::: figure fig:ftr-schwartz {fig=n8-ftr-schwartz width=0.95}
$[-3, 3]$ üzerinde $\mathcal{S}(\mathbb{R})$'nin üç fonksiyonu (düz çizgi) ve dönüşümleri (kesikli çizgi). (a) Kendi dönüşümü olan $e^{-\pi x^2}$. (b) $x e^{-\pi x^2}$ ve dönüşümünün sanal kısmı; gerçek kısım $0$'dır. (c) $(-1, 1)$ üzerinde $\psi(x) = e^{-1/(1 - x^2)}$ yumuşatıcısı ve sayısal integralle hesaplanan dönüşümü; $\hat \psi(0) = \int \psi = 0.4440$'tır ve ilk sıfırı $\xi = 0.80$ yakınındadır.
:::

Kısım 5.6, @thm:ftr-schwartz-invariant teoremindeki dönüşümün örten olduğunu ve tersinin aynı biçimde olduğunu gösterir. $\mathcal{S}(\mathbb{R}^n)$ üzerinde ispatlanan teoremler sonra yoğunlukla daha büyük uzaylara geçer. Yoğunluk, $p < \infty$ olan her $L^p$'de geçerlidir.

::: proposition prop:ftr-schwartz-dense (Yoğunluk)
$1 \le p < \infty$ olsun. O zaman $C_c^\infty(\mathbb{R}^n)$, dolayısıyla $\mathcal{S}(\mathbb{R}^n)$ de $L^p(\mathbb{R}^n)$'de yoğundur.
:::

::: proof
$f \in L^p(\mathbb{R}^n)$ ve $\varepsilon > 0$ olsun. @thm:lsp-dense gereğince $\lVert f - g \rVert_p < \varepsilon$ olan kompakt destekli sürekli bir $g$ vardır. $\varphi$ bir yumuşatıcı olsun. @prop:lsp-mollify gereğince küçük $r > 0$ için $\lVert g * \varphi_r - g \rVert_p < \varepsilon$ olur. $g * \varphi_r$ fonksiyonunun desteği kompakttır. Her mertebeden türevi vardır, çünkü @thm:mct-parameter-derivative gereğince $\partial^\beta (g * \varphi_r) = g * \partial^\beta \varphi_r$'dir. Demek ki $g * \varphi_r \in C_c^\infty(\mathbb{R}^n)$'dir ve $f$'ye uzaklığı $2\varepsilon$'dan küçüktür. Son olarak $\mathcal{S}(\mathbb{R}^n) \subset L^p(\mathbb{R}^n)$'dir: her $f \in \mathcal{S}(\mathbb{R}^n)$ sınırlı ve integrallenebilirdir ve $|f|^p \le \lVert f \rVert_\infty^{p-1} |f|$ olur.
:::

::: lean prop:ftr-schwartz-dense
:::

Mathlib'de $\mathcal{S}(\mathbb{R}^n)$, @eq:ftr-seminorm yarı normlarıyla birlikte `SchwartzMap` adıyla bulunur; dönüşüm de onun sürekli bir doğrusal dönüşümü olarak bulunur. Adları bölümün notları verir.

::: check chk:ftr-schwartz
1. $x^3 e^{-\pi x^2}$, $\mathcal{S}(\mathbb{R})$'de midir? $e^{-\pi x^2} \sin(e^{x^2})$ orada mıdır?
2. $\lVert e^{-\pi x^2} \rVert_{1, 0}$'ı, yani $|x| e^{-\pi x^2}$'nin supremumunu hesaplayın.
3. $f \in \mathcal{S}(\mathbb{R}^2)$ olsun. @eq:ftr-schwartz-rule eşitliğini kullanarak $\xi_1 \, \partial_2 \hat f(\xi)$'yi $f$'den kurulan bir fonksiyonun dönüşümü olarak yazın.
:::
