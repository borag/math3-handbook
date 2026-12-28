---
title: Karesel ortalamada türevlenebilirlik
source: content/P7-mathematical-statistics/10-contiguity/05-cgla-dqm.md
source_hash: "8b56d093"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi modeller, olabilirlik oranının normal bir limiti olması için yeterince pürüzsüzdür?

$\{P_\theta : \theta \in \Theta\}$, $\Theta \subseteq \mathbb{R}^k$, $\mathcal{X}$ üzerindeki σ-sonlu bir $\mu$ ölçüsüne göre $p_\theta$ yoğunlukları olan bir model olsun. $\Theta$, $\theta_0$ çevresinde bir yuvar içersin. $L^2(\mu)$'daki norm $\lVert \cdot \rVert$'dir. $\sqrt{p_\theta}$ fonksiyonunun normu $1$'dir ve $\lVert \sqrt{p_\theta} - \sqrt{p_{\theta_0}} \rVert$ Hellinger uzaklığıdır (@def:umpt-hellinger).

::: definition def:cgla-dqm (Karesel ortalamada türev)
Şu koşulu sağlayan ölçülebilir bir $s_{\theta_0} \colon \mathcal{X} \to \mathbb{R}^k$ dönüşümü varsa model $\theta_0$'da **karesel ortalamada türevlenebilir**dir (differentiable in quadratic mean):
$$ \int \Big( \sqrt{p_{\theta_0 + h}} - \sqrt{p_{\theta_0}} - \tfrac12 h^{\mathsf T} s_{\theta_0} \sqrt{p_{\theta_0}} \Big)^2 d\mu = o(\lvert h \rvert^2) , \quad h \to 0 . $$ {#eq:cgla-dqm}
$s_{\theta_0}$ dönüşümü, $\theta_0$'daki [[score-function|skordur]].
:::

$\frac12$ çarpanı $\nabla \sqrt{p_\theta} = \frac12 (\nabla \ln p_\theta) \sqrt{p_\theta}$ eşitliğinden gelir. Ama tanım, tek tek $x$'lerin hiçbirinde bir türevin var olmasını istemez.

*Biriciklik.* $s$ ve $\tilde s$'nin ikisi de @eq:cgla-dqm koşulunu sağlıyorsa $\lVert h^{\mathsf T} (s - \tilde s) \sqrt{p_{\theta_0}} \rVert = o(\lvert h \rvert)$ olur. Sol taraf $h$'ye göre homojendir, dolayısıyla $0$'dır. Demek ki $P_{\theta_0}$'a göre hemen hemen kesin olarak $s = \tilde s$'dir ve bundan daha fazlası belirlenmez.

*Kayan kütle.* $\{ p_{\theta_0} = 0 \}$ kümesi üzerinde integralin içi $p_{\theta_0 + h}$'dir. Demek ki @eq:cgla-dqm şu koşulu içerir:
$$ P_{\theta_0 + h} ( p_{\theta_0} = 0 ) = o(\lvert h \rvert^2) . $$ {#eq:cgla-new-mass}

::: proposition prop:cgla-dqm-score (Skor, bilgi ve uzaklık) {lean="none: not in Mathlib"}
Model $\theta_0$'da karesel ortalamada türevlenebilir olsun. O zaman $E_{\theta_0} \lvert s_{\theta_0} \rvert^2 < \infty$ ve $E_{\theta_0} s_{\theta_0} = 0$'dır. $I(\theta_0) = E_{\theta_0} s_{\theta_0} s_{\theta_0}^{\mathsf T}$ bilgi matrisiyle şu sağlanır:
$$ H^2(P_{\theta_0 + h}, P_{\theta_0}) = \tfrac14 \, h^{\mathsf T} I(\theta_0) \, h + o(\lvert h \rvert^2) , \quad h \to 0 . $$ {#eq:cgla-hellinger}
:::

::: proof
$r_h = \sqrt{p_{\theta_0 + h}}$, $g_h = \frac12 h^{\mathsf T} s_{\theta_0} r_0$ ve $R_h = r_h - r_0 - g_h$ olsun. Küçük $h$ için @eq:cgla-dqm içindeki integral sonludur, dolayısıyla $g_h = r_h - r_0 - R_h$, $L^2(\mu)$'dadır. $h$'yi eksenler boyunca alınca bu, $E_{\theta_0} \lvert s_{\theta_0} \rvert^2$'nin sonlu olduğunu gösterir. $\lVert g_h \rVert^2 = \frac14 h^{\mathsf T} I(\theta_0) h$ ve $\lVert R_h \rVert = o(\lvert h \rvert)$'dir.

*Uzaklık.* $H^2 = \lVert r_h - r_0 \rVert^2 = \lVert g_h + R_h \rVert^2 = \lVert g_h \rVert^2 + o(\lvert h \rvert^2)$.

*Ortalama.* $r_h$'nin de $r_0$'ın da normu $1$'dir. Buradan şu çıkar:
$$ 0 = \lVert r_h \rVert^2 - \lVert r_0 \rVert^2 = 2 \langle r_0, g_h \rangle + 2 \langle r_0, R_h \rangle + \lVert r_h - r_0 \rVert^2 . $$
Son iki terim $o(\lvert h \rvert)$'dir. Demek ki $h^{\mathsf T} E_{\theta_0} s_{\theta_0} = 2 \langle r_0, g_h \rangle = o(\lvert h \rvert)$'dir. Sol taraf $h$'ye göre doğrusaldır, dolayısıyla $0$'dır.
:::

$h$ yerine $h/\sqrt n$ ile $n H^2(P_{\theta_0 + h/\sqrt n}, P_{\theta_0}) \to \frac14 h^{\mathsf T} I(\theta_0) h$ elde ederiz.

::: proposition prop:cgla-dqm-sufficient (Bilgi koşulları yeterlidir) {lean="none: Mathlib has no differentiable statistical models"}
Model, açık bir $\Theta \subseteq \mathbb{R}^k$ kümesi üzerinde bilgi koşullarını (@def:unbi-regular) sağlasın. O zaman her $\theta_0 \in \Theta$'da karesel ortalamada türevlenebilirdir ve skoru, $\nabla_\theta \ln p_\theta$'nın $\theta_0$'daki değeridir.
:::

::: proof
@lem:unbi-interchange lemmasının 2. maddesi, $r_\theta = \sqrt{p_\theta}$ ve $\dot r_\theta = \frac12 s_\theta \sqrt{p_\theta}$ ile $\lVert r_{\theta_0 + h} - r_{\theta_0} - h^{\mathsf T} \dot r_{\theta_0} \rVert = o(\lvert h \rvert)$ olduğunu söyler. Bu, @eq:cgla-dqm koşulunun kareköküdür.
:::

::: example ex:cgla-laplace (Bir köşenin zararı yoktur)
$p_\theta(x) = \frac12 e^{-\lvert x - \theta \rvert}$ ve $\theta_0 = 0$ olsun. Her $x$ için $\theta \mapsto p_\theta(x)$ fonksiyonunun $\theta = x$'te bir köşesi vardır. Demek ki bilgi koşulları sağlanmaz. $s(x) = \operatorname{sgn} x$ olsun. $t > 0$ için $x < 0$, $0 < x < t$ ve $x > t$ üzerindeki integraller afiniteyi verir:
$$ \int \sqrt{p_t \, p_0} \, dx = \tfrac12 e^{-t/2} + \tfrac t2 e^{-t/2} + \tfrac12 e^{-t/2} = \big( 1 + \tfrac t2 \big) e^{-t/2} . $$
$s$ işaretiyle birinci ve üçüncü integral birbirini götürür ve $\int s \sqrt{p_t \, p_0} \, dx = \frac t2 e^{-t/2}$ olur. Ayrıca $\int s \, p_0 \, dx = 0$ ve $\int s^2 p_0 \, dx = 1$'dir. Demek ki @eq:cgla-dqm içindeki integral şudur:
$$ \begin{aligned} & \lVert \sqrt{p_t} - \sqrt{p_0} \rVert^2 - t \int s \sqrt{p_0} \, \big( \sqrt{p_t} - \sqrt{p_0} \big) \, dx + \tfrac{t^2}{4} \\ & \quad = 2 - (2 + t) e^{-t/2} - \tfrac{t^2}{2} e^{-t/2} + \tfrac{t^2}{4} = O(t^3) . \end{aligned} $$
$t < 0$ için $p_0$'ın simetrisi aynısını verir. Demek ki model, $\operatorname{sgn} x$ skoru ve $1$ bilgisiyle, karesel ortalamada türevlenebilirdir (@fig:cgla-root-density).
:::

::: example ex:cgla-uniform-fails (Bir sıçramanın zararı vardır)
$P_\theta$, $(0, \theta)$ üzerindeki düzgün dağılım olsun. $h > 0$ için $P_{\theta_0 + h}(p_{\theta_0} = 0) = h/(\theta_0 + h)$'dir. Bu $o(h^2)$ değildir, dolayısıyla @eq:cgla-new-mass sağlanmaz. $h < 0$ için yeni kütle yoktur, ama uzaklık sıçrama yüzünden fazla büyüktür: $H^2 = 2 - 2 \sqrt{(\theta_0 + h)/\theta_0} = \lvert h \rvert/\theta_0 + O(h^2)$. @eq:cgla-hellinger gereğince $O(h^2)$ olması gerekirdi. Demek ki model karesel ortalamada türevlenebilir değildir, tek yandan bile.
:::

::: figure fig:cgla-root-density {fig=p7-cgla-root-density width=0.98 panels=2}
$\theta = \theta_0$ için (düz) ve yakın bir parametre için (kesikli) $\sqrt{p_\theta}$ fonksiyonu, türevin öngördüğü değişimle birlikte (noktalı, düz eğriye eklenmiş). (a) Ötelemesi $0.4$ olan Laplace dağılımı. (b) $(0, 1)$ ve $(0, 1.2)$ üzerindeki düzgün dağılımlar, yeni kütle boyalı. Noktalı eğri yoktur, çünkü hiçbir türev uymaz.
:::

::: check chk:cgla-dqm
1. Laplace dağılımı için $H^2(P_t, P_0)$'ı $t^2$ mertebesine kadar hesaplayın ve @eq:cgla-hellinger ile kontrol edin.
2. Bir paranın tura olasılığı $\theta^2$'dir, $-1 < \theta < 1$. Model $\theta_0 = 0$'da karesel ortalamada türevlenebilir midir?
3. Model, $k = 1$ ile, $\theta_0$'da karesel ortalamada türevlenebilir olsun. $\eta \mapsto P_{\theta_0 + 2 \eta}$ modelinin $\eta = 0$'daki skoru nedir?
:::
