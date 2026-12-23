---
title: "Kurallar"
source: content/N13-harmonic-analysis/06-multipliers/02-hml-rules.md
source_hash: "18158241"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:hml-lp-multiplier (Çarpan) {lean="none: Mathlib has multipliers on Schwartz functions and tempered distributions, not on Lp"}
$1 \le p \le \infty$ olsun. Bir $m \in L^\infty(\mathbb{R}^n)$ fonksiyonu için şunu sağlayan bir $C$ sabiti varsa $m$'ye bir **$L^p$ çarpanı** ($L^p$ multiplier) denir:
$$ \lVert T_m f \rVert_p \le C \lVert f \rVert_p \qquad (f \in L^2(\mathbb{R}^n) \cap L^p(\mathbb{R}^n)) . $$ {#eq:hml-multiplier}
En küçük $C$, $\lVert m \rVert_{\mathcal{M}_p}$ normudur ve $\mathcal{M}_p = \mathcal{M}_p(\mathbb{R}^n)$ bu $m$'lerin uzayıdır. Hemen her yerde eşit olan fonksiyonlar $\mathcal{M}_p$'nin aynı elemanıdır.
:::

$p < \infty$ için $L^2 \cap L^p$ uzayı $L^p$'de yoğundur. Demek ki $T_m$'nin, $L^p$ üzerinde sınırlı bir operatöre, normu aynı olan yalnız bir genişlemesi vardır (@thm:cmpl-extension). Ona yine $T_m$ deriz. Schwartz fonksiyonlarını test etmek yeter: her $f \in L^2 \cap L^p$ için iki normda da $f$'ye yakınsayan $f_k \in \mathcal{S}$ vardır. $p = \infty$ için $\lVert f_k \rVert_\infty \le \lVert f \rVert_\infty$ ile $L^2$'de $f_k \to f$ alırız. O zaman $L^2$'de $T_m f_k \to T_m f$'dir, dolayısıyla bir alt dizi hemen her yerde yakınsar. Fatou lemması gereğince $f_k$'ler için olan sınır $f$ için olan sınırı verir ve $p = \infty$ için sınır hemen her noktada geçerlidir.

::: proposition prop:hml-rules (Çarpanlar için kurallar) {lean="none: new; Mathlib has the product rule on Schwartz functions but no norm on Lp"}
$1 \le p \le \infty$ olsun.

1. $m_1, m_2 \in \mathcal{M}_p$ ise $L^2 \cap L^p$ üzerinde $T_{m_1} T_{m_2} = T_{m_1 m_2}$'dir ve $\lVert m_1 m_2 \rVert_{\mathcal{M}_p} \le \lVert m_1 \rVert_{\mathcal{M}_p} \lVert m_2 \rVert_{\mathcal{M}_p}$'dir. Bu çarpımla $\mathcal{M}_p$ bir Banach cebiridir.
2. $\mathcal{M}_p = \mathcal{M}_{p'}$'dür ve normlar eşittir.
3. $q$, $p$ ile $2$ arasındaysa $\lVert m \rVert_\infty = \lVert m \rVert_{\mathcal{M}_2} \le \lVert m \rVert_{\mathcal{M}_q} \le \lVert m \rVert_{\mathcal{M}_p}$'dir.
4. Her tersinir $L$ matrisi ve bütün $a, b \in \mathbb{R}^n$ için $m(L\xi + b)$ ve $e^{2\pi i a \cdot \xi} m(\xi)$ sembollerinin normu $m$'nin normudur. $m(\xi) = m_1(\xi_1)$ ise $\lVert m \rVert_{\mathcal{M}_p(\mathbb{R}^n)} \le \lVert m_1 \rVert_{\mathcal{M}_p(\mathbb{R})}$'dir.
5. Hemen her yerde $m_k \to m$ ve bütün $k$'ler için $\lVert m_k \rVert_{\mathcal{M}_p} \le C$ ise $\lVert m \rVert_{\mathcal{M}_p} \le C$'dir.
:::

@exr:hml-rules ve @exr:hml-between ispatları ister. Kural 5, bir sınırı basit semboller için ispatlayıp limite geçmemizi sağlar. Kural 4'te $L$ matrisi birim matrisin bir katı olabilir. Demek ki $m$ sembolü için bir sınır, onun bütün $m(t\xi)$, $t > 0$, genleştirilmişleri için de bir sınırdır. Bir yuvarın gösterge fonksiyonu buna örnektir: $\mathbb{R}^n$'nin bütün yuvarları $\mathcal{M}_p$'de aynı normu verir.

@ex:hml-chirp örneğinin $p > 2$ durumunu da belirlemesinin nedeni kural 2'dir. $T_m$'nin eşleniğinin sembolü $\overline m$'dir ve kural 3, $p$ ile $p'$ arasındaki interpolasyondan çıkar. Norm $p = 2$ için en küçük, $p = 1$ ya da $p = \infty$ için en büyüktür. Bu uç durumda bütün çarpanları biliyoruz.

::: proposition prop:hml-one ($p = 1$ durumu) {lean="none: new; Mathlib has the transform of a measure but no multipliers on L1"}
Bir $m$ fonksiyonu ancak ve ancak $\mathbb{R}^n$ üzerindeki karmaşık bir $\mu$ Borel ölçüsünün $\hat\mu(\xi) = \int e^{-2\pi i x \cdot \xi} d\mu(x)$ Fourier dönüşümüne hemen her yerde eşitse $\mathcal{M}_1(\mathbb{R}^n)$'ye aittir. O zaman $T_m f = f * \mu$ ve $\lVert m \rVert_{\mathcal{M}_1} = |\mu|(\mathbb{R}^n)$'dir.
:::

$m = \hat\mu$ ise Tonelli teoremi $\lVert f * \mu \rVert_1 \le |\mu|(\mathbb{R}^n) \lVert f \rVert_1$ verir. Öteki yönde $\mu$, $\varphi_\varepsilon(x) = \varepsilon^{-n} e^{-\pi |x|^2 / \varepsilon^2}$ olmak üzere $T_m \varphi_\varepsilon$ fonksiyonlarının bir limitidir. Bunların $L^1$'deki normları en çok $\lVert m \rVert_{\mathcal{M}_1}$'dir ve ölçülerin zayıf-yıldız kompaktlığı $\mu$'yü verir. Ayrıntılar @exr:hml-one içindedir.

Bu yüzden $p = 1$ için bir çarpan, sürekli bir fonksiyona hemen her yerde eşittir. $\operatorname{sgn} \xi$ ve $n \ge 2$ için $\xi_1^2 / |\xi|^2$ sembolleri böyle değildir, dolayısıyla $\mathcal{M}_1 = \mathcal{M}_\infty$'da değildirler. Bu bölümün teoremlerinde $1 < p < \infty$ olmasının nedeni budur.

::: example ex:hml-positive (Pozitif çekirdekler)
$\mu \ge 0$ ise $\hat\mu(0) = \mu(\mathbb{R}^n)$'dir. Demek ki bütün $p$'ler için $\lVert \hat\mu \rVert_{\mathcal{M}_p} = \mu(\mathbb{R}^n)$'dir, çünkü kural 3 gereğince norm $\sup |\hat\mu|$ ile $\lVert \hat\mu \rVert_{\mathcal{M}_1}$ arasındadır. Isı çekirdeğinin $e^{-4\pi^2 t|\xi|^2}$ sembolünün ve Poisson çekirdeğinin $e^{-2\pi t|\xi|}$ sembolünün normu $1$'dir.
:::

::: check chk:hml-rules
1. $m \in \mathcal{M}_p$ olmasının, aynı normla $\overline m \in \mathcal{M}_p$ olmasını gerektirdiğini gösterin.
2. $|m| \ge c > 0$ olmak üzere $m \in \mathcal{M}_p$ olsun. $p = 2$ için $1/m \in \mathcal{M}_p$ midir? Nedenini belirtin.
3. $a + b \operatorname{sgn} \xi$ hangi $a, b \in \mathbb{C}$ için $\mathcal{M}_1(\mathbb{R})$'dedir?
:::
