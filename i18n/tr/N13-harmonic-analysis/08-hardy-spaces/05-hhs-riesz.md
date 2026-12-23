---
title: "Riesz dönüşümleri belirler"
source: content/N13-harmonic-analysis/08-hardy-spaces/05-hhs-riesz.md
source_hash: "500ad881"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@def:hcz-riesz-transform tanımındaki $R_j$ Riesz dönüşümleri de $f$'nin $H^1$'de olup olmadığını bize söyler.

::: theorem thm:hhs-riesz (Riesz dönüşümleri ve $H^1$) {lean="none: new; Mathlib has no singular integrals and no Hardy spaces"}
$f \in L^1(\mathbb{R}^n)$ olsun. Ancak ve ancak $R_1 f, \dots, R_n f$'nin hepsi $L^1(\mathbb{R}^n)$'de ise $f \in H^1(\mathbb{R}^n)$'dir. Yalnızca $n$'ye bağlı, şunu sağlayan bir $C$ vardır:
$$ \frac1C \lVert f \rVert_{H^1} \le \lVert f \rVert_1 + \sum_{j=1}^n \lVert R_j f \rVert_1 \le C \lVert f \rVert_{H^1} . $$ {#eq:hhs-riesz}
$n = 1$ için koşul $Hf \in L^1(\mathbb{R})$'dir.
:::

İkinci eşitsizlik @thm:hhs-singular teoremidir. Birincisi için ispatı $n = 1$ durumunda veriyoruz. $n \ge 2$ için teorem Fefferman ve Stein'ındır [@feffermanstein1972] ve [@stein1993, Bölüm III] içinde bir ispat vardır.

$n = 1$ için fikir: gerçek $f$ için $f + i Hf$ fonksiyonu, üst yarı düzlemdeki analitik bir $G$ fonksiyonunun sınır değeridir. Her noktada $|G|^{1/2}$, küçük çemberler üzerindeki ortalamasını aşmaz. Demek ki $|f + i Hf| \in L^1$ yerine $|f + i Hf|^{1/2} \in L^2$ için maksimal teoremi kullanabiliriz.

::: lemma lem:hhs-square-root (Analitik bir fonksiyonun karekökü) {lean="none: new; Mathlib has subharmonic functions, but no statement on powers of analytic functions"}
$G$, bir $U \subseteq \mathbb{C}$ açık kümesi üzerinde holomorf olsun. Her $z_0 \in U$ ve bütün küçük $r > 0$ için
$$ |G(z_0)|^{1/2} \le \frac{1}{2\pi} \int_0^{2\pi} |G(z_0 + r e^{is})|^{1/2} \, ds . $$ {#eq:hhs-square-root}
:::

::: proof
$G(z_0) = 0$ ise sol taraf $0$'dır. $G(z_0) \ne 0$ ise $z_0$ çevresindeki bir $D$ diskinde $G$'nin hiç sıfırı yoktur. @cor:cint-log-simply-connected gereğince $D$ üzerinde $g^2 = G$ olan holomorf bir $g$ vardır. Demek ki $D$ üzerinde $|G|^{1/2} = |g|$'dir. @prop:cif-mean-value gereğince $g(z_0)$, $g$'nin $D$ içinde $z_0$ çevresindeki her çember üzerindeki ortalamasıdır ve $|g(z_0)|$, $|g|$'nin ortalamasını aşmaz.
:::

@fig:hhs-subharmonic, $G$'nin bir sıfırı çevresinde bir çember ile onun yakınında bir çember gösteriyor.

::: figure fig:hhs-subharmonic {fig=n13-hhs-subharmonic width=0.95}
$G(z) = z (z + 2)$ fonksiyonu, $r = 0.4$ ve iki merkez için $|z - z_0| = r$ çemberi üzerinde: $z_0 = 0$ sıfırı (solda) ve $z_0 = 0.3$ (sağda). Eğriler, açıya göre $|G|$ ve $|G|^{1/2}$'dir, kesikli çizgiler bunların ortalamaları, noktalar $z_0$'daki değerleridir.
:::

::: proof (@thm:hhs-riesz teoreminin ispatı)
*$n = 1$ için birinci eşitsizlik.* $H$ operatörü gerçek fonksiyonları gerçek fonksiyonlara götürür. Demek ki $\operatorname{Re} f$ ve $\operatorname{Im} f$'nin dönüşümleri de integrallenebilirdir ve gerçek $f$'yi ele almak yeter. $f, Hf \in L^1(\mathbb{R})$ ve $h = f + i Hf$ olsun. $x \in \mathbb{R}$ ve $t > 0$ için şöyle olsun:
$$ G(x + it) = \frac i\pi \int_{\mathbb{R}} \frac{f(y)}{x + it - y} \, dy = (P_t * f)(x) + i \, (Q_t * f)(x) , \qquad Q_t(x) = \frac{x}{\pi (x^2 + t^2)} . $$
Demek ki $G$, $t > 0$ için holomorftur. Her $\varepsilon > 0$ ve $t \ge \varepsilon$ için $|G(x + it)| \le \frac{1}{\pi \varepsilon} \lVert f \rVert_1$'dir. Baskın yakınsaklık gereğince, $t \ge \varepsilon$ içinde $|x| + t \to \infty$ iken $G(x + it) \to 0$'dır.

*Sınır değerleri.* @thm:hmx-fatou gereğince hemen her yerde $P_\varepsilon * f \to f$'dir. $q = Q_1 - \frac{1}{\pi x} 1_{\{|x| > 1\}}$ olsun. Bu fonksiyon tek fonksiyondur ve $|q| \le P_1$'dir, çünkü $|x| > 1$ için $q(x) = - \frac{1}{\pi x (x^2 + 1)}$'dir. Demek ki $Q_\varepsilon * f = H_\varepsilon f + f * q_\varepsilon$'dur; burada $H_\varepsilon f$, @eq:hht-pointwise içindeki integraldir. $\int q = 0$ olduğundan
$$ |f * q_\varepsilon(x)| = \Big| \int \big( f(x - y) - f(x) \big) \, q_\varepsilon(y) \, dy \Big| \le \int P_\varepsilon(y) \, |f(x - y) - f(x)| \, dy . $$
@thm:hmx-fatou teoreminin ispatı, sağ tarafın $f$'nin her $x$ Lebesgue noktasında $0$'a yakınsadığını gösterir. @eq:hht-pointwise gereğince hemen her yerde $H_\varepsilon f \to Hf$'dir. Buradan hemen her $x$ için $G(x + i\varepsilon) \to h(x)$'tir. Üstelik $W = H^* f + 2 Mf$ ile $|G(x + i\varepsilon)| \le W(x)$'tir ve @cor:hht-pointwise ve @thm:ldiff-maximal-inequality gereğince $|\{W > \alpha\}| \le \frac C\alpha \lVert f \rVert_1$'dir.

*Harmonik bir majorant.* $\varepsilon > 0$'ı sabit tutalım. $x \mapsto |G(x + i\varepsilon)|^{1/2}$ fonksiyonu süreklidir ve sonsuzda $0$'a yakınsar. $u$ onun Poisson genişlemesi olsun. $t > 0$ için harmoniktir ve @thm:fpde-half-plane gereğince $t \ge 0$ için süreklidir. O da sonsuzda $0$'a yakınsar. Kompakt destekli sınır değerleri için bu, $P_t(x) \le \frac{1}{\pi \sqrt{x^2 + t^2}}$'den çıkar ve sınır değerlerinin geri kalanı düzgün olarak küçük yapılabilir.

$t \ge 0$ için $V(x, t) = |G(x + i(t + \varepsilon))|^{1/2} - u(x, t)$ olsun. $V$ süreklidir, $t = 0$ için $0$'dır ve sonsuzda $0$'a yakınsar. $V$ bir yerde pozitifse bir $m > 0$ en büyük değeri vardır. $V = m$ olan küme $t > 0$ yarı düzleminde kapalıdır. @lem:hhs-square-root ve $u$'nun ortalama değer özelliği (@thm:harm-mean-value) gereğince $V$, küçük çemberler üzerindeki ortalamasını aşmaz, dolayısıyla küme aynı zamanda açıktır. O zaman bütün $t > 0$ için $V = m$'dir ve bu, $t = 0$ için $V = 0$ ile çelişir. Demek ki $V \le 0$'dır, yani
$$ |G(x + i(t + \varepsilon))|^{1/2} \le \int P_t(x - y) \, |G(y + i\varepsilon)|^{1/2} \, dy . $$ {#eq:hhs-majorant}

*$\varepsilon \to 0$ limiti.* İntegralin içindeki fonksiyon en çok $P_t(x - y) W(y)^{1/2}$'dir. Bu fonksiyon integrallenebilirdir: $W \le 1$ olan yerde en çok $P_t(x - y)$'dir ve $\{W > 1\}$ kümesinin ölçüsü sonludur, dolayısıyla @prop:hmx-kolmogorov gereğince $W^{1/2}$ onun üzerinde integrallenebilirdir. Baskın yakınsaklık gereğince
$$ |(P_t * f)(x)| \le |G(x + it)| \le \Big( \int P_t(x - y) \, |h(y)|^{1/2} \, dy \Big)^2 \le \big( M(|h|^{1/2})(x) \big)^2 . $$
Son adım, $|h|^{1/2} \in L^2$ için @prop:hmx-poisson önermesinin 3. maddesidir. $M$, $L^2$ üzerinde sınırlı olduğundan
$$ \Big\lVert \sup_{t > 0} |P_t * f| \Big\rVert_1 \le C \int |h| \, dx \le C \big( \lVert f \rVert_1 + \lVert Hf \rVert_1 \big) . $$ {#eq:hhs-poisson-maximal}

*Poisson çekirdeğinden $M_\Phi$'ye.* $P_1$ çekirdeği yalnızca $x^{-2}$ gibi azalır. Ama üç genleştirilmişinin bir toplamı daha hızlı azalır:
$$ \Phi = \frac52 P_1 - 2 P_2 + \frac12 P_3 = \frac{60}{\pi (1 + x^2)(4 + x^2)(9 + x^2)} . $$
Burada $L = 5$'tir, dolayısıyla $\lVert \Phi \rVert_{(L)} < \infty$'dur ve $\int \Phi = 1$'dir. $\Phi_t = \frac52 P_t - 2 P_{2t} + \frac12 P_{3t}$'dir, dolayısıyla $M_\Phi f \le 5 \sup_t |P_t * f|$'dir. @thm:hhs-maximal ve @eq:hhs-poisson-maximal gereğince $f \in H^1$ ve $\lVert f \rVert_{H^1} \le C (\lVert f \rVert_1 + \lVert Hf \rVert_1)$'dir.
:::

Gerçek $f$'ye geçiş adımı gereklidir. Karmaşık $f$ için $f + i Hf$ fonksiyonu $f$'yi denetlemez: bütün $\xi > 0$ için $\hat f(\xi) = 0$ ise bu fonksiyon $0$'dır.

::: corollary cor:hhs-hilbert ($H^1$ üzerinde Hilbert dönüşümü) {lean="none: new; Mathlib has no Hardy spaces of functions on the space"}
Hilbert dönüşümü $H^1(\mathbb{R})$'yi kendisinin üzerine götürür ve $f \in H^1(\mathbb{R})$ için $H(Hf) = -f$'dir.
:::

::: proof
$f_m$'ler atomların katlarının sonlu toplamları olmak üzere, $H^1$'de $f_m \to f$ olsun. O zaman @thm:hhs-singular gereğince $L^1$'de $Hf_m \to Hf$'dir, dolayısıyla ölçüde $H(Hf_m) \to H(Hf)$'dir. $f_m \in L^2$ olduğundan $H(Hf_m) = -f_m$'dir. Demek ki $H(Hf) = -f$'dir. Şimdi $Hf$ ve $H(Hf)$, $L^1$'dedir ve @thm:hhs-riesz, $Hf \in H^1$ verir.
:::

Özel olarak, $f$ ve $Hf$, $L^1(\mathbb{R})$'de ise $\int f = \int Hf = 0$'dır.

::: check chk:hhs-riesz
1. İspat $|G|^{1/2}$'yi nerede kullanır ve $|G|$ neden işe yaramaz?
2. $f(x) = \frac{1}{1 + x^2}$, $H^1(\mathbb{R})$'de midir? Peki $g(x) = \frac{x}{(1 + x^2)^2}$ için yanıt nedir?
3. $\Phi = \frac52 P_1 - 2P_2 + \frac12 P_3$ için $\int \Phi = 1$ olduğunu kontrol edin ve $\Phi$'nin sonsuzdaki $x^{-2}$ ve $x^{-4}$ terimlerini bulun.
:::
