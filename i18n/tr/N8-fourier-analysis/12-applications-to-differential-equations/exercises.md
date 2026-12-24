---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/exercises.md
source_hash: "420fb8c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fpde-gaussian {level=1}
$\mathbb{R}$ üzerinde $u_t = u_{xx}$ denklemini $u(x, 0) = e^{-\pi x^2}$ ile çözün. $u(\cdot, t)$'nin yüksekliğini ve alanını bulun.
:::

::: exercise exr:fpde-standing {level=1}
d'Alembert formülünü $f(x) = \sin x$ ve $g = 0$ için kullanın. Çözümü bir çarpım olarak yazın ve hiç hareket etmeyen noktaları bulun.
:::

::: exercise exr:fpde-hyperbolic {level=1}
$\mathbb{R}^2$ üzerinde $\frac{\partial^2}{\partial x^2} - \frac{\partial^2}{\partial y^2}$'nin çarpanını bulun. Nerede sıfırdır?
:::

::: exercise exr:fpde-moments {level=2}
$\mathbb{R}^n$ üzerinde $\int x_j K_t(x) \, dx = 0$ ve $\int |x|^2 K_t(x) \, dx = 2nt$ olduğunu gösterin. Orijinden çıkan ısı $t$ anında ne kadar uzağa yayılmıştır?
:::

::: exercise exr:fpde-one-wave {level=2}
$n = 1$, $f \in \mathcal{S}(\mathbb{R})$ gerçek ve $g = f'$ olsun. Dalga denkleminin çözümünün sola hareket eden yalnızca bir dalga olduğunu gösterin. Enerjisinin iki parçasını karşılaştırın.
:::

::: exercise exr:fpde-plane-box {level=2}
$f = \mathbf{1}_{[-1, 1]}$ ve $u(x, y) = (P_y * f)(x)$ olsun.

1. $u$'yu arktanjantla ifade edin ve $u(0, 1)$'i bulun.
2. $y \to 0$ iken $u(1, y)$'nin limitini bulun.
:::

::: exercise exr:fpde-double-pole {level=2}
$\mathcal{S}'(\mathbb{R})$'de $-u'' + u = e^{-|x|}$ denklemini çözün. $u$ kaç kez sürekli türevlenebilirdir?
:::

::: exercise exr:fpde-multiplier-norm {level=2}
$m$ sınırlı ve ölçülebilir olsun. $T_m$'nin $L^2(\mathbb{R}^n)$ üzerindeki normunun $\lVert m \rVert_\infty$ olduğunu gösterin. $T_m$ ne zaman üniterdir?
:::

::: exercise exr:fpde-backward {level=2}
$k = 1, 2, \dots$ için $f_k(x) = e^{-k} \cos(2\pi k x)$ olsun. $-1 \le t \le 0$ için $u_t = u_{xx}$ denkleminin $u_k(x, 0) = f_k(x)$ olan sınırlı $u_k$ çözümünü bulun. $f_k$'nin ve bütün türevlerinin düzgün olarak $0$'a yakınsadığını, her $t < 0$ için ise $\sup_x |u_k(x, t)| \to \infty$ olduğunu gösterin.
:::

::: exercise exr:fpde-large-time {level=3}
$f \in L^1(\mathbb{R}^n)$ ve $M = \int f$ olsun. $t \to \infty$ iken $\lVert K_t * f - M K_t \rVert_1 \to 0$ olduğunu gösterin. Isı, toplam miktarı dışında her şeyi hangi anlamda unutur?
:::

::: exercise exr:fpde-plane-growth {level=3}
$u$, $y \ge 0$ için sürekli, $y > 0$ için harmonik ve $u(x, 0) = 0$ olsun. $a < 1$ ile $|u(x, y)| \le C (1 + |x| + y)^a$ olduğunu varsayın. $u = 0$ olduğunu gösterin. Demek ki @thm:fpde-half-plane teoreminin daha büyük bir teklik sınıfı vardır.
:::

::: exercise exr:fpde-poisson-regularity {level=3}
Bir $s \in \mathbb{R}$ için $u \in L^2(\mathbb{R}^n)$ ve $\Delta u \in H^s(\mathbb{R}^n)$ olsun. $u \in H^{s + 2}(\mathbb{R}^n)$ olduğunu gösterin. $u \in \mathcal{S}'(\mathbb{R}^n)$ olmasının yetmediğini bir örnekle gösterin.
:::

::: exercise exr:fpde-decay {level=3}
$u$, serbest Schrödinger denkleminin $f$ verisiyle çözümü olsun.

1. $f \in L^1 \cap L^2$ ve $2 \le p \le \infty$ olsun. $\lVert u(t) \rVert_p \le (4\pi|t|)^{-n(\frac12 - \frac1p)} \lVert f \rVert_1^{1 - \frac2p} \lVert f \rVert_2^{\frac2p}$ olduğunu gösterin.
2. $f \in L^2(\mathbb{R}^n)$ ve $R > 0$ olsun. $|t| \to \infty$ iken $\int_{|x| \le R} |u(x, t)|^2 \, dx \to 0$ olduğunu gösterin.
:::

::: exercise exr:fpde-kirchhoff {level=3}
$f, g \in \mathcal{S}(\mathbb{R}^3)$ ve $t > 0$ olsun. $e^{2\pi i y \cdot \xi}$'nin $|y| = t$ küresi üzerindeki ortalamasının $\frac{\sin(2\pi t|\xi|)}{2\pi t|\xi|}$ olduğunu gösterin. @eq:fpde-kirchhoff formülünü @thm:fpde-wave teoreminden çıkarın.
:::

::: exercise exr:fpde-fourier-line {level=4 source=fourier1822}
$f$, $\mathbb{R}$ üzerinde sürekli olsun ve bazı $A, a > 0$ için $|f(x)| \le A e^{ax^2}$ olsun. Fourier'nin
$$ u(x, t) = \frac{1}{\sqrt\pi} \int_{-\infty}^\infty f \big( x + 2\sqrt t \, q \big) \, e^{-q^2} \, dq $$
integralinin $0 < t < \frac{1}{4a}$ için yakınsadığını, orada $u_t = u_{xx}$ denklemini çözdüğünü ve $(x, t) \to (x_0, 0)$ iken $u(x, t) \to f(x_0)$ olduğunu gösterin. $\frac{1}{4a}$ zamanının iyileştirilemeyeceğini gösterin.
:::

::: exercise exr:fpde-tychonoff {level=4 source=tychonoff1935b}
$t > 0$ için $g(t) = e^{-1/t^2}$ ve $t \le 0$ için $g(t) = 0$ olsun. Aşağıdaki
$$ u(x, t) = \sum_{k=0}^\infty \frac{g^{(k)}(t)}{(2k)!} \, x^{2k} $$
fonksiyonunun $\mathbb{R}^2$ üzerinde her mertebeden türevleri olduğunu, $u_t = u_{xx}$ denklemini çözdüğünü ve $t \le 0$ için sıfır olduğunu, $t > 0$ için ise sıfır olmadığını gösterin. İpucu: $g^{(k)}(t)$'yi $\frac{k!}{(\theta t)^k} e^{-1/(2t^2)}$ ile sınırlamak için, sabit ve küçük bir $\theta > 0$ ile, $t$ çevresinde $\theta t$ yarıçaplı çember üzerinde Cauchy kestirimini kullanın.
:::

::: exercise exr:fpde-heat-compute {level=2 compute=true}
@alg:fpde-heat algoritmasını $f(x) = e^{-\pi x^2}$ ve $t = 1$ için, $L = 8$, $16$, $24$ ve $N = 128$, $256$, $512$ ile çalıştırın. @exr:fpde-gaussian alıştırmasının çözümüyle karşılaştırın. En büyük hatanın büyüklüğünü, $f$'nin $L$ uzaklığındaki kopyalarıyla açıklayın.
:::

::: exercise exr:fpde-lean {level=2 lean=true}
$\mathbb{R}^n$ üzerindeki bir Schwartz fonksiyonuna Laplace operatörü uygulanınca elde edilenin, çarpanı $|\xi|^2$ olan operatör aynı fonksiyona uygulanınca elde edilenin $-(2\pi)^2$ katı olduğunu Lean'de ifade edin. Bunu Mathlib'den ispatlayın.
:::

## Konuşalım

- Bir arkadaşınıza, bir mürekkep damlasının neden yayıldığını ama bir sesin neden ulaştığını, yalnızca yüksek bir frekanstaki iki çarpanı kullanarak açıklayın.
- Grubunuzla tartışın: ısı denklemi uzakta hemen sıfırdan farklı bir sıcaklık verir. Bu, modelin bir kusuru mudur?
- Ana fikri kendi sözlerinizle anlatın: sabit katsayılı bir denklem neden her frekans için küçük bir denklemdir?
- Proje: dalga paketini $k = 0$, $1$ ve $2$ ile çalıştırın. Merkezini ve genişliğini birkaç anda ölçün ve @ex:fpde-packet örneğiyle karşılaştırın.
