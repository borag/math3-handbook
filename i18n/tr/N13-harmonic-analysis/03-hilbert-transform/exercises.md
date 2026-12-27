---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/03-hilbert-transform/exercises.md
source_hash: "3588831f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hht-two-blocks {level=1}
$E = [0, 1] \cup [2, 3]$ olsun. $H 1_E$'yi ve $x = \frac32$'deki değerini bulun.
:::

::: exercise exr:hht-scaling {level=1}
$f \in L^2(\mathbb{R})$ için @eq:hht-symmetry eşitliklerini ispatlayın ve $H$'nin ötelemelerle değişmeli olduğunu ispatlayın.
:::

::: exercise exr:hht-even {level=1}
$f \in L^2(\mathbb{R})$ çift fonksiyon olsun. $Hf$'nin tek fonksiyon olduğunu gösterin. $f$ tek fonksiyonsa ne geçerlidir?
:::

::: exercise exr:hht-sine {level=1}
$u$, dönüşümü $\xi_j \ne 0$ noktalarındaki nokta kütlelerin sonlu bir toplamı olan ılımlı bir distribüsyon olsun. $Hu$'yu $\widehat{Hu} = -i \operatorname{sgn}(\xi) \, \hat u$ ile tanımlarız. $H \cos$ ve $H \sin$'i bulun.
:::

::: exercise exr:hht-transpose {level=2}
$1 < p < \infty$ olmak üzere $f \in L^p(\mathbb{R})$ ve $g \in L^{p'}(\mathbb{R})$ için $\int (Hf) \, g \, dx = - \int f \, (Hg) \, dx$ olduğunu ispatlayın.
:::

::: exercise exr:hht-mean-zero {level=2}
$f \in L^1(\mathbb{R})$ ve $Hf \in L^1(\mathbb{R})$ olsun. $\int f \, dx = 0$ olduğunu ispatlayın. $I = \int f \ne 0$ ise $T < |x| < 2T$ kümeleri üzerinde $Hf$'yi $\frac{I}{\pi x}$ ile karşılaştırın.
:::

::: exercise exr:hht-square {level=2}
@lem:hht-square lemmasını ispatlayın. $m(\eta) = -i \operatorname{sgn} \eta$ olsun. Önce $\xi$, $\eta$ ve $\xi - \eta$'nın hiçbiri $0$ değilse $m(\eta) m(\xi - \eta) = 1 + m(\xi) \big( m(\eta) + m(\xi - \eta) \big)$ olduğunu gösterin.
:::

::: exercise exr:hht-dual-norm {level=2}
$1 < p < \infty$ olsun. $H$'nin $L^p(\mathbb{R})$ üzerindeki normunun $L^{p'}(\mathbb{R})$ üzerindekiyle aynı olduğunu ispatlayın.
:::

::: exercise exr:hht-l1-divergence {level=2}
$S_N f$ kısmi toplamlarının $L^1(\mathbb{T})$'de yakınsamadığı bir $f \in L^1(\mathbb{T})$'nin bulunduğunu gösterin. $S_N$'yi Fejér çekirdeklerine uygulayın.
:::

::: exercise exr:hht-characterization {level=3}
@prop:hht-characterization önermesini ispatlayın. $g(x) = e^{-\pi x^2}$ olsun ve $T$'nin, dönüşümü $m = \widehat{Tg} / \hat g$ ile çarpma olduğunu gösterin.
:::

::: exercise exr:hht-growth {level=3}
$E$'nin ölçüsü sonlu ve $1 < p < \infty$ olsun. Şunu ispatlayın:
$$ \lVert H 1_E \rVert_p^p = \frac{4 \, \Gamma(p + 1)}{\pi^p} \, |E| \sum_{j \ge 0} \frac{1}{(2j + 1)^p} . $$
$N_p \ge \frac{p}{e \pi}$ sonucunu çıkarın. $p = 2$ ve $p = 4$ için hangi değeri elde edersiniz?
:::

::: exercise exr:hht-two-intervals {level=3}
$E = [0, 1] \cup [2, 3]$ ve $\alpha > 0$ olmak üzere $k = e^{\pi \alpha}$ olsun. $\{ H 1_E > \alpha \}$'nın dört aralığını açık olarak bulun. Her denklemin köklerini uç noktalardaki işaretlerle sayın ve $E$ için @thm:hht-stein-weiss teoremini kontrol edin.
:::

::: exercise exr:hht-cotangent {level=3}
$f$, $\mathbb{T}$ üzerinde iki kez sürekli türevlenebilir olsun. Şunu ispatlayın:
$$ \tilde f(x) = \lim_{\varepsilon \to 0} \int_{\varepsilon < |y| < 1/2} f(x - y) \cot(\pi y) \, dy . $$
:::

::: exercise exr:hht-rademacher {level=3}
$j \ge 1$ için $(0, 1)$ üzerinde $r_j(x) = \operatorname{sgn} \sin(2^j \pi x)$ olsun ve $\sum |a_j|^2 < \infty$ olsun. $\sum_j a_j r_j$'nin hemen her yerde yakınsadığını ispatlayın. @thm:hht-rademacher-menshov ile karşılaştırın.
:::

::: exercise exr:hht-best-constants {level=4 source=pichorides1972}
$1 < p < 2$ için $N_p \ge \tan \frac{\pi}{2p}$ ve $p > 2$ için $N_p \ge \cot \frac{\pi}{2p}$ olduğunu ispatlayın. $0 < a < \frac1p$ için, esas kuvvetle alınan $G(z) = \big( i \frac{z + 1}{z - 1} \big)^a - i^a$'nın gerçek eksendeki sınır değerlerini kullanın.
:::

::: exercise exr:hht-kolmogorov-proof {level=4}
Bu, @eq:hht-weak eşitsizliğinin analitik fonksiyonlarla bir ispatıdır. $f \ge 0$ sınırlı ve kompakt destekli olsun, $\operatorname{Im} z > 0$ için $F(z) = \frac{i}{\pi} \int \frac{f(y)}{z - y} \, dy$ ve $\Phi = \frac{F}{F + \alpha}$ olsun. $\operatorname{Re} \Phi \ge 0$ olduğunu ve $|F| \ge \alpha$ olan yerde $\operatorname{Re} \Phi \ge \frac12$ olduğunu gösterin. $\Phi$'nin yatay bir doğru üzerinde integralini alın ve $|\{ |Hf| > \alpha \}| \le \frac2\alpha \lVert f \rVert_1$'i ispatlayın. Gerçek $f$ için hangi sabit çıkar?
:::

::: exercise exr:hht-compute {level=2 compute=true}
$n = 16, 64, 256$ için $|a_k| = n^{-1/2}$ olan ve argümanları rastgele olan $a_1, \dots, a_n$ rastgele sayılarını seçin ve $f = \sum_{k=1}^n a_k e_k$ olsun. $\max_{j \le n} \big| \sum_{k \le j} a_k e_k \big|$ maksimal fonksiyonunun $L^2(\mathbb{T})$'deki normunu bir ızgara üzerinde hesaplayın. @lem:hht-dyadic-max lemmasının sınırıyla karşılaştırın.
:::

::: exercise exr:hht-lean {level=2 lean=true}
Farklı $x, y, z$ gerçek sayıları için şunu Lean'de ispatlayın:
$$ \frac{1}{(x - y)(y - z)} + \frac{1}{(y - z)(z - x)} + \frac{1}{(z - x)(x - y)} = 0 . $$
Bu özdeşlik @lem:hht-square lemmasının $2 H(f \, Hf)$ terimine nasıl götürür?
:::

::: lean exr:hht-lean
:::

## Konuşalım

- Kötü bir parçanın integralinin $0$ olmasının neden büyüklüğü için bir sınırdan daha değerli olduğunu bir sınıf arkadaşınıza öğretin.
- Tartışın: bu bölümde @thm:hht-riesz teoreminin birkaç ispatı var. Bunların hangileri $\mathbb{R}^n$'de işleyebilir?
- Proje: elle çizdiğiniz bir $E$ kümesi için $H 1_E$'nin düzey kümelerini çizdirin ve ölçülerini kontrol edin.
