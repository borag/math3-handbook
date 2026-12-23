---
title: "Alıştırmalar"
source: content/C6-signal-processing/06-time-frequency/exercises.md
source_hash: "3488d238"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tfrq-count {level=1}
Bir saniyelik bir kayıtta $8000$ örnek vardır. $H = 64$ atlamasıyla, $N = 256$ uzunluğundaki kaç parça bütünüyle onun içindedir? Bir parçanın frekanslarının arası kaç hertzdir?
:::

::: exercise exr:tfrq-tone-window {level=1}
İki tonun frekansları $440$ ve $450$ Hz'dir. Hangi Gauss pencereleri iki sırt gösterir? Sınırdaki pencerenin kutusunu bulun.
:::

::: exercise exr:tfrq-mercedes {level=1}
@eq:tfrq-mercedes ile verilen üç vektörün, $\mathbb{R}^2$'nin $A = \frac32$ olan bir sıkı çatısı olduğunu gösterin. $f = (2, 1)$'i @eq:tfrq-tight ile bunların bir bileşimi olarak yazın.
:::

::: exercise exr:tfrq-overlap-add {level=2}
@prop:tfrq-overlap-add önermesini ispatlayın. $H \le N$ varsayımı nerede işe girer?
:::

::: exercise exr:tfrq-hann-third {level=2}
$3 \mid N$ olsun ve $w$, $H = \frac N3$ atlamasıyla Hann penceresi olsun. Taşınmış pencerelerin toplamının $\frac32$, karelerinin toplamının $\frac98$ olduğunu gösterin. $H = \frac N2$ için ne bozulur?
:::

::: exercise exr:tfrq-three-vectors {level=2}
$\mathbb{R}^2$'de $(1, 0)$, $(1, 1)$, $(1, -1)$'in en iyi çatı sınırlarını ve dual çatısını bulun.
:::

::: exercise exr:tfrq-triangle-window {level=2}
$g(t) = \max(0, 1 - |t|)$, $a = 1$ ve $b = \frac12$ olsun. $G$'yi, en iyi çatı sınırlarını ve @thm:tfrq-painless teoreminin dual penceresini bulun.
:::

::: exercise exr:tfrq-density {level=2}
$g$, @thm:tfrq-painless teoremindeki gibi olsun ve Gabor sistemi, sınırları $A$, $B$ olan bir çatı olsun. $abA \le \lVert g \rVert^2 \le abB$ olduğunu gösterin. Sistem bir ortonormal tabansa $ab$ için ne çıkar?
:::

::: exercise exr:tfrq-envelope {level=2}
$u \in L^2(\mathbb{R})$ gerçek olsun, $|\xi| \ge \nu$ için $\hat u(\xi) = 0$ olsun ve $f(t) = u(t) \cos 2\pi\nu t$ olsun. $f_+(t) = u(t) \, e^{2\pi i \nu t}$ olduğunu gösterin ve anlık frekansı bulun.
:::

::: exercise exr:tfrq-sine-window {level=2}
$w[n] = \sin \frac{\pi (n + 1/2)}{2N}$ sinüs penceresinin @eq:tfrq-pb koşullarını sağladığını gösterin. Sonra $\beta[0], \dots, \beta[N - 1]$, her $n$ için $\beta[n] + \beta[N - 1 - n] = \frac\pi2$ olan gerçek sayılar olsun. Bunlardan, @eq:tfrq-pb koşullarını sağlayan bir pencere bulun.
:::

::: exercise exr:tfrq-frame-algorithm {level=3}
@prop:tfrq-frame-algorithm önermesini ispatlayın. Hangi çatılar için bir adım çözümü tam olarak verir?
:::

::: exercise exr:tfrq-chirp {level=3}
@prop:tfrq-chirp önermesinin 2. maddesini @exr:tdis-chirp ile ispatlayın. Sonra sabit tutulan bir $\xi$'de sırtın $x$'teki standart sapmasını ve bunun en küçük olduğu pencereyi bulun.
:::

::: exercise exr:tfrq-marginals {level=3}
@prop:tfrq-wigner önermesinin 1. maddesini ispatlayın. $\iint W_f \, dx \, d\xi = \lVert f \rVert^2$ olduğu sonucunu çıkarın.
:::

::: exercise exr:tfrq-unit-tight {level=3}
$\varphi_1, \dots, \varphi_n$, her $j$ için $\lVert \varphi_j \rVert = 1$ olan, $\mathbb{C}^d$'nin bir sıkı çatısı olsun. $A = \frac nd$ ve $\sum_{i, j} |\langle \varphi_i, \varphi_j \rangle|^2 = \frac{n^2}{d}$ olduğunu gösterin. Sıkı çatı olsun olmasın, bütün birim vektörler için sol tarafın en az $\frac{n^2}{d}$ olduğunu gösterin.
:::

::: exercise exr:tfrq-painless-report {level=4 source=daubechiesgrossmannmeyer1986}
Makaleyi okuyun ve bir sayfalık bir rapor yazın. Kuruluşlarından birini ispatlayın: $a < \frac1b \le 2a$ olsun, $\lambda = \frac1b - a$ olsun ve $\nu$, $x \le 0$ için $\nu(x) = 0$, $x \ge 1$ için $\nu(x) = 1$ olan pürüzsüz bir fonksiyon olsun. $\nu$'den, desteği $[0, \frac1b]$ içinde olan, $[\lambda, a]$ üzerinde $1$'e eşit olan ve Gabor sistemi bir sıkı çatı olan pürüzsüz bir pencere bulun. $ab$, $1$'e yakınsadığında ne olur?
:::

::: exercise exr:tfrq-hudson {level=4 source=hudson1974}
Hudson'ın teoremini bir yönde ispatlayın: $f \in L^2(\mathbb{R})$, $f \ne 0$ ve her yerde $W_f \ge 0$ olsun. $\operatorname{Re} \alpha > 0$ ile $f(t) = e^{-\alpha t^2 + \beta t + \gamma}$ olduğunu gösterin.

1. @eq:tfrq-smoothing eşitliğini kullanarak, $g(t) = e^{-\pi t^2}$ penceresi için $V_g f$'nin sıfırı olmadığını gösterin.
2. $F(z) = \int_{\mathbb{R}} f(t) \, e^{-\pi t^2 + 2\pi t z} \, dt$'nin, sıfırı olmayan ve mertebesi en çok $2$ olan bir tam fonksiyon olduğunu gösterin.
3. @thm:ent-hadamard ile sonuca varın.
:::

::: exercise exr:tfrq-compute {level=2 compute=true}
@alg:tfrq-griffin-lim algoritmasını, $x[n] = \cos \frac{\pi n^2}{64}$'ün (periyot $64$, Hann penceresi, $N = 16$, $H = 4$) modülleri için, on rastgele ilk kayıttan, her biri $200$ adımla çalıştırın. $d(x_{200})/\lVert A \rVert$ bağıl hatalarını yazdırın. Kaç çalıştırma $\pm x$'i bulur?
:::

::: exercise exr:tfrq-lean {level=2 lean=true}
$(x, y)$'nin @eq:tfrq-mercedes vektörleriyle üç iç çarpımının karelerinin toplamının $\frac32 (x^2 + y^2)$ olduğunu Lean 4'te Mathlib ile ifade edin ve ispatlayın. `Real.sq_sqrt` lemması yardımcı olur.
:::

::: lean exr:tfrq-lean
:::

## Konuşalım

- Bir arkadaşınıza, bir nota kâğıdının neden zamanın ve frekansın bir resmi olduğunu ve Heisenberg sınırını neden çiğnemediğini açıklayın.
- Grubunuzla tartışın: spektrogram fazları yitirir, ama sinyali seyrek olarak yitirir. İçindeki hangi sayılar fazlar hakkındaki bilgiyi taşır?
- @thm:tfrq-balian-low teoreminin ispatının fikrini beş cümleyle öğretin.
- Proje: bir kuşu ya da bir sireni kaydedin, anlık frekansını sırttan bulun ve pencereyi @eq:tfrq-best-window ile seçin.
