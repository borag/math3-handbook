---
title: "Mercer teoremi"
source: content/N7-functional-analysis/10-compact-spectral-theorem/06-cst-mercer.md
source_hash: "350c240a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$ için @eq:cst-kernel-expansion serisi şudur:
$$ \min(x, y) - x y = \sum_{n=1}^{\infty} \frac{2 \sin(n \pi x) \sin(n \pi y)}{n^2 \pi^2} . $$
$y = x$ köşegeni üzerinde sol yan, integrali $\frac16$ olan $x (1 - x)$'tir ve sağ yanın integrali $\sum_n 1/(n^2 \pi^2)$'dir. Köşegen üzerindeki eşitlik $\sum_n 1/n^2 = \pi^2/6$ verirdi. Ama @eq:cst-kernel-expansion, $L^2([0, 1]^2)$ içinde geçerlidir ve köşegenin ölçüsü $0$'dır. @fig:cst-mercer içindeki resim, kısmi toplamların orada gerçekten $x (1 - x)$'e yakınsadığını gösteriyor ve Mercer teoremi bunu ispatlar.

::: figure fig:cst-mercer {fig=n7-cst-mercer width=0.6}
$[0, 1]$ üzerinde, $N = 1, 2, 4, 8$ için $\sum_{n \le N} 2 \sin^2(n \pi x)/(n^2 \pi^2)$ kısmi toplamları (ince), $x (1 - x)$ fonksiyonunun (kalın) altında. Eklenen her terim $\ge 0$'dır, dolayısıyla kısmi toplamlar $N$ ile artar. $N = 8$ için aradaki fark yaklaşık $0.016$'dır.
:::

## Pozitif çekirdekler

Bu kısımda $[a, b]$ kompakt bir aralıktır ve bir çekirdek, $[a, b]^2$ üzerinde sürekli bir fonksiyondur.

::: definition def:cst-positive-kernel (Mercer çekirdeği)
$k$, $[a, b]^2$ üzerinde sürekli bir fonksiyon olsun. Bütün $x, y$ için $k(y, x) = \overline{k(x, y)}$ ise ve bütün $x_1, \dots, x_m \in [a, b]$ noktaları ve $c_1, \dots, c_m \in \mathbb{K}$ sayıları için aşağıdaki eşitsizlik geçerliyse $k$'ye **Mercer çekirdeği** (Mercer kernel) denir:
$$ \sum_{i, j = 1}^{m} \overline{c_i} \, k(x_i, x_j) \, c_j \ge 0 . $$
:::

::: lean def:cst-positive-kernel
:::

Demek ki her $(k(x_i, x_j))$ matrisi pozitif yarı tanımlıdır ve $k(x, x) \ge 0$'dır. $[a, b]$ üzerinde @thm:cst-hilbert-schmidt-kernel gereğince $T_k$ kompakttır ve $k$'nin simetrisi onu öz-eşlenik yapar.

Koşul $T_k$'yi pozitif yapar. Sürekli $f$ için $\langle f, T_k f \rangle$, uzunluğu $h$ olan $m$ parçanın $x_i$ orta noktaları üzerinden $h^2 \sum_{i, j} \overline{f(x_i)} k(x_i, x_j) f(x_j) \ge 0$ Riemann toplamlarının limitidir. Sürekli fonksiyonlar $L^2[a, b]$ içinde yoğundur, dolayısıyla her $f$ için $\langle f, T_k f \rangle \ge 0$ olur. @exr:cst-mercer-positive karşıtını ispatlar.

Özfonksiyonlar süreklidir. $f \in L^2[a, b]$ için Cauchy-Schwarz eşitsizliği $|T_k f(x) - T_k f(x')| \le \sup_y |k(x, y) - k(x', y)| \, \sqrt{b - a} \, \lVert f \rVert$ verir, dolayısıyla $e_n = T_k e_n / \mu_n$'nin sürekli bir temsilcisi vardır ve her zaman onu kullanırız.

$x \mapsto g_x$, $[a, b]$'den $L^2[0, 1]$'e sürekli olmak üzere $k(x, y) = \int_0^1 \overline{g_x(t)} g_y(t) \, dt$ biçimindeki bir çekirdek bir Mercer çekirdeğidir, çünkü tanımdaki toplam $\lVert \sum_j c_j g_{x_j} \rVert^2$'dir. Bu kısmın iki çekirdeği de bu biçimdedir:
$$ \min(x, y) = \int_0^1 \mathbb{1}_{[0, x]} \mathbb{1}_{[0, y]} \, dt , \qquad \min(x, y) - x y = \int_0^1 \big( \mathbb{1}_{[0, x]} - x \big) \big( \mathbb{1}_{[0, y]} - y \big) \, dt . $$ {#eq:cst-gram-kernels}

## Mercer teoremi

::: theorem thm:cst-mercer (Mercer teoremi) {lean="none: Mathlib has no theorem of Mercer and no expansion of a continuous kernel in eigenfunctions"}
$k$, $[a, b]^2$ üzerinde bir Mercer çekirdeği ve $\mu_n$ ile $e_n$, @thm:cst-spectral teoremindeki gibi, $T_k$'nin özdeğerleri ve sürekli özfonksiyonları olsun. O zaman
$$ k(x, y) = \sum_n \mu_n \, e_n(x) \, \overline{e_n(y)} , $$ {#eq:cst-mercer}
olur ve seri $[a, b]^2$ üzerinde mutlak ve düzgün yakınsar. Özel olarak şu geçerlidir:
$$ \sum_n \mu_n = \int_a^b k(x, x) \, dx . $$ {#eq:cst-trace}
:::

Buna **Mercer teoremi** (Mercer's theorem) denir ve @exr:cst-mercer-proof ispatı Dini teoremiyle (@prop:nsp-dini) verir.

Bir matris için özdeğerlerin toplamı da köşegen elemanlarının toplamı da [[trace|izdir]].

::: proposition prop:cst-basel ($1/n^2$ toplamı)
$$ \sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
$K$'nin $\min(x, y) - x y$ çekirdeği @eq:cst-gram-kernels gereğince bir Mercer çekirdeğidir. Özdeğerleri $1/(n^2 \pi^2)$'dir ve $k(x, x) = x (1 - x)$'tir. @eq:cst-trace gereğince $\sum_n 1/(n^2 \pi^2) = \int_0^1 x (1 - x) \, dx = \frac16$ olur.
:::

::: lean prop:cst-basel
:::

## $\min(x, y)$ çekirdeği

$\min(x, y)$ çekirdeği Brown hareketinin kovaryansıdır. @fig:cst-min-kernel içindeki resim onu $x$'in bir fonksiyonu olarak, ilk özfonksiyonlarıyla birlikte gösteriyor.

::: figure fig:cst-min-kernel {fig=n7-cst-min-kernel width=0.95}
Solda: $y = 0.25, 0.5, 0.75, 1$ için, $x \in [0, 1]$'in bir fonksiyonu olarak $\min(x, y)$ çekirdeği. Sağda: $n = 1, 2, 3$ için $\sqrt2 \sin((n - \frac12) \pi x)$ özfonksiyonları.
:::

::: proposition prop:cst-min-kernel ($\min(x, y)$ çekirdeği) {lean="none: Mathlib does not have the complete system of sines with half-integer frequencies on an interval"}
$L^2[0, 1]$ üzerinde çekirdeği $\min(x, y)$ olan integral operatörü $V V^*$'dır. Özdeğerleri $n \ge 1$ için $1/((n - \frac12)^2 \pi^2)$, özfonksiyonları $\sqrt2 \sin((n - \frac12) \pi x)$'tir ve $[0, 1]^2$ üzerinde düzgün olarak
$$ \min(x, y) = \sum_{n=1}^{\infty} \frac{2 \sin((n - \frac12) \pi x) \sin((n - \frac12) \pi y)}{(n - \frac12)^2 \pi^2} $$
olur. İzi $\frac12$'dir.
:::

::: proof
Fubini teoremi gereğince $V V^* f(x) = \int_0^x \int_t^1 f(y) \, dy \, dt = \int_0^1 \min(x, y) f(y) \, dy$ olur, çünkü sabit $y$ için $t$ değişkeni $[0, \min(x, y)]$ üzerinden geçer. @thm:cst-schmidt teoremini, $V^* V$'nin $e_n = \sqrt2 \cos((n - \frac12) \pi x)$ özfonksiyonları ve @prop:cst-volterra-norm önermesindeki $s_n = 1/((n - \frac12) \pi)$ ile $V$'ye uygulayın. O zaman $\tilde e_n = V e_n / s_n = \sqrt2 \sin((n - \frac12) \pi x)$ olur. @eq:cst-schmidt eşitliğinde eşlenik operatör almak $V^* y = \sum_n s_n \langle \tilde e_n, y \rangle e_n$ verir, dolayısıyla şu geçerlidir:
$$ V V^* y = \sum_n s_n^2 \, \langle \tilde e_n, y \rangle \, \tilde e_n . $$
Bu, $V V^*$'ın @eq:cst-expansion açılımıdır ve $\tilde e_n$'ler onun, özdeğerleri $s_n^2$ olan özfonksiyonlarıdır. $\min(x, y)$ çekirdeği @eq:cst-gram-kernels gereğince bir Mercer çekirdeğidir, dolayısıyla @thm:cst-mercer düzgün açılımı, @eq:cst-trace ise $\int_0^1 x \, dx = \frac12$ izini verir.
:::

$V^* V$ ile $V V^*$'ın özdeğerleri aynıdır, ama özfonksiyonları farklıdır: $V^* V$ için kosinüsler, $V V^*$ için sinüsler.

## İz sınıfı operatörler

::: definition def:cst-trace-class (İz sınıfı operatör)
$T \colon H_1 \to H_2$, Hilbert uzayları arasında kompakt bir operatör olsun. $\sum_n s_n(T) < \infty$ ise $T$'ye **iz sınıfı operatör** (trace class operator) denir. $T \in B(H)$ pozitif ve iz sınıfından ise izi $\operatorname{tr} T = \sum_n \mu_n$'dir.
:::

::: lean def:cst-trace-class
:::

Ayrılabilir uzaylar arasında, $\sum_n s_n^2 \le s_1 \sum_n s_n$ olduğundan, bir iz sınıfı operatör bir Hilbert-Schmidt operatörüdür. @thm:cst-mercer gereğince her Mercer çekirdeği bir iz sınıfı operatör verir ve bu operatörün izi köşegenin integralidir; örneğin $\operatorname{tr} K = \frac16$'dır.

::: check chk:cst-mercer
1. $k(x, y) = x - y$ çekirdeği $[0, 1]^2$ üzerinde bir Mercer çekirdeği midir? $k(x, y) = x y$ öyle midir?
2. $[0, 1]^2$ üzerinde çekirdeği $e^{x + y}$ olan integral operatörünün izini @eq:cst-trace ile bulun ve sıfırdan farklı tek özdeğerini bulun.
3. $V$ bir iz sınıfı operatör müdür?
:::
