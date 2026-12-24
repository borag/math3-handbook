---
title: Kompakt rezolvent
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/07-spub-compact-resolvent.md
source_hash: "c646cbbc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:spub-oscillator önermesindeki salınıcı, özvektörlerden oluşan ortonormal bir tabanı ve sonsuza ıraksayan özdeğerleriyle, bir matris gibi davranır. Bu kısım böyle operatörleri rezolventleriyle karakterize eder; bu, sınırlı bir bölgedeki diferansiyel bir operatörün özfonksiyonlardan oluşan bir tabanı olduğunu ispatlamanın olağan yoludur.

::: definition def:spub-compact-resolvent (Kompakt rezolvent)
Öz-eşlenik bir $A$ operatörünün $R(z) = (z - A)^{-1}$ rezolventi bir $z \in \rho(A)$ için kompakt ise $A$'nın **kompakt rezolvent**i (compact resolvent) vardır denir.
:::

O zaman $R(w)$ her $w \in \rho(A)$ için kompakttır, çünkü $R(z) - R(w) = (w - z) R(z) R(w)$ rezolvent özdeşliği $R(w) = R(z) ( I - (w - z) R(w) )$ verir.

::: theorem thm:spub-compact-resolvent (Kompakt rezolvent ve özvektörler)
$A$, sonsuz boyutlu bir $\mathcal{H}$ Hilbert uzayında öz-eşlenik olsun. Aşağıdakiler denktir.

1. $A$'nın kompakt rezolventi vardır.
2. $\mathcal{H}$'nin, $A e_n = \lambda_n e_n$ olan tam bir ortonormal $(e_n)$ dizisi vardır; burada her özdeğerin katlılığı sonludur ve $|\lambda_n| \to \infty$ olur.

O zaman $\sigma(A) = \{ \lambda_n : n \ge 1 \}$'dir, spektrumun her noktası bir özdeğerdir ve her $f$ Borel fonksiyonu için, $D(f(A)) = \{ u : \sum_n |f(\lambda_n)|^2 |\langle e_n, u \rangle|^2 < \infty \}$ ile, $f(A) u = \sum_n f(\lambda_n) \langle e_n, u \rangle e_n$ olur.
:::

::: proof
*1, 2'yi gerektirir.* $k(\lambda) = (1 + \lambda^2)^{-1}$ olsun ve @prop:spub-integral önermesinin 3. maddesi ile @prop:spub-commuting-resolvents önermesinin ispatındaki $R(z) = \int (z - \lambda)^{-1} \, dE$ formülü gereğince $K = k(A) = R(i) R(-i)$ olsun. $K$ kompakt ve öz-eşleniktir; birebirdir de: $\lVert K x \rVert^2 = \int k^2 \, d\mu_x$ yalnızca $\mu_x = 0$ ise sıfırdır. @thm:cst-spectral gereğince $\mathcal{H}$, $\kappa \ne 0$ olmak üzere, her biri sonlu boyutlu olan $\ker(K - \kappa)$ özuzaylarının ortogonal toplamıdır ve $\kappa$ özdeğerleri $0$'a yakınsar. $\kappa \in (0, 1]$ için $\beta = (\kappa^{-1} - 1)^{1/2}$ olsun. @prop:spub-spectrum-support önermesinin 2. maddesindeki akıl yürütme, $K - \kappa = \int (k - \kappa) \, dE$'ye uygulanınca, $\ker(K - \kappa)$'nın $E(k^{-1}(\kappa)) = E(\{ \beta, -\beta \})$'nın görüntüsü olduğunu gösterir; bu da @prop:spub-spectrum-support önermesinin 2. maddesi gereğince $\ker(A - \beta) \oplus \ker(A + \beta)$'dır. $A$'nın bu sonlu boyutlu özuzaylarının ortonormal tabanları birlikte, özvektörlerden oluşan tam bir ortonormal dizi oluşturur. Her $\pm \beta$ özdeğerinin katlılığı sonludur ve $\kappa \to 0$ olduğundan ve her $\kappa$ sonlu sayıda $n$ için ortaya çıktığından $|\lambda_n| \to \infty$ olur.

*2, 1'i gerektirir.* $U u = (\langle e_n, u \rangle)_n$, yani $\ell^2$ üzerine üniter bir dönüşüm, $M$ de maksimal tanım kümesi üzerinde $\lambda_n$ ile çarpma olsun. $u \in D(A)$ için $\langle e_n, A u \rangle = \langle A e_n, u \rangle = \lambda_n \langle e_n, u \rangle$'dir, dolayısıyla $A \subset U^{-1} M U$ olur. İkisi de öz-eşleniktir, dolayısıyla eşittirler: $(U^{-1} M U)^* = U^{-1} M U \subset A^* = A$. @ex:spub-diagonal ve @eq:spub-unitary-invariance gereğince, iddia edildiği gibi, $f(A) u = \sum_n f(\lambda_n) \langle e_n, u \rangle e_n$ olur. Özel olarak $R(i) u = \sum_n (i - \lambda_n)^{-1} \langle e_n, u \rangle e_n$'dir. $\varepsilon > 0$ için yalnızca sonlu sayıda $n$, $|i - \lambda_n|^{-1} \ge \varepsilon$ eşitsizliğini sağlar, dolayısıyla kısmi toplamlar, normda $R(i)$'ye yakınsayan sonlu ranklı operatörlerdir ve $R(i)$ kompakttır.

Spektrum üzerine ifade @prop:spub-spectrum-support önermesinden çıkar, çünkü $\sum_n \delta_{\lambda_n}$'nin desteği kapalı $\{ \lambda_n \}$ kümesidir.
:::

Teorem gereğince salınıcının kompakt rezolventi vardır, $\mathbb{R}^n$ üzerindeki $-\Delta$'nın ise yoktur: $[0, \infty)$ spektrumunda hiç özdeğer yoktur.

::: example ex:spub-dirichlet-interval (Bir aralıkta Dirichlet operatörü)
$A_D$, $L^2(0, 1)$ üzerinde @ex:sadj-dirichlet örneğindeki operatör olsun. Oradaki formül, $G(x, t) = \min(x, t) (1 - \max(x, t))$ Green fonksiyonuyla $A_D^{-1} f = \int_0^1 G(x, t) f(t) \, dt$ verir. $G$ süreklidir, dolayısıyla $A_D^{-1}$ bir Hilbert-Schmidt operatörüdür (@thm:cst-hilbert-schmidt-kernel), @prop:cst-hs-compact gereğince kompakttır ve $A_D$'nin, $z = 0$ ile, kompakt rezolventi vardır. Bir özvektör, $u(0) = u(1) = 0$ ile $-u'' = \lambda u$ denklemini çözer, dolayısıyla $\lambda = (k\pi)^2$ ile $\sin k\pi x$'in bir katıdır. @thm:spub-compact-resolvent gereğince $k \ge 1$ olmak üzere $\sqrt 2 \sin k\pi x$ fonksiyonları tam bir ortonormal dizi oluşturur; bu, sinüs serisinin tamlığının ikinci bir ispatıdır.
:::

::: example ex:spub-periodic (Periyodik operatör)
$u(1) = u(0)$ ile $P_0 = -i \frac{d}{dx}$ olsun; bu, @ex:sadj-momentum-theta örneğindeki $A_\theta$ operatörünün $\theta = 0$ durumudur. $u(1) = u(0)$ ile $i u' + z u = f$ denklemini sabitlerin değişimi yöntemiyle çözmek, $z \notin 2\pi \mathbb{Z}$ için şunu verir:
$$ R(z) f(x) = -i \int_0^1 e^{iz(x - t)} \Big( \frac{e^{iz}}{1 - e^{iz}} + \chi_{\{ t < x \}} \Big) f(t) \, dt , $$
bu, çekirdeği sınırlı bir integral operatörüdür, dolayısıyla kompakttır. Özvektörler $u(1) = u(0)$ ile $-i u' = \lambda u$ denklemini çözer, dolayısıyla $k \in \mathbb{Z}$ olmak üzere $\lambda = 2\pi k$ ile $e^{2\pi i k x}$'tir ve tam bir ortonormal sistem oluştururlar. O zaman $-\Delta_{\mathrm{per}} = P_0^2 = \int \lambda^2 \, dE_{P_0}$, $u$ ve $u'$ periyodik olmak üzere, periyodik $-u''$ operatörüdür, yani periyodik $\Delta_{\mathrm{per}}$ Laplasyeninin negatifidir. Özdeğerleri $4\pi^2 k^2$'dir; bunların katlılığı $k \ge 1$ için $2$, özvektörleri $e^{\pm 2\pi i k x}$'tir ve teorem gereğince operatörün kompakt rezolventi vardır.
:::

Aynı akıl yürütme, kompakt bir aralıkta ayrılmış ya da periyodik sınır koşullu her düzgün Sturm-Liouville operatörüne uygulanır. Rezolventi, çekirdeği sürekli olan bir integral operatörüdür, dolayısıyla özfonksiyonlardan oluşan ortonormal bir tabanı vardır.

::: example ex:spub-heat-interval (Bir aralıkta ısı operatörü)
$L^2(0, \pi)$ üzerinde $x \mapsto x/\pi$ ölçek değişikliği, @ex:spub-dirichlet-interval örneğini, özdeğerleri $k^2$ ve özvektörleri $\sqrt{2/\pi} \sin kx$ olan $A$ Dirichlet operatörüne çevirir. @thm:spub-compact-resolvent gereğince $t > 0$ için şu geçerlidir:
$$ e^{-tA} u(x) = \int_0^\pi p_t(x, y) u(y) \, dy , \qquad p_t(x, y) = \frac{2}{\pi} \sum_{k \ge 1} e^{-k^2 t} \sin kx \sin ky . $$
$\sum e^{-k^2 t} < \infty$ olduğundan seri düzgün yakınsar, dolayısıyla toplam integralin dışına alınabilir. $u = 1$ için $\langle \sin kx, 1 \rangle = (1 - (-1)^k)/k$ ve $e^{-tA} 1 = \frac{4}{\pi} \sum_{k \text{ tek}} k^{-1} e^{-k^2 t} \sin kx$ olur. $t = 0$'da bu, $1$ sabitinin Fourier sinüs serisidir; $L^2$ içinde yakınsar ama düzgün yakınsamaz. Büyük $t$ için birinci terim olan $\frac{4}{\pi} e^{-t} \sin x$ baskındır. Genel olarak $\lVert e^{-tA} \rVert = e^{-t}$, yani en küçük özdeğerdeki değerdir.
:::

::: pitfall
Ayrık özdeğerler yetmez. Rezolventi kompakt olan bir $A$ için $\ell^2(\mathcal{H})$ üzerindeki $A \oplus A \oplus \cdots$ operatörünün özdeğerleri $A$'nınkilerle aynıdır, her birinin katlılığı sonsuzdur ve rezolventi kompakt değildir. $|\lambda_n| \to \infty$ olması da gereklidir: $\ell^2$ üzerinde $1/n$ ile çarpmanın özdeğerleri basittir, ama $(i - 1/n)^{-1} \to -i \ne 0$ olduğundan $i$'deki rezolventi kompakt değildir.
:::

::: check chk:spub-compact-resolvent
1. Sonsuz boyutlu bir uzay üzerinde sınırlı öz-eşlenik bir operatörün hiçbir zaman kompakt rezolventinin olmadığını gösterin.
2. Periyodik operatör için $e^{t \Delta_{\mathrm{per}}} u$'yu ve $t \to \infty$ iken limitini bulun.
:::
