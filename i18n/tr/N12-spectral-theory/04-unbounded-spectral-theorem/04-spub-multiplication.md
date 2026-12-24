---
title: Fonksiyonel hesap ve çarpma biçimi
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/04-spub-multiplication.md
source_hash: "edd7833a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:spub-functional-calculus (Fonksiyonel hesap)
$A$, izdüşüm değerli ölçüsü $E$ olan öz-eşlenik bir operatör olsun. Bir $f \colon \mathbb{R} \to \mathbb{C}$ Borel fonksiyonu için, $D(f(A)) = \{ x : \int |f|^2 \, d\mu_x < \infty \}$ üzerinde $f(A) = \int f \, dE$ olsun. $f \mapsto f(A)$ dönüşümüne **öz-eşlenik operatörün fonksiyonel hesabı** (functional calculus of a self-adjoint operator) denir.
:::

@prop:spub-integral gereğince $f(A)$, $f(A)^* = \overline f(A)$ olmak üzere kapalı ve normaldir, gerçek $f$ için de öz-eşleniktir. Sınırlı $f$ için sınırlıdır ve @thm:spbd-borel-calculus teoremindeki kurallar aynı ispatlarla geçerlidir: $f \mapsto f(A)$ çarpımsal bir $*$-dönüşümdür ve sınırlı noktasal limitler güçlü limitler verir. $f(\lambda) = \lambda$ için @thm:spub-spectral gereğince $A$'yı elde ederiz. @prop:spub-integral önermesinin 4. maddesi ve tümevarım gereğince $D(A^k) = \{ x : \int \lambda^{2k} \, d\mu_x < \infty \}$ üzerinde $A^k = \int \lambda^k \, dE$'dir, dolayısıyla her $p$ polinomu için $p(A) = \int p \, dE$ olur. Ayrıca $E(N) = 0$ olan bir $N$ kümesinin dışında $f = g$ olduğunda $f(A) = g(A)$'dır.

Hesap, $U \colon \mathcal{H} \to \mathcal{K}$ üniter dönüşümleri altında değişmezdir: $\Omega \mapsto U E(\Omega) U^{-1}$, $\lambda$'ya göre integrali $U A U^{-1}$ olan izdüşüm değerli bir ölçüdür, dolayısıyla teklik gereğince $U A U^{-1}$'in ölçüsüdür ve şu geçerlidir:
$$ f(U A U^{-1}) = U f(A) U^{-1} . $$ {#eq:spub-unitary-invariance}

::: example ex:spub-multiplication-pvm (Bir çarpma operatörünün fonksiyonları)
$(X, \mu)$ $\sigma$-sonlu bir ölçü uzayı ve $g$, $X$ üzerinde gerçek ölçülebilir bir fonksiyon olsun. O zaman $M_g$ öz-eşleniktir (@ex:sadj-multiplication-adjoint) ve $E_{M_g}(\Omega) = M_{\chi_\Omega \circ g}$ olur; her $f$ Borel fonksiyonu için, maksimal tanım kümesi üzerinde, $f(M_g) = M_{f \circ g}$ olur. Gerçekten, $L^2(X, \mu)$ içinde baskın yakınsaklık gereğince $G(\Omega) = M_{\chi_\Omega \circ g}$ izdüşüm değerli bir ölçüdür ve basit $f$ için, dolayısıyla düzgün limitlerle sınırlı $f$ için $\int f \, dG = M_{f \circ g}$'dir. $u$'nun spektral ölçüsü $\mu^G_u(\Omega) = \int_{g^{-1}(\Omega)} |u|^2 \, d\mu$'dür, dolayısıyla $\int |f|^2 \, d\mu^G_u = \int |f \circ g|^2 |u|^2 \, d\mu$ olur ve $\int f \, dG$'nin tanım kümesi $M_{f \circ g}$'nin maksimal tanım kümesidir. Onun üzerinde $(f_n \circ g) u$ kesmeleri baskın yakınsaklık gereğince $L^2$ içinde $(f \circ g) u$'ya yakınsar. $f(\lambda) = \lambda$ ile bu $\int \lambda \, dG = M_g$ verir, dolayısıyla teklik gereğince $G = E_{M_g}$'dir.
:::

@eq:spub-unitary-invariance ile birlikte bu, @sec:spub-opening kısmındaki hesaptır: @eq:spub-laplacian-line gereğince her $f$ Borel fonksiyonu için $f(-\frac{d^2}{dx^2}) = \mathcal{F}^{-1} M_{f(4\pi^2 \xi^2)} \mathcal{F}$ olur. Aynısı momentum için de geçerlidir.

::: example ex:spub-momentum (Momentumun spektral izdüşümleri)
$H^1(\mathbb{R})$ üzerinde $P = -i \frac{d}{dx}$ olsun. @sec:sadj-examples gereğince $P = \mathcal{F}^{-1} M_{2\pi\xi} \mathcal{F}$'dir, dolayısıyla $E_P(\Omega) = \mathcal{F}^{-1} M_{\chi_\Omega(2\pi\xi)} \mathcal{F}$ ve $f(P) = \mathcal{F}^{-1} M_{f(2\pi\xi)} \mathcal{F}$ olur. $\chi_{(-\infty, 0)}(P)$ izdüşümü negatif frekansları tutar: görüntüsü, $(0, \infty)$ üzerinde $\hat u = 0$ olan $u \in L^2(\mathbb{R})$'lerin kümesidir. Örneğin $v(x) = (1 + i x)^{-1}$ için $\hat v(\xi) = 2\pi e^{2\pi\xi} \chi_{(-\infty, 0)}(\xi)$'dir, çünkü $\int_{-\infty}^0 2\pi e^{2\pi \xi (1 + i x)} \, d\xi = (1 + i x)^{-1}$ olur. Demek ki $\chi_{(-\infty, 0)}(P) v = v$ ve $\chi_{(-\infty, 0)}(P) \overline v = 0$'dır. $|P|$, $2\pi |\xi|$ çarpanı, $\operatorname{sgn}(P)$ ise $\operatorname{sgn} \xi$ çarpanıdır ve $E_P(\{0\}) = 0$ olduğundan bu ikincisi üniterdir; bunlar $P = \operatorname{sgn}(P) \, |P|$ kutupsal ayrışımını ve $H^2(\mathbb{R})$ üzerinde $P^2 = |P|^2 = -\frac{d^2}{dx^2}$'yi verir.
:::

Ayrılabilir bir uzay üzerindeki her öz-eşlenik operatör bu yolla bir çarpma operatörüdür. İspat onu, $\mathbb{R}$'yi $(-1, 1)$ üzerine birebir götüren ve tersi $s / \sqrt{1 - s^2}$ olan sınırlı $h(t) = t / \sqrt{1 + t^2}$ fonksiyonuyla Bölüm 3'e indirger. $\tilde h \colon \mathbb{R} \to \mathbb{R}$, $(-1, 1)$ üzerinde bu ters, başka yerlerde $0$ olsun; böylece $\tilde h \circ h$ birim dönüşümdür.

::: theorem thm:spub-multiplication-form (Çarpma biçimi)
$\mathcal{H}$ ayrılabilir ve $A$, $\mathcal{H}$ içinde öz-eşlenik olsun. Öyle sonlu bir $(X, \mu)$ ölçü uzayı, $X$ üzerinde gerçek ölçülebilir bir $g$ fonksiyonu ve üniter bir $W \colon L^2(X, \mu) \to \mathcal{H}$ vardır ki maksimal $\{ u : g u \in L^2(X, \mu) \}$ tanım kümesi üzerinde $W^{-1} A W = M_g$ olur. O zaman her $f$ Borel fonksiyonu için $W^{-1} f(A) W = M_{f \circ g}$'dir.
:::

::: proof
$h$ gerçek ve $|h| < 1$ olduğundan $B = h(A)$ sınırlı ve öz-eşleniktir. @thm:spbd-multiplication-form gereğince sonlu bir $(X, \mu)$ ölçü uzayı, sınırlı, gerçek, ölçülebilir bir $k$ ve $W^{-1} B W = M_k$ olan üniter bir $W$ vardır.

@lem:spub-image lemmasındaki $h_* E_A$ görüntüsü, desteği $[-1, 1]$ içinde olan izdüşüm değerli bir ölçüdür ve $\int s \, d(h_* E_A)(s) = \int h \, dE_A = B$'dir. @thm:spbd-spectral teoremindeki teklik gereğince $h_* E_A = E_B$ olur. $\tilde h \circ h$ birim dönüşüm olduğundan @lem:spub-image, $E_A = \tilde h_* E_B$ ve $A = \int \lambda \, dE_A(\lambda) = \int \tilde h \, dE_B = \tilde h(B)$ verir. @ex:spub-multiplication-pvm ve @eq:spub-unitary-invariance gereğince $W^{-1} \tilde h(B) W = M_{\tilde h \circ k}$'dir. Demek ki $g = \tilde h \circ k$ iş görür. Son ifade @ex:spub-multiplication-pvm örneğinden çıkar.
:::

Çarpma biçiminde $E(\Omega)$, $\chi_{g^{-1}(\Omega)}$ ile çarpmaya dönüşür ve $W u$'nun spektral ölçüsü $|u|^2 \mu$'nün $g$ altındaki görüntüsüdür. @fig:spub-multiplication, $X = \mathbb{R}$, Lebesgue ölçüsü, $W = \mathcal{F}^{-1}$ ve $g(\xi) = 4\pi^2 \xi^2$ ile $-\frac{d^2}{dx^2}$'yi gösteriyor. Bu $\mu$ sonlu değildir, @ex:spub-multiplication-pvm buna izin verir; ispat, daha az açık bir $X$ pahasına $\mu$'yü sonlu yapar.

::: figure fig:spub-multiplication {fig=n12-spub-multiplication width=0.95}
$u(x) = e^{-\pi x^2}$ için $-\frac{d^2}{dx^2} = \mathcal{F}^{-1} M_{4\pi^2 \xi^2} \mathcal{F}$'nin iki tarafı. (a) Konum uzayında $u$ ve $-u'' = (2\pi - 4\pi^2 x^2) e^{-\pi x^2}$. (b) $\hat u(\xi) = e^{-\pi \xi^2}$ ve $4\pi^2 \xi^2 e^{-\pi \xi^2}$: operatör yalnızca çarpar.
:::

::: proposition prop:spub-spectrum-support (Spektrum ve destek)
$A$, izdüşüm değerli ölçüsü $E$ olan öz-eşlenik bir operatör olsun.

1. $\sigma(A)$, $E$'nin desteğidir. @thm:spub-multiplication-form teoremindeki gibi $W^{-1} A W = M_g$ ise $g$'nin esas görüntüsüdür.
2. $\lambda$, ancak ve ancak $E(\{\lambda\}) \ne 0$ ise $A$'nın bir özdeğeridir ve $E(\{\lambda\})$, $\ker(A - \lambda)$ üzerine ortogonal izdüşümdür.
:::

::: proof
*2. madde.* @prop:spub-integral önermesinin 3. maddesi gereğince $A - \lambda = \int (t - \lambda) \, dE(t)$'dir, dolayısıyla $x \in D(A)$ için @eq:spub-unbounded-norm gereğince $\lVert (A - \lambda) x \rVert^2 = \int (t - \lambda)^2 \, d\mu_x(t)$ olur. Bu, ancak ve ancak $\mu_x$, $\{ \lambda \}$ üzerinde taşınırsa, yani $\mu_x(\mathbb{R} \setminus \{\lambda\}) = \lVert x - E(\{\lambda\}) x \rVert^2 = 0$ ise sıfırdır. $E(\{\lambda\}) x = x$ olan her $x$ de $D(A)$ içindedir, çünkü o zaman $\int t^2 \, d\mu_x = \lambda^2 \lVert x \rVert^2$ olur.

*1. madde, ayrılabilir $\mathcal{H}$ için.* $W$ ve $g$'yi @thm:spub-multiplication-form teoreminden alın. @ex:spub-multiplication-pvm gereğince $W^{-1} E((\lambda - \varepsilon, \lambda + \varepsilon)) W$, $\{ |g - \lambda| < \varepsilon \}$'nin gösterge fonksiyonuyla çarpmadır; bu, ancak ve ancak bu kümenin $\mu$ ölçüsü sıfırsa $0$'dır. Demek ki $\lambda$, ancak ve ancak $g$'nin esas görüntüsünün dışındaysa (@def:ubd-essential-range) $E$'nin desteğinin dışındadır. @thm:ubd-multiplication-spectrum gereğince $g$'nin esas görüntüsü $\sigma(M_g)$'dir ve üniter denklik spektrumu koruduğundan $\sigma(M_g) = \sigma(A)$'dır.
:::

@exr:spub-spectrum-support, 1. maddeyi her $\mathcal{H}$ için, @prop:spbd-support önermesinden sonraki açıklamadaki gibi $(\lambda - t)^{-1}$ ile ispatlar. @def:spbd-spectral-types tanımındaki spektral tipler buraya taşınır: $\mathcal{H}_{pp}$, $\mathcal{H}_{ac}$ ve $\mathcal{H}_{sc}$ spektral ölçülerle tanımlanır ve @thm:spbd-spectral-subspaces teoreminin ispatı ayrışımı verir. Üçünün $A$'yı indirgemesi yeni bir adım gerektirir. $P$, bunlardan biri üzerine izdüşüm olsun. Görüntüsündeki $x$ için $E(\Omega) x$'in spektral ölçüsü, $\mu_x$ ile aynı tipten olan $\chi_\Omega \mu_x$'tir. Demek ki sınırlı öz-eşlenik $E(\Omega)$, $P$'nin görüntüsünü kendi içine götürür ve $P$ ile değişmelidir; $R(i) = \int (i - t)^{-1} \, dE(t)$ de öyledir. $D(A)$ içindeki $x = R(i) y$ için $P x = R(i) P y \in D(A)$ ve $(i - A) P x = P y = P (i - A) x$ olur, dolayısıyla $P A \subset A P$'dir.

::: check chk:spub-multiplication
1. $P = -i \frac{d}{dx}$ için $E_P([0, 2\pi])$ ve $e^{i s P}$'yi Fourier çarpanları olarak betimleyin ve $u \in L^2(\mathbb{R})$ için $(e^{i s P} u)(x)$'i bulun.
2. $A$, $\sigma(A) = \{ 0 \}$ olan öz-eşlenik bir operatör olsun. $A = 0$ olduğunu gösterin.
:::
