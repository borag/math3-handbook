---
title: "Pozitiflik"
source: content/N12-spectral-theory/06-quadratic-forms/06-qfrm-positivity.md
source_hash: "fa8c682a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ üzerinde, @def:fpde-heat-kernel tanımının pozitif $K_t$ Gauss fonksiyonuyla, $e^{t\Delta} f = K_t * f$'dir. Genel bir açık küme üzerinde çekirdek için bir formül yoktur ve pozitifliği formdan okuruz.

$\mu$, $\sigma$-sonlu olmak üzere $\mathcal{H} = L^2(X, \mu)$ olsun. $f \ge 0$ olması hemen her yerde $T f \ge 0$ olmasını gerektiriyorsa sınırlı bir $T$ pozitifliği koruyandır. O zaman $T$, gerçek $f = f^+ - f^-$'yi gerçek fonksiyonlara götürür ve $|T f| \le T |f|$'dir, çünkü sayılabilir yoğun bir kümedeki $\theta$'lar için $\operatorname{Re}(e^{i\theta} T f) = T \operatorname{Re}(e^{i\theta} f) \le T |f|$'dir. Böyle operatörlerin norm limitleri pozitifliği korur.

::: theorem thm:qfrm-beurling-deny (Beurling ve Deny ölçütü)
$A \ge m$, $L^2(X, \mu)$'de kapalı formu $q$ olan öz-eşlenik bir operatör olsun. Aşağıdakiler denktir.

1. Her $t > 0$ için $e^{-tA}$ pozitifliği korur.
2. $u \in Q(q)$ ise $|u| \in Q(q)$ ve $q(|u|) \le q(u)$'dur.
3. Her $\lambda > -m$ için $(\lambda + A)^{-1}$ pozitifliği korur.
:::

2\. maddeye **Beurling-Deny ölçütü** (Beurling-Deny criterion) denir (@fig:qfrm-beurling-deny).

::: proof
$A$'nın yerine $A - m$ koymak $e^{-tA}$'yı $e^{tm}$ ile çarpar, $\lambda$'yı kaydırır ve 2. maddede iki taraftan $m \lVert u \rVert^2 = m \lVert |u| \rVert^2$'yi çıkarır, dolayısıyla $m = 0$ olduğunu varsayabiliriz.

*1, 2'yi gerektirir.* $P_t = e^{-tA}$ ve $q_t(u) = \frac1t \langle u, (1 - P_t) u \rangle$ olsun. $\langle u, P_t u \rangle$ gerçek ve $|P_t u| \le P_t |u|$ olduğundan şu geçerlidir:
$$ \langle u, P_t u \rangle \le \int |u| \, |P_t u| \, d\mu \le \langle |u|, P_t |u| \rangle , $$
dolayısıyla $u \in Q(q)$ için @eq:qfrm-form-limit gereğince $q_t(|u|) \le q_t(u) \le q(u)$'dur ve $t \to 0$ iken aynı eşitlik $|u| \in Q(q)$ ve $q(|u|) \le q(u)$ verir.

*2, 3'ü gerektirir.* $\lambda > 0$, $f \ge 0$ ve $u = (\lambda + A)^{-1} f$ olsun. Kapalı $p = q + \lambda \lVert \cdot \rVert^2$ formunun operatörü $\lambda + A$'dır, dolayısıyla $v \in Q(q)$ için $p(v, u) = \langle v, f \rangle$'dir ve şu geçerlidir:
$$ J(v) = p(v) - 2 \operatorname{Re} \langle f, v \rangle = p(v - u) - p(u) . $$
$p(w) \ge \lambda \lVert w \rVert^2$ olduğundan $u$, $J$'yi $Q(q)$ üzerinde en küçük yapan biricik fonksiyondur. 2. madde gereğince $p(|u|) \le p(u)$'dur ve $f \ge 0$ olduğundan $\operatorname{Re} \langle f, u \rangle \le \langle f, |u| \rangle$'dur. Demek ki $J(|u|) \le J(u)$'dur, buradan $|u| = u$ ve $u \ge 0$ çıkar.

*3, 1'i gerektirir.* $(1 + \frac tn A)^{-n} = (\frac nt)^n (\frac nt + A)^{-n}$ operatörü pozitifliği korur ve @prop:ston-euler gereğince normda $e^{-tA}$'ya yakınsar.
:::

::: figure fig:qfrm-beurling-deny {fig=n12-qfrm-beurling-deny width=0.95}
$H_0^1(0, 1)$'deki iki $u$ fonksiyonu ve modülleri, $\int |u'|^2$ enerjileriyle. (a) $u = \sin 2\pi x$: $|u|$'nun $\frac12$'de bir köşesi vardır ve enerjisi aynı, yani $2\pi^2$'dir. (b) $u = \sin(\pi x) e^{2\pi i x}$, gerçek ve sanal kısımlarıyla: $|u| = \sin \pi x$'in enerjisi $\pi^2 / 2$'dir; bu, $q(u) = 5\pi^2 / 2$'den küçüktür.
:::

## Dirichlet Laplasyeni

$-\Delta_U$ için $|u| \in Q_U$ gerekir; aşağıdaki baskınlık ise iki olgu daha gerektirir. İspat, @eq:qfrm-cutoff içindeki $G_\varepsilon$ kesme fonksiyonunu kullanır.

::: lemma lem:qfrm-lattice (Form tanım kümelerinin kafesi)
$U \subset \mathbb{R}^n$ açık olsun.

1. $u \in Q_U$ ise $|u| \in Q_U$ ve $\int |\nabla |u||^2 \le \int |\nabla u|^2$'dir.
2. $u \in H^1(\mathbb{R}^n)$, $U$'nun kompakt bir alt kümesinin dışında $0$ ise $u \in Q_U$'dur. $u \in H^1(\mathbb{R}^n)$ gerçek, sürekli ve sınırlı destekli ise ve $U$'nun dışında $u = 0$ ise aynısı geçerlidir.
3. $u \in Q_U$, $w \in H^1(\mathbb{R}^n)$ ve $0 \le w \le |u|$ ise $w \in Q_U$'dur.
:::

::: proof
*Madde 1.* $u \in C_c^\infty(U)$ ve $\varepsilon > 0$ için $g = (|u|^2 + \varepsilon^2)^{1/2} - \varepsilon \in C_c^\infty(U)$'nun gradyanı $\nabla g = \operatorname{Re}(\bar u \nabla u) / (|u|^2 + \varepsilon^2)^{1/2}$'dir, dolayısıyla $|\nabla g| \le |\nabla u|$'dur ve $\varepsilon \to 0$ iken $g$, $|u|$'ya düzgün yakınsar. @prop:qfrm-lower-semicontinuous gereğince $q_U(|u|) \le q_U(u)$ ile $|u| \in Q_U$'dur. Genel $u$ için, form normunda $u_k \to u$ olan $u_k \in C_c^\infty(U)$ alın. O zaman $L^2$'de $|u_k| \to |u|$ ve $q_U(|u_k|) \le q_U(u_k) \to q_U(u)$'dur ve aynı önerme uygulanır.

*Madde 2.* Bir $\varphi_\delta$ yumuşatıcısı ve küçük $\delta$ için $\varphi_\delta * u \in C_c^\infty(U)$'dur ve baskın yakınsaklık gereğince $L^2((1 + |\xi|^2) \, d\xi)$'de $\hat \varphi_\delta \hat u \to \hat u$ olur, dolayısıyla $u \in Q_U$'dur. İkinci iddia için önce $\nabla G_\varepsilon(u) = G_\varepsilon'(u) \nabla u$ ile $G_\varepsilon(u) \in H^1$ olduğunu gösterelim. $u_k = \varphi_{1/k} * u$ olsun; bu dizi $H^1$'de ve, bir alt dizi için, hemen her yerde $u$'ya yakınsar. O zaman $L^2$'de $G_\varepsilon(u_k) \to G_\varepsilon(u)$'dur ve
$$ G_\varepsilon'(u_k) \nabla u_k - G_\varepsilon'(u) \nabla u = G_\varepsilon'(u_k) (\nabla u_k - \nabla u) + (G_\varepsilon'(u_k) - G_\varepsilon'(u)) \nabla u \to 0 $$
yakınsaması $L^2$'de geçerlidir, ikinci terim için baskın yakınsaklık gereğince; $G_\varepsilon(u_k) \partial_j \varphi$'nin kısmi integrasyonunu yapın ve limite geçin. Şimdi $G_\varepsilon(u)$, kompakt $\{ |u| \ge \varepsilon \} \subset U$ kümesinin dışında $0$'dır, dolayısıyla $q_U(G_\varepsilon(u)) \le \int |\nabla u|^2$ ile $G_\varepsilon(u) \in Q_U$'dur ve $L^2$'de $G_\varepsilon(u) \to u$'dur. @prop:qfrm-lower-semicontinuous, $u \in Q_U$ verir.

*Madde 3.* Form normunda $u_k \to u$ olan $u_k \in C_c^\infty(U)$ ve $z_k = \min(w, |u_k|) = \frac12 (w + |u_k| - |w - |u_k||)$ alın. $\mathbb{R}^n$ için 1. madde gereğince $z_k \in H^1(\mathbb{R}^n)$'dir ve $\lVert \nabla z_k \rVert \le \lVert \nabla w \rVert + \lVert \nabla u_k \rVert$ sınırlıdır; 2. madde gereğince de $z_k \in Q_U$'dur. $|\min(w, a) - \min(w, b)| \le |a - b|$ olduğundan $L^2$'de $z_k \to \min(w, |u|) = w$'dir ve @prop:qfrm-lower-semicontinuous, $w \in Q_U$ verir.
:::

1\. madde ve @thm:qfrm-beurling-deny gereğince $e^{t\Delta_U}$, her açık $U$ kümesi için pozitifliği korur.

::: proposition prop:qfrm-domination (Isı operatörlerinde baskınlık)
$U \subset V$ açık kümeler, $f \in L^2(U)$ fonksiyonu $V$'ye $0$ ile genişletilmiş ve $t > 0$ olsun. O zaman $V$ üzerinde hemen her yerde şu geçerlidir:
$$ |e^{t\Delta_U} f| \le e^{t\Delta_V} |f| \le K_t * |f| , $$
burada $e^{t\Delta_U} f$, $U$'nun dışına $0$ ile genişletilmiştir ve $K_t$, @def:fpde-heat-kernel tanımının ısı çekirdeğidir.
:::

::: proof
*Rezolventler.* $\lambda > 0$, $f \ge 0$, $u = (\lambda - \Delta_U)^{-1} f \ge 0$ ve $v = (\lambda - \Delta_V)^{-1} f \ge 0$ olsun (@thm:qfrm-beurling-deny). $p(w) = \int |\nabla w|^2 + \lambda \lVert w \rVert^2$ ile $u$ ve $v$, $J(w) = p(w) - 2 \operatorname{Re} \langle f, w \rangle$'yi sırasıyla $Q_U$ üzerinde ve $Q_V \supset Q_U$ (@prop:qfrm-domain-inclusion) üzerinde en küçük yapan biricik fonksiyonlardır. $0 \le \min(u, v) = \frac12 (u + v - |u - v|) \le u$ olduğundan @lem:qfrm-lattice lemmasının 3. maddesi onu $Q_U$'ya, 1. maddesi ise $\max(u, v) = \frac12 (u + v + |u - v|)$'yi $Q_V$'ye koyar. Paralelkenar yasası ve 1. madde gereğince şu geçerlidir:
$$ p(\min(u, v)) + p(\max(u, v)) = \tfrac12 \big( p(u + v) + p(|u - v|) \big) \le \tfrac12 \big( p(u + v) + p(u - v) \big) = p(u) + p(v) , $$
doğrusal terimlerin toplamı ise $\langle f, u \rangle + \langle f, v \rangle$'dir. Demek ki $J(\min(u, v)) + J(\max(u, v)) \le J(u) + J(v)$'dir; bu, $J(\min(u, v)) \ge J(u)$ ve $J(\max(u, v)) \ge J(v)$ ile birlikte $\min(u, v) = u$, yani $u \le v$ olmasını zorlar.

*Isı operatörleri.* $R_U = (\lambda - \Delta_U)^{-1}$ ve $R_V = (\lambda - \Delta_V)^{-1}$ ile, $0 \le g \le h$ ve $g$'nin desteği $U$'da ise $R_U g \le R_V g \le R_V h$'dir, dolayısıyla $f \ge 0$ için $R_U^k f \le R_V^k f$'dir. $\lambda = k/t$ alın ve $k \to \infty$ olsun: @prop:ston-euler, $e^{t\Delta_U} f \le e^{t\Delta_V} f$ verir. Karmaşık $f$ için $|e^{t\Delta_U} f| \le e^{t\Delta_U} |f| \le e^{t\Delta_V} |f|$'dir. İkinci eşitsizlik, $(V, \mathbb{R}^n)$ çifti için birincisidir, çünkü $e^{t\Delta_{\mathbb{R}^n}}$, @prop:spub-laplacian gereğince $e^{-4\pi^2 t |\xi|^2}$ çarpanıdır ve bu, $K_t$'nin dönüşümüdür (@def:fpde-heat-kernel), dolayısıyla @thm:fpde-heat teoreminin 1. maddesi gereğince $e^{t\Delta_{\mathbb{R}^n}} |f| = K_t * |f|$'dir.
:::

$(0, \pi)$'nin sürekli $p_t(x, y)$ çekirdeği için (@ex:spub-heat-interval), $y$'de yoğunlaşan $f \ge 0$'lar $0 \le p_t(x, y) \le K_t(x - y)$ verir (@fig:qfrm-heat-domination).

::: figure fig:qfrm-heat-domination {fig=n12-qfrm-heat-domination width=0.95}
$t = 0.05$, $0.2$ ve $0.5$ için $(0, \pi)$'nin $p_t(x, \pi/4)$ Dirichlet ısı çekirdeği (düz çizgi) ve serbest $K_t(x - \pi/4)$ çekirdeği (kesikli). Isı uçlardan çıkar: $\int_0^\pi p_t(x, \pi/4) \, dx$ sırasıyla $0.99$, $0.79$ ve $0.55$'tir, serbest çekirdeğin integrali ise $1$ olarak kalır.
:::

::: pitfall
Testi geçmeyen kapalı formlar da vardır. Kapalı $\{ u \in H^1(0, 1) : u(1) = -u(0) \}$ alt uzayı (@eq:ubd-sup-bound) üzerinde $q(u) = \int_0^1 |u'|^2$ olsun. $u(0) = 1$ ise $|u|$ onun içinde değildir. Operatörün özdeğerleri $(2j + 1)^2 \pi^2$'dir, özfonksiyonları $\cos (2j+1)\pi x$ ve $\sin (2j+1)\pi x$'tir. $f = \chi_{(0, 1/2)}$ ve büyük $t$ için $e^{-tA} f \approx \frac{2}{\pi} e^{-\pi^2 t} (\cos \pi x + \sin \pi x)$'tir; bu ise $x = 1$ yakınında negatiftir.
:::

::: check chk:qfrm-positivity
1. $\lVert T \rVert \le 1$ olan, pozitifliği koruyan öz-eşlenik bir $T$'nin $\langle |u|, (1 - T) |u| \rangle \le \langle u, (1 - T) u \rangle$ eşitsizliğini sağladığını gösterin.
2. $u \in C^1[0, 1]$, sonlu sayıda sıfırı olan gerçek bir fonksiyon olsun. $\int_0^1 |(|u|)'|^2 = \int_0^1 |u'|^2$ ile $|u| \in H^1(0, 1)$ olduğunu gösterin.
:::
