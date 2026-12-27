---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/08-currents/exercises.md
source_hash: "e99422f7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S$ birim çember ve $D$, $\mathbb{R}^2$ içindeki kapalı birim disktir; her ikisi de alışılmış yönlendirmeyle alınır.

::: exercise exr:curr-triple-segment {level=1}
$|p - q| = 2$ ve $T = 3 [\![p, q]\!]$ olsun. $\partial T$, $\mathbf{M}(T)$ ve $\mathbf{M}(\partial T)$ değerlerini bulun. Aynı sınıra sahip başka bir integral akım verin ve kütleleri karşılaştırın.
:::

::: exercise exr:curr-boundary-twice {level=1}
Her $T$ akımı için $\partial \partial T = 0$ ve $\operatorname{supp} \partial T \subset \operatorname{supp} T$ olduğunu gösterin.
:::

::: exercise exr:curr-half-discs {level=1}
$D^+$ ve $D^-$, $D$'nin üst ve alt yarısı, $T^\pm = \partial [\![D^\pm]\!]$ olsun. $T^+$, $T^-$, $T^+ + T^-$ ve $T^+ - T^-$ akımlarının kütlelerini hesaplayın.
:::

::: exercise exr:curr-comass-one-form {level=1}
$\omega = x \, dy - y \, dx$ formunun kokütlesini $\mathbb{R}^2$'nin her noktasında hesaplayın. $D$ içinde uzunluğu $\ell$ olan kapalı bir eğrinin $\big| \int \omega \big| \le \ell$ eşitsizliğini sağladığı sonucunu çıkarın. Bir kez dolaşılan bir eğri için eşitlik ne zaman geçerlidir?
:::

::: exercise exr:curr-comass-four {level=2}
$\varphi = \lambda \, dx^1 \wedge dx^2 + \mu \, dx^3 \wedge dx^4$ ve $\lambda \ge \mu > 0$ olsun. $\varphi$'nin kokütlesinin $\lambda$ olduğunu koordinatlarla gösterin. $\lambda$ değerinin alındığı bütün düzlemleri $\lambda > \mu$ için ve $\lambda = \mu$ için bulun.
:::

::: exercise exr:curr-infinite-mass {level=2}
$\mathbb{R}$ üzerinde $T(g \, dx) = g'(0)$ olsun.

1. $T \in \mathcal{D}_1(\mathbb{R})$ akımının kütlesinin sonsuz olduğunu gösterin. $\partial T$'yi bulun.
2. Sonlu kütleli $T_j \to T$ akımları bulun. @eq:curr-lsc, $\mathbf{M}(T_j)$ hakkında ne söyler?
:::

::: exercise exr:curr-semicontinuity {level=2}
$\mathcal{D}_m(U)$ içinde $T_j \to T$ olsun ve hepsinin kütlesi sonlu olsun.

1. Her açık $V \subset U$ için $\lVert T \rVert(V) \le \liminf_j \lVert T_j \rVert(V)$ olduğunu gösterin. $T_j \ne 0$ olan ve eşitsizliğin kesin olduğu bir örnek verin.
2. $\mathbf{M}(T_j) \to \mathbf{M}(T)$ olsun. Zayıf yıldız anlamında $\lVert T_j \rVert \to \lVert T \rVert$ olduğunu gösterin.
:::

::: exercise exr:curr-constant-map {level=2}
$T \in \mathcal{D}_m(\mathbb{R}^n)$ kompakt destekli olsun ve $f \colon \mathbb{R}^n \to \mathbb{R}^p$ olsun.

1. Sabit bir $f = c$ dönüşümü için $f_\# T$'yi bulun.
2. $f$ pürüzsüzse ve $Df$'nin rankı her noktada $m$'den küçükse $f_\# T = 0$ olduğunu gösterin.
3. $m \ge 1$ olsun, $T$ normal olsun ve $f$, $\mathcal{H}^m(f(\operatorname{supp} T)) = 0$ koşulunu sağlayan bir Lipschitz dönüşümü olsun. $f_\# T = 0$ olduğunu gösterin.
:::

::: exercise exr:curr-cone-circle {level=2}
$T = [\![S]\!]$, $\mathbb{R}^3$'ün $x_3 = 0$ düzleminde olsun. $C_a(T)$'yi ve kütlesini $a = 0$ için, $a = (0, 0, h)$ için ve $a = (\frac12, 0, 0)$ için hesaplayın. @cor:curr-cone ile karşılaştırın.
:::

::: exercise exr:curr-circle-constancy {level=2}
$T \in \mathcal{D}_1(\mathbb{R}^2)$ sonlu kütleli olsun, desteği $S$ içinde olsun ve $\partial T = 0$ olsun.

1. Her $1$-form $\eta$ için $T(g \eta) = 0$ ve her $\varphi$ fonksiyonu için $T(\varphi \, dg) = 0$ olduğunu gösterin; burada $g(x) = |x|^2 - 1$.
2. Bir $c$ gerçek sayısı için $T = c \, [\![S]\!]$ olduğunu gösterin.
3. Sonlu kütle olmadan madde 2'nin yanlış olduğunu gösterin. $R(\varphi \, dx \wedge dy) = \int_S \varphi \, d\mathcal{H}^1$ için $\partial R$'ye bakın.
:::

::: exercise exr:curr-two-points {level=2}
$p, q \in \mathbb{R}^n$ ve $|p - q| = d > 0$ olsun. $\mathbf{F}([\![q]\!] - [\![p]\!]) = \min(2, d)$ olduğunu gösterin.
:::

::: exercise exr:curr-segment-slices {level=2}
$\mathbb{R}^2$ içinde $T = [\![(-2, 1), (2, 1)]\!]$ ve $f(x) = |x|$ olsun. $\langle T, f, r \rangle$ dilimini $r \ne 1, \sqrt5$ için hesaplayın ve $\int \mathbf{M}(\langle T, f, r \rangle) \, dr$ integralini hesaplayın. @sec:curr-slicing kısmındaki her iki formülle karşılaştırın.
:::

::: exercise exr:curr-not-rectifiable {level=2}
$X \in C_c^\infty(\mathbb{R}^2; \mathbb{R}^2)$ ve $T(\omega) = \int \langle \omega, X \rangle \, dx$ olsun. $\mathbf{M}(T)$, $\partial T$ ve $\mathbf{M}(\partial T)$ değerlerini hesaplayın. $T$'nin yalnızca $X = 0$ için doğrultulabilir olduğunu gösterin. $\partial T = 0$ olan bir $X \ne 0$ alanı bulun.
:::

::: exercise exr:curr-grid-loops {level=2 compute=true}
@eq:curr-grid-price içinde $N = 1$ olsun ve $T$, ızgaranın karelerinden oluşan, kenarı $s \in \{1, 2, \dots\}$ olan bir karenin sınırı olsun.

1. Minimumun $\min(s^2, 4s)$ olduğunu gösterin.
2. Kenarı $6$ olan bir kareden, merkezindeki kenarı $2$ olan kareyi çıkarın. Bu halkanın sınırı için minimumu programla bulun. $B$ zincirini açıklayın.
:::

::: exercise exr:curr-zigzag {level=2}
$\gamma_k$, $[0, 1]$ üzerinde $k$ eşit dişi olan, eğimleri $\pm 1$ olan ve her dişin uçlarında $0$ değerini alan fonksiyonun grafiği olsun. $T_k = [\![\gamma_k]\!]$ soldan sağa doğru dolaşılsın. $T$ limitini, $\mathbf{F}(T_k - T)$ için bir sınırı ve $\lVert T_k \rVert$'nin zayıf yıldız limitini bulun. Bu limiti $\lVert T \rVert$ ile karşılaştırın.
:::

::: exercise exr:curr-product-mass {level=3}
$T \in \mathcal{D}_m(\mathbb{R}^n)$ sonlu kütleli olsun. $\mathbf{M}([\![0, 1]\!] \times T) = \mathbf{M}(T)$ olduğunu gösterin. Önce $\lVert \partial_t \wedge \xi \rVert = \lVert \xi \rVert$ olduğunu gösterin; burada $\xi \in \Lambda_m \mathbb{R}^n$ ve $\partial_t \wedge \xi \in \Lambda_{m+1}(\mathbb{R} \times \mathbb{R}^n)$ için kütle normları alınır.
:::

::: exercise exr:curr-lean {level=3 lean=true}
Lean'de Mathlib ile çalışın. Bir gerçek normlu uzay üzerindeki `(k+1)`-formlar üzerinde tanımlı bir `T` doğrusal fonksiyoneli için `boundary T`'yi `ω ↦ T (extDeriv ω)` ile tanımlayın. `C^2` sınıfından her `k`-form `ω` için `boundary (boundary T) ω = 0` olduğunu ve `boundary T`'nin türevlenebilir formlar üzerinde toplamsal olduğunu ispatlayın.
:::

::: exercise exr:curr-flat-duality {level=4 source=federer1969}
$T \in \mathcal{D}_m(\mathbb{R}^n)$ sonlu kütleli ve kompakt destekli olsun. Şunu gösterin:
$$ \mathbf{F}(T) = \sup \{ T(\omega) : \omega \in \mathcal{D}^m(\mathbb{R}^n), \ \sup \lVert \omega \rVert \le 1, \ \sup \lVert d\omega \rVert \le 1 \} . $$
$(\omega, d\omega) \mapsto T(\omega)$ fonksiyonelini, sonsuzda sıfır olan sürekli formların bütün ikililerine genişletin. Sonra destekleri kompakt yapın.
:::

## Konuşalım

1. Bir yol haritası yalnızca yolların nerede olduğunu gösterir. Bir akım ayrıca yönleri ve şeritleri de gösterir. Bir akımın sınırı trafik hakkında ne söyler?
2. $\mathbf{M}(T)$, $\mathbf{M}(\partial T)$ ve $\mathbf{F}(T)$ olmak üzere üç sayıdan hangileri limitte sıçrayabilir ve hangi yönde sıçrayabilir?
3. Zıt yönlü yaprakların birbirini götürmesi ne zaman iyidir, ne zaman görmek istediğiniz şeyi kaybettirir?

Proje: kareli kâğıda iki kapalı eğriyi ızgara üzerinde zincirler olarak çizin. Farklarının düz normunu ızgaranın birkaç boyutu için programla hesaplayın. Hangi parçalar doldurulur, hangileri korunur?
