---
title: "Kesilmeler ve bir noktadaki değerler"
source: content/N13-harmonic-analysis/03-hilbert-transform/05-hht-truncations.md
source_hash: "4019f14c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar $Hf$, normda ya da ölçüde bir limittir. $Hf(x)$, hemen her $x$ için integrallerin de limiti midir? İntegralin $|x - y| \le \varepsilon$ olan parçasını dışarıda bırakırız. $f = 1_{[0,1]}$ bloğu için bu parça, $x$'in $0$ ve $1$'e uzaklığı $\varepsilon$'dan büyükse simetri gereğince $0$'dır ve tam olarak $Hf(x)$'i elde ederiz. $|x| < \varepsilon < \frac12$ için $\frac1\pi \log \frac{\varepsilon}{1 - x}$ elde ederiz, dolayısıyla $0$'daki kutup neredeyse düz bir parçaya dönüşür (@fig:hht-truncation).

::: definition def:hht-truncation (Kesilmiş tekil integral)
$K$, $\mathbb{R}^n \setminus \{0\}$ üzerinde $|K(x)| \le A |x|^{-n}$ olan ölçülebilir bir fonksiyon olsun, $\varepsilon > 0$ olsun ve $1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ olsun. $f$'nin $K$ çekirdekli **kesilmiş tekil integral**i (truncated singular integral) şudur:
$$ T_\varepsilon f(x) = \int_{|x - y| > \varepsilon} K(x - y) f(y) \, dy \qquad (x \in \mathbb{R}^n) . $$ {#eq:hht-truncation}
Doğru üzerinde $K(x) = \frac{1}{\pi x}$ için $H_\varepsilon f$ yazarız. $f$'nin **maksimal Hilbert dönüşümü** (maximal Hilbert transform) $H^* f(x) = \sup_{\varepsilon > 0} |H_\varepsilon f(x)|$'tir.
:::

::: lean def:hht-truncation
:::

$|x|^{-n} 1_{\{|x| > \varepsilon\}}$ fonksiyonu her $p' > 1$ için, $p' = \infty$ için de, $L^{p'}$'dedir. Demek ki Hölder eşitsizliği gereğince integral her $x$ için mutlak yakınsar. $x$'in sürekli bir fonksiyonudur, çünkü öteleme $L^p$'de süreklidir (@prop:lsp-translation). Demek ki $H^* f$ sürekli fonksiyonların bir supremumudur ve $\{ H^* f > \alpha \}$ kümeleri açıktır. @prop:plch-principal-value önermesinin kesilmesi $|x - y| \ge \frac1\varepsilon$'u da dışarıda bırakır.

::: figure fig:hht-truncation {fig=n13-hht-truncation width=0.8}
$f = 1_{[0,1]}$ bloğunun $H_\varepsilon f$ kesilmiş dönüşümleri, $0$'daki sıçramasının yakınında, $\varepsilon = 0.2, 0.05, 0.01$ için. Her biri $|x| > \varepsilon$ olan yerde $Hf$'ye (ince) eşittir. $x = 0$'da değerler $\frac1\pi \log \varepsilon = -0.512, -0.954, -1.466$'dır.
:::

## Cotlar eşitsizliği

Her $H_\varepsilon$ için bir sınır, bütün $\varepsilon$'lar üzerinden bir supremum için yetmez. Cotlar eşitsizliği supremumu, N6'nın (merkezli aralıklarla alınan) $M$ maksimal fonksiyonunun $f$'ye ve $Hf$'ye uygulanmasıyla denetler.

::: theorem thm:hht-cotlar (Cotlar eşitsizliği) {lean="none: Mathlib has no Hilbert transform"}
$1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R})$ olsun. O zaman her $x \in \mathbb{R}$ için
$$ H^* f(x) \le 3 \, \big( M(|Hf|^{1/2})(x) \big)^2 + 220 \, Mf(x) . $$ {#eq:hht-cotlar}
Özellikle $C = 220$ ile $H^* f \le C ( M(Hf) + Mf )$'dir.
:::

$H_\varepsilon f(x)$'i, $f$'nin uzak parçasının $x$'in yakınındaki $z$ noktalarındaki dönüşümüyle karşılaştırırız. Uzak parçanın dönüşümü $x$'in yakınında pürüzsüzdür, dolayısıyla fark küçüktür. Yakın parça için zayıf sınırı kullanırız. Bu sınır karekökün ortalamasını denetler.

::: proof
$x$ ve $\varepsilon$'u sabit tutun ve $Mf(x) < \infty$ olduğunu varsayın. $[x - \varepsilon, x + \varepsilon]$ üzerinde $f_1 = f$, başka yerlerde $f_1 = 0$ ve $f_2 = f - f_1$ olsun. O zaman $\lVert f_1 \rVert_1 \le 2 \varepsilon Mf(x)$ ile $f_1 \in L^1 \cap L^p$'dir ve
$$ H_\varepsilon f(x) = \frac1\pi \int \frac{f_2(y)}{x - y} \, dy . $$

*Uzak parça.* $J = (x - \frac\varepsilon2, x + \frac\varepsilon2)$ olsun. @lem:hht-away ve @thm:hht-kolmogorov teoreminin 2. maddesi gereğince, hemen her $z \in J$ için $H f_2(z)$ değeri, $x$ yerine $z$ konan integraldir. $|x - y| > \varepsilon$ için $|z - y| \ge \frac12 |x - y|$'dir, dolayısıyla
$$ \Big| \frac{1}{x - y} - \frac{1}{z - y} \Big| = \frac{|z - x|}{|x - y| \, |z - y|} \le \frac{\varepsilon}{|x - y|^2} . $$
$\psi(y) = \min(\frac1\varepsilon, \frac{\varepsilon}{y^2})$ fonksiyonu $|y|$ arttıkça azalır ve $\int \psi = 4$'tür. Demek ki @thm:hmx-majorant şunu verir:
$$ |H_\varepsilon f(x) - H f_2(z)| \le \frac1\pi \int \psi(x - y) |f(y)| \, dy \le \frac4\pi Mf(x) . $$

*$J$ üzerindeki ortalama.* $H f_2 = Hf - H f_1$ olduğundan, hemen her $z \in J$ için
$$ |H_\varepsilon f(x)|^{1/2} \le |Hf(z)|^{1/2} + |H f_1(z)|^{1/2} + \big( \tfrac4\pi Mf(x) \big)^{1/2} . $$
$z \in J$ üzerinden ortalama alırız. Birinci terim en çok $M(|Hf|^{1/2})(x)$ verir. İkincisi için @prop:hmx-kolmogorov önermesini $1$ ve $\frac12$ üsleriyle, ölçüsü $\varepsilon$ olan $J$ kümesi üzerinde ve @eq:hht-weak eşitsizliğini kullanırız:
$$ \frac1\varepsilon \int_J |H f_1|^{1/2} \, dz \le \frac1\varepsilon \cdot 2 \varepsilon^{1/2} \big( 9 \lVert f_1 \rVert_1 \big)^{1/2} \le 2 \big( 18 \, Mf(x) \big)^{1/2} . $$
Şimdi $(a + b + c)^2 \le 3 (a^2 + b^2 + c^2)$, @eq:hht-cotlar eşitsizliğini verir, çünkü $3 \big( 72 + \frac4\pi \big) < 220$'dir. Son iddia $(M(|g|^{1/2}))^2 \le Mg$'den çıkar; bu, ortalamalar için Cauchy-Schwarz eşitsizliğidir.
:::

::: corollary cor:hht-pointwise (Maksimal sınırlar ve bir noktadaki değerler) {lean="none: Mathlib has no Hilbert transform"}
1. $1 < p < \infty$ için öyle bir $C_p$ vardır ki bütün $f \in L^p(\mathbb{R})$ için $\lVert H^* f \rVert_p \le C_p \lVert f \rVert_p$'dir. Öyle bir $C_1$ vardır ki bütün $f \in L^1(\mathbb{R})$ ve $\alpha > 0$ için $|\{ H^* f > \alpha \}| \le \frac{C_1}{\alpha} \lVert f \rVert_1$'dir.
2. $1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R})$ için
$$ Hf(x) = \lim_{\varepsilon \to 0} \frac1\pi \int_{|x - y| > \varepsilon} \frac{f(y)}{x - y} \, dy \qquad \text{şu noktaların hemen hepsi için: } x . $$ {#eq:hht-pointwise}
$p > 1$ için ayrıca $\lVert H_\varepsilon f - Hf \rVert_p \to 0$'dır.
:::

::: proof
*Madde 1.* $p > 1$ için $f$'ye ve $Hf$'ye @prop:ldiff-maximal-lp önermesini uygular ve @thm:hht-riesz teoremini kullanırız. $p = 1$ olsun, $h = |Hf|^{1/2}$ ve $G = 9 \lVert f \rVert_1$ olsun. O zaman $t > 0$ için $|\{ h > t \}| \le G t^{-2}$'dir. $\beta > 0$ için, $h > \frac\beta2$ olan yerde $h_\beta = h$, başka yerlerde $h_\beta = 0$ olsun. @eq:hmx-power gereğince
$$ \int h_\beta \, dx = \tfrac\beta2 \, |\{ h > \tfrac\beta2 \}| + \int_{\beta/2}^\infty |\{ h > t \}| \, dt \le \frac{4G}{\beta} . $$
$h \le \frac\beta2 + h_\beta$ olduğundan $Mh > \beta$, $M h_\beta > \frac\beta2$'yi gerektirir. @thm:ldiff-maximal-inequality gereğince $|\{ Mh > \beta \}| \le \frac{6}{\beta} \cdot \frac{4G}{\beta}$'dır. Demek ki $(Mh)^2$, $24 G$ sabitiyle, $Mf$ ise $3 \lVert f \rVert_1$ ile bir zayıf sınırı sağlar. @eq:hht-cotlar gereğince $H^* f$ de bir zayıf sınırı sağlar.

*Madde 2.* $s$, kompakt destekli ve sürekli türevlenebilir olsun. O zaman @prop:plch-principal-value gereğince hemen her $x$ için $H_\varepsilon s(x) \to Hs(x)$'tir, çünkü küçük $\varepsilon$ için ikinci kesimin $x$'te etkisi yoktur. Böyle fonksiyonlar @prop:lsp-mollify ve @thm:lsp-dense gereğince $L^p$'de yoğundur. $f \in L^p$ için $\Lambda f(x) = \limsup_{\varepsilon \to 0} |H_\varepsilon f(x) - Hf(x)|$ olsun. O zaman
$$ \Lambda f = \Lambda (f - s) \le H^*(f - s) + |H(f - s)| \qquad \text{hemen her yerde.} $$
1. madde ve Markov eşitsizliği gereğince ya da @eq:hht-weak gereğince, sağ tarafın $\alpha$'dan büyük olduğu kümenin ölçüsü en çok $C \alpha^{-p} \lVert f - s \rVert_p^p$'dir. Onu istediğimiz kadar küçük yapabiliriz. Demek ki hemen her yerde $\Lambda f = 0$'dır. $p > 1$ için $|H_\varepsilon f - Hf|$ fonksiyonlarının $L^p$'de $H^* f + |Hf|$ majorantı vardır ve baskın yakınsaklık son iddiayı verir.
:::

::: pitfall
Burada $H^*$ sembolü $H$'nin eşlenik operatörü değildir. @eq:hht-transpose gereğince eşlenik operatör $-H$'dir.
:::

::: check chk:hht-truncations
1. Her $\varepsilon > 0$ için $H_\varepsilon 1_{[0,1]}(\frac12)$'yi bulun.
2. @thm:hht-cotlar teoreminin ispatı zayıf sınırı nerede kullanır ve neden $L^p$ üzerindeki sınırı kullanmaz?
3. $f$, @eq:hht-not-integrable eşitsizliğindeki fonksiyon olsun. @thm:hht-cotlar teoreminin iki biçimi $H^* f$ hakkında ne söyler?
:::
