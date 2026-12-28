---
title: "$L^2$ üzerinde dönüşüm"
source: content/N8-fourier-analysis/06-plancherel/03-plch-extension.md
source_hash: "46c3c7d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yoğun bir alt uzayda normları koruyan bir doğrusal dönüşüm kapanışa genişler. Burada alt uzay $\mathcal{S}(\mathbb{R}^n)$, kapanış $L^2(\mathbb{R}^n)$, genişleme de karesi integrallenebilir bir fonksiyonun dönüşümüdür.

$\mathcal{S}(\mathbb{R}^n)$'den $L^2(\mathbb{R}^n)$'ye $f \mapsto \hat f$ dönüşümü @thm:plch-schwartz gereğince $\lVert \hat f - \hat g \rVert_2 = \lVert f - g \rVert_2$ eşitliğini sağlar, dolayısıyla $L^2$'nin uzaklığına göre düzgün süreklidir. Schwartz uzayı $L^2(\mathbb{R}^n)$'de yoğundur ve $L^2(\mathbb{R}^n)$ tamdır (@thm:lsp-riesz-fischer). @thm:cmpl-extension gereğince, $L^2(\mathbb{R}^n)$'den kendi içine, $\mathcal{S}(\mathbb{R}^n)$ üzerinde $f \mapsto \hat f$ ile çakışan tek bir sürekli dönüşüm vardır (@fig:plch-extension).

::: definition def:plch-transform-l2 (Fourier-Plancherel dönüşümü)
**Fourier-Plancherel dönüşümü** (Fourier-Plancherel transform), $f \in \mathcal{S}(\mathbb{R}^n)$ için $\mathcal{F} f = \hat f$ olan sürekli $\mathcal{F} \colon L^2(\mathbb{R}^n) \to L^2(\mathbb{R}^n)$ dönüşümüdür. $f_k \in \mathcal{S}(\mathbb{R}^n)$ ve $\lVert f_k - f \rVert_2 \to 0$ ise $\mathcal{F} f$, $\hat f_k$'lerin $L^2$'deki limitidir.
:::

::: lean def:plch-transform-l2
:::

::: figure fig:plch-extension {fig=n8-plch-extension width=0.85}
Genişletme. $f_k \to f$ olan Schwartz fonksiyonlarının $\hat f_k$ dönüşümleri arasındaki uzaklıklar, fonksiyonların kendi aralarındaki uzaklıklarla aynıdır, dolayısıyla bunlar yakınsar ve limitleri $\mathcal{F} f$'dir.
:::

::: theorem thm:plch-plancherel (Plancherel teoremi)
1. $\mathcal{F}$, $L^2(\mathbb{R}^n)$'nin bir üniter operatörüdür: doğrusal ve örtendir ve bütün $f, g$ için $\langle \mathcal{F} f, \mathcal{F} g \rangle = \langle f, g \rangle$ olur. Özel olarak $\lVert \mathcal{F} f \rVert_2 = \lVert f \rVert_2$'dir. Tersi, $g \mapsto \check g$ dönüşümünün $\mathcal{S}(\mathbb{R}^n)$'den sürekli genişlemesidir.
2. $f \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$ ise hemen her yerde $\mathcal{F} f = \hat f$ olur.
:::

::: proof
Madde 1. $f_k, g_k \in \mathcal{S}(\mathbb{R}^n)$ olmak üzere $L^2$'de $f_k \to f$ ve $g_k \to g$ olsun ve $a, b \in \mathbb{C}$ olsun. O zaman $a f_k + b g_k \to a f + b g$ olur, dolayısıyla $\mathcal{F}(a f + b g)$, $a \hat f_k + b \hat g_k$'nin limitidir; bu limit $a \mathcal{F} f + b \mathcal{F} g$'dir. İç çarpım, Cauchy-Schwarz eşitsizliği gereğince $L^2 \times L^2$ üzerinde süreklidir. Demek ki $\langle \hat f_k, \hat g_k \rangle = \langle f_k, g_k \rangle$ eşitliğinin (@thm:plch-schwartz) limiti $\langle \mathcal{F} f, \mathcal{F} g \rangle = \langle f, g \rangle$ verir.

Aynı biçimde $g \mapsto \check g$, $L^2(\mathbb{R}^n)$'nin sürekli bir doğrusal $\mathcal{G}$ dönüşümüne genişler, çünkü $\mathcal{S}(\mathbb{R}^n)$ üzerinde $\lVert \check g \rVert_2 = \lVert g \rVert_2$'dir. Fourier ters çevirme teoremi gereğince $f \in \mathcal{S}(\mathbb{R}^n)$ için $\mathcal{G} \mathcal{F} f = f$ ve $\mathcal{F} \mathcal{G} f = f$ olur. İki taraf da $f$'ye göre süreklidir ve yoğun bir kümede çakışır, dolayısıyla $L^2(\mathbb{R}^n)$ üzerinde çakışırlar. Demek ki $\mathcal{F}$ birebir örtendir ve tersi $\mathcal{G}$'dir.

Madde 2. $f \in L^1 \cap L^2$ olsun. Baskın yakınsaklık (@thm:mct-dominated) gereğince, uygun bir $R_k$ için $g_k = f \, \mathbf{1}_{\{|x| \le R_k\}}$ fonksiyonu $\lVert f - g_k \rVert_1 < \frac1k$ ve $\lVert f - g_k \rVert_2 < \frac1k$ koşullarını sağlar. $\varphi$ bir yumuşatıcı olsun (@def:lsp-mollifier). $p = 1$ ve $p = 2$ için @prop:lsp-mollify gereğince, bir $r_k > 0$ için $f_k = g_k * \varphi_{r_k}$'nin $g_k$'ye uzaklığı iki normda da $\frac1k$'den küçüktür. $f_k$ fonksiyonunun desteği kompakttır ve, @prop:ftr-schwartz-dense önermesinin ispatındaki gibi, @thm:mct-parameter-derivative gereğince her mertebeden türevi vardır. Demek ki $f_k \in \mathcal{S}(\mathbb{R}^n)$'dir ve hem $L^1$'de hem $L^2$'de $f_k \to f$ olur.

Şimdi her $\xi$ için $|\hat f_k(\xi) - \hat f(\xi)| \le \lVert f_k - f \rVert_1$'dir, dolayısıyla her noktada $\hat f_k \to \hat f$ olur. Ayrıca $L^2$'de $\hat f_k \to \mathcal{F} f$ olur. @prop:lsp-modes ve @prop:lsp-riesz-subsequence gereğince $(\hat f_k)$'nin bir alt dizisi hemen her yerde $\mathcal{F} f$'ye yakınsar. Demek ki hemen her yerde $\mathcal{F} f = \hat f$'dir.
:::

::: lean thm:plch-plancherel
:::

Bu, **Plancherel teoremi** (Plancherel's theorem) adını taşır. 1\. madde gereğince $\mathcal{F}$, A2'deki anlamda bir [[unitary-operator|üniter operatör]] olur, ama artık sonsuz boyutlu bir uzaydadır. 1\. madde, N7'de verilen, bunu N8'in ispatlayacağı sözünü yerine getirir. 2\. madde gereğince $\mathcal{F} f$ yerine karışıklığa yol açmadan $\hat f$ yazabiliriz ve sık sık böyle yaparız.

2\. madde kendiliğinden geçerli değildir. $\mathcal{F} f$ dönüşümü, hemen her yerde eşit olan fonksiyonların bir sınıfıdır ve bir noktada değeri yoktur; 2. madde bu sınıfın sürekli $\hat f$ fonksiyonunu içerdiğini söyler.

## Bir limit olarak dönüşüm

$f \in L^2$ için $\int f(x) e^{-2\pi i x \cdot \xi} \, dx$ integrali ıraksayabilir, ama kesilmiş hâlleri $L^2$'de yakınsar.

::: proposition prop:plch-limit (İntegrallerin limiti olarak dönüşüm) {lean="none: Mathlib defines the transform on L2 by density from Schwartz functions and has no truncated integrals converging to it"}
$f \in L^2(\mathbb{R}^n)$ ve $R > 0$ için $F_R$ şöyle tanımlansın:
$$ F_R(\xi) = \int_{|x| \le R} f(x) \, e^{-2\pi i x \cdot \xi} \, dx . $$
O zaman $F_R(\xi)$ her $\xi$ için tanımlıdır ve $R \to \infty$ iken $\lVert F_R - \mathcal{F} f \rVert_2 \to 0$ olur.
:::

::: proof
$f_R = f \, \mathbf{1}_{\{|x| \le R\}}$ ve $B_R$, $R$ yarıçaplı yuvar olsun. $p = 2$ ile Hölder eşitsizliği (@thm:lsp-holder) gereğince $\lVert f_R \rVert_1 \le m(B_R)^{1/2} \lVert f \rVert_2$'dir, dolayısıyla $f_R \in L^1 \cap L^2$ olur ve $F_R = \hat f_R$ her yerde tanımlıdır. @thm:plch-plancherel teoreminin 2. maddesi gereğince hemen her yerde $F_R = \mathcal{F} f_R$'dir. 1\. madde gereğince $\lVert F_R - \mathcal{F} f \rVert_2 = \lVert f_R - f \rVert_2$ olur. $|f - f_R|^2 \le |f|^2$ ve her noktada $f_R \to f$ olduğundan bu, baskın yakınsaklık gereğince $0$'a yakınsar.
:::

Kısım 6.1'deki $s(x) = \frac{\sin \pi x}{\pi x}$ fonksiyonunu $n = 1$ ile alın. @prop:plch-limit gereğince $L^2$'de $\hat s_R \to \mathcal{F} s$ olur. Kutunun @prop:ftr-dirichlet-integral önermesindeki ters çevrilmesi gereğince $\xi \ne \pm\frac12$ için $\hat s_R(\xi) \to \chi(\xi)$ olur. @prop:lsp-riesz-subsequence gereğince bir $R_k \to \infty$ dizisinin, hemen her yerde $\hat s_{R_k} \to \mathcal{F} s$ olan bir alt dizisi vardır. Demek ki $\mathcal{F} s = \chi$'dir; bu, Kısım 6.1'in beklediği dönüşümdür. @thm:plch-plancherel teoreminin 1. maddesi gereğince şu geçerlidir:
$$ \lVert \hat s_R - \chi \rVert_2^2 = \lVert s_R - s \rVert_2^2 = 2 \int_R^\infty \frac{\sin^2 \pi x}{\pi^2 x^2} \, dx \approx \frac{1}{\pi^2 R} , $$
çünkü $\sin^2$'nin ortalaması $\frac12$'dir. Bu, $R = 2$, $8$ ve $32$ için $0.2251$, $0.1125$ ve $0.0563$ verir; Kısım 6.1'deki kesin değerler $0.2237$, $0.1125$ ve $0.0563$'tür.

Önerme, yuvarlar yerine $[-R, R]^n$ küpleriyle de aynı ispatla geçerlidir. Hemen her $\xi$ için $F_R(\xi) \to \mathcal{F} f(\xi)$ olduğunu söylemez. Bu, Fourier serileri için Carleson teoreminin (@rem:fejr-carleson) cevapladığı sorudur ve bu bölümün buna ihtiyacı yoktur.

::: check chk:plch-extension
1. Bir normlu uzayda $\lVert T f - T g \rVert = \lVert f - g \rVert$ olan bir $T$ dönüşümü neden düzgün süreklidir?
2. $f = \mathbf{1}_{[0, 1]}$ olsun. $\mathcal{F} f$ nedir?
3. @thm:plch-plancherel teoreminin 1. maddesini ve $\mathcal{F} s = \chi$ eşitliğini kullanarak $s(x) = \frac{\sin \pi x}{\pi x}$ olmak üzere $\int s(x) \, \frac{\sin 2\pi x}{2\pi x} \, dx$ integralini hesaplayın.
:::
