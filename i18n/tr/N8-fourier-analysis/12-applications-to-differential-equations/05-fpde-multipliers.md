---
title: "Fourier çarpanları ve eliptik denklemler"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/05-fpde-multipliers.md
source_hash: "6ea1e187"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadarki her çözüm, dönüşümü $\xi$'nin bir fonksiyonuyla çarpar.

::: definition def:fpde-multiplier (Fourier çarpanı)
$m$, $\mathbb{R}^n$ üzerinde bir fonksiyon olsun. $T_m$ operatörü $u$'yu $m \hat u$'nun ters dönüşümüne götürür. İki durumda tanımlıdır.

1. $m$ yavaş artan bir fonksiyon ise $T_m$, bütün $u \in \mathcal{S}'(\mathbb{R}^n)$'ler üzerinde etki eder ve $\mathcal{S}(\mathbb{R}^n)$'yi kendi içine gönderir.
2. $m$ sınırlı ve ölçülebilir ise $T_m$, $\mathcal{F}$ dönüşümüyle, $L^2(\mathbb{R}^n)$ üzerinde etki eder.

$m$ fonksiyonuna **Fourier çarpanı** (Fourier multiplier), $T_m$'ye ise $m$ çarpanlı operatör denir.
:::

::: lean def:fpde-multiplier
:::

İki durum da $m$'ye uygulanırsa, @thm:tdis-l2-restriction gereğince $L^2(\mathbb{R}^n)$ üzerinde çakışırlar. İki durumda da $T_m T_k = T_{mk}$'dir, dolayısıyla bu operatörler birbiriyle değişmelidir. İkinci durumda Plancherel teoremi $\lVert T_m f \rVert_2 \le \lVert m \rVert_\infty \lVert f \rVert_2$ verir ve @exr:fpde-multiplier-norm, $\lVert m \rVert_\infty$'un $T_m$'nin normu olduğunu gösterir.

Isı, dalga ve Schrödinger çarpanları 1. durumdadır. Yarı düzlemin $e^{-2\pi y|\xi|}$ çarpanı ve Hilbert dönüşümünün $-i \operatorname{sgn}(\xi)$ çarpanı yalnızca 2. durumdadır. @fig:fpde-multiplier içindeki resim bunların üçünü karşılaştırıyor.

::: figure fig:fpde-multiplier {fig=n8-fpde-multiplier width=0.85}
Doğru üzerinde $0.1$ anında üç çarpan: ısı, $e^{-4\pi^2 t \xi^2}$; $y = 0.1$'de yarı düzlem, $e^{-2\pi y|\xi|}$; ve dalgalar, $\cos(2\pi t|\xi|)$. $\xi = 1$'deki değerleri $0.019$, $0.533$ ve $0.809$'dur.
:::

::: proposition prop:fpde-laplacian-multiplier (Çarpan olarak diferansiyel operatörler)
1. Laplace operatörü, $m(\xi) = -4\pi^2 |\xi|^2$ ile $\mathcal{S}'(\mathbb{R}^n)$ üzerindeki $T_m$ operatörüdür.
2. Sabit katsayılı $\sum_\beta a_\beta \partial^\beta$ operatörünün (sonlu bir toplam) çarpanı $\sum_\beta a_\beta (2\pi i \xi)^\beta$'dır.
:::

::: proof
Madde 2, türevler için kuraldır (@prop:tdis-rules), 1. madde ise $\sum_j (2\pi i \xi_j)^2 = -4\pi^2 |\xi|^2$ durumudur.
:::

::: lean prop:fpde-laplacian-multiplier
:::

## Eliptik bir denklem

$u - \Delta u = f$'yi çözmek için, sıfırı olmayan $1 + 4\pi^2 |\xi|^2$'ye böleriz. $1 - \Delta$ gibi, büyük $|\xi|$ için çarpanının mutlak değeri, bir sabit ile $|\xi|^2$'nin çarpımından küçük olmayan bir operatöre *eliptik* denir. Sıradaki teorem $u$'ya $f$'den iki fazla türev verir.

::: theorem thm:fpde-elliptic (İki türev kazancı) {lean="none: Mathlib has Bessel potentials and Sobolev spaces for the operator 1 minus (2 pi) to the power -2 times the Laplacian, but not the solution of u minus the Laplacian of u equal to f with these bounds"}
$f \in \mathcal{S}'(\mathbb{R}^n)$ olsun. $u - \Delta u = f$ olan yalnızca bir $u \in \mathcal{S}'(\mathbb{R}^n)$ vardır. Bu, $\hat u = \frac{\hat f}{1 + 4\pi^2 |\xi|^2}$ ile verilir. Bir $s \in \mathbb{R}$ için $f \in H^s(\mathbb{R}^n)$ ise $u \in H^{s + 2}(\mathbb{R}^n)$'dir ve şu geçerlidir:
$$ \lVert u \rVert_{H^{s + 2}} \le \lVert f \rVert_{H^s} \le 4\pi^2 \lVert u \rVert_{H^{s + 2}} . $$ {#eq:fpde-elliptic}
$f \in \mathcal{S}(\mathbb{R}^n)$ ise $u \in \mathcal{S}(\mathbb{R}^n)$'dir.
:::

::: proof
Denklem $(1 + 4\pi^2 |\xi|^2) \hat u = \hat f$'ye denktir. $1 + 4\pi^2 |\xi|^2$ ve $m = \frac{1}{1 + 4\pi^2 |\xi|^2}$ fonksiyonlarının ikisi de yavaş artan fonksiyonlardır ve çarpımları $1$'dir. Demek ki denklem $\hat u = m \hat f$'ye denktir; bu, varlığı ve tekliği verir ve $f \in \mathcal{S}(\mathbb{R}^n)$ için $u = T_m f \in \mathcal{S}(\mathbb{R}^n)$ olur. $\hat f$ bir fonksiyon ise $\hat u$ da öyledir ve $1 + |\xi|^2 \le 1 + 4\pi^2 |\xi|^2 \le 4\pi^2 (1 + |\xi|^2)$ eşitsizlikleri $(1 + |\xi|^2) |\hat u| \le |\hat f| \le 4\pi^2 (1 + |\xi|^2) |\hat u|$ verir. Kare alır, $(1 + |\xi|^2)^s$ ile çarpar ve integral alırız.
:::

Sobolev gömmesi (@thm:tdis-sobolev-embedding) gereğince, $s + 2 > \frac n2 + k$ olur olmaz $u$, $C^k$ sınıfındandır.

::: example ex:fpde-elliptic-box (Sıçramaları olan bir sağ taraf)
$n = 1$ ve $f = \mathbf{1}_{[-1, 1]}$ olsun. Çekirdek $\frac12 e^{-|x|}$'tir (@ex:ftr-four), dolayısıyla $u(x) = \frac12 \int_{-1}^1 e^{-|x - y|} \, dy$'dir ve bu şudur:
$$ u(x) = 1 - e^{-1} \cosh x \quad (|x| \le 1) , \qquad u(x) = \sinh(1) \, e^{-|x|} \quad (|x| \ge 1) . $$
$x = \pm 1$'de hem $u$ hem $u'$ süreklidir ve $u'' = u - f$, $f$'nin sıçradığı yerde sıçrar. Dönüşüm $f$ için $|\xi|^{-1}$ gibi, $u$ için $|\xi|^{-3}$ gibi azalır (@fig:fpde-elliptic).
:::

::: figure fig:fpde-elliptic {fig=n8-fpde-elliptic width=0.95}
Solda: $f = \mathbf{1}_{[-1, 1]}$ (ince çizgi) ve $u - u'' = f$'nin, $u(0) = 0.632$ ve $u(1) = 0.432$ olan $u$ çözümü. Sağda: $\hat f(\xi) = \frac{\sin 2\pi\xi}{\pi \xi}$ (ince çizgi) ve $\hat u(\xi) = \frac{\hat f(\xi)}{1 + 4\pi^2 \xi^2}$.
:::

Aynı bölme, evrişimli denklemleri çözer.

::: example ex:fpde-integral-equation (Evrişim türünde bir integral denklem)
$f \in L^2(\mathbb{R})$ olsun ve şunu sağlayan bir $u \in L^2(\mathbb{R})$ arayın:
$$ u(x) + \int_{-\infty}^{\infty} e^{-|x - y|} \, u(y) \, dy = f(x) . $$
$a > 0$ için $e^{-a|x|}$'in dönüşümü $\frac{2a}{a^2 + 4\pi^2 \xi^2}$'dir. Demek ki $\big( 1 + \frac{2}{1 + 4\pi^2 \xi^2} \big) \hat u = \hat f$'dir ve şu geçerlidir:
$$ \hat u = \frac{1 + 4\pi^2 \xi^2}{3 + 4\pi^2 \xi^2} \, \hat f = \hat f - \frac{2}{3 + 4\pi^2 \xi^2} \, \hat f , \qquad u(x) = f(x) - \frac{1}{\sqrt 3} \int_{-\infty}^\infty e^{-\sqrt3 |x - y|} f(y) \, dy . $$
Bu, $L^2(\mathbb{R})$'deki yegâne çözümdür, çünkü $\hat u$'nun önündeki çarpan en az $1$'dir.
:::

## Laplace operatörünün kendisi

$-\Delta u = f$ için $4\pi^2 |\xi|^2$ çarpanı $\xi = 0$'da sıfırdır. Teklik bozulur: $\Delta u = 0$'ın $\mathcal{S}'(\mathbb{R}^n)$'deki çözümleri harmonik polinomlardır (@exr:tdis-liouville). $\mathbb{R}^3$ üzerinde $-\Delta \Phi = \delta$'nın bir çözümü, @eq:tdis-newton gereğince $\Phi(x) = \frac{1}{4\pi|x|}$'dir. Isı çekirdeği onu yeniden bulur. $\xi \ne 0$ için $\int_0^\infty e^{-4\pi^2 t|\xi|^2} \, dt = \frac{1}{4\pi^2 |\xi|^2}$'dir. $s = \frac{|x|^2}{4t}$ değişken değişikliği $n = 3$ için şunu verir:
$$ \int_0^\infty K_t(x) \, dt = \frac{1}{4 \pi^{3/2} |x|} \int_0^\infty s^{-1/2} e^{-s} \, ds = \frac{1}{4\pi|x|} , $$ {#eq:fpde-heat-newton}
çünkü son integral $\sqrt\pi$'dir. Demek ki $\Phi$, $0$'daki bir birim ısıdan sonra $x$'teki sıcaklığın bütün zamanlar üzerinden toplanmış hâlidir. $n = 1$ ve $n = 2$ için büyük $t$ üzerinden integral ıraksar, çünkü $t^{-n/2}$ orada integrallenebilir değildir.

::: check chk:fpde-multipliers
1. $h \in \mathbb{R}^n$ olmak üzere $e^{2\pi i h \cdot \xi}$ çarpanı hangi operatöre aittir?
2. $u, f \in \mathcal{S}'(\mathbb{R}^n)$ ve $\Delta u + u = f$ olsun. Bölme neden bozulur? $\Delta u + u = 0$ olan sınırlı bir $u \ne 0$ verin.
3. $\delta$'yı içeren bir $H^s(\mathbb{R}^3)$ uzayı var mıdır? @thm:fpde-elliptic, $f = \delta$ için ne söyler?
:::
