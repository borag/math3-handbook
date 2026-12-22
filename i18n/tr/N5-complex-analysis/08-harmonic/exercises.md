---
title: Alıştırmalar
source: content/N5-complex-analysis/08-harmonic/exercises.md
source_hash: "ce34c45b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:harm-conjugates {level=1}
Her fonksiyon için bir harmonik eşlenik ve $\operatorname{Re} f = u$ olan holomorf bir $f$ bulun.

1. $\mathbb{C}$ üzerinde $u = x^2 - y^2 + 3xy$.
2. $\mathbb{C}$ üzerinde $u = e^{-y} \sin x$.
3. $\mathbb{C} \setminus \{0\}$ üzerinde $u = \frac{y}{x^2 + y^2}$.
:::

::: exercise exr:harm-poisson-trig {level=1}
$g(t) = \cos^3 t$ ve $g(t) = \sin t \cos t$ fonksiyonlarının Poisson integrallerini $x$ ve $y$ cinsinden polinomlar olarak bulun. Her birinin harmonik olduğunu kontrol edin.
:::

::: exercise exr:harm-mean-x2y2 {level=1}
$u = x^2 - y^2$ ve $a = \alpha + i\beta$ olsun. $|z - a| = r$ çemberi üzerinde $u$'nun ortalamasını doğrudan integral alarak hesaplayın ve her $r > 0$ için bunun $u(a)$ olduğunu kontrol edin.
:::

::: exercise exr:harm-abs-cos {level=2}
Diskte, $g(\theta) = |\cos \theta|$ sınır değerleriyle Dirichlet problemini bir seri olarak çözün. $|\cos t| = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k \ge 1} \frac{(-1)^{k + 1}}{4k^2 - 1} \cos 2kt$ eşitliğini kullanın. $u(0)$ ve $u(1/2)$ değerlerini üç basamağa kadar bulun.
:::

::: exercise exr:harm-unbounded {level=2}
1. $u = \operatorname{Im} z$ ve $u = \operatorname{Im}(-1/z)$ fonksiyonlarının $\mathbb{H}$ üzerinde harmonik olduğunu, gerçek eksene kadar sürekli olduğunu (ikincisi için $0$ hariç) ve gerçek eksen üzerinde $0$ olduğunu gösterin. Demek ki sınırsız bir bölgede Dirichlet probleminin birçok çözümü olabilir.
2. $u$, $\mathbb{H}$ üzerinde sınırlı ve harmonik olsun, kapanışında sürekli olsun ve $\mathbb{R}$ üzerinde $0$ olsun. @thm:harm-schwarz-reflection ve @cor:harm-liouville sonuçlarını kullanarak $u = 0$ olduğunu gösterin.
:::

::: exercise exr:harm-half-plane {level=2}
@prop:harm-half-plane sonucunu kullanarak $g(t) = \frac{1}{1 + t^2}$ sınır değerlerine sahip, $\mathbb{H}$ üzerinde sınırlı harmonik fonksiyonu bulun. İpucu: $g = \operatorname{Re} \frac{i}{t + i}$ ve $\frac{i}{z + i}$, $\mathbb{H}$ üzerinde holomorf ve sınırlıdır.
:::

::: exercise exr:harm-source-vortex {level=2}
1. Yarıklı düzlemde $\Phi = \operatorname{Log} z$ olsun. @eq:harm-velocity ile verilen hız vektörünün $z/|z|^2$ olduğunu ve bunun $\mathbb{C} \setminus \{0\}$ kümesine genişlediğini gösterin. Akım çizgilerini bulun ve hızın her $|z| = r$ çemberinden dışarı akısının $2\pi$ olduğunu gösterin. Bu akış bir kaynaktır.
2. Aynısını $\Phi = -i \operatorname{Log} z$ için yapın. Hızın $iz/|z|^2$ olduğunu, akım çizgilerinin çemberler olduğunu ve $|z| = r$ çevresindeki $\oint v \cdot T \, ds$ dolaşımının $2\pi$ olduğunu gösterin. Bu akış bir girdaptır.
:::

::: exercise exr:harm-step {level=2}
@eq:harm-step eşitliğini ispatlayın. @eq:harm-poisson-series içinde $g(t) = \frac{1}{2} + \frac{2}{\pi} \sum_{k \text{ tek}} \frac{\sin kt}{k}$ Fourier serisini ve $|z| < 1$ için $\operatorname{Log} \frac{1 + z}{1 - z} = 2 \sum_{k \text{ tek}} \frac{z^k}{k}$ serisini kullanın. Sonra $\operatorname{Arg} \frac{1 + z}{1 - z} = \arctan \frac{2r \sin\theta}{1 - r^2}$ olduğunu gösterin.
:::

::: exercise exr:harm-schwarz-example {level=2}
$g(t) = \frac{1}{5 - 4\cos t}$ olsun. $g = \frac{1}{3} P_{1/2}$ olduğunu gösterin. Çember üzerinde $\operatorname{Re} f = g$ olan ve $f(0)$ gerçek olan, $\bar{\mathbb{D}}$'nin bir komşuluğunda holomorf $f$ fonksiyonunu önce @prop:harm-schwarz-formula ile, sonra @eq:harm-kernel-complex ile bulun.
:::

::: exercise exr:harm-poisson-proof {level=3}
Bu alıştırma @thm:harm-poisson-formula sonucunu Cauchy integral formülünden ispatlar. $f$, $R > 1$ için $D(0, R)$ üzerinde holomorf olsun ve $0 < |z| < 1$ olsun.

1. $z^* = 1/\bar z$ koyun. $\oint_{|\zeta| = 1} \frac{f(\zeta)}{\zeta - z^*} \, d\zeta = 0$ olduğunu gösterin.
2. $|\zeta| = 1$ için şunu gösterin:
$$ \frac{1}{\zeta - z} - \frac{1}{\zeta - z^*} = \frac{1}{\zeta} \cdot \frac{1 - |z|^2}{|\zeta - z|^2} . $$
3. $f(z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{1 - |z|^2}{|e^{it} - z|^2} f(e^{it}) \, dt$ olduğunu sonuçlandırın ve $u = \operatorname{Re} f$ için @eq:harm-poisson eşitliğini çıkarın.
:::

::: exercise exr:harm-dirichlet-proof {level=3}
$g$ fonksiyonunun periyodu $2\pi$ olsun, sınırlı olsun ve $[0, 2\pi)$ içinde sonlu sayıda sıçrama dışında sürekli olsun.

1. $P[g]$ fonksiyonunun $\mathbb{D}$ üzerinde harmonik olduğunu gösterin.
2. @thm:harm-dirichlet-disc ispatını uyarlayarak, $g$ fonksiyonu $\theta_0$ noktasında sürekli ise $z \to e^{i\theta_0}$ iken $P[g](z) \to g(\theta_0)$ olduğunu gösterin.
3. Tek yönlü limitleri $g(\theta_0^-)$ ve $g(\theta_0^+)$ olan bir $\theta_0$ sıçrama noktasında, $r \to 1$ iken $P[g](re^{i\theta_0}) \to \frac{1}{2} \big( g(\theta_0^-) + g(\theta_0^+) \big)$ olduğunu gösterin. İpucu: @eq:harm-step fonksiyonunun $\theta_0$ kadar döndürülmüş bir katını çıkarın.
:::

::: exercise exr:harm-harnack-proof {level=3}
$u \ge 0$, $D(a, R)$ üzerinde harmonik olsun.

1. @thm:harm-harnack sonucunu kullanarak $|\nabla u(a)| \le \frac{2}{R} u(a)$ olduğunu gösterin. İpucu: bir birim vektör $e$ ve küçük $h > 0$ için $u(a + he)$ ile $u(a)$ değerlerini karşılaştırın.
2. $2$ sabitinin en iyi sabit olduğunu, $\mathbb{D}$ üzerinde $\operatorname{Re} \frac{1 + z}{1 - z}$ fonksiyonuyla gösterin.
3. @cor:harm-liouville sonucunu yeniden çıkarın: $\mathbb{C}$ üzerinde pozitif bir harmonik fonksiyonun gradyanı $0$'dır.
:::

::: exercise exr:harm-reflection-proof {level=3}
1. $f$, bir $W$ açık kümesi üzerinde holomorf olsun ve $W^* = \{ \bar z : z \in W \}$ olsun. Fark oranlarıyla $z \mapsto \overline{f(\bar z)}$ fonksiyonunun $W^*$ üzerinde holomorf olduğunu gösterin.
2. @thm:harm-schwarz-reflection teoreminin 2. maddesini [[morera-theorem]] ile ikinci bir yoldan ispatlayın. Önce bir kenarı $I$ üzerinde olan $T \subseteq U$ üçgeni için $\oint_{\partial T} F(z) \, dz = 0$ olduğunu gösterin. Bu kenarı $\varepsilon$ kadar yukarı kaydırın ve $F$ fonksiyonunun kompakt kümeler üzerindeki düzgün sürekliliğini kullanın.
:::

::: exercise exr:harm-perron {level=4 source=perron1923}
Bir $U$ açık kümesi üzerinde sürekli bir $v$ fonksiyonuna, her $a \in U$ için $0 < r < \rho_a$ olmak üzere $v(a) \le \frac{1}{2\pi} \int_0^{2\pi} v(a + re^{it}) \, dt$ eşitsizliğini sağlayan bir $\rho_a$ yarıçapı varsa alt harmonik denir. $U$ sınırlı bir bölge ve $g$, $\partial U$ üzerinde sürekli olsun.

1. Alt harmonik bir fonksiyonun maksimum ilkesini sağladığını ve iki alt harmonik fonksiyonun maksimumunun alt harmonik olduğunu gösterin.
2. $v$ alt harmonik olsun ve $\bar D(a, r) \subseteq U$ olsun. $D(a, r)$ üzerinde $v$ yerine, çember üzerindeki değerlerinin Poisson integralini koyun. Yeni fonksiyonun alt harmonik olduğunu ve $v$'den küçük olmadığını gösterin.
3. $\mathcal{P}$, $\zeta \in \partial U$ için $\limsup_{z \to \zeta} v(z) \le g(\zeta)$ koşulunu sağlayan, $U$ üzerindeki alt harmonik $v$ fonksiyonlarının kümesi olsun ve $u = \sup_{v \in \mathcal{P}} v$ koyun. 1. ve 2. maddeleri ve @thm:harm-harnack-principle sonucunu kullanarak $u$ fonksiyonunun harmonik olduğunu gösterin. Bu, Perron yöntemidir.
4. $U = D'(0, 1)$ olsun, birim çember üzerinde $g = 0$ ve $g(0) = 1$ olsun. $u = 0$ olduğunu, yani Dirichlet probleminin çözümünün olmadığını gösterin. İpucu: $v \in \mathcal{P}$ ve $\varepsilon > 0$ için $v + \varepsilon \log |z|$ fonksiyonuna maksimum ilkesini uygulayın.
:::

::: exercise exr:harm-harnack-removable {level=4 source=harnack1887}
$u$, delinmiş $D'(0, 1)$ diski üzerinde harmonik ve sınırlı olsun.

1. $w$, $D(0, 1/2)$ üzerinde $u$'nun sınır değerleriyle Dirichlet problemini çözsün ve $0 < |z| \le 1/2$ üzerinde $h = u - w$ koyun. $\delta < |z| < 1/2$ dairesel halkalarında maksimum ilkesini kullanarak, $\varepsilon > 0$ için $h + \varepsilon \log(2|z|) \le 0$ olduğunu gösterin.
2. $\varepsilon \to 0$ yapın ve aynısını $-h$ için yapın. $u = w$ olduğunu, yani $u$'nun $D(0, 1)$ üzerinde harmonik bir fonksiyona genişlediğini sonuçlandırın.
3. $\log |z|$ fonksiyonunun genişlemediğini gösterin. Hangi varsayım sağlanmıyor?
:::

::: exercise exr:harm-compute {level=2 compute=true}
1. `examples/N5/poisson` ile ya da kendi programınızla $|\cos t|$ fonksiyonunun Poisson integralini $z = 0.5$ noktasında $N = 16$, $64$ ve $256$ ile hesaplayın. Sonucu @exr:harm-abs-cos ile karşılaştırın. Hata ne kadar hızlı azalıyor ve neden bir trigonometrik polinomdakinden daha yavaş?
2. Aynı problemi $m = 20$, $40$ ve $80$ ile gevşetme yoluyla çözün ve $z = 0.5$ düğümündeki değeri Poisson integraliyle karşılaştırın.
:::

::: exercise exr:harm-lean {level=2 lean=true}
Mathlib ortalama değer özelliğini `InnerProductSpace.HarmonicOnNhd.circleAverage_eq` ile ifade eder. $f$, `closedBall c |R|` kümesinin bir komşuluğunda harmonik ise `circleAverage f c R = f c` olur. Bunu kullanarak, böyle bir komşulukta harmonik olan iki $u$ ve $w$ fonksiyonu için $u - w$ fonksiyonunun çember ortalamasının $u(c) - w(c)$ olduğunu gösterin.
:::

::: lean exr:harm-lean
:::
