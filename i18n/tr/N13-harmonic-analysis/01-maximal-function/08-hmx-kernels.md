---
title: "Çekirdekler ve sınır değerleri"
source: content/N13-harmonic-analysis/01-maximal-function/08-hmx-kernels.md
source_hash: "1561b558"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$'nin bir yuvar üzerindeki ortalaması, $\frac{1}{\omega_n r^n} 1_{B_r(0)}$ ile bir evrişimdir. Çekirdek $|x|$'in azalan bir fonksiyonunun altında kalıyorsa, $Mf$'nin başka çekirdeklerle bütün $t$ ölçeklerindeki evrişimleri de denetlediğini gösteriyoruz.

$\mathbb{R}^n$ üzerinde bir $k$ fonksiyonu ve $t > 0$ için $k_t(x) = t^{-n} k(x/t)$ olsun. Bu, integrali korur. Azalan bir $\psi_0 : (0, \infty) \to [0, \infty)$ fonksiyonuyla, bütün $x \ne 0$ için $|k(x)| \le \psi(x)$ ve $\psi(x) = \psi_0(|x|)$ ise bir $\psi$ fonksiyonuna $k$'nin bir **radyal majorant**ı (radial majorant) denir.

::: theorem thm:hmx-majorant (Evrişimler ve maksimal fonksiyon) {lean="none: Mathlib has no Hardy-Littlewood maximal function"}
$k$, $\mathbb{R}^n$ üzerinde, bir $\psi \in L^1(\mathbb{R}^n)$ radyal majorantı olan ölçülebilir bir fonksiyon olsun. Her $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ ve her $x$ için
$$ \sup_{t > 0} \int |k_t(y)| \, |f(x - y)| \, dy \le \lVert \psi \rVert_1 \, Mf(x) . $$ {#eq:hmx-majorant}
Özellikle, $Mf$'nin sonlu olduğu her yerde $\sup_{t > 0} |f * k_t| \le \lVert \psi \rVert_1 \, Mf$'dir.
:::

$\psi$'yi yatay katmanlara keseriz. Her katman $0$ çevresinde bir yuvardır ve bir yuvar için iddia, $Mf$'nin tanımıdır.

::: proof
$\psi_t$ fonksiyonu, integrali $\psi$'ninkiyle aynı olan, $k_t$'nin bir radyal majorantıdır. Demek ki her radyal majorant için $\int \psi(y) |f(x - y)| \, dy \le \lVert \psi \rVert_1 Mf(x)$ olduğunu ispatlamak yeter. $s > 0$ için $L_s = \{y \ne 0 : \psi(y) > s\}$ olsun. $\psi_0$ azalan olduğundan $L_s$ boştur ya da $0$ çevresinde, merkezi çıkarılmış bir açık ya da kapalı yuvardır. Ölçüsü en çok $\frac1s \lVert \psi \rVert_1$'dir, dolayısıyla yarıçapı sonludur. Kürelerin ölçüsü $0$'dır, dolayısıyla $\int_{L_s} |f(x - y)| \, dy \le |L_s| \, Mf(x)$'tir. Şimdi $y \ne 0$ için $\psi(y) = \int_0^\infty 1_{L_s}(y) \, ds$'dir ve Tonelli teoremi şunu verir:
$$ \int \psi(y) |f(x - y)| \, dy = \int_0^\infty \int_{L_s} |f(x - y)| \, dy \, ds \le Mf(x) \int_0^\infty |L_s| \, ds = \lVert \psi \rVert_1 \, Mf(x) . $$ {#eq:hmx-layers}
:::

$k(x) = e^{-\pi |x|^2}$ Gauss fonksiyonu, integrali $1$ olan kendi radyal majorantıdır. Demek ki $\sup_t |f * k_t| \le Mf$'dir. Doğru üzerinde $1_{[1, 2]}$ çekirdeğinin majorantı $1_{[-2, 2]}$'dir, dolayısıyla integrali $1$ olduğu hâlde sabiti $4$'tür.

## Poisson çekirdeği

N8, yarı düzlemde Dirichlet problemini $\frac1\pi \frac{y}{x^2 + y^2}$ [[poisson-kernel-half-plane|Poisson çekirdeği]] ile çözdü. $\mathbb{R}^n$'de, dönüşümü $e^{-2\pi t |\xi|}$ olan $P_t$ fonksiyonlarını ararız. O zaman $\hat{f}(\xi) e^{-2\pi t|\xi|} e^{2\pi i x \cdot \xi}$, $(x, t)$'nin $n + 1$ değişkeninde harmoniktir ve $t = 0$'da $\hat{f}(\xi) e^{2\pi i x \cdot \xi}$'dir. Bir Gauss fonksiyonunun dönüşümünü biliyoruz, bu yüzden $e^{-2\pi t|\xi|}$'yi Gauss fonksiyonlarının bir ortalaması olarak yazarız. $\beta = 2\pi t |\xi|$ ile @eq:ftr-subordination gereğince
$$ e^{-2\pi t |\xi|} = \frac{1}{\sqrt \pi} \int_0^\infty \frac{e^{-u}}{\sqrt u} \, e^{-\pi^2 t^2 |\xi|^2 / u} \, du . $$ {#eq:hmx-subordination}
@thm:ftr-gaussian gereğince $a^{n/2} e^{-\pi a |x|^2}$ fonksiyonunun dönüşümü $e^{-\pi |\xi|^2 / a}$'dır. $a = \frac{u}{\pi t^2}$ gerekir. Bu fonksiyonların aynı ortalaması şudur:
$$ \frac{1}{\sqrt \pi} \int_0^\infty \frac{e^{-u}}{\sqrt u} \Big( \frac{u}{\pi t^2} \Big)^{n/2} e^{-u |x|^2 / t^2} \, du = \frac{t^{-n}}{\pi^{(n+1)/2}} \int_0^\infty u^{\frac{n-1}{2}} e^{-u (1 + |x|^2/t^2)} \, du , $$
ve son integral $\Gamma\big( \frac{n+1}{2} \big) \big( 1 + \frac{|x|^2}{t^2} \big)^{-(n+1)/2}$'dir.

::: definition def:hmx-poisson (Poisson çekirdeği ve genişlemesi)
$\mathbb{R}^{n+1}_+ = \{(x, t) : x \in \mathbb{R}^n, \, t > 0\}$ yarı uzayının Poisson çekirdeği şudur:
$$ P_t(x) = c_n \frac{t}{(t^2 + |x|^2)^{(n+1)/2}} , \qquad c_n = \frac{\Gamma\big( \frac{n+1}{2} \big)}{\pi^{(n+1)/2}} . $$ {#eq:hmx-poisson}
$1 \le p \le \infty$ ve $f \in L^p(\mathbb{R}^n)$ için $f$'nin Poisson genişlemesi $u(x, t) = P_t * f(x)$'tir.
:::

::: lean def:hmx-poisson
:::

::: proposition prop:hmx-poisson (Poisson çekirdeğinin özellikleri) {lean="none: this library has only the positivity of the kernel"}
1. $P_t > 0$, $\int P_t \, dx = 1$ ve $\hat{P_t}(\xi) = e^{-2\pi t |\xi|}$'dir.
2. $f \in L^p(\mathbb{R}^n)$, $1 \le p \le \infty$ için $u$ fonksiyonu $\mathbb{R}^{n+1}_+$'da harmoniktir.
3. $f \in L^p(\mathbb{R}^n)$ ve her $x$ için $\sup_{t > 0} |u(x, t)| \le Mf(x)$'tir.
:::

::: proof
*Madde 1.* $P_t$'nin pozitif Gauss fonksiyonlarının bir ortalaması olduğunu hesapladık. Bunların her birinin integrali $1$'dir ve $\frac{1}{\sqrt\pi} e^{-u} u^{-1/2}$ ağırlığının integrali $\frac{1}{\sqrt\pi} \Gamma(\frac12) = 1$'dir. Demek ki Tonelli teoremi gereğince $\int P_t = 1$'dir ve Fubini teoremi dönüşümü integralin altında almamıza izin verir. Bu, @eq:hmx-subordination eşitliğini verir.

*Madde 2.* $X = (x, t)$ ve $N = n + 1$ olsun. $X \ne 0$ için $\Delta |X|^{-N} = 2N |X|^{-N-2}$ ve $\partial_t |X|^{-N} = -N t |X|^{-N-2}$'dir. Demek ki $\Delta ( t |X|^{-N} ) = t \, \Delta |X|^{-N} + 2 \, \partial_t |X|^{-N} = 0$'dır ve $P_t(x)$, $(x, t)$'ye göre harmoniktir. Yarı uzayda küçük bir yuvardaki $(x, t)$'ler için $P_t(x - y)$ ve mertebesi en çok $2$ olan türevleri en çok $C (1 + |y|)^{-n-1}$'dir. Bu fonksiyon her $p'$ için $L^{p'}$'dedir, dolayısıyla integralin altında türev alabiliriz (@thm:mct-parameter-derivative) ve $\Delta u = 0$'dır.

*Madde 3.* $P_t = (P_1)_t$'dir ve $P_1$, integrali $1$ olan kendi radyal majorantıdır. @thm:hmx-majorant teoremini kullanın.
:::

## Teğetsel olmayan limitler

$u$, yarı uzayın sınırında $f$'ye geri döner mi? Hemen her $x$ için, $(x, 0)$'a giden ve yarı uzayın sınırına fazla yaklaşmayan her yol boyunca $f(x)$ limitini istiyoruz. $\beta > 0$ için $\{(y, t) : |y - x| < \beta t\}$ kümesi, tepesi $(x, 0)$'da olan bir konidir. Her $\beta > 0$ için, $(y, t)$ bu koninin içinde $(x, 0)$'a giderken $u(y, t) \to L$ ise yarı uzay üzerindeki bir $u$ fonksiyonunun $x$'te $L$ **teğetsel olmayan limit**i (nontangential limit) vardır.

::: theorem thm:hmx-fatou (Teğetsel olmayan limitler) {lean="none: the proof needs the bound of the Poisson extension by the maximal function, which this library has not stated yet"}
$1 \le p \le \infty$ ve $f \in L^p(\mathbb{R}^n)$ olsun ve $u$ onun Poisson genişlemesi olsun.

1. Her $\beta > 0$ ve her $x$ için
$$ \sup_{|y - x| < \beta t} |u(y, t)| \le C_\beta \, Mf(x) , \qquad C_\beta = (2 + 2\beta^2)^{(n+1)/2} . $$ {#eq:hmx-cone-maximal}
2. $f$'nin her $x$ [[lebesgue-point|Lebesgue noktasında]], dolayısıyla hemen her $x$ için, $u$'nun teğetsel olmayan limiti $f(x)$'tir.
:::

::: proof
*Çekirdeklerin bir karşılaştırması.* $|y - x| < \beta t$ olsun. Her $z$ için $|x - z|^2 \le 2|y - z|^2 + 2\beta^2 t^2$'dir, dolayısıyla $t^2 + |x - z|^2 \le (2 + 2\beta^2)(t^2 + |y - z|^2)$'dir. Demek ki
$$ P_t(y - z) \le C_\beta \, P_t(x - z) \qquad (|y - x| < \beta t) . $$ {#eq:hmx-kernel-shift}

*Madde 1.* @eq:hmx-kernel-shift gereğince $|u(y, t)| \le C_\beta \int P_t(x - z) |f(z)| \, dz$'dir ve @thm:hmx-majorant gereğince bu en çok $C_\beta Mf(x)$'tir.

*Madde 2.* $x$, $f$'nin bir Lebesgue noktası olsun ve $h(z) = |f(z) - f(x)|$ koyun. $\int P_t = 1$ olduğundan @eq:hmx-kernel-shift, $|y - x| < \beta t$ için şunu verir:
$$ |u(y, t) - f(x)| \le \int P_t(y - z) \, h(z) \, dz \le C_\beta \int P_t(x - z) \, h(z) \, dz . $$
$\varepsilon > 0$ olsun. Her $r \le \delta$ için $h$'nin $B_r(x)$ üzerindeki ortalaması en çok $\varepsilon$ olacak biçimde bir $\delta > 0$ vardır. Son integrali $|x - z| = \delta$'da ayırın.

*$x$'in yakınında.* $P_t 1_{B_\delta(0)}$ çekirdeği, integrali en çok $1$ olan, yarıçapın azalan bir fonksiyonudur. $L_s$ katmanları, yarıçapı en çok $\delta$ olan yuvarlardır. Demek ki @eq:hmx-layers, bu çekirdek ve $h$ fonksiyonu için, $h$'nin yalnızca yarıçapı en çok $\delta$ olan yuvarlar üzerindeki ortalamalarını gerektirir ve $|x - z| < \delta$ üzerindeki integral en çok $\varepsilon$'dur.

*$x$'ten uzakta.* $P_t^\delta = P_t 1_{\{|\cdot| \ge \delta\}}$ olsun. Hölder eşitsizliği gereğince
$$ \int_{|x - z| \ge \delta} P_t(x - z) \, h(z) \, dz \le \lVert P_t^\delta \rVert_{p'} \lVert f \rVert_p + |f(x)| \, \lVert P_t^\delta \rVert_1 . $$
$t \to 0$ için $\lVert P_t^\delta \rVert_\infty \le c_n t \delta^{-n-1} \to 0$ ve $\lVert P_t^\delta \rVert_1 = \int_{|y| \ge \delta/t} P_1 \, dy \to 0$'dır. $1 < p' < \infty$ için $\lVert P_t^\delta \rVert_{p'}^{p'} \le \lVert P_t^\delta \rVert_\infty^{p'-1} \lVert P_t^\delta \rVert_1$'i kullanırız. Demek ki uzak parça her $p$ için $0$'a gider.

Demek ki konide $|u(y, t) - f(x)|$'in üst limiti her $\varepsilon$ için en çok $C_\beta \varepsilon$'dur, dolayısıyla $0$'dır. @thm:ldiff-lebesgue-differentiation gereğince hemen her nokta bir Lebesgue noktasıdır.
:::

2\. madde yoğun bir sınıf gerektirmez, dolayısıyla $p = \infty$ için de geçerlidir. Doğru üzerinde $f = 1_{[0, 1]}$ bloğu için $u(x, t) = \frac1\pi \big( \arctan \frac{x}{t} + \arctan \frac{1 - x}{t} \big)$'dir. Bu, $(x, t)$ noktasının aralığı gördüğü açının $\frac1\pi$ katıdır. @fig:hmx-cone, bu açının sabit olduğu yayları gösterir. $x = \frac12$ sınır noktasında konideki bütün yollar $1$ değerine götürür. $x = 0$ uç noktasında yaylar birbirine kavuşur ve bir yol boyunca limit yolun yönüne bağlıdır.

::: figure fig:hmx-cone {fig=n13-hmx-cone width=0.95}
Sol: $\frac12$ noktası üzerinde bir $|y - \frac12| < t$ konisi ve $1_{[0,1]}$'in $u$ Poisson genişlemesinin $\frac14$, $\frac12$ ve $\frac34$ değerlerini aldığı yaylarla birlikte yarı düzlem. Sağ: $u(y, t)$'nin konide $t$ yüksekliğindeki en büyük ve en küçük değeri. $t = \frac14$'te bunlar $0.705$ ve $0.648$'dir ve $t \to 0$ için ikisi de $1$'e gider.
:::

::: check chk:hmx-kernels
1. $c_2$'yi bulun ve $n = 2$ için $P_t(x)$'i yazın.
2. Doğru üzerinde $k(x) = \frac{1}{1 + x^2}$ olsun. $\sup_t |f * k_t|$'yi $Mf$ ile sınırlayın.
3. Doğru üzerinde $f = 1_{(0, \infty)}$ olsun. Sabit tutulan $s \in \mathbb{R}$ ve $t \to 0$ için $u(st, t)$'nin limitini bulun. Bu, @thm:hmx-fatou hakkında ne söyler?
:::
